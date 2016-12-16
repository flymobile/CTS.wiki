> android.security.cts.EncryptionTest#testEncryption


 ** 平台：QC8916**

 **GMS版本：R8**

 **CTS版本：R9**

## waive说明

>    QC: Storm
>    according to the Android Compatibility Design Document, this test can be waived for existing hardware where encryption was not required. Quote: "For device implementations supporting full-disk encryption and with Advanced Encryption Standard (AES) crypto performance above 50MiB/sec, the full-disk encryption MUST be enabled by default at the time the user has completed the out-of-box setup experience. *If a device implementation is already launched on an earlier Android version with full-disk encryption disabled by default, such a device cannot meet the requirement through a system software update and thus MAY be exempted."