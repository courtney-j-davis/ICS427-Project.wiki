##Welcome to the Cipher Guardian wiki!

### What is Cipher Guardian?
Cipher Guardian is a local CLI password manager. With Cipher Guardian it allows you to securely store your login credentials for various applications. You can also use Cipher Guardian to create a cryptographically secure password. 

![image](https://github.com/Courtney-Davis808/ICS427-Project/assets/77418067/6d96cf08-78e9-4eea-9414-899dd20f74b3)

### Contact Us
Members
* Courtney Davis ([Github](https://github.com/Courtney-Davis808))
* Michael Chun ([Github](https://github.com/mhkfchun))
* Trey Yasunaga ([Githb](https://github.com/yertsti))

### User Guide
**Setup and Installation**
1. Get started by downloading the jar file found in and make sure you have Java 8 installed on your computer.
2. To run the application go to the directory that contains the jar file and enter the command ```java -jar ics427.jar login```.
   - If this is your first time using the app, you need to create a login, to do this use the -c flag like this ```java -jar ics427.jar login -c```.
   - This will prompt you to enter a username and password.
3. Once you do this you can then login, using the login command, and access your credentials.
4. Follow the prompts that are printed in the console to interact with the application.

After running the command initially, a CipherGuardian.db file will be generated. **Do not move this file from the location of the .jar file.** If moved from the location of the .jar file a new CipherGuardian.db file will be generated, which will have completely different information than the one provided including user accounts.

You may move the CipherGuardian.db file along with the .jar file and it will still keep the information provided. This is helpful if you are trying to make a more portable CipherGuardian to keep on a usb or other device.

**Key files generated for the user cannot be regenerated, so keep these safe.** Users will not be able to retrieve their login information without their .key file in the same folder as the .jar file. **Do not leave the key file inside of the same folder as the .jar file. This allows anyone to retrieve your passwords as long as they know your master password.

There is also the -u flag for the login command that lets you enter your username through the initial command instead of after. It would look something like this ```java -jar ics427.jar login -u username```.

**Features**
1. Create a new login
   - Creates a new login with a provided name, username, and (optional) password.
   - If no password is provided a password will be generated for you.
2. Retrieve login
   - Retrieves a login username and password for the user.
3. Edit login
   - Modify one or more parts of an existing login for the user.
4. Delete login
   - Deletes on of the logins associated with the user.
5. Delete account
   - Deletes the account and all logins associated with that user. Password is required before deleting the account.

### Disclaimer
This is a project for school purposes. It should be secure and function as intended, but there is always the chance of bugs or errors. Although we have done our best to protect your passwords, your data is ultimately your responsibility. Please use precaution and safe practices while using Cipher Guardian.

If the generated database is deleted or moved, then all user's credentials will be lost and a new database will be generated. The same goes for the generated key for each user account. Once lost, you will be unable to retrieve your .key file and will need to make a new account to receive a new key. You may log in and delete your old account and create a new one when generating a new .key file. You cannot move your old accounts to the new one through Cipher Guardian. This process must be done manually.

### Copyright
Apache license