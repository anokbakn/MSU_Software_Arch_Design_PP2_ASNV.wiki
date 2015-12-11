Please first download xampp web server from the  zip folder inside the Professional_Practice_2_php folder.

download both the Kite folder and the Professional_Practice_1 folder. Place Professional_Practice_1 in the place of your choosing.

then before you use the systhem put the Kite folder inside the Xampp's htdocs folder or your _**local**_ web server's public_html folder so it can be available as a web app locally.



then inside the kite folder find the db_location.txt file and replace that location with the location of the BAMS7.db file inside your Professional_Practice_1 folder.

Please don't add anything but the path to the BAMS7.db file to your db_location.txt file. It should be the path, going from the Kite folder which is at this point inside the htdocs folder.

then on your web browser enter:
http://localhost/kite/Trade_Net/home/index



To start the Professional_Pactice_1:
please keep every single one of these files into the same folder.
From the command line navigate to that folder and enter:
java -classpath ".;sqlite-jdbc-3.8.11.2.jar" BankSystem
Thank you.


