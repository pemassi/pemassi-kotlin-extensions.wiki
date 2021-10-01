This document has example of each extension functions.

# Binary Extensions

# Concurrent Extensions

## CompletableFuture<T>

### getResult

# Crypto Extensions

## ByteArray

### hashWithSHA256
```kotlin
val byteArray = ByteArray(8) { 0x00 }
val result = byteArray.hashWithSHA256() //AF5570F5A1810B7AF78CAF4BC70A660F0DF51E42BAF91D4DE5B2328DE0E83DFC
```

### hashWithMD5
```kotlin
val byteArray = ByteArray(8) { 0x00 }
byteArray.hashWithMD5() //0x7DEA362B3FAC8E00956A4952A3D4F474
```

### hash
```kotlin
//Use default Provider
val byteArray = ByteArray(8) { 0x00 }
byteArray.hash("MD5") //0x7DEA362B3FAC8E00956A4952A3D4F474

//Use another provider
val byteArray = ByteArray(8) { 0x00 }
byteArray.hash("ALGORITHM", "YOUR_PROVIDER") //??
```

## String

### hashWithSHA256
```kotlin
val string = "this is a test."
string.hashWithSHA256(charset = Charsets.UTF_8, isUpperCase = false) //aaae6f4e850e064ee0cbce6ac8fc6cab0a17f0ce112aaedba122fbc782d8251b
```
> You could skip `charset` and `isUpperCase` parameters to use default parameters.

### hashWithMD5
```kotlin
val string = "this is a test."
string.hashWithMD5(charset = Charsets.UTF_8, isUpperCase = false) //09cba091df696af91549de27b8e7d0f6
```
> You could skip `charset` and `isUpperCase` parameters to use default parameters.

### hash
```kotlin
//Use default Provider
val string = "this is a test."
string.hash("MD5", charset = Charsets.UTF_8, isUpperCase = false) //09cba091df696af91549de27b8e7d0f6

//Use another provider
val string = "this is a test."
string.hash("ALGORITHM", "YOUR_PROVIDER") //??
```
> You could skip `charset` and `isUpperCase` parameters to use default parameters.

# Date Extensions

# Hex Extensions

# Optional Extensions

# String Extensions

## Operator

### get(range: IntRange)
This operator substring the string.
```kotlin
val string = "this is a test."
string[5..6] //is
```
