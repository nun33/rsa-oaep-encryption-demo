# RSA-OAEP Encryption Demo

A small Java program that encrypts and decrypts a message with RSA-2048 and OAEP padding.
Alice encrypts with Bob's public key, and only Bob's private key can decrypt it.

This was a group project for my IS course (4 people). I did the encryption part,
which is `EncryptionDemo.java`.

## What the program does
1. Encrypts a message for Bob and prints the ciphertext in Base64
2. Decrypts it with Bob's private key
3. Tries to decrypt with Alice's private key instead, which fails
4. Encrypts the same message twice to show the ciphertexts come out different, and both still decrypt fine

## OAEP settings
I used `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` with the parameters set explicitly:
SHA-256, MGF1 with SHA-256, and the default label. Encryption and decryption use the same settings.

## How to run
You need JDK 17 or 21. No other libraries.

```
javac rsa_project/KeyManager.java rsa_project/EncryptionDemo.java
java rsa_project.EncryptionDemo
```

Run these from the folder that has the `rsa_project` folder in it.

## Sample output
```
[Test 1] Correct private key (Bob) decrypts
Ciphertext length: 256 bytes
Matches original: true

[Test 2] Wrong private key (Alice) fails to decrypt
Decryption failed as expected: BadPaddingException - Padding error in decryption

[Test 3] Repeated encryption of the same message
Ciphertexts are different: true
```

The keys are made fresh every run and never saved anywhere. It's just for learning, don't use it for real stuff.
