GET_TRANS_DETAILS
Basil Miller edited this page on Feb 1 · 4 revisions
This page describes the Akurateco Android SDK GET_TRANS_DETAILS Adapter.

Overview
Gets all history of transactions by the order.



GET_TRANS_DETAILS
The GET_TRANS_DETAILS Adapter operation method based on the cardholder data:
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
The GET_TRANS_DETAILS Adapter operation method based on the hash data:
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
The AkuratecoGetTransactionDetailsCallback results:
Result	Description
AkuratecoGetTransactionDetailsResult.Success	success result.
Go to RECURRING_SALE
