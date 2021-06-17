
This page describes the Akurateco Android SDK CREDITVOID Adapter.

# Overview

CREDITVOID request is used to complete both REFUND and REVERSAL transactions:

* REVERSAL transaction is used to cancel hold from funds on card account, previously authorized by AUTH transaction.

* REFUND transaction is used to return funds to card account, previously submitted by SALE or CAPTURE transactions.

![](https://user-images.githubusercontent.com/85153851/122379268-605d9f80-cf6f-11eb-998f-58bdab807ca0.gif)

# CREDITVOID

1. The CREDITVOID Adapter operation method based on the cardholder data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [AkuratecoCreditvoidCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    payerEmail: String,
    @NonNull
    cardNumber: String,
    @Nullable
    amount: Double?,
    @NonNull
    callback: AkuratecoCreditvoidCallback
)
```

2. The CREDITVOID Adapter operation method based on the hash data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [AkuratecoCreditvoidCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    hash: String,
    @Nullable
    amount: Double?,
    @NonNull
    callback: AkuratecoCreditvoidCallback
)

```

3. The `AkuratecoCreditvoidCallback` results:

|Result|	Description|
|---------|----------|
|`AkuratecoCreditvoidResult.Success`|	success result.|


[Go to GET_TRANS_STATUS](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/GET_TRANS_STATUS)

![](https://user-images.githubusercontent.com/85153851/122368628-2b991a80-cf66-11eb-96d2-e7123e7507ee.png)

Website: https://montypay.com

Phone: +961-1-748847

Email: support@montypay.com

Address: MontyPay - Swizerland