service mysql stop

sudo mkdir /var/run/mysqld

chown mysql: /var/run/mysqld/

sudo mysqld_safe --skip-grant-tables --skip-networking &

mysql --user=root mysql

UPDATE mysql.user SET authentication_string=PASSWORD('moderno2018')  WHERE User='root' AND Host='%';

flush privileges;

mysqladmin -u root -p shutdown