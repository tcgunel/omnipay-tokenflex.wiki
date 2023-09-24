```php
/** @var \Omnipay\Tokenflex\Gateway $gateway */
$gateway = Omnipay::create('Tokenflex');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setTestMode(true);

/** @var \Omnipay\Tokenflex\Message\VerifyOtpRequest $verifyOtp */
$verifyOtp = $gateway->verifyOtp();

$verifyOtp
    /** 
     * Ödeme işlemi için gönderilmiş id.
     */ 
    ->setTransactionId(8237647823648)
    ->setAmount('10.12')
    ->setOtpCode(123456);

/** @var \Omnipay\Tokenflex\Message\VerifyOtpResponse $verifyOtp_response */
$verifyOtp_response = $verifyOtp->send();

/** @var \Omnipay\Tokenflex\Models\VerifyOtpResponseModel $verifyOtp_response_data */
$verifyOtp_response_data = $verifyOtp_response->getData();

$verifyOtp_response->isSuccessful();
```
