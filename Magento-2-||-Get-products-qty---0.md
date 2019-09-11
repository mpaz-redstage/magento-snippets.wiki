```sql
SELECT
    i.sku,
    k.qty
FROM
    catalog_product_entity i
RIGHT JOIN cataloginventory_stock_item k ON
    i.entity_id = k.item_id
WHERE 
    k.qty < 1
GROUP BY
    i.sku
ORDER BY
    i.sku ASC
```