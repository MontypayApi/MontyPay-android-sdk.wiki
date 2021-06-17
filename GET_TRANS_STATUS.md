GET_TRANS_STATUS
Basil Miller edited this page on Feb 1 · 4 revisions
This page describes the Akurateco Android SDK GET_TRANS_STATUS Adapter.

Overview
Gets order status from Payment Platform.



GET_TRANS_STATUS
The GET_TRANS_STATUS Adapter operation method based on the cardholder data:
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
The GET_TRANS_STATUS Adapter operation method based on the hash data:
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
The AkuratecoGetTransactionStatusCallback results:
Result	Description
AkuratecoGetTransactionStatusResult.Success	success result.
Go to GET_TRANS_DETAILS