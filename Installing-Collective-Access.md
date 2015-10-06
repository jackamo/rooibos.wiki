SSH into the server then follow these instructions:
## 1. Install dependencies
### Either batch install:
```cd / && sudo apt-get update && sudo apt-get install apache2 php5 mysql-client-core-5.5 php5-mysql GraphicsMagick ImageMagick exiftool git && sudo apt-get install mysql-server-5.5```
MySQL is last because it'll ask for a password. We use 'root' by default.
### Or go step by step:
1.  Navigate to the root directory with ```cd /```
2. ```sudo apt-get update```
3. ```sudo apt-get install apache2```
4. ```sudo apt-get install php5```
5. ```sudo apt-get install mysql-client-core-5.5```
6. ```sudo apt-get install php5-mysql```
7. ```sudo apt-get install mysql-server-5.5``` and choose the password "root"
8. ```sudo apt-get install GraphicsMagick```
9. ```sudo apt-get install ImageMagick```
10. ```sudo apt-get install exiftool```
11. ```sudo apt-get install git```

## 2. Set up the database
1. Enter the database with ```mysql -u root -p``` and password "root"
2. Create the database with ```create database collectiveaccess;```
3. Call ```show databases;``` and ensure that the collectiveaccess database is now listed
4. Grant privileges to the user with ```grant all on collectiveaccess.* to 'ca_user'@'localhost' identified by 'ca_password';```
5. Exit MySQL with ```exit```

## 3. Set up PHP
1. Open the php.ini file in a text editor, e.g. ```sudo nano /etc/php5/cli/php.ini```
2. Set the value of ```post_max_size``` to ```100```
3. Set the value of ```upload_max_filesize``` to ```25```
4. Set the value of ```memory_limit``` to ```-1``` (no limit)

## 4. Clone the repository to ```/opt/```
1. Change current directory and clone the GitHub repository:
  * ```cd /opt/ && sudo git clone https://github.com/collectiveaccess/providence.git vic-ca```

## 5. Set up Collective Access
1. Enter the vic-ca directory with ```cd /opt/vic-ca/```
2. Rename the setup file with ```sudo cp setup.php-dist setup.php```
3. Open the setup.php file in an editor, e.g. ```sudo nano setup.php``` then update the following fields:
  * ```_CA_DB_USER_``` => ```'ca_user'```
  * ```_CA_DB_PASSWORD_``` => ```'ca_password'```
  * ```_CA_DB_DATABASE_``` => ```'collectiveaccess'```
  * ```_CA_ADMIN_EMAIL_``` => ```youremail@example.com```
  * ```_CA_ALLOW_INSTALLER_TO_OVERWRITE_EXISTING_INSTALLS_```  =>  ```true```
  * ```_CA_ALLOW_DRAG_AND_DROP_PROFILE_UPLOAD_IN_INSTALLER_```  =>  ```true```
  * ```_CA_ENABLE_DEBUG_OUTPUT_```  =>  ```true```
4. Give write permissions to all users on the following directories:
  * ```sudo chmod a+w app/tmp && sudo chmod a+w vendor/ezyang/htmlpurifier/library/HTMLPurifier/DefinitionCache && sudo chmod a+w media```
5. Link the www directory to the vic-ca directory with the following:
  * ```sudo ln -s /opt/vic-ca/ /var/www/html/ca15```
6. Ensure you can load Collective Access at the url ```http://<your-ip>/ca15/```
7. If you cannot, [try turning it off and back on again](https://fangirlfatale.files.wordpress.com/2014/09/it-crowd-2.jpg?w=500) ```sudo service apache2 restart```