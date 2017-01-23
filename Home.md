Welcome to the nc-util-ejabberd-conf wiki!

## Timestamp update trigger

> Trigger auto update timestamp for offline message on `archive` table

Convert time zone online: 

<http://www.epochconverter.com/>

<https://time.is/UTC>

```sql
DELIMITER $$
DROP TRIGGER IF EXISTS `before_insert_archive`$$
CREATE TRIGGER `before_insert_archive` BEFORE INSERT ON `archive`
FOR EACH ROW
BEGIN
	-- verify timestamp
    SET @XML = NEW.xml;
    SET @KEY = "stamp='";
    SET @DELAY_L = LOCATE("stamp='",@XML) + LENGTH(@KEY);
    SET @DELAY_R = LOCATE("'>Offline Storage</delay>",@XML);
    SET @TIME_STAMP =  (CASE WHEN @DELAY_R > @DELAY_L THEN SUBSTRING(@XML, @DELAY_L, @DELAY_R - @DELAY_L) ELSE NULL END);
    IF @TIME_STAMP IS NOT NULL THEN
         SET NEW.timestamp = ROUND(UNIX_TIMESTAMP(CONVERT_TZ(@TIME_STAMP, '+00:00', @@global.time_zone))*1000000);
    END IF;

    -- verify seen
    SET @USER_NAME = NEW.username;
    SET @FULL_PEER = NEW.peer;

    SET @NEW_PEER = SUBSTRING_INDEX(@FULL_PEER, '@', 1);
    SET @JSON = NEW.txt;

	SET @KEY = "id='";
	SET @DELAY_L = LOCATE(@KEY, @JSON) + LENGTH(@KEY);
	SET @DELAY_R = LOCATE("' xmlns=", @JSON);
	SET @MID = SUBSTRING(@JSON, @DELAY_L, @DELAY_R - @DELAY_L);

	SET @COUNT_R = (SELECT COUNT(*) FROM archive WHERE username = @NEW_PEER AND peer LIKE CONCAT(@USER_NAME, '@%') AND xml LIKE CONCAT('%', @MID, '%') AND txt LIKE '%"read":true%');

	IF @COUNT_R > 0 THEN
		SET NEW.txt = REPLACE(NEW.txt, '"seen":false', '"seen":true');
	END IF;
END
$$
DELIMITER ;
```
## Last message trigger
```sql
--
-- Table structure for table `last_message`
--
DROP TABLE IF EXISTS `last_message`;
CREATE TABLE `last_message` (
  `peer1` varchar(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `peer2` varchar(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `body` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `timestamp` BIGINT UNSIGNED NOT NULL,
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `last_message`
  ADD PRIMARY KEY (`peer1`,`peer2`);

-- after insert trigger

DELIMITER $$
DROP TRIGGER IF EXISTS `after_insert_archive`$$
CREATE TRIGGER `after_insert_archive` AFTER INSERT ON `archive`
FOR EACH ROW 
BEGIN
  SET @NEW_PEER = SUBSTRING_INDEX(NEW.peer, '@', 1);
  SET @NEW_TXT = NEW.txt;
  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      
      INSERT INTO last_message (peer1, peer2, body, timestamp) VALUES (NEW.username, @NEW_PEER, @NEW_TXT, NEW.timestamp);

    ELSE

      UPDATE last_message SET body = @NEW_TXT, timestamp = NEW.timestamp WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;

    END IF;

END
$$
DELIMITER ;

-- after update trigger

DELIMITER $$
DROP TRIGGER IF EXISTS `after_update_archive`$$
CREATE TRIGGER `after_update_archive` AFTER UPDATE ON `archive`
FOR EACH ROW 
BEGIN
  SET @NEW_PEER = SUBSTRING_INDEX(NEW.peer, '@', 1);
  SET @NEW_TXT = NEW.txt;
  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      
      SET @NEW_TXT = (SELECT REPLACE(NEW.txt, '"read":true', '"read":false'));
      INSERT INTO last_message (peer1, peer2, body, timestamp) VALUES (NEW.username, @NEW_PEER, @NEW_TXT, NEW.timestamp);

    ELSE

      UPDATE last_message SET body = NEW.txt, timestamp = NEW.timestamp WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;

    END IF;

END
$$
DELIMITER ;

-- after delete trigger

DELIMITER $$
DROP TRIGGER IF EXISTS `after_delete_archive`$$
CREATE TRIGGER `after_delete_archive` AFTER DELETE ON `archive`
FOR EACH ROW 
BEGIN
  SET @OLD_PEER = SUBSTRING_INDEX(OLD.peer, '@', 1);
  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer1 = OLD.username AND peer2 = @OLD_PEER AND body = OLD.txt);
    IF @COUNT > 0 THEN
        DELETE FROM `last_message` WHERE peer1 = OLD.username AND peer2 = @OLD_PEER;
    END IF;
END
$$
DELIMITER ;
```

## Read counter trigger
```sql
--
-- Table structure for table `read_counter`
--
DROP TABLE IF EXISTS `read_counter`;
CREATE TABLE `read_counter` (
  `peer1` varchar(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `peer2` varchar(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `counter` int NOT NULL,
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `read_counter`
  ADD PRIMARY KEY (`peer1`,`peer2`);

-- after insert trigger

DELIMITER $$
DROP TRIGGER IF EXISTS `after_insert_archive`$$
CREATE TRIGGER `after_insert_archive` AFTER INSERT ON `archive`
FOR EACH ROW 
BEGIN
  SET @NEW_PEER = SUBSTRING_INDEX(NEW.peer, '@', 1);
  
  SET @COUNT = (SELECT COUNT(*) FROM read_counter WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      
      INSERT INTO read_counter (peer1, peer2, counter) VALUES (NEW.username, @NEW_PEER, 1);

    ELSE
      SET @COUNTER = (SELECT counter FROM read_counter WHERE peer1 = NEW.username AND peer2 = @NEW_PEER) + 1;
      UPDATE read_counter SET counter = @COUNTER WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;

    END IF;

END
$$
DELIMITER ;

-- after update trigger

DELIMITER $$
DROP TRIGGER IF EXISTS `after_update_archive`$$
CREATE TRIGGER `after_update_archive` AFTER UPDATE ON `archive`
FOR EACH ROW 
BEGIN
  SET @NEW_PEER = SUBSTRING_INDEX(NEW.peer, '@', 1);
  
  SET @COUNT = (SELECT COUNT(*) FROM read_counter WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      
      INSERT INTO read_counter (peer1, peer2, counter) VALUES (NEW.username, @NEW_PEER, 1);

    ELSE
      IF LOCATE('"read":true', NEW.txt) > 0 THEN
		SET @COUNTER = (SELECT counter FROM read_counter WHERE peer1 = NEW.username AND peer2 = @NEW_PEER) - 1;
      	UPDATE read_counter SET counter = @COUNTER WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;
      END IF;
    END IF;

END
$$
DELIMITER ;

-- after delete trigger

DELIMITER $$
DROP TRIGGER IF EXISTS `after_delete_archive`$$
CREATE TRIGGER `after_delete_archive` AFTER DELETE ON `archive`
FOR EACH ROW 
BEGIN
  SET @OLD_PEER = SUBSTRING_INDEX(OLD.peer, '@', 1);
  SET @COUNT = (SELECT COUNT(*) FROM read_counter WHERE peer1 = OLD.username AND peer2 = @OLD_PEER);
    IF @COUNT > 0 THEN
        DELETE FROM read_counter WHERE peer1 = OLD.username AND peer2 = @OLD_PEER;
    END IF;
END
$$
DELIMITER ;
```

***
# Last message and read counter
```sql
--
-- Table structure for table `last_message`
--
DROP TABLE IF EXISTS `last_message`;
CREATE TABLE `last_message` (
  `peer1` varchar(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `peer2` varchar(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `body` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `timestamp` BIGINT UNSIGNED NOT NULL,
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `last_message`
  ADD PRIMARY KEY (`peer1`,`peer2`);

--
-- Table structure for table `read_counter`
--
DROP TABLE IF EXISTS `read_counter`;
CREATE TABLE `read_counter` (
  `peer1` varchar(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `peer2` varchar(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `counter` int NOT NULL,
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `read_counter`
  ADD PRIMARY KEY (`peer1`,`peer2`);

-- after insert trigger

DELIMITER $$
DROP TRIGGER IF EXISTS `after_insert_archive`$$
CREATE TRIGGER `after_insert_archive` AFTER INSERT ON `archive`
FOR EACH ROW 
BEGIN
  SET @NEW_PEER = SUBSTRING_INDEX(NEW.peer, '@', 1);
  SET @NEW_TXT = NEW.txt;
  -- read_counter
  SET @COUNT = (SELECT COUNT(*) FROM read_counter WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      INSERT INTO read_counter (peer1, peer2, counter) VALUES (NEW.username, @NEW_PEER, 1);
    ELSE
      SET @COUNTER = (SELECT counter FROM read_counter WHERE peer1 = NEW.username AND peer2 = @NEW_PEER) + 1;
      UPDATE read_counter SET counter = @COUNTER WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;
    END IF;

  -- last_message
  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      INSERT INTO last_message (peer1, peer2, body, timestamp) VALUES (NEW.username, @NEW_PEER, @NEW_TXT, NEW.timestamp);
    ELSE
      UPDATE last_message SET body = @NEW_TXT, timestamp = NEW.timestamp WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;
    END IF;

END
$$
DELIMITER ;

-- after update trigger

DELIMITER $$
DROP TRIGGER IF EXISTS `after_update_archive`$$
CREATE TRIGGER `after_update_archive` AFTER UPDATE ON `archive`
FOR EACH ROW 
BEGIN
  SET @NEW_PEER = SUBSTRING_INDEX(NEW.peer, '@', 1);
  SET @NEW_TXT = NEW.txt;
  -- read_counter
  SET @COUNT = (SELECT COUNT(*) FROM read_counter WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      INSERT INTO read_counter (peer1, peer2, counter) VALUES (NEW.username, @NEW_PEER, 1);
    ELSE
      IF LOCATE('"read":true', @NEW_TXT) > 0 THEN
        SET @COUNTER = (SELECT counter FROM read_counter WHERE peer1 = NEW.username AND peer2 = @NEW_PEER) - 1;
        UPDATE read_counter SET counter = @COUNTER WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;
      END IF;
    END IF;

  -- last_message
  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      SET @NEW_TXT = (SELECT REPLACE(NEW.txt, '"read":true', '"read":false'));
      INSERT INTO last_message (peer1, peer2, body, timestamp) VALUES (NEW.username, @NEW_PEER, @NEW_TXT, NEW.timestamp);
    ELSE
      IF LOCATE('"read":true', @NEW_TXT) > 0 THEN
        UPDATE last_message SET body = @NEW_TXT, timestamp = NEW.timestamp WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;
      END IF;
    END IF;


END
$$
DELIMITER ;

-- after delete trigger

DELIMITER $$
DROP TRIGGER IF EXISTS `after_delete_archive`$$
CREATE TRIGGER `after_delete_archive` AFTER DELETE ON `archive`
FOR EACH ROW 
BEGIN
  SET @OLD_PEER = SUBSTRING_INDEX(OLD.peer, '@', 1);

  -- read_counter
  SET @COUNT = (SELECT COUNT(*) FROM read_counter WHERE peer1 = OLD.username AND peer2 = @OLD_PEER);
    IF @COUNT > 0 THEN
        DELETE FROM read_counter WHERE peer1 = OLD.username AND peer2 = @OLD_PEER;
    END IF;

  -- last_message
  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer1 = OLD.username AND peer2 = @OLD_PEER AND body = OLD.txt);
    IF @COUNT > 0 THEN
        DELETE FROM `last_message` WHERE peer1 = OLD.username AND peer2 = @OLD_PEER;
    END IF;

END
$$
DELIMITER ;
```





