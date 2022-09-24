### SSMTP configuration


1. Sign in to your Google Account.<br>
2. Go to **Security** >  **Less secure app access** . Click  **Turn on access** .<br>
<img width="778" alt="allow access" src="https://user-images.githubusercontent.com/22894897/155022065-514ede27-ad2c-45dc-8197-f112b013e61f.png"><br>
<img width="778" alt="gmail account settings" src="https://user-images.githubusercontent.com/22894897/155022067-a634a449-b1cf-4ac4-a92f-c7e35e146d30.png"><br>
3. Open email settings<br>
<img width="778" alt="imap settings" src="https://user-images.githubusercontent.com/22894897/155022063-a3b20b5f-52c9-4b19-be70-763dc68199b0.png"><br>
4. Enable POP/IMAP<br>
<img width="778" alt="imap pop enabled" src="https://user-images.githubusercontent.com/22894897/155022062-5361bc21-1b74-405f-baa5-7a90b06e6b31.png"><br>



   Notes:

      1. Less secure app access is not available for accounts with 2-step verification
         enabled. Such accounts need an application-specific password to grant
         access.



1. Enter the email address to send emails from (gmail)

   * The email you will use to send email alerts to the same and/or other email addresses.
   * Example: miemail@gmail.com
2. Enter the email password

* It won't be shown in the screen, this will provide the RaspberryPi access to your email for the only purpose to use it to send email alerts.

3. Enter email(s) to send error alerts.

* You can add as many emails as you want, but they have to be sorrounded by single quotes and separated by a comma.
* Example: 'email1@email.com', 'email2@email.com'
* The provider doesn't matter, could be any valid email address.
