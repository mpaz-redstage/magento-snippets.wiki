```console
export _USER='root'; \
export _IP='00.00.00'; \
export _FILE='/home/www.whitemountainshoes.com/files/html/whitemountain_2019-09-12_121205.sql.gz'; \
export _DESTINY='/var/www/redstage/m2/white-mountain-shoes-m2'; \
\
scp -o ServerAliveInterval=60 \
$_USER@$_IP:$_FILE \
$_DESTINY
```