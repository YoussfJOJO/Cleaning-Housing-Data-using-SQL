# Nashville Housing Data Cleaning — SQL

A SQL Server practice project focused on preparing a Nashville housing dataset for analysis.

## What the SQL script covers
- Standardizing sale-date values into a date column.
- Filling missing property addresses by matching parcel records.
- Splitting property and owner addresses into separate fields.
- Standardizing `SoldAsVacant` values.
- Identifying potential duplicate records with `ROW_NUMBER()`.
- Removing selected source columns after transformation.

## Technologies
- Microsoft SQL Server
- T-SQL

## Run it
1. Obtain the Nashville Housing dataset separately; it is not included in this repository.
2. Load it into a SQL Server database.
3. Update the database and table references in `NashvilleHousing.sql`.
4. Review each statement and run against a copy of the source table first.

## Important
The script contains `UPDATE` and `ALTER TABLE ... DROP COLUMN` statements that modify data and schema. The duplicate section currently identifies duplicate rows; it does not delete them. Back up your data and inspect each transformation before execution.
