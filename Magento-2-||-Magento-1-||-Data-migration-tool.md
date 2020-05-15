1 - Instalar o data migration tool na mesma versao do magento 2. Exemplo:
Magento 2.3.1 -> Data migration tool 2.3.1;

2 - Criar arquivo por patch 
patches/vendor/magento/data-migration-tool/etc/opensource-to-opensource/1.7.0.2/config.xml
com as configuracoes da migração

3 - Importar banco magento 1 e magento 2 no mesmo servidor mysql, e entrar com as configurações dos banco de dados no config.xml (item 2)

4 - Alterar configuracoes de timeout e packet no phpmyadmin.
no phpmyadmin, entrar em variaveis, e buscar por:
wait timeout -> de 600 pra 6000
max allowed packet -> alterar para 1.073.741.824

bin/magento migrate:data -r -a /var/www/html/vendor/magento/data-migration-tool/etc/opensource-to-opensource/1.7.0.2/config.xml
