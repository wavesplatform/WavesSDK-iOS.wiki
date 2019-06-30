It is matcher for DEX, decentralized exchange of Waves. It collects orders from users who created CreateOrderRequest, matches and sends it to blockchain by Exchange transactions .

The full list of matcher methods is available at [Matcher Service Swagger](https://matcher.wavesplatform.com/api-docs/index.html#/matcher)

## Methods list:
* createOrder()
```kotlin
    /**
     * Place a new limit order (buy or sell)
     */
    @POST("matcher/orderbook")
    fun createOrder(@Body orderRequest: CreateOrderRequest): Observable<Any>
```
* cancelOrder()
```kotlin
    /**
     * Cancel previously submitted order if it's not already filled completely
     */
    @POST("matcher/orderbook/{amountAsset}/{priceAsset}/cancel")
    fun cancelOrder(
        @Path("amountAsset") amountAsset: String?,
        @Path("priceAsset") priceAsset: String?,
        @Body cancelOrderRequest: CancelOrderRequest?
    ): Observable<Any>
```
* balanceReserved()
```kotlin
    /**
     * Get non-zero balance of open orders
     */
    @GET("matcher/balance/reserved/{publicKey}")
    fun balanceReserved(
        @Path("publicKey") publicKey: String?,
        @Header("Timestamp") timestamp: Long,
        @Header("Signature") signature: String
    ): Observable<Map<String, Long>>
```
* orderBook()
```kotlin
    /**
     * Get the all open trading markets along with trading pairs meta data
     */
    @GET("matcher/orderbook")
    fun orderBook(): Observable<MarketsResponse>
```
* orderBook()
```kotlin
    /**
     * Get orderbook for a given asset pair
     */
    @GET("matcher/orderbook/{amountAsset}/{priceAsset}")
    fun orderBook(
            @Path("amountAsset") amountAsset: String?,
            @Path("priceAsset") priceAsset: String?
    ): Observable<OrderBookResponse>
```
* orderBookTradableBalance()
```kotlin
    /**
     * Get Tradable balance for the given Asset Pair
     */
    @GET("matcher/orderbook/{amountAsset}/{priceAsset}/tradableBalance/{address}")
    fun orderBookTradableBalance(
        @Path("amountAsset") amountAsset: String?,
        @Path("priceAsset") priceAsset: String?,
        @Path("address") address: String?
    ): Observable<LinkedTreeMap<String, Long>>
```
* myOrders()
```kotlin
    /**
     * Get OrderResponse History for a given Asset Pair and Public Key
     */
    @GET("matcher/orderbook/{amountAsset}/{priceAsset}/publicKey/{publicKey}")
    fun myOrders(
        @Path("amountAsset") amountAsset: String?,
        @Path("priceAsset") priceAsset: String?,
        @Path("publicKey") publicKey: String?,
        @Header("signature") signature: String?,
        @Header("timestamp") timestamp: Long
    ): Observable<List<AssetPairOrderResponse>>
```
* matcherPublicKey()
```kotlin
    /**
     * Get matcher public key
     */
    @GET("matcher")
    fun matcherPublicKey(): Observable<String>
```