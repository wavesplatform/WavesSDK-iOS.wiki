Collection of functions used for cooperating with Waves basic types and crypto primitives.

## Main definitions

###### Seed or seed-phrase
is a list of words that stores all the information needed to recover a private key. Usually, it is generated from prepared by BIP39 mnemonic code 2048 words list and looks like `"same era morning alarm must faculty wealth sister wise myth install party fabric unaware depart"` but can be also any string with any length.

###### Private key or secret key
is a string or byte array that can be paired with a public key for setting algorithms for text encryption and decryption. It is created as a part of public key cryptography during asymmetric-key encryption and used to decrypt and transform a message into a readable format. Public and private keys are paired for secure communication. It gives access to account! **Loss or publicity** of it can lead to loss of control of the funds registered to the blockchain address.

###### Public key
is a string or byte array, open part of pair public and private keys. The public key can be computed from the private key only by the owner. The owner can also create signatures with his private key. Everyone who has a signature can verify it.

###### Base64
is a binary-to-text and text-to-binary encoding that functions use to represent binary data in the ASCII string format by translating it into a radix-64 representation. The implementation uses A–Z, a–z, and 0–9 and '+', '/' characters for the first 62 values. In Waves blockchain it is often used for different attachments and aliases.

###### Base58
is a binary-to-text and text-to-binary encoding used by functions to represent large integers as alphanumeric text. Compared to Base64 the following similar-looking letters are omitted: * 0 (zero), O (capital o), I (capital i) and l (lower case L) as well as the non-alphanumeric characters '+', '/'. 

Crypto-methods blake2b, keccak and sha256 are used for the private key from seed creation.

###### Signification
is a process of specific crypto-function calculation that returns the unique data array from data transaction and the unique data of private key known only by the owner. The signature determines if the issuer public key equals the transaction creator's public key.

## Methods list:

* blake2b()
```swift
    /**
     BLAKE2 are cryptographic hash function
     
     - Parameter: input byte array of input data
     - Returns: byte array of hash values
     */
    func blake2b256(input: Bytes) -> Bytes
```
* keccak()
```swift
   /**
     Keccak are secure hash algorithm
     
     - Parameter: input byte array of input data
     - Returns: byte array of hash values
     */ 
    func keccak256(input: Bytes) -> Bytes
```
* sha256()
```swift
    /**
     SHA-256 are cryptographic hash function
     
     - Parameter: input byte array of input data
     - Returns: byte array of hash values
     */
    func sha256(input: Bytes) -> Bytes
```
* base58encode()
```swift
    /**
     Base58 binary-to-text encoding function used to represent large integers as alphanumeric text.
     Compared to Base64 like in base64encode(), the following similar-looking letters are omitted:
     0 (zero), O (capital o), I (capital i) and l (lower case L) as well
     as the non-alphanumeric characters + (plus) and / (slash)
     
     - Parameter: input byte array containing binary data to encode
     - Returns: encoded string containing Base58 characters
     */
    func base58encode(input: Bytes) -> String?
```
* base58decode()
```swift
    /**
     Base58 text-to-binary function used to restore data encoded by Base58,
     reverse of base58encode()
     
     - Parameter: input encoded Base58 string
     - Returns: decoded byte array
     */
    func base58decode(input: String) -> Bytes?
```
* base64encode()
```swift
    /**
      Base64 binary-to-text encoding function used to represent binary data in an ASCII
      string format by translating it into a radix-64 representation.
      The implementation uses A–Z, a–z, and 0–9 for the first 62 values and '+', '/'
     
      - Parameter: input byte array containing binary data to encode.
      - Returns: String containing Base64 characters
     */
    func base64encode(input: Bytes) -> String
```
* base64decode()
```swift
    /**
     Base64 text-to-binary function used to restore data encoded by Base64,
     reverse of base64encode()
     
     - Parameter: input encoded Base64 string
     - Returns: decoded byte array
     */
    func base64decode(input: String) -> Bytes?
```
* keyPair()
```swift
    /**
     - Returns: a public and private key-pair by seed-phrase
     */
    func keyPair(seed: Seed) -> KeyPair?
```
* publicKey()
```swift
    /**
     - Returns: a public key as String by seed-phrase
     */
    func publicKey(seed: Seed) -> PublicKey?
```
* privateKey()
```swift
    /**
     - Returns: a private key as String by seed-phrase
     */
    func privateKey(seed: Seed) -> PrivateKey?
```
* address(publicKey: PublicKey)
```swift
    /**
     - Returns: a new generated Waves address as String from the publicKey and chainId
     */
    func address(publicKey: PublicKey, chainId: String?) -> Address?
```
* address(seed: Seed)
```swift
    /**
     - Returns: a new generated Waves address as String from the seed-phrase
     */
    func address(seed: Seed, chainId: String?) -> Address?
```
* randomSeed()
```swift
    /**
     Random Seed-phrase generator from 2048 prepared words.
     It is a list of words which store all the information needed to recover a private key
     - Returns: a new randomly generated BIP39 seed-phrase
     */
    func randomSeed() -> Seed
```
* signBytes(bytes: Bytes, privateKey: PrivateKey)
```swift
    /**
     - Parameter: privateKey is a key to an address that gives access
     to the management of the tokens on that address as String.
     It is string encoded by Base58 from byte array.
     - Returns: signature for the bytes by privateKey as byte array
     */
    func signBytes(bytes: Bytes, privateKey: PrivateKey) -> Bytes?
```
* signBytes(bytes: Bytes, seed: Seed)
```swift
    /**
     - Returns: signature for the bytes by seed-phrase as byte array
     */
    func signBytes(bytes: Bytes, seed: Seed) -> Bytes?
```
* verifySignature()
```swift
    /**
     - Returns: true if signature is a valid signature of bytes by publicKey
     */
    func verifySignature(publicKey: PublicKey, bytes: Bytes, signature: Bytes) -> Bool
```
* verifyPublicKey()
```swift
    /**
     - Returns: true if publicKey is a valid public key
     */
    func verifyPublicKey(publicKey: PublicKey) -> Bool
```
* verifyAddress()
```swift
    /**
     Checks address for a valid by optional chainId and publicKey params
     If params non null it iss will be checked.
     - Parameter: address a unique identifier of an account on the Waves blockchain
     - Parameter: chainId it is id of blockchain network 'W' for production and 'T' for test net
     - Parameter: publicKey
     - Returns: true if address is a valid Waves address for optional chainId and publicKey
     */
    func verifyAddress(address: Address, chainId: String?, publicKey: PublicKey?) -> Bool
```