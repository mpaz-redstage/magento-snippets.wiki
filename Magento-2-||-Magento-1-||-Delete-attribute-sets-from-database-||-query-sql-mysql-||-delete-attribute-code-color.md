```
delete magento.eav_attribute_option
	from magento.eav_attribute_option
    left join magento.eav_attribute_option_value on magento.eav_attribute_option_value.option_id = magento.eav_attribute_option.option_id
   	where 
        magento.eav_attribute_option.attribute_id = 90 and 
        magento.eav_attribute_option_value.value in 
        (
            select 
                #eov.store_id as eov_store_id,
                eov.value as evo_value 
                #eov.option_id as eov_option_id, 
                #eo.option_id as eo_option_id, 
                #eo.attribute_id
            from 
                magento1.eav_attribute_option_value as eov 
                join magento1.eav_attribute_option as eo 
                    on eov.option_id = eo.option_id 
            where 
                eo.attribute_id=157 
                and eov.store_id = 0
            )
```