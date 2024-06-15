# Primary Key og Foreign Key

## Primary Key

PRIMARY KEY identificere alle records i en tabel. PRIMARY KEY skal have UNIQUE values og kan ikke have NULL values. En tabel kan kun have en PRIMARY KEY fordi det er unikt, og PRIMARY KEY can godt have flere fields eller columns.

```sql
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    PRIMARY KEY (ID)
);
```
Det bruges til at identificere ting i databasen.

## Foreign Key

Et FOREIGN KEY bruges til at stoppe h andlinger som kan ødelægge links mellem tabeller. FOREIGN KEY er et field (eller collection af fields) i en tabel som refererer til PRIMARY KEY. Tabellen med FOREIGN KEY bliver kaldt "child table" og den tabel med PRIMARY KEY kaldes "parent table"
```sql
CREATE TABLE Orders (
    OrderID int NOT NULL,
    OrderNumber int NOT NULL,
    PersonID int,
    PRIMARY KEY (OrderID),
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);
```
# Important Commands
```sql
SELECT - extracts data from a database
UPDATE - updates data in a database
DELETE - deletes data from a database
INSERT INTO - inserts new data into a database
CREATE DATABASE - creates a new database
ALTER DATABASE - modifies a database
CREATE TABLE - creates a new table
ALTER TABLE - modifies a table
DROP TABLE - deletes a table
CREATE INDEX - creates an index (search key)
DROP INDEX - deletes an index
```