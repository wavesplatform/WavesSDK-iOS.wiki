Models of transactions and other data transfer objects for work with Waves Services, also it is release signing data with private key. It contains transactions and matcher requests

# Transactions

All information sends to the blockchain by transactions signed by the sender's private key. Transactions are validates by node owner for correctness of data, commission and signature. After it transaction writes to block by miners.

Find full methods list of the Node available in [Node-Service](https://github.com/wavesplatform/WavesSDK-android/wiki/Node-Service)

There are a total of 16 transactions of the Waves platform. There is no exchange-transaction in this implementation. It will available soon. Also there is no genesis-transaction it is the first transaction in blockchain and deprecated payment-transaction.

```kotlin
        const val GENESIS = 1 // Not using
        const val PAYMENT = 2 // Not using
        const val ISSUE = 3
        const val TRANSFER = 4
        const val REISSUE = 5
        const val BURN = 6
        const val EXCHANGE = 7
        const val CREATE_LEASING = 8
        const val CANCEL_LEASING = 9
        const val CREATE_ALIAS = 10
        const val MASS_TRANSFER = 11
        const val DATA = 12
        const val ADDRESS_SCRIPT = 13
        const val SPONSORSHIP = 14
        const val ASSET_SCRIPT = 15
        const val SCRIPT_INVOCATION = 16
```

### TransferTransaction – sends amount of asset on address
```kotlin
/**
 * Transfer transaction sends amount of asset on address.
 * It is used to transfer a specific amount of an asset (WAVES by default)
 * to the recipient (by address or alias).
 */
class TransferTransaction(
    /**
     * Id of transferable asset in Waves blockchain, different for main and test net
     */
    @SerializedName("assetId") var assetId: String,
    /**
     * Address or alias of Waves blockchain
     */
    @SerializedName("recipient") var recipient: String,
    /**
     * Amount of Waves in satoshi
     */
    @SerializedName("amount") var amount: Long,
    /**
     * Fee for transaction in satoshi
     */
    fee: Long,
    /**
     * Additional info [0,[MAX_ATTACHMENT_SIZE]] bytes of string encoded in Base58
     */
    @SerializedName("attachment") var attachment: String?,
    /**
     * Asset id instead Waves for transaction commission withdrawal
     */
    @SerializedName("feeAssetId") var feeAssetId: String = ""
) : BaseTransaction(TRANSFER) {
```

### DataTransaction – stores data in account data storage of the blockchain
```kotlin
/**
 * The data transaction stores data in account data storage of the blockchain.
 *
 * The storage contains data recorded using a data transaction or an invoke script transaction.
 * The maximum length of the data array is 100 elements.
 * The maximum size of the data array is 140 kilobytes.
 * Each element of the data array is an object that has 3 fields: key, type, value.
 * The array of data cannot contain two elements with the same key field.
 *
 * Fee depends of data transaction length (0.001 per 1kb)
 */
class DataTransaction(
        /**
         * Data as JSON-string as byte array
         * The value of the key field is a UTF-8 encoded string
         * of length from 1 to 100 characters inclusive.
         * It can be of four types - integer(0), boolean(1), binary array(2) and string(3).
         * The size of value field can be from 0 to 65025 bytes.
         * Example:
         * "data": [
         *      {"key": "int", "type": "integer", "value": 24},
         *      {"key": "bool", "type": "boolean", "value": true},
         *      {"key": "blob", "type": "binary", "value": "base64:BzWHaQU="}
         *      {"key": "My poem", "type": "string", "value": "Oh waves!"}
         * ],
         */
        @SerializedName("data") var data: List<Data> = mutableListOf())
    : BaseTransaction(DATA) {

    
    /**
     * Data transaction a entity type.
     */
    class Data(
        /**
         * Data transaction key
         */
        @SerializedName("key")
        var key: String?,

        /**
         * Data transaction type can be only "string", "boolean", "integer", "binary"
         */
        @SerializedName("type")
        var type: String?,

        /**
         * Data transaction value can be one of four types:
         * [Long] for integer(0),
         * [Boolean] for boolean(1),
         * [String] for binary(2)
         * and [String] string(3). You can use "base64:binaryString" and just "binaryString". Can't be empty string
         */
        @SerializedName("value")
        var value: Any?) : Parcelable {
```

### InvokeScriptTransaction – invokes functions of the dApp script
```kotlin
/***
 * Invoke script transaction is a transaction that invokes functions of the dApp script.
 * dApp contains compiled functions  developed with [Waves Ride IDE]({https://ide.wavesplatform.com/)
 * You can invoke one of them by name with some arguments.
 */
class InvokeScriptTransaction(
    /**
     * Asset id instead Waves for transaction commission withdrawal
     */
    @SerializedName("feeAssetId") var feeAssetId: String? = null,
    /**
     * dApp – address or alias of contract with function on RIDE language
     */
    @SerializedName("dApp") var dApp: String,
    /**
     * Function name in dApp with array of arguments
     */
    @SerializedName("call") var call: Call? = null,
    /**
     * Payment for function of dApp. Now it works with only one payment.
     */
    @SerializedName("payment") var payment: List<Payment> = mutableListOf()
) : BaseTransaction(SCRIPT_INVOCATION) {
```
InvokeScriptTransaction parameters:
```kotlin
    /**
     * Payment for function of dApp. Now it works with only one payment.
     */
    @Parcelize
    class Payment(
        /**
         * Amount in satoshi
         */
        @SerializedName("amount") var amount: Long,
        /**
         * Asset Id in Waves blockchain
         */
        @SerializedName("assetId") var assetId: String? = null
    ) : Parcelable

    /**
     * Call the function from dApp (address or alias) with typed arguments
     */
    @Parcelize
    class Call(
        /**
         * Function unique name
         */
        @SerializedName("function") var function: String,
        /**
         * List of arguments
         */
        @SerializedName("args") var args: List<Arg> = mutableListOf()
    ) : Parcelable

    /**
     * Arguments for the [Call.function] in [Call]
     */
    class Arg(
        /**
         * Type can be of four types - integer(0), boolean(1), binary(2) and string(3).
         */
        @SerializedName("type") var type: String?,
        /**
         * Argument value can be one of four types:
         * [Long] for integer(0),
         * [Boolean] for boolean(1),
         * [String] for binary(2)
         * and [String] string(3). You can use "base64:binaryString" and just "binaryString". Can't be empty string
         *
         * And it depends on type.
         */
        @SerializedName("value") var value: Any?
    ) : Parcelable {
```

### AliasTransaction – creates short readable alias for address

```kotlin
class AliasTransaction(
        /**
         * Alias, short name for address in Waves blockchain.
         * Alias bytes must be in [4;30]
         * Alphabet: -.0123456789@_abcdefghijklmnopqrstuvwxyz
         */
        @SerializedName("alias") var alias: String = "")
    : BaseTransaction(CREATE_ALIAS)
```
### BurnTransaction – irreversible deletes amount of some asset. It's impossible to burn WAVES with the burn transaction.

```kotlin
class BurnTransaction(
        /**
         * Id of burnable asset in Waves blockchain, different for main and test net
         */
        @SerializedName("assetId") val assetId: String,
        /**
         * Amount of asset to burn in satoshi
         */
        @SerializedName("quantity") var quantity: Long) : BaseTransaction(BURN) {
```
### IssueTransaction – add a new asset in blockchain
```kotlin
/**
 * Issue transaction add a new asset in blockchain.
 *
 * Issue transaction is used to give the user the possibility to issue his/her own tokens
 * on Waves blockchain. The user can define the exact amount of the issued tokens
 * and he can reissue more tokens later by enabling the reissuable flag (1- true).
 *
 * Script can be developed with [Waves Ride IDE]({https://ide.wavesplatform.com/)
 */
class IssueTransaction(
    /**
     * Name of your new asset byte length must be in [[MIN_ASSET_NAME_LENGTH],[MAX_ASSET_NAME_LENGTH]]
     */
    @SerializedName("name") val name: String,
    /**
     * Description of your new asset byte length must be in [0;[MAX_DESCRIPTION_LENGTH]]
     */
    @SerializedName("description") val description: String = "",
    /**
     * Quantity defines the total tokens supply that your asset will contain.
     */
    @SerializedName("quantity") val quantity: Long,
    /**
     * Decimals defines the number of decimals that your asset token will be divided in.
     * Max decimals is [MAX_DECIMALS]
     */
    @SerializedName("decimals") val decimals: Byte,
    /**
     * Reissuability allows for additional tokens creation that will be added
     * to the total token supply of asset.
     * A non-reissuable asset will be permanently limited to the total token supply
     * defined during the transaction.
     */
    @SerializedName("reissuable") val reissuable: Boolean,
    /**
     * A Smart Asset is an asset with an attached script that places conditions
     * on every transaction made for the token in question.
     * Each validation of a transaction by a Smart Asset's script increases the transaction fee
     * by 0.004 WAVES. For example,
     *
     * if a regular tx is made for a Smart Asset, the cost is 0.001 + 0.004 = 0.005 WAVES.
     * If an exchange transaction is made, the cost is 0.003 + 0.004 = 0.007 WAVES.
     *
     * Null - issue without script.
     *
     * You can update it later only if here in issue script != null.
     * You can't update later if set script == null now
     *
     * You can use "base64:compiledScriptStringInBase64" and just "compiledScriptStringInBase64"
     * Can't be empty string
     */
    @SerializedName("script") val script: String? = null
) : BaseTransaction(ISSUE) {
```
### LeaseCancelTransaction – cancel leasing transaction
```kotlin
/**
 * The cancel leasing transaction reverse [LeaseTransaction].
 * Lease cancel transaction is used to to cancel
 * and discontinue the WAVES leasing process to a Waves node.
 */
class LeaseCancelTransaction(
        /**
         * Id of Leasing Transaction to cancel
         */
        @SerializedName("leaseId") var leaseId: String = "")
    : BaseTransaction(CANCEL_LEASING) {
```
### LeaseTransaction – leases amount of Waves to node operator
```kotlin
/**
 * The transaction leases amount of Waves to node operator.
 * it can be address or alias by Proof-of-Stake consensus. It will perform at non-node address.
 * You always can reverse the any leased amount by [LeaseCancelTransaction]
 */
@Parcelize
class LeaseTransaction(
        /**
         * Address or alias of Waves blockchain to lease
         */
        @SerializedName("recipient") var recipient: String,
        /**
         * Amount to lease of Waves in satoshi
         */
        @SerializedName("amount") var amount: Long)
    : BaseTransaction(CREATE_LEASING), Parcelable {
```
### MassTransferTransaction – sends a lot of transactions of asset for recipients set
```kotlin
/**
 * Mass-Transfer transaction sends a lot of transactions of asset for recipients set
 *
 * Transfer transaction is used to combine several ordinary transfer transactions
 * that share single sender and asset ID (it has a list of recipients,
 * and an amount to be transferred to each recipient).
 * The maximum number of recipients in a single transaction is 100.
 *
 * The transfers to self are allowed, as well as zero valued transfers.
 * In the recipients list, a recipient can occur several times, this is not considered an error.
 *
 * Fee depends of mass transactions count
 * 0.001 + 0.0005 × N, N is the number of transfers inside of a transaction
 */
class MassTransferTransaction(
        /**
         * Id of transferable asset in Waves blockchain, different for main and test net
         */
        @SerializedName("assetId") var assetId: String?,
        /**
         * Additional info in Base58 converted string
         * [0,[MAX_ATTACHMENT_SIZE]] bytes of string encoded in Base58
         */
        @SerializedName("attachment") var attachment: String,
        /**
         * Collection of recipients with amount each
         */
        @SerializedName("transfers") var transfers: List<Transfer> = mutableListOf())
    : BaseTransaction(MASS_TRANSFER) {
```
### ReissueTransaction – used to give the ability to reissue more tokens of an asset
```kotlin
/**
 * Reissue transaction is used to give the ability to reissue more tokens of an asset
 * by specifying the amount and the asset id. Only quantity and reissuable can be new values
 */
class ReissueTransaction(
        /**
         * Id of asset that should be changed
         */
        @SerializedName("assetId") val assetId: String,
        /**
         * Quantity defines the total tokens supply that your asset will contain
         */
        @SerializedName("quantity") val quantity: Long,
        /**
         * Reissuability allows for additional tokens creation that will be added
         * to the total token supply of asset.
         * A non-reissuable asset will be permanently limited to the total token supply
         * defined during the transaction.
         */
        @SerializedName("reissuable") val reissuable: Boolean) : BaseTransaction(REISSUE) {
```
### SetAssetScriptTransaction – set script to account
```kotlin
/**
 * Set asset script transaction (set script to asset)
 *
 * You can only update script of asset, that was issued before by [IssueTransaction]
 *
 * An asset script is a script that is attached to an asset with a set asset script transaction.
 * An asset with the attached script is called a smart asset.
 * You can attach a script to an asset only during the creation of the asset.
 * Script can be developed with [Waves Ride IDE]({https://ide.wavesplatform.com/)
 *
 * Smart assets are unique virtual currency tokens that may represent a tangible real-world asset,
 * or a non-tangible ownership that can be purchased, sold, or exchanged as defined
 * by the rules of a script on the Waves blockchain network.
 *
 * Only the issuer of that asset can change the asset's script.
 */
class SetAssetScriptTransaction(
    /**
     * Selected for script asset Id
     */
    @SerializedName("assetId") var assetId: String,
    /**
     * Base64 binary string with Waves Ride script
     * You can use "base64:compiledScriptStringInBase64" and just "compiledScriptStringInBase64".
     * Can't be empty string
     */
    @SerializedName("script") var script: String
) : BaseTransaction(ASSET_SCRIPT) {
```
### SetScriptTransaction – set script to account
```kotlin
/**
 * Script transactions (set script to account) allow you to extend the available functionality
 * of the standard Waves application. One of the uses of script transaction
 * is creating a multi-signature wallet. Script can be developed
 * with [Waves Ride IDE]({https://ide.wavesplatform.com/)
 *
 * An account with the attached script is called a smart account.
 *
 * You can also cancel the active script transaction. You must send transaction with null script.
 *
 * Before you start, please keep in mind.
 * We do not recommend you submit script transactions unless you are an experienced user.
 *
 * !!! Errors can lead to permanent loss of access to your account.
 *
 * Set script transaction is used to setup an smart account,
 * The account needs to issue Set script transaction which contains the predicate.
 * Upon success, every outgoing transaction will be validated not by the default mechanism
 * of signature validation, but according to the predicate logic.
 *
 * Account script can be changed or cleared if the script installed allows
 * the new set script transaction to process. The set script transaction can be changed
 * by another set script transaction call unless it’s prohibited by a previous set script.
 */
class SetScriptTransaction(
    /**
     * Base64 binary string with Waves Ride script
     * Null for cancel script. Watch out about commissions on set and cancel script
     * You can use "base64:compiledScriptStringInBase64" and just "compiledScriptStringInBase64".
     * Can't be empty string
     */
    @SerializedName("script") var script: String? = null
) : BaseTransaction(ADDRESS_SCRIPT) {
```
### SponsorshipTransaction – moves Waves-fees for selected asset for all transfer transactions to your account
```kotlin
/**
 * Sponsorship transaction (or is Autonomous Assets)
 * moves Waves-fees for selected asset for all transfer transactions
 * to your account.
 *
 * Sponsorship transaction is used to set a transaction fee nominated in an asset.
 * However, node owners need to explicitly allow transaction fees in the asset
 * by manually editing node configuration file.
 * Otherwise, node won't be able to mine a block with these transactions.
 *
 * The sponsorship could be set for an asset. In this case miner will receive fee in waves
 * for the processing of transactions, the fee of which is nominated in sponsored asset.
 *
 * After this transaction is confirmed, it becomes possible to use this asset
 * as a fee (automatically for all miners). When transaction with fee in sponsored fee
 * asset appears any miner just puts it to forged block.
 * Instead of just transferring fee asset to miner's balance blockchain does a bit different thing:
 * It automatically moves fee asset to sponsor's (issuer's) account
 * and transfers standard transaction cost in WAVES from sponsor's to miner's accounts.
 * In fact two miners will receive these WAVES because of NG 40/60 fee distributions.
 *
 * Example:
 * I issue my own asset - Super Coin. I want others to use super coin as a fee.
 * I create SponsorshipTransaction(asset="Super Coin's id", sponsored=true, transactionFee=0.1).
 * Then I put 100 waves to my account. Now anyone can create Transfer transaction
 * with 0.1 super coin as a fee. Someone creates transaction with fee = 0.1 super coin,
 * as a result I get 0.1 super coin on my account, and miners get 0.001 waves from my account.
 * Since I have 100 waves, users can do 100000 transaction until
 * the deposit will be fully transferred to miners,
 * at this moment I will have 10000 super coins from fees.
 * When deposit is gone no new transactions with super coin fees can be made.
 *
 * Only the issuer of an asset can set up sponsorship.
 * The sponsorship is set by giving the rate at which fee in an asset is converted to Waves.
 *
 * For cancel send with minSponsoredAssetFee == 0
 */
class SponsorshipTransaction(
        /**
         * Selected asset Id
         */
        @SerializedName("assetId") var assetId: String,
        /**
         * Min sponsored asset fee. If "0" Sponsorship will be cancelled
         */
        @SerializedName("minSponsoredAssetFee") var minSponsoredAssetFee: Long?)
    : BaseTransaction(SPONSORSHIP) {
```
### _ExchangeTransaction_ – Will available later! Matches a sell and buy orders

All response by requests in success returns init transaction with common parameters.
```kotlin
    /**
     * ID of the transaction type. Correct values in [1; 16] @see[BaseTransaction.Companion]
     */
    @SerializedName("type") val type: Int) {

    /**
     * Account public key of the sender in Base58
     */
    @SerializedName("senderPublicKey")
    var senderPublicKey: String = ""

    /**
     * Unix time of sending of transaction to blockchain, must be in current time +/- half of hour
     */
    @SerializedName("timestamp")
    var timestamp: Long = 0L

    /**
     * A transaction fee is a fee that an account owner pays to send a transaction.
     * Transaction fee in WAVELET
     */
    @SerializedName("fee")
    var fee: Long = 0L

    /**
     * Version number of the data structure of the transaction.
     * The value has to be equal to [WavesConstants.VERSION]
     */
    @SerializedName("version")
    var version: Int = WavesConstants.VERSION

    /**
     * Signatures v2 string set.
     * A transaction signature is a digital signature
     * with which the sender confirms the ownership of the outgoing transaction.
     * If the array is empty, then S= 3. If the array is not empty,
     * then S = 3 + 2 × N + (P1 + P2 + ... + Pn), where N is the number of proofs in the array,
     * Pn is the size on N-th proof in bytes.
     * The maximum number of proofs in the array is 8. The maximum size of each proof is 64 bytes
     */
    @SerializedName("proofs")
    val proofs: MutableList<String> = mutableListOf()

    /**
     * Signature v1. See also [proofs]
     */
    @SerializedName("signature")
    var signature: String? = null

    /**
     * Determines the network where the transaction will be published to.
     * [WavesCrypto.TEST_NET_CHAIN_ID] for test network,
     * [WavesCrypto.MAIN_NET_CHAIN_ID] for main network
     */
    @SerializedName("chainId")
    var chainId: Byte = WavesSdk.getEnvironment().scheme

    /**
     * @return bytes to sign of the transaction
     */
    abstract fun toBytes(): ByteArray

    /**
     * Sign the transaction with seed-phrase with current time if null
     * and [WavesConstants.WAVES_MIN_FEE] if it equals 0
     * @param seed Seed-phrase
     */
    open fun sign(seed: String): String {
        if (senderPublicKey == "") {
            senderPublicKey = WavesCrypto.publicKey(seed)
        }
        if (timestamp == 0L) {
            timestamp = WavesSdk.getEnvironment().getTime()
        }
        if (fee == 0L) {
            fee = WavesConstants.WAVES_MIN_FEE
        }
        proofs.clear()
        val signature = getSignedStringWithSeed(seed)
        proofs.add(signature)
        return signature
    }
```

# Matcher Requests

Find full methods list of the Matcher available in [Matcher-Service](https://github.com/wavesplatform/WavesSDK-android/wiki/Matcher-Service)

* CreateOrderRequest – create a order to DEX-matcher, decentralized exchange of Waves
```kotlin
/**
 * Create Order Request to DEX-matcher, decentralized exchange of Waves.
 * It collects orders from users who created CreateOrderRequest,
 * matches and sends it to blockchain it by Exchange transactions.
 */
data class CreateOrderRequest(
        /**
         * Matcher Public Key, available in MatcherService.matcherPublicKey() for DEX
         */
        @SerializedName("matcherPublicKey") var matcherPublicKey: String = "",
        /**
         * Account public key of the sender in Base58
         */
        @SerializedName("senderPublicKey") var senderPublicKey: String = "",
        /**
         * Exchangeable pair. We sell or buy always amount asset and we always give price asset
         */
        @SerializedName("assetPair") var assetPair: OrderBookResponse.PairResponse = OrderBookResponse.PairResponse(),
        /**
         * Order type buy(0) or sell(1)
         */
        @SerializedName("orderType") var orderType: Int = 0,
        /**
         * Price for amount
         */
        @SerializedName("price") var price: Long = 0L,
        /**
         * Amount of Waves in satoshi
         */
        @SerializedName("amount") var amount: Long = 0L,
        /**
         * Unix time of sending of transaction to blockchain
         */
        @SerializedName("timestamp") var timestamp: Long = WavesSdk.getEnvironment().getTime(),
        /**
         * Unix time of expiration of transaction
         */
        @SerializedName("expiration") var expiration: Long = 0L,
        /**
         * Amount matcher fee of Waves in satoshi
         */
        @SerializedName("matcherFee") var matcherFee: Long = 300000,
        /**
         * Version number of the data structure of the transaction.
         * The value has to be equal to 2
         */
        @SerializedName("version") var version: Int = WavesConstants.VERSION,
        /**
         * If the array is empty, then S= 3. If the array is not empty,
         * then S = 3 + 2 × N + (P1 + P2 + ... + Pn), where N is the number of proofs in the array,
         * Pn is the size on N-th proof in bytes.
         * The maximum number of proofs in the array is 8. The maximum size of each proof is 64 bytes
         */
        @SerializedName("proofs") var proofs: MutableList<String?>? = null
) {
```
* CancelOrderRequest – cancel the order in DEX-matcher
```kotlin
/**
 * Cancel Order Request in DEX-matcher, decentralized exchange of Waves.
 *
 * It collects orders from users who created CreateOrderRequest,
 * matches and sends it to blockchain it by Exchange transactions.
 */
class CancelOrderRequest(
        /**
         * Order Id of order to cancel
         */
        @SerializedName("orderId") var orderId: String = "",
        /**
         * Sender address or alias
         */
        @SerializedName("sender") var sender: String = "",
        /**
         * Order signature by account private key
         */
        @SerializedName("signature") var signature: String? = null
) {
```