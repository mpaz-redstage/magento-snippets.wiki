```console
mysqldump -u magento -pmagento magento > redding.backup.sql;
```

```console
n98-magerun2.phar db:dump --compression="gzip" --strip="@stripped" --add-time="suffix"
```