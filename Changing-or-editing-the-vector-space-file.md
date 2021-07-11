*THE VECTOR SPACE FILE SHOULD HAVE VALUES THAT ARE **SPACE (NOT TAB!)** SEPARATED, WITH A NEW EMBEDDING ENTRY ON EACH LINE!!


You must always do three things:
1. Add the file to /home/vectorswebtool/vectors-webtool/data (see upload instrucions below)
2. Update the configuration file to reflect the name of the semspace (about line 19 in "
/home/vectorswebtool/vectors-webtool/config.ini". Then press "save file"
3. Reload the website by clicking the reload button at https://www.pythonanywhere.com/user/vectorswebtool/webapps/#tab_id_vectorswebtool_pythonanywhere_com




*If you want to edit, edit on your computer, delete the old semspace, and reupload the file.  You cannot edit such a large file on Pythonanywhere

*To upload a large file (>100MB) to Pythonanywhere, use the following command in your terminal:
rsync -avzhe ssh <LOCAL LOCATION OF FILE> vectorswebtool@ssh.pythonanywhere.com:/home/vectorswebtool/vectors-webtool/data

You'll have to enter the pword to the account.