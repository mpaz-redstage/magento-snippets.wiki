## Extract database and compact

### Using https://github.com/netz98/n98-magerun2
```bash
-bash-4.2$ /opt/rh/rh-php72/root/usr/bin/php -d memory_limit=3G ~/n98-magerun2.phar db:dump --compression="gzip" --strip="@stripped" --add-time="suffix"
```

### Using mysqldump
```bash
mysqldump --user=root --single-transaction cupid-dev | sed -e 's/DEFINER[ ]*=[ ]*[^*]*\*/\*/' | gzip > dump_cupid.sql.gz
```
