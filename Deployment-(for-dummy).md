_This is step-by-step instruction on how to install Fabric Lab Scheduler website. This page is intended for people with little or no background knowledge on installing a website. For compacted version, please refer to this [page](https://github.com/vaimi/Fab-Lab-Scheduler/wiki/Deployment)._
To run commands on remote Linux server, we use a program called Putty, you can download it [here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
For convenience reason, assume that our server's hostname is fablab.oulu.fi 

## 1. Install the requirements:
- PHP 5.4+
- MySQL 5.0+

There are several choices to install PHP and MySQL in software packages such as Xampp, WampServer, EasyPHP... In this example, we use Xampp on CentOS. Instruction on how to install Xampp on different OSes can be found [here](https://www.apachefriends.org/faq_linux.html).
- **Step 1**: go to https://www.apachefriends.org/download.html and download the lastest Xampp version. The downloaded file should have name like this: xampp-linux-*-installer.run
- **Step 2**: upload the file to CentOS server
- **Step 3**: use Putty to login to server
- **Step 4**: run the following commands (replace * to fit your downloaded file)

> chmod 755 xampp-linux-*-installer.run

> sudo ./xampp-linux-*-installer.run

- **Step 5**: to start xampp, run

> sudo /opt/lampp/lampp start

## 2. Install the website
- **Step 1**: download the website from [repository](https://github.com/vaimi/Fab-Lab-Scheduler/archive/master.zip) as zip and unzip it
- **Step 2**: upload the content of the zip file to **/opt/lampp/htdocs/fablab**
- **Step 3**: run your local web browser and go to http://fablab.oulu.fi/phpmyadmin/, login with account "root", password blank
