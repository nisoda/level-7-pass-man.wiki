## 1. Installation  
Level 7 has used the following tools to create the Pass Man application. For best results, please install the versions listed below:  
* Java Version 7.0  
* Eclipse Mars (4.5)  
* MySQL Workbench Version 6.3.4  
* MySQL Server 5.6  

## 2. Set-up  
Once you have installed the aforementioned applications we can begin the set-up process.  

**MySQL Server**  
Open MySQL Server and create a connection called **passman** and set the root password to **password**.  
You then want to create a database user called **passmandb** with the password **passmandb**.

**MySQL Workbench**  
Open MySQL Workbench and sign in to the connection you just created above.  
In order to create a schema, you want to open the 'PASSMANDB.mwb' file that has been included in this repository. In the toolbar, select 'Database' and then 'Forward Engineer'. Use the wizard to create the schema using the 'PASSMANDB.mwb'.  
Once the schema is created, open the 'data-load-scripts.sql' file, which has also been provided in this repository. Double-click on the 'passman' database in databases list to select and then run the script. This is to verify that the script runs without any errors.  

**Eclipse**  
Open Eclipse and go to the menu bar. Click 'File' the scroll to and click 'Import'. There should be a pop-up Import window. Find the 'Git' folder and click the arrow on the left to view the folder's contents. Select 'Projects from Git' and click the 'Next' button at the bottom of the pop-up window.  
Select 'Clone URI' and click the 'Next' button again. Copy and paste the following URL into the URI text field and click the 'Next' button:  
https://github.com/nisoda/level-7-pass-man.git  
Select the 'master' branch and click the 'Next' button. Then choose the directory where you wish to store the repository files and click the 'Next' button.  
Make sure the button for 'Import existing Eclipse projects' is selected and click the 'Next' button.  
Finally, click the 'Finish' button.  

If there are any problems please contact us via the Contact Us page.  

## 3. Run the Application  
In Eclipse, there is a toolbar. In the toolbar there should be a green play button (green circle with a white triangle in the center). If you hover over this button, a small text box should appear briefly with the word 'Run'. Click this button.  
The Pass Man application should start.  

Need to finish the rest of the user guide on how to use the application.

This is just a placeholder for the following:

The User Guide should describe step by step how to use your program, given the code in the GitHub directory. This should be easy to follow, even for fairly non-technical people. Include screenshots.