# Overview
This page contains the instructions on how to handle the registrations of new client and demo databases. Unfortunately, handling the database is done manually in order to be published to live. The shared web hosting server does not allowed to programmatically create a database on the live database server. So process described below are done locally then manually import the application to the live server. This is the same for demo and client database.

## Register Demo Database
1. Open Visual Studio Code and open Reserbiz workspace directory.
2. Run the Web API application by running the cli command below.
```cmd
cd .\ReserbizAPP.API\
dotnet watch run
```
3. Open Postman application.
4. Open request tab _Reserbiz Application/Clients/Register new demo_.
5. Make sure the request URL is pointing to the localhost web api server.
6. Go to Body tab, provide request payload with the information of the client. See example below. Click the Send button.
```json
{
    "name": "Twice Inc.",
    "firstname": "Jihyo",
    "middlename": "Park",
    "lastname": "Park",
    "emailAddress": "park.jihyo@gmail.com",
    "contactnumber": "09979476977"
}
```
7. An email will be sent afterwards to the email address provided on the request payload. See example email content below.
``` 
Hi Jihyo Park,

Get started on your test period!

Here, your login information comes to a demo account that shows what Reserbiz looks like and how it can help you with your business.

Login to Reserbiz. You can already log in and see Reserbiz on your own.

Company: Twice Inc.
Username: jipa
Password: Starta123

Your test period is valid until Oct 28, 2021

We hope you enjoy it!
Reserbiz
```
8. The process above involve the creation of database demo on the local SQL server. Open SQL Server Management Studio application and locate the newly created database. Create a backup of this database and place it on _D:\Database\Backup_ directory because we will manually import it on the live database server.
9. On the SSMS application, connect to the local database server. Run the script below to get the information of the newly created demo database. This data will be later used on the next step.
```sql
SELECT TOP 1 * FROM Clients WHERE [Type] = 1 ORDER BY Id DESC
```
10. On the SSMS application, connect to the database live server **sql5104.site4now.net** using the username **db_a727c0_dbreserbizsyssql_admin**, password can be found on Keepass. Open a new query window and run the script provided below. Use the column values of the newly created demo client information from the script provided on the previous step to supply on the following variables below on the script.

```sql
USE db_a727c0_dbreserbizsyssql;

-- Insert new client information
DECLARE @companyName AS NVARCHAR(MAX)
DECLARE @dbname AS NVARCHAR(MAX)
DECLARE @dbhashname AS NVARCHAR(MAX)
DECLARE @contactinfo AS NVARCHAR(MAX)
DECLARE @datejoined AS DATETIME
DECLARE @datecreated AS DATE
DECLARE @dbtype AS INT

SET @companyName = '<CompanyName>'
SET @dbname = '<DatabaseName>'
SET @dbhashname = 'DatabaseHasName'
SET @contactinfo = '<ContactNumber>' 
SET @datejoined = '<DateJoined>'
SET @datecreated = '<DateCreated>'
SET @dbtype = 1 -- (1) Demo (2) Regular

INSERT INTO Clients (
	Name
	, DBName
	, DBHashName
	, Description
	, ContactNumber
	, DateJoined
	, DateEnded
	, IsActive
	, IsDelete
	, DateDeleted
	, DateDeactivated
	, DateCreated
	, DateUpdated
	, Type
) VALUES (
	@companyName, 
	@dbname, 
	@dbhashname
	,NULL
	, @contactInfo
	, @datejoined
	, ''
	, 1	
	, 0	
	, ''
	, ''
	, @datecreated
	, ''
	, @dbtype
)

```
11. At this point, we will now import the database to live server. To do this, login to the hosting server website. Account credentials is available on Keepass.
12. Proceed to _Database -> MSSSQL_. Click the **Add Database** button. This will open up a dialog. On the database name field, make sure to enter the database name, the only thing that we will provide on the field is the portion of the database name after the prefix **db_a727c0_**. Example: demo36 so the final name is db_a727c0_demo36. For the password field, we will provide a standard password which is **Starta123**.
13. Back from step #8, we have created a backup of the newly created database. Now, we will import it on the live database server. On the hosting webserver, go to **Files**. From the list of directory, select folder named **db**. From this folder, upload the database backup file.
14. Back on the _Databases -> MSSSQL_, click the **Restore** option on the database that we recently created. From the restore page, go to the **From My Account** tab. From the left panel, locate the database backup file that we have just uploaded from the previous step and click **Submit** button. This will start the process of restoring the database. This will normally take just few minutes.
14. Back on the _Databases -> MSSSQL_, click on More icon -> Database User Manager menu option. On this page, we will assign the shared database user credentials on the newly restored database. This credentials will be used on the connection string. 