```php
/** @var \Omnipay\Tokenflex\Gateway $gateway */
$gateway = Omnipay::create('Tokenflex');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setTestMode(true);

/** @var \Omnipay\Tokenflex\Message\VoidRequest $void */
$void = $gateway->void();

$void
    /** 
     * Ödeme işlemi için gönderilmiş id.
     */ 
    ->setTransactionId(8237647823648)
    ->setAmount('10.12');

/** @var \Omnipay\Tokenflex\Message\VoidResponse $void_response */
$void_response = $void->send();

/** @var \Omnipay\Tokenflex\Models\VoidResponseModel $void_response_data */
$void_response_data = $void_response->getData();

$void_response->isSuccessful();
```
