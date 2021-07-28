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
8. The process above involve the creation of database demo on the local SQL server. Open SQL Server Management Studio application and locate the newly created database. Create a backup of this database because we will manually import it on the live database server.
9. On the SSMS application, 

