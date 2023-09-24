```php
/** @var \Omnipay\Tokenflex\Gateway $gateway */
$gateway = Omnipay::create('Tokenflex');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setTestMode(true);

/** @var \Omnipay\Tokenflex\Message\FetchTransactionRequest $fetchTransaction */
$fetchTransaction = $gateway->fetchTransaction();

$fetchTransaction
    /** 
     * Ödeme işlemi için gönderilmiş id.
     */ 
    ->setTransactionId(8237647823648);

/** @var \Omnipay\Tokenflex\Message\FetchTransactionResponse $fetchTransaction_response */
$fetchTransaction_response = $fetchTransaction->send();

/** @var \Omnipay\Tokenflex\Models\FetchTransactionResponseModel $fetchTransaction_response_data */
$fetchTransaction_response_data = $fetchTransaction_response->getData();

/**
 * Status
 * 0-InProgress :Satıl isteği alındı,
 * 1-WaitingInquiry:İşleme onay verildi, terminal sorgulaması bekleniyor,
 * 2-WaitingConfirmation:İşlem sorgulaması yapıldı, konfirmasyon bekleniyor,
 * 3- Succeeded: İşlem konfirm edildi / Başarılı,
 * 4- Rollbacked: İşlem reverse edildi,
 * 5- Rejected: İşlem reject edildi,
 * 6- Voided: İşlem iptal edildi,
 * 7- WaitingOtpValidation:Otp doğrulaması bekleniyor.
 */
$fetchTransaction_response_data->Data->Status;

$fetchTransaction_response_data->Data->StatusMessage;
```
