ขั้นตอนแรก
https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-14-04
และตั้งให้ clinet connect เข้ามา 
https://www.youtube.com/watch?v=43UYh5xBIP0


CREATE USER 'agent'@'10.130.23.85' IDENTIFIED BY 'agent2017'; // ip ไครเอน
GRANT ALL ON *.* TO 'agent'@'10.130.23.85';
 flush privileges;

