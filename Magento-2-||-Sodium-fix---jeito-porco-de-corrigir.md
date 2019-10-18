To fix this error:
```php
Fatal error: Uncaught TypeError: Return value of Magento\Framework\Encryption\Adapter\SodiumChachaIetf::decrypt() must be of the type string, boolean returned in /var/www/html/vendor/magento/framework/Encryption/Adapter/SodiumChachaIetf.php:68 Stack trace: #0 /var/www/html/vendor/magento/framework/Encryption/Encryptor.php(373): Magento\Framework\Encryption\Adapter\SodiumChachaIetf->decrypt('\x82\xF3\x90\x92\xA8+\xF9\xA6\xF7Yw\xFCFKR...') #1 /var/www/html/vendor/magento/module-config/Model/Config/Backend/Encrypted.php(111): Magento\Framework\Encryption\Encryptor->decrypt('gvOQkqgr+ab3WXf...') #2 /var/www/html/generated/code/Magento/Config/Model/Config/Backend/Encrypted/Interceptor.php(37): Magento\Config\Model\Config\Backend\Encrypted->processValue('0:3:gvOQkqgr+ab...') #3 /var/www/html/vendor/magento/framework/App/Config/MetadataConfigTypeProcessor.php(131): Magento\Config\Model\Config\Backend\Encrypted\Interceptor->processValue('0:3:gvOQkqgr+ab...') #4 /var/www/html/vendor/magento/framework/App/Config/MetadataConfigTypeP in /var/www/html/vendor/magento/framework/Encryption/Adapter/SodiumChachaIetf.php on line 68
```
```php

Edit this file: `vendor/magento/framework/Encryption/Adapter/SodiumChachaIetf.php`
<?php
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
​
declare(strict_types=1);
​
namespace Magento\Framework\Encryption\Adapter;
​
/**
 * Sodium adapter for encrypting and decrypting strings
 */
class SodiumChachaIetf implements EncryptionAdapterInterface
{
    /**
     * @var string
     */
    private $key;
​
    /**
     * Sodium constructor.
     * @param string $key
     */
    public function __construct(
        string $key
    ) {
        $this->key = $key;
    }
​
    /**
     * Encrypt a string
     *
     * @param string $data
     * @return string string
     */
    public function encrypt(string $data): string
    {
        $nonce = random_bytes(SODIUM_CRYPTO_AEAD_CHACHA20POLY1305_IETF_NPUBBYTES);
        $cipherText = sodium_crypto_aead_chacha20poly1305_ietf_encrypt(
            (string)$data,
            $nonce,
            $nonce,
            $this->key
        );
​
        return $nonce . $cipherText;
    }
​
    /**
     * Decrypt a string
     *
     * @param string $data
     * @return string
     */
    public function decrypt(string $data): string
    {
        $nonce = mb_substr($data, 0, SODIUM_CRYPTO_AEAD_CHACHA20POLY1305_IETF_NPUBBYTES, '8bit');
        $payload = mb_substr($data, SODIUM_CRYPTO_AEAD_CHACHA20POLY1305_IETF_NPUBBYTES, null, '8bit');
​
        $plainText = sodium_crypto_aead_chacha20poly1305_ietf_decrypt(
            $payload,
            $nonce,
            $nonce,
            $this->key
        );
        if ($plainText == false)
        {
            return "";
        }
        return $plainText;
    }
}
```