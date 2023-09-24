```php
/** @var \Omnipay\Tokenflex\Gateway $gateway */
$gateway = Omnipay::create('Tokenflex');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setTestMode(true);

/** @var \Omnipay\Tokenflex\Message\CompletePurchaseRequest $complete_purchase */
$complete_purchase = $gateway->completePurchase();

$complete_purchase
    /** 
     * Ödeme işlemi için gönderilmiş id.
     */ 
    ->setTransactionId(8237647823648)
    ->setAmount('10.12');

/** @var \Omnipay\Tokenflex\Message\CompletePurchaseResponse $complete_purchase_response */
$complete_purchase_response = $complete_purchase->send();

/** @var \Omnipay\Tokenflex\Models\CompletePurchaseResponseModel $complete_purchase_response_data */
$complete_purchase_response_data = $complete_purchase_response->getData();

$complete_purchase_response->isSuccessful();
```
