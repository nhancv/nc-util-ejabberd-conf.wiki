Welcome to the nc-util-ejabberd-conf wiki!

## Trigger auto update timestamp for offline message on `archive` table
Test: 

http://www.epochconverter.com/

https://time.is/UTC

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


