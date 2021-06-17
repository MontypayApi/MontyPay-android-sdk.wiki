This page describes MontyPay Android SDK GET_TRANS_DETAILS Adapter.

# Overview

Gets all history of transactions by the order.

![](https://user-images.githubusercontent.com/85153851/122382517-abc57d00-cf72-11eb-83ec-1c849da21d06.gif)

# GET_TRANS_DETAILS

1. The GET_TRANS_DETAILS Adapter operation method based on the cardholder data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param callback the [AkuratecoGetTransactionDetailsCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    payerEmail: String,
    @NonNull
    cardNumber: String,
    @NonNull
    callback: AkuratecoGetTransactionDetailsCallback
)

```

2. The GET_TRANS_DETAILS Adapter operation method based on the hash data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param callback the [AkuratecoGetTransactionDetailsCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    hash: String,
    @NonNull
    callback: AkuratecoGetTransactionDetailsCallback
)

```

The `AkuratecoGetTransactionDetailsCallback` results:

|Result|	Description|
|-------------|-----------|
|`AkuratecoGetTransactionDetailsResult.Success`|	success result.|

[Go to RECURRING_SALE](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/RECURRING_SALE)

![](https://user-images.githubusercontent.com/85153851/122368628-2b991a80-cf66-11eb-96d2-e7123e7507ee.png)

Website: [https://www.montypay.com](https://www.montypay.com)

Phone: +961-1-748847

Email: support@montypay.com

Address: MontyPay - Swizerland 



© 2021 MontyPay. All rights reserved.
