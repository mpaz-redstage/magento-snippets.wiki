## Folder to remove
```sh
rm -rf var/view_preprocessed/* var/cache/* var/page_cache/* var/tmp/* var/generation/* pub/static/frontend/* var/generation/* var/di/* pub/static/* generated/*
```
```bash
php bin/magento c:f && 
&& php bin/magento c:c && 
php bin/magento setup:upgrade && 
php bin/magento setup:di:compile && 
php bin/magento indexer:reindex && 
php bin/magento setup:static-content:deploy -f
```
