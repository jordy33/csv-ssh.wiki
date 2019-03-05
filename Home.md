Welcome to the csv wiki!

```
 /var/lib/mysql-files
```

```
CREATE TABLE csv (id INT);
ALTER TABLE csv ADD COLUMN c01 VARCHAR(256);
ALTER TABLE csv ADD COLUMN c02 VARCHAR(256);
ALTER TABLE csv ADD COLUMN c03 VARCHAR(256);
ALTER TABLE csv ADD COLUMN c04 VARCHAR(256);
ALTER TABLE csv ADD COLUMN c05 decimal(10,6);
ALTER TABLE csv ADD COLUMN c06 decimal(10,6);
ALTER TABLE csv ADD COLUMN c07 decimal(10,6);
ALTER TABLE csv ADD COLUMN c08 VARCHAR(256);
ALTER TABLE csv ADD COLUMN c09 decimal(10,6);
ALTER TABLE csv ADD COLUMN c10 VARCHAR(256);
ALTER TABLE csv ADD COLUMN c11 decimal(10,6);
ALTER TABLE csv ADD COLUMN c12 decimal(10,6);
ALTER TABLE csv ADD COLUMN c13 decimal(10,6);
ALTER TABLE csv ADD COLUMN c14 decimal(10,6);
ALTER TABLE csv ADD COLUMN c15 VARCHAR(256);
ALTER TABLE csv ADD COLUMN c16 decimal(10,6);
ALTER TABLE csv ADD COLUMN c17 decimal(10,6);
ALTER TABLE csv ADD COLUMN c18 decimal(10,6);
```

```
mysqlimport --ignore-lines=1 \
            --fields-terminated-by=, \
            --local -u gpscontrol \
            --columns=c01,c02,c03,c04,c05,c06,c07,c08,c09,c10,c11,c12,c13,c14,c15,c16,c17,c18 \
            -p jetvan \
             /var/lib/mysql-files/csv.csv
```
Add index
```
SET @i=0;   
update csv set id=(@i:=@i+1);
```
Output
```
SELECT * INTO OUTFILE '/var/lib/mysql-files/table.csv'
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\n'
FROM csv;
```

```
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
locale-gen en_US.UTF-8
```