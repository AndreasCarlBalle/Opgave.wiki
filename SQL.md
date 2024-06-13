# Primary Key og Foreign Key

Et primary key er en unik identifier i en database som fx CPR-nummer, telefon-nummer osv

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

Et foreign key bruges til at stoppe handlinger som ville ødelægger connections mellem links i et table.