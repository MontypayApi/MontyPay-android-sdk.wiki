This page describes MontyPay Android SDK GET_TRANS_STATUS Adapter.

# Overview

Gets order status from Payment Platform.

![](https://user-images.githubusercontent.com/85153851/122381273-6785ad00-cf71-11eb-8354-bbe1566734b5.gif)

# GET_TRANS_STATUS

1. The GET_TRANS_STATUS Adapter operation method based on the cardholder data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param callback the [AkuratecoGetTransactionStatusCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    payerEmail: String,
    @NonNull
    cardNumber: String,
    @NonNull
    callback: AkuratecoGetTransactionStatusCallback
)

```

2. The GET_TRANS_STATUS Adapter operation method based on the hash data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param callback the [AkuratecoGetTransactionStatusCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    hash: String,
    @NonNull
    callback: AkuratecoGetTransactionStatusCallback
)

```

The `AkuratecoGetTransactionStatusCallback` results:

|Result|	Description|
|--------------|-----------|
|`AkuratecoGetTransactionStatusResult.Success`|	success result.|

[Go to GET_TRANS_DETIALS](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/GET_TRANS_DETAILS)

![](https://user-images.githubusercontent.com/85153851/122368628-2b991a80-cf66-11eb-96d2-e7123e7507ee.png)

Website: [https://www.montypay.com](https://www.montypay.com)

Phone: +961-1-748847

Email: support@montypay.com

Address: MontyPay - Swizerland 



© 2021 MontyPay. All rights reserved.