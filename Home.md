Welcome to the nc-util-ejabberd-conf wiki!

## Timestamp update trigger

> Trigger auto update timestamp for offline message on `archive` table

Convert time zone online: 

<http://www.epochconverter.com/>

<https://time.is/UTC>

```sql
DELIMITER $$
CREATE TRIGGER `update_delay_timestamp` BEFORE INSERT ON `archive`
FOR EACH ROW
BEGIN
    SET @XML = NEW.xml;
    SET @KEY = "stamp='";
    SET @DELAY_L = LOCATE("stamp='",@XML) + LENGTH(@KEY);
    SET @DELAY_R = LOCATE("'>Offline Storage</delay>",@XML);
    SET @TIME_STAMP =  (CASE WHEN @DELAY_R > @DELAY_L THEN SUBSTRING(@XML, @DELAY_L, @DELAY_R - @DELAY_L) ELSE NULL END);
    IF @TIME_STAMP IS NOT NULL THEN
         SET NEW.timestamp = ROUND(UNIX_TIMESTAMP(CONVERT_TZ(@TIME_STAMP, '+00:00', @@global.time_zone))*1000000);
    END IF;
END
$$
DELIMITER ;
```
## Last message trigger

> Trigger auto update on new table called last_message with the rules is: insert/update with double record a->b and b->a, but only delete with specific peer

```sql
--
-- Table structure for table `last_message`
--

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
CREATE TRIGGER `after_insert_archive` AFTER INSERT ON `archive`
FOR EACH ROW 
BEGIN
  SET @NEW_PEER = SUBSTRING_INDEX(NEW.peer, '@', 1);
  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      INSERT INTO last_message (peer1, peer2, body, timestamp) VALUES (NEW.username, @NEW_PEER, NEW.txt, NEW.timestamp); 
    ELSE
      UPDATE last_message SET body = NEW.txt, timestamp = NEW.timestamp WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;
    END IF;

  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer2 = NEW.username AND peer1 = @NEW_PEER);
    IF @COUNT = 0 THEN 
      INSERT INTO last_message (peer1, peer2, body, timestamp) VALUES (@NEW_PEER, NEW.username, NEW.txt,  NEW.timestamp); 
    ELSE
      UPDATE last_message SET body = NEW.txt, timestamp = NEW.timestamp WHERE peer2 = NEW.username AND peer1 = @NEW_PEER;
    END IF;

END
$$
DELIMITER ;


-- after update trigger

DELIMITER $$
CREATE TRIGGER `after_update_archive` AFTER UPDATE ON `archive`
FOR EACH ROW 
BEGIN
  SET @NEW_PEER = SUBSTRING_INDEX(NEW.peer, '@', 1);
  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer1 = NEW.username AND peer2 = @NEW_PEER);
    IF @COUNT = 0 THEN
      INSERT INTO last_message (peer1, peer2, body, timestamp) VALUES (NEW.username, @NEW_PEER, NEW.txt, NEW.timestamp); 
    ELSE
      UPDATE last_message SET body = NEW.txt, timestamp = NEW.timestamp WHERE peer1 = NEW.username AND peer2 = @NEW_PEER;
    END IF;

  SET @COUNT = (SELECT COUNT(*) FROM last_message WHERE peer2 = NEW.username AND peer1 = @NEW_PEER);
    IF @COUNT = 0 THEN 
      INSERT INTO last_message (peer1, peer2, body, timestamp) VALUES (@NEW_PEER, NEW.username, NEW.txt,  NEW.timestamp); 
    ELSE
      UPDATE last_message SET body = NEW.txt, timestamp = NEW.timestamp WHERE peer2 = NEW.username AND peer1 = @NEW_PEER;
    END IF;

END
$$
DELIMITER ;

-- after delete trigger

DELIMITER $$
CREATE TRIGGER `delete_last_message` AFTER DELETE ON `archive`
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





