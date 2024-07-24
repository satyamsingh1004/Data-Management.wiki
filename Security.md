## 1. Encryption
  * Sometimes hashing is used as verification of transmission integrity or identity
  * There are four main methods of encryption – hash, symmetric, private-key, and public-key
  * Symmetric encryption involves using a single secret key to encrypt and decrypt data, while asymmetric encryption uses a pair of keys – a public key and a private key – to encrypt and decrypt data. 

### 1.1 Hashing
  * Common hashing algorithms are Message Digest 5 (MD5) and Secure Hashing Algorithm (SHA).

### 1.2 Private-key
  * Private-key encryption uses one key to encrypt the data. Both the sender and the recipient must have the key to read the original data. Data can be encrypted one character at a time (as in a stream) or in blocks. Common private-key algorithms include Data Encryption Standard (DES), Triple DES (3DES), Advanced Encryption Standard (AES), and International Data Encryption Algorithm (IDEA). Cyphers Twofish and Serpent are also considered secure. The use of simple DES is unwise as it is susceptible to many easy attacks.

### 1.3 Public-key
  * In public-key encryption, the sender and the receiver have different keys. The sender uses a public key that is freely available, and the receiver uses a private key to reveal the original data. This type of encryption is useful when many data sources must send protected information to just a few recipients, such as when submitting data to clearinghouses. Public-key methods include Rivest-Shamir-Adelman (RSA) Key Exchange and Diffie-Hellman Key Agreement. PGP (Pretty Good Privacy) is a freely available application of public-key encryption.


## 2. Obfuscation or Masking

## Anonymization Techniques -
   * Masking
   * Generalization

## Protecting Sensitive Data
![image](https://github.com/satyamsingh1004/Data-Management/assets/18613788/52e7d1dd-9ee3-43af-a933-9b634d305b2c)

  * https://stackoverflow.com/questions/73088119/how-would-i-encrypt-a-list-of-files-in-python-using-fernet
