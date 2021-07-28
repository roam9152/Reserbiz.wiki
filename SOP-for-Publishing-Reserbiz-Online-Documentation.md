# Overview
Reserbiz application has its dedicated website for online documentation/reference. Below are the instructions for deploying the website to live.

## Procedures
1. Open Visual Studio Code and open Reserbiz workspace.
2. Switch to master branch and make sure that the branch is sync with the origin.
3. From within the visual studio code, open terminal window and run the cli command below which basically navigates to the Reserbiz online documentation project directory and generates distribution files for the website which will be deployed later.
```cmd
cd .\ReserbizOnlineDocumentation\
ng build --configuration production
```
4. After running the script above, this will create the files on dist/ReserbizOnlineHelp directory. 
5. Open FileZilla application and connect to the hosting server. Use the FTP account found on KeePass.
6. From the FileZilla application, on the Remote site panel, go to reserbiz-docs directory.
7. On the Local Site panel, navigate to the ~/ReserbizOnlineDocumentatation/dist/ReserbizOnlineHelp folder and move modified files from local site to remote site. I suggest to transfer all files except the files inside the assets folder. Transfer only files that were updated or newly added inside the assets folder.
8. After transferring, verify that the updates were deployed properly. Website can be accessed from this URL: [http://docs.reserbiz.com/](http://docs.reserbiz.com/)