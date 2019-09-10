Today I had a difficult problem to fix.
products was not adding to cart, and the admin was not opening.

so, I had to set to NULL, all the domains from cookie:
```sql
SELECT * FROM `core_config_data` WHERE `path` LIKE '%cookie%'
```