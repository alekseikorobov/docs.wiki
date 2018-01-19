Полезная статья, но не пользовался [link](https://www.digitalocean.com/community/tutorials/linux-apache-mysql-php-lamp-ubuntu-16-04-ru)
### Установки
```bash
zypper install php7-gd php7-gettext php7-mbstring php7-mysql
zypper install php7.0-zip
zypper install php7-zip
zypper install apache2
zypper install mysql-workbench
```
### MySQL
меняем пароль для root пользователя
```
root# mysql -u root mysql
MariaDB [mysql]> SET PASSWORD FOR root@localhost=PASSWORD('new_pass');
Query OK, 0 rows affected (0.00 sec)
root# systemctl restart mysql
```

[Запуск Apache2](https://ru.opensuse.org/SDB:%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0_LAMP)\
Если запуск не работает [тут](https://www.linuxquestions.org/questions/linux-software-2/apache2-complains-%27sysconfig-d-include-conf%27-not-found-248319/) советуют выполнить:
```
/usr/sbin/rcapache2 start
```
Корневую директорию меняем тут
```
sudo vim /etc/apache2/default-server.conf
```