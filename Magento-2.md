## Update URL Magento 2

### Find the URLs Magento 2
```sql
select * from core_config_data where value like '%http%'
```

### Update URLs Magento 2
```sql
update core_config_data set value = 'http://domainname/' where path = 'web/unsecure/base_url';
update core_config_data set value = 'http://domainname/' where path = 'web/secure/base_url';
```