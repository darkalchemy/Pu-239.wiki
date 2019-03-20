I use ssmpt to send emails using my gmail credentials.

Edit /etc/ssmtp/ssmtp.conf
```
root=username@gmail.com
mailhub=smtp.gmail.com:587
hostname=smtp.gmail.com:587
UseSTARTTLS=YES
AuthMethod=LOGIN
AuthUser=username@gmail.com
AuthPass=password
FromLineOverride=yes
```

That's it!

If you are having any issues, look at the error log, ```/var/log/mail.log```.