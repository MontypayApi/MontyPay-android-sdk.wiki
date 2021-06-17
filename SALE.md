This page describes MontyPay Android SDK SALE Adapter.

# Overview

Payment Platform supports two main operation type: Single Message System (SMS) and Dual Message System (DMS).

* SMS is represented by SALE transaction. It is used for authorization and capture at a time. This operation is commonly used for immediate payments.

* DMS is represented by AUTH and CAPTURE transactions. AUTH is used for authorization only, without capture. This operation used to hold the funds on card account (for example to check card validity).

SALE request is used to make both SALE and AUTH transactions.

If you want to make AUTH transaction, you need to use parameter auth with value Y.

If you want to send a payment for the specific sub-account (channel), you need to use channel_id, that specified in your Payment Platform account settings.

![](https://user-images.githubusercontent.com/85153851/122377832-1a540c00-cf6e-11eb-9a97-67ce903c0894.gif)

# **SALE**
The SALE Adapter operation method:

```
/**
 * @param termUrl3ds URL to which Customer should be returned after 3D-Secure. String up to 1024 characters.
 * @param auth indicates that transaction must be only authenticated, but not captured (AUTH or SALE).
 * @param callback the [AkuratecoSaleCallback].
 */
fun execute(
    @NonNull
    order: AkuratecoSaleOrder,
    @NonNull
    card: AkuratecoCard,
    @NonNull
    payer: AkuratecoPayer,
    @NonNull
    termUrl3ds: String,
    @Nullable
    options: AkuratecoSaleOptions? = null,
    @NonNull
    auth: Boolean,
    @NonNull
    callback: AkuratecoSaleCallback
)
```
If your account supports 3D-Secure, transaction result will be sent to your Notification URL.

2. The ``AkuratecoSaleCallback`` results:

|Results|Description|
|---------|----------|
|`AkuratecoSaleResult.Success`|	success result.|
|`AkuratecoSaleResult.Decline`|	result with the decline reason.|
|`AkuratecoSaleResult.Recurring`|	result with the recurring parameters.|
|`AkuratecoSaleResult.Secure3D`|	result with the redirect parameters.|

[Go to CAPTURE](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/CAPTURE)

![](https://user-images.githubusercontent.com/85153851/122368628-2b991a80-cf66-11eb-96d2-e7123e7507ee.png)

Website: [https://www.montypay.com](https://www.montypay.com)

Phone: +961-1-748847

Email: support@montypay.com

Address: MontyPay - Swizerland 



© 2021 MontyPay. All rights reserved.