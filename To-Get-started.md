### INSTRUCTIONS TO GET STARTED WITH THE SYSTEM (The complete system is everything within the Professional_Practice_2_php folder).


1. Please first download xampp web server from https://www.apachefriends.org/download.html or use the local web server that you already own.

2. Download both the Kite folder and the Professional_Practice_1 folder. Place Professional_Practice_1 in the place of your choosing.

3. Then before you use the system put the Kite folder inside the Xampp's htdocs folder or your _**local**_ web server's public_html folder so it can be available as a web app locally.

4. Then inside the kite folder find the db_location.txt file and replace that location with the location of the BAMS7.db file inside your Professional_Practice_1 folder. Please don't add anything but the path to the BAMS7.db file to your db_location.txt file. It should be the path, going from within the Kite folder which is at this point inside the htdocs folder. **This is crucial for the web app to communicate with the database.** (for help please see contact below). 

5. Start the Xampp server.

6. Then on your web browser enter:
http://localhost/kite/Trade_Net/home/index

7. Make sure that you have the java Virtual Machine installed on your PC.

8. To start the Professional_Pactice_1:
please keep every single one of these files into the same folder.
From the command line navigate to that folder and enter:
java -classpath ".;sqlite-jdbc-3.8.11.2.jar" BankSystem

for admin use the username: TrentBoult     and password:    ABCDEFGH124
Then you can create a new customer, assign account to new customer also. Make sure to remember the customer ssn, which will be required to assign accounts.

If you need a customer that already has a brokerage account use username:  ArmandNokbak    and password:   ABCDEFGH124

CONTACT: If you have any questions email an499@msstate.edu

Thank you.

@authors: Armand Nokbak, Narendra Mallela, Srikar Devarakonda, Vijayant Kanwar.
12/11/2015


