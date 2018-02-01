## **No fedora 27:**

* ### **Para instalar o apache e o php basta executar o comando:**
   sudo dnf group install "Web Server"

* ### **Para instalar MySQL:**
   dnf install https://dev.mysql.com/get/mysql57-community-release-fc27-10.noarch.rpm

* ### **Para iniciar o apache e mysql utilize os comandos:**
   systemctl start httpd ## use restart after update

   systemctl start mysqld.service ## use restart after update

* ### **Para receber uma senha temporaria do mysql para o usuario root:**
   grep 'A temporary password is generated for root@localhost' /var/log/mysqld.log |tail -1

* ### **Para trocar a senha dê o comando e utilize a senha temporária e altere a senha:**
   /usr/bin/mysql_secure_installation

* ### **Colocar a pasta do EdiMM na pasta /var/www/html/ e acessar no browzer como localhost/EdiMM**

## **No Windows:**
* Instalar o software XAMPP para administrar o apache e o php 
* Utilizar o xampp-control para executar o apache e o php
* Colocar a pasta do EdiMM na pasta c:/xampp/htdocs/ e acessar no browzer como localhost/EdiMM
 
## **BANCO EdiMM**
* Para criar a tabela utilizada pelo EdiMM é utilizado o arquivo svgtable.sql que está em EdiMM/schema/
* É necessário trocar o usuário e senha do banco de dados nos dois arquivos encontrados em EdiMM/dml/