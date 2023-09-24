```php
/** @var \Omnipay\Tokenflex\Gateway $gateway */
$gateway = Omnipay::create('Tokenflex');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setTestMode(true);

/** @var \Omnipay\Tokenflex\Message\PurchaseRequest $purchase */
$purchase = $gateway->purchase();

$purchase
    /** 
     * Üye iş yeri tarafında ödeme işlemine ait unique referans bilgisi. 
     * Her istekte farklı değer gönderilmelidir. 
     * Aynı ReferenceId değeri ile ikinci bir istek geldiğinde işlem reddedilir. 
     */ 
    ->setTransactionId(8237647823648)
    ->setCashierInfo('Kasiyer bilgisi.')
    /**
     * Ürüne ait servis numarası. Yemek için 7000 değeri gönderilecek.
     */
    ->setServiceId(\Omnipay\Tokenflex\Constants\Services::FOOD)
    ->setAmount('10.12') // Tutar.
    ->setSalesMediaType(\Omnipay\Tokenflex\Constants\SalesMediaTypes::CardNo);
    
$card = new \Omnipay\Common\CreditCard();
$card->setNumber('1344956223833654');

$purchase->setCard($card);

/** @var \Omnipay\Tokenflex\Message\PurchaseResponse $purchase_response */
$purchase_response = $purchase->send();

/** @var \Omnipay\Tokenflex\Models\PurchaseResponseModel $purchase_response_data */
$purchase_response_data = $purchase_response->getData();
```