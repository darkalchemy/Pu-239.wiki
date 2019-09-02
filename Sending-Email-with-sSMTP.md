Pu-239 uses phpmailer to send email. The info below is no longer necessary.

I use ssmpt to send emails using my gmail credentials.

Edit /etc/ssmtp/ssmtp.conf
```
root=username@gmail.com
mailhub=smtp.gmail.com:587
hostname=yoursite.com
UseSTARTTLS=YES
AuthMethod=LOGIN
AuthUser=username@gmail.com
AuthPass=password
FromLineOverride=yes
```
And edit /etc/ssmtp/revaliases
```
root:username@gmail.com:smtp.gmail.com:587
mainuser:username@gmatil.com:smtp.gmail.com:587
```
I also chose to enable 2-factor authentication and add an 'App Password'.
If you prefer a less secure method, you may [allow less secure app access](https://devanswers.co/allow-less-secure-apps-access-gmail-account/).  
That's it!

If you are having any issues, look at the error log, ```/var/log/mail.log```.