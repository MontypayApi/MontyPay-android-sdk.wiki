
This page describes the Akurateco Android SDK CAPTURE Adapter.

# Overview

CAPTURE request is used to submit previously authorized transaction (created by SALE request with parameter auth = Y).

Hold funds will be transferred to Merchants account.

![](https://user-images.githubusercontent.com/85153851/122348660-10251400-cf54-11eb-969f-1c329519fe5d.gif)

# CAPTURE

1. The CAPTURE Adapter operation method based on the cardholder data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [AkuratecoCaptureCallback].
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
    callback: AkuratecoCaptureCallback
)
```

2. The CAPTURE Adapter operation method based on the hash data:

```
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param amount the amount for capture. Only one partial capture is allowed. Numbers in the form XXXX.XX (without leading zeros).
 * @param callback the [AkuratecoCaptureCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    hash: String,
    @Nullable
    amount: Double?,
    @NonNull
    callback: AkuratecoCaptureCallback
)
```
3. The ``AkuratecoCaptureCallback`` results:

| Result  | Description |
| ------------- | ------------- |
| ``AkuratecoCaptureResult.Success``  | success result.  |
| ``AkuratecoCaptureResult.Decline``  | result with the decline reason.  |

[Go to CREDITVOID](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/CREDITVOID)

![](https://user-images.githubusercontent.com/85153851/122368628-2b991a80-cf66-11eb-96d2-e7123e7507ee.png)

Website: [https://www.montypay.com](https://www.montypay.com)

Phone: +961-1-748847

Email: support@montypay.com

Address: MontyPay - Swizerland 



© 2021 MontyPay. All rights reserved.