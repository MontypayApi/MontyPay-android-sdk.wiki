# Setup
# **1. Info Setup**
You should get the following information from the administrator to begin working with the Payment Platform.
| Info | Description |
| ------------- | ------------- |
| CLIENT_KEY  | Unique key to identifying the account in Payment Platform (used as request parameter)  |
| CLIENT_PASS  |Password for Client authentication in Payment Platform (used for calculating hash parameter) |
| PAYMENT_URL  |URL to request the Payment Platform |

Where to get this information? Follow the [introduction guide](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/Introduction)
# 2. Android Setup
MontyPay Android SDK supports two initialization methods: explicit and implicit.

**Implicit**
1. In AndroidManifest.xml provide the meta-data with following credentials:

```
<meta-data
    android:name="com.akurateco.sdk.CLIENT_KEY"
    android:value="merchant-client-key" />
<meta-data
    android:name="com.akurateco.sdk.CLIENT_PASS"
    android:value="merchant-client-pass" />
<meta-data
    android:name="com.akurateco.sdk.PAYMENT_URL"
    android:value="merchant-payment-url" />

```

MontyPay Android SDK credentials are the mirror of the Payment Platform fields. See above.

2. Call the SDK initialization in the ``Application``:
```
override fun onCreate() {
    super.onCreate()
    AkuratecoSdk.init(this)
}
```
**Explicit**
1. Call the SDK initialization in the ``Application``:
```
override fun onCreate() {
    super.onCreate()
    AkuratecoSdk.init(
        this,
        "merchant-client-key",
        "merchant-client-pass",
        "merchant-payment-url",
    )
}
```
One more thing
1. MontyPay Android SDK requires the Internet permission:

``<uses-permission android:name="android.permission.INTERNET" />``

2. In case the SDK is not initialized the AkuratecoSdkIsNotInitializedException will be thrown.

3. To use the testing environment, please use test cards.

[Go to Adapters](https://github.com/MontypayApi/MontyPay-android-sdk/wiki/Adapters)