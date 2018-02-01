## **No fedora 27: **

### **Para instalar o apache e o php basta executar o comando:**

sudo dnf group install "Web Server"

para instalar mysql:
dnf install https://dev.mysql.com/get/mysql57-community-release-fc27-10.noarch.rpm

para iniciar o apache e mysql utilize os comandos:
systemctl start httpd

systemctl start mysqld.service ## use restart after update

para receber uma senha temporaria do mysql pro usuario root:
grep 'A temporary password is generated for root@localhost' /var/log/mysqld.log |tail -1

para trocar a senha dê o comando e utilize a senha temporária e altere a senha:
/usr/bin/mysql_secure_installation

colocar a pasta do EdiMM na pasta /var/www/html/
e acessar no browzer como localhost/EdiMM

no windows:
Instalar XAMPP para administrar apache e php

utilizar o xampp-control para executar o apache e o php

colocar a pasta do EdiMM na pasta c:/xampp/htdocs/ e acessar no browzer como localhost/EdiMM
 
BANCO EdiMM
para criar a tabela utilizada pelo EdiMM é utilizado o arquivo svgtable.sql que está em EdiMM/schema/
é necessário trocar o usuário e senha do banco de dados nos dois arquivos encontrados em EdiMM/dml/