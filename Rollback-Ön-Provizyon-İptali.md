```php
/** @var \Omnipay\Tokenflex\Gateway $gateway */
$gateway = Omnipay::create('Tokenflex');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setTestMode(true);

/** @var \Omnipay\Tokenflex\Message\RefundRequest $refund */
$refund = $gateway->refund();

$refund
    /** 
     * Ödeme işlemi için gönderilmiş id.
     */ 
    ->setTransactionId(8237647823648)
    ->setAmount('10.12');

/** @var \Omnipay\Tokenflex\Message\RefundResponse $refund_response */
$refund_response = $refund->send();

/** @var \Omnipay\Tokenflex\Models\RefundResponseModel $refund_response_data */
$refund_response_data = $refund_response->getData();

$refund_response->isSuccessful();
```
