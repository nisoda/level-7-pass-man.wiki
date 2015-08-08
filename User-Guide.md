## 1. Installation  
Level 7 has used the following tools to create the Pass Man application. For best results, please install the versions listed below:  
* Java Version 7.0  
* Eclipse Mars (4.5)  
* MySQL Workbench Version 6.3.4  
* MySQL Server 5.6  

## 2. Set-up  
Once you have installed the aforementioned applications we can begin the set-up process.  

**MySQL Server**  
Open MySQL Server and create a connection called _passman_ and set the root password to _password_.  
You then want to create a database user called _passmandb_ with the password _passmandb_.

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
The Pass Man application should start and this is what it should look like.  
![](http://i1081.photobucket.com/albums/j357/Lauren_Ogawa/Screen%20Shot%202015-08-07%20at%207.22.21%20PM_zpsqp1bi998.png)

**Registering**  
In order to register simply type your desired username and password into the fields and click the 'Register' button. Your account will be automatically created and you can log in immediately.  

**Logging In**  
Input your username and password into the appropriate fields and click the 'Login' button. It should take you to the following page.  

![](http://i1081.photobucket.com/albums/j357/Lauren_Ogawa/Screen%20Shot%202015-08-07%20at%207.17.38%20PM_zpstucejxzi.png)

From here you can access your password for an account, by simply by clicking on a row. The application will automatically copy the password to your computer's clipboard and you can paste it into the appropriate field for that account.  
  
**Add A New Site**  
To add a new site, click the 'Add' button and the following pop-up should appear. Input the appropriate information into the fields. Once you are done, click the 'Ok' button to add the new site.  
If at anytime you decide not to add the site, simply click the 'Cancel' button or the leftmost button at the top of the pop-up.  
![](http://i1081.photobucket.com/albums/j357/Lauren_Ogawa/Screen%20Shot%202015-08-07%20at%207.18.01%20PM_zpsrez80vat.png)  

**Deleting A Site**  
To delete a site, simply select the site you wish to get rid of. Then click the 'Delete' button. The site should be deleted immediately from the list.  

**Searching**  
To search, simply type what you are looking for in the the text box at the top of the application. Then click the 'Search' button and the application will look for the input. You can search for both websites and usernames. Here is a sample of what a simple search of website would look like:  
![](http://i1081.photobucket.com/albums/j357/Lauren_Ogawa/Screen%20Shot%202015-08-07%20at%207.53.43%20PM_zpslljcgwhu.png)