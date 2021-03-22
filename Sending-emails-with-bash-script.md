## [Resource](https://linuxhint.com/bash_script_send_email/)

* First enable less secure apps on the gmail account to be used (if using gmail)

```
sudo apt-get install ssmtp -y
nano /etc/ssmtp/ssmtp.conf
```
Add the following lines to the file
```
UseSTARTTLS=YES
FromLineOverride=YES
root=admin@example.com
mailhub=smtp.gmail.com:587
AuthUser=username@gmail.com
AuthPass=password
```