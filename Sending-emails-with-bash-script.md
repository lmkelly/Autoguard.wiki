### [Resource](https://vitux.com/how-to-use-gmail-from-the-ubuntu-terminal-to-send-emails/)
### [Resource2](https://linuxhint.com/bash_script_send_email/)

* First enable less secure apps on the gmail account to be used (if using gmail)

```
sudo apt-get install msmtp-mta
nano ~/.msmtprc
```
Add the following lines to the file
```
defaults
#change the location of the log file to any desired location.
logfile ~/msmtp.log
account gmail
auth on
host smtp.gmail.com
from <yourmail@gmail.com>
auth on
tls on
tls_trust_file /etc/ssl/certs/ca-certificates.crt
user <yourmail@gmail.com>
password <your-password>
port 587
#set gmail as your default mail server.
account default : gmail
```
Lock it down
```
chmod 600 .msmtprc
```
Install heirloom-mailx source
```
nano /etc/apt/sources.list
```
Add the following
```
deb http://security.ubuntu.com/ubuntu trusty-security main universe
```
Install heirloom-mailx
```
sudo apt-get update
sudo apt-get install heirloom-mailx
```
Create config file for mailx
```
nano ~/.mailrc
```
Add the following lines
```
set sendmail="/usr/bin/msmtp"
set message-sendmail-extra-arguments="-a gmail"
```
Example command to send mail
```
mail -s 'message subject' username@gmail.com <<< 'testing message body'
```