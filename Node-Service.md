The main service for working with Waves blockchain. Miners deploy their nodes. They process requests, store all information about the network, transactions, and check new transactions with network rules, confirm or reject tries to mate a transaction in a new block. The network rewards miners for this with network tokens.

For users, it looks like a normal Internet service on client-server principle. Each node is a synchronized, full or partial copy of a chain of blocks. Cloud infrastructure distribute requests from users.

The full list of node methods is available at [Node Service Swagger](https://nodes.wavesnodes.com/api-docs/index.html)

## Methods list:
* wavesBalance()
```kotlin
    /**
     * Account's Waves balance
     * @param address Address
     */
    @GET("addresses/balance/{address}")
    fun wavesBalance(@Path("address") address: String?): Observable<WavesBalanceResponse>
```

* scriptInfo()
```kotlin
    /**
     * Account's script
     * @param address Address
     */
    @GET("addresses/scriptInfo/{address}")
    fun scriptInfo(@Path("address") address: String): Observable<ScriptInfoResponse>
```

* assetsBalance()
```kotlin
    /**
     * Account's balances for all assets by address
     * @param address Address
     */
    @GET("assets/balance/{address}")
    fun assetsBalance(@Path("address") address: String?): Observable<AssetBalancesResponse>
```

* addressBalance()
```kotlin
    /**
     * Account's assetId balance by address
     * @param address Address
     * @param assetId AssetId
     */
    @GET("assets/balance/{address}/{assetId}")
    fun addressBalance(
            @Path("address") address: String?,
            @Path("assetId") assetId: String?
    ): Observable<AddressAssetBalanceResponse>
```

* assetDetails()
```kotlin
    /**
     * Provides detailed information about given asset
     * @param assetId Asset Id
     */
    @GET("/assets/details/{assetId}")
    fun assetDetails(@Path("assetId") assetId: String): Observable<AssetsDetailsResponse>
```

* transactionsAddress()
```kotlin
    /**
     * Get list of transactions where specified address has been involved
     * @param address Address
     * @param limit Number of transactions to be returned. Max is last 1000.
     */
    @GET("transactions/address/{address}/limit/{limit}")
    fun transactionsAddress(@Path("address") address: String?,
                            @Path("limit") limit: Int): Observable<List<List<HistoryTransactionResponse>>>
```

* blockHeight()
```kotlin
    /**
     * Get current Waves block-chain height
     */
    @GET("blocks/height")
    fun blockHeight(): Observable<HeightResponse>
```
* leasingActive()
```kotlin
    /**
     * Active leasing transactions of account
     * @param address Address
     */
    @GET("leasing/active/{address}")
    fun leasingActive(@Path("address") address: String?): Observable<List<HistoryTransactionResponse>>
```

* utilsTime()
```kotlin
    /**
     * Current Node time (UTC)
     */
    @GET("/utils/time")
    fun utilsTime(): Observable<UtilsTimeResponse>
```

* transactionsBroadcast() – IssueTransaction
```kotlin
    /**
     * Broadcast issue-transaction (typeId = 3)
     * @param transaction IssueTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: IssueTransaction): Observable<IssueTransactionResponse>
```
* transactionsBroadcast() – TransferTransaction
```kotlin
    /**
     * Broadcast transfer-transaction (typeId = 4)
     * @param transaction TransferTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: TransferTransaction): Observable<TransferTransactionResponse>
```
* transactionsBroadcast() – ReissueTransaction
```kotlin
    /**
     * Broadcast reissue-transaction (typeId = 5)
     * @param transaction ReissueTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: ReissueTransaction): Observable<ReissueTransactionResponse>
```
* transactionsBroadcast() - BurnTransaction
```kotlin
   /**
     * Broadcast burn-transaction (typeId = 6)
     * @param transaction BurnTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: BurnTransaction): Observable<BurnTransactionResponse>
```
* transactionsBroadcast() - ExchangeTransaction
```kotlin
    /**
     * Broadcast exchange-transaction (typeId = 7)
     * @param transaction ExchangeTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: ExchangeTransaction): Observable<ExchangeTransactionResponse>
```
* transactionsBroadcast() - CreateLeasingTransaction
```kotlin
    /**
     * Broadcast lease-transaction (typeId = 8)
     * @param transaction LeaseTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: LeaseTransaction): Observable<LeaseTransactionResponse>
```
* transactionsBroadcast() - CancelLeasingTransaction
```kotlin
   /**
     * Broadcast lease-cancel-transaction (typeId = 9)
     * @param transaction LeaseCancelTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: LeaseCancelTransaction): Observable<LeaseCancelTransactionResponse>
```
* transactionsBroadcast() - AliasTransaction
```kotlin
   /**
     * Create alias-transaction. Alias - short name for address  (typeId = 10)
     * @param transaction AliasTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: AliasTransaction): Observable<AliasTransactionResponse>
```
* transactionsBroadcast() - MassTransferTransaction
```kotlin
    /**
     * Broadcast mass-transfer-transaction (typeId = 11)
     * @param transaction MassTransferTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: MassTransferTransaction): Observable<MassTransferTransactionResponse>
```
* transactionsBroadcast() - DataTransaction
```kotlin
    /**
     * Broadcast data-transaction (typeId = 12)
     * @param transaction DataTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: DataTransaction): Observable<DataTransactionResponse>
```
* transactionsBroadcast() - ScriptTransaction
```kotlin
    /**
     * Broadcast set-script-transaction, also called address-script  (typeId = 13)
     * @param transaction SetScriptTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: SetScriptTransaction): Observable<SetScriptTransactionResponse>
```
* transactionsBroadcast() - SponsorshipTransaction
```kotlin
   /**
     * Broadcast sponsorship-transaction  (typeId = 14)
     * @param transaction SponsorshipTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: SponsorshipTransaction): Observable<SponsorshipTransactionResponse>
```
* transactionsBroadcast() - SetAssetScriptTransaction
```kotlin
    /**
     * Broadcast set-asset-script-transaction (typeId = 15)
     * @param transaction SetAssetScriptTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: SetAssetScriptTransaction): Observable<SetAssetScriptTransactionResponse>
```
* transactionsBroadcast() - ScriptInvocationTransaction
```kotlin
    /**
     * Broadcast invoke-script-transaction (typeId = 16)
     * @param transaction InvokeScriptTransaction with signature by privateKey
     */
    @POST("transactions/broadcast")
    fun transactionsBroadcast(@Body transaction: InvokeScriptTransaction): Observable<InvokeScriptTransactionResponse>
```