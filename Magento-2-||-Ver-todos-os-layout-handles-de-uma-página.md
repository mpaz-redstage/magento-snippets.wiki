Abrir o arquivo   
```
src/vendor/magento/framework/View/Model/Layout/Merge.php
```   
encontrar a função `addHandle`, e substituir   
```php   
public function addHandle($handleName)
{
        if (is_array($handleName)) {
            foreach ($handleName as $name) {
                $this->handles[$name] = 1;
                echo $name . "<br/>";
            }
        } else {
            $this->handles[$handleName] = 1;
            echo $handleName . "<br/>";
        }
        return $this;
}
```