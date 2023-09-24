```php
/** @var \Omnipay\Tokenflex\Gateway $gateway */
$gateway = Omnipay::create('Tokenflex');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setTestMode(true);

/** @var \Omnipay\Tokenflex\Message\ResendOtpRequest $resendOtp */
$resendOtp = $gateway->resendOtp();

$resendOtp
    /** 
     * Ödeme işlemi için gönderilmiş id.
     */ 
    ->setTransactionId(8237647823648);

/** @var \Omnipay\Tokenflex\Message\ResendOtpResponse $resendOtp_response */
$resendOtp_response = $resendOtp->send();

/** @var \Omnipay\Tokenflex\Models\ResendOtpResponseModel $resendOtp_response_data */
$resendOtp_response_data = $resendOtp_response->getData();

$resendOtp_response->isSuccessful();
```
