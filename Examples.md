Create signature and verify validity:
```java
Cryptotool sut = new CryptotoolImpl(CryptotoolOptionsImpl.createDefault());

Cryptotool.Keys keys = this.sut.generateKeys().block();

String anyMessage = SecureRandomUtils.generateRandomHexString(128);
Cryptotool.Signature signature = this.sut.generateSignature(anyMessage, keys.getPrivateKey()).block();
Cryptotool.Validity validity = this.sut.verifySignature(anyMessage, signature.getSignature(), keys.getPublicKey()).block();

assertThat(validity, is(Cryptotool.Validity.VALID));
```