Welcome to the librenms wiki!
```
sudo service mysql restart
sudo service mysql start
sudo service mysql status

CREATE DATABASE librenms;
DROP DATABASE librenms;
SHOW DATATBASES;
CREATE USER 'librenmsuser'@'localhost' IDENTIFIED BY '123456';
CREATE USER 'librenmstest'@'localhost' IDENTIFIED BY '123456';
GRANT ALL ON librenms.* TO 'librenmstest'@'localhost' IDENTIFIED BY '123456' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```
# Websites
```
https://community.librenms.org/
https://www.itzgeek.com/how-tos/linux/how-to-add-devices-to-librenms-monitoring-tool.html

```
