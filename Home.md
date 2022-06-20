# Premise
We had a document for set takkyu-navi, so before set up tkec, please set up takkyu-navi first: [How to set up takkyu-navi](https://github.com/lifemax/takkyu-navi/wiki/How-to-setup-Takkyu-navi)
# Environement
* Apache/2.4.6
* PHP 5.6.32
* Mysql 5.6.38

# Setup vagrant
Please download box here(password: ymk): [ec-cube box](https://19.gigafile.nu/1105-e1bcaacc1cb906e21a9df4e250b2aaaa6)

Please refer here (just replace folder name. ex: use tkec instead of takkyu-navi): [Set up vagrant](https://github.com/lifemax/takkyu-navi/wiki/How-to-setup-vagrant-enviroment)


**Note: in this step, modify same as below**
```
config.vm.synced_folder "../data", "/vagrant_data"
↓
config.vm.synced_folder "/local/path/to/tkec", "/var/www/html/tkec", id: "vagrant-root", :nfs => false, :owner => "apache", :group => "apache", :mount_options => ["dmode=7777,fmode=777"]
```
Ex:
> config.vm.synced_folder "D:/project/tkec", "/var/www/html/tkec", id: "vagrant-root", :nfs => false, :owner => "apache", :group => "apache", :mount_options => ["dmode=7777,fmode=777"]

# Install tkec
## 1. Delete existing takkyu-ec database from phpmyadmin
## 2. Download the latest tkec source and the latest `tkec` database in production
Please refer here to see the way to import data if you need: [Import data](https://github.com/lifemax/takkyu-navi/wiki/How-to-setup-Takkyu-navi#9-config-codeigniter-databasephp-file-to-connect-to-takkyu-ec-database)
## 3. Config host and domain
### Modify host

1. Go to C:\Windows\System32\drivers\etc , open file hosts in text editor.

Add following IP config (you can use any ip that you want, but please use diffrence your locall current takkyu-navi ip)

Ex:
if your current takkyu-navi ip/domain is: `192.168.33.10 local.takkyu-jp.com`
we suggest to use the following ip/domain for tkec
```
192.168.33.31 ec.local.takkyu-jp.com
```
### Modify vhost

1. access vagrant SSH;
```
$ vagrant ssh
```
if it require input password, please input: vagrant

2. add in /etc/httpd/conf.d/vhost.conf

```
$ sudo vi /etc/httpd/conf.d/vhost.conf
<VirtualHost *:80>
      DocumentRoot /var/www/html/tkec/html
      ServerName ec.local.takkyu-jp.com
      <Directory "/var/www/html/tkec">
           AllowOverride All
      </Directory>
</VirtualHost>
```
3. restart httpd
```
$ sudo service httpd restart
```

### Grant tkec sever connect to takkyu-navi sever, in takkyu-navi phpadmin, run below
```
CREATE USER 'root'@'{tkec ip}' IDENTIFIED BY 'root';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'{tkec ip}' IDENTIFIED BY '***' REQUIRE NONE WITH GRANT OPTION MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0;
CREATE DATABASE IF NOT EXISTS `root`;GRANT ALL PRIVILEGES ON `root`.* TO 'root'@'{tkec ip}';
GRANT ALL PRIVILEGES ON `root\_%`.* TO 'root'@'{tkec ip}';
```

## 4. Modify ec source config and synchronize to takkyu-navi config
1. Modify app/config/eccube/config.yml
```
force_ssl: 0
```
2. Modify app/config/eccube/constant.yml
```
cookie_domain: .local.takkyu-jp.com
takkyu_navi_cookie_expiration: 8640000
takkyu_navi_salt: ''
takkyu_navi_url: http://{takkyu-navi ip}/takkyu-navi
database_takkyu_navi:
    driver: 'pdo_mysql'
    host: '{takkyu-navi ip}'
    dbname: '{takkyu-navi database name}'
    port: '3306'
    user: 'root'
    password : 'root'
    charset: utf8
    defaultTableOptions: { collate: utf8_general_ci }
takkyu_navi_language: japanese
```
3. Modify app/config/eccube/database.yml
```
database:
    driver: 'pdo_mysql'
    host: 'localhost'
    dbname: 'tkec'
    port: ''
    user: 'root'
    password : 'root'
    charset: utf8
    defaultTableOptions: { collate: utf8_general_ci }
```

4. Run alter update user email to prevent we accidentaly send email to users, in tkec phpadmin, run alter bellow
```
UPDATE dtb_customer
SET email = concat('customer', customer_id, '@localhost.com')
WHERE email NOT LIKE 'ozawa.lifemax@gmail.com'
AND email NOT LIKE 'info2@takkyu-navi.jp'
AND email NOT LIKE 'info@takkyu-navi.jp';

UPDATE dtb_order
SET order_email = concat('customer', order_id, '_', COALESCE(customer_id, ''), '@localhost.com')
WHERE order_email NOT LIKE 'ozawa.lifemax@gmail.com'
AND order_email NOT LIKE 'info2@takkyu-navi.jp'
AND order_email NOT LIKE 'info@takkyu-navi.jp';

UPDATE `dtb_base_info` SET `email01` = 'ozawa.lifemax@gmail.com' WHERE `dtb_base_info`.`id` = 1;
UPDATE `dtb_base_info` SET `email02` = 'ozawa.lifemax@gmail.com' WHERE `dtb_base_info`.`id` = 1;
UPDATE `dtb_base_info` SET `email03` = 'ozawa.lifemax@gmail.com' WHERE `dtb_base_info`.`id` = 1;
UPDATE `dtb_base_info` SET `email04` = 'ozawa.lifemax@gmail.com' WHERE `dtb_base_info`.`id` = 1;
```
## 5. Change config in takkyu-navi to synchronize to tkec
Before we set up takkyu-navi withou synchronize to tkec, 
now after finish set up tkec, we should modify config in takkyu-navi

### Modify tkec database connection information
In takkyu-navi source, go to application/config/development/database.php
change
```
$db['takkyu_ec']['hostname'] = 'localhost';
$db['takkyu_ec']['username'] = 'root';
$db['takkyu_ec']['password'] = 'root';
$db['takkyu_ec']['database'] = 'tkec';
```
to
```
$db['takkyu_ec']['hostname'] = '{tkec ip}';
$db['takkyu_ec']['username'] = 'root';
$db['takkyu_ec']['password'] = 'root';
$db['takkyu_ec']['database'] = 'tkec';
```

### Grant takkyu-navi sever connect to tkec sever, in tkec phpadmin, run below
```
CREATE USER 'root'@'{takkyu-navi ip}' IDENTIFIED BY 'root';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'{takkyu-navi ip}' IDENTIFIED BY '***' REQUIRE NONE WITH GRANT OPTION MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0;
CREATE DATABASE IF NOT EXISTS `root`;GRANT ALL PRIVILEGES ON `root`.* TO 'root'@'{takkyu-navi ip}';
GRANT ALL PRIVILEGES ON `root\_%`.* TO 'root'@'{takkyu-navi ip}';
```

## 6. Result
* User page: http://ec.local.takkyu-jp.com/
* Admin page: http://ec.local.takkyu-jp.com/tkeccms/ (tkec/tkec1234)