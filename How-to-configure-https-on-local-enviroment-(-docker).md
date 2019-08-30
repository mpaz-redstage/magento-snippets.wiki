Create the cert:  
`openssl req –new –newkey rsa:2048 –nodes –keyout server.key –out server.csr`  

Install:  
`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/apache.key -out /etc/apache2/ssl/apache.crt`  

Configure the apache2 with ssl using port 443: 
`
<vhost  ....
SSLEngine on
SSLCertificateFile /etc/apache2/ssl/apache.crt
SSLCertificateKeyFile /etc/apache2/ssl/apache.key
...  
`
enable ssl:  
`a2enmod ssl`  

if you are using docker, you need to enable port 443 on docker-compose.yaml.  