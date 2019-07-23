This service contains methods for integrating Matcher (aka DEX) features into the app. DEX is a hosted by Waves decentralized exchange platform that can be used on the [official page](https://dex.wavesplatform.com).

## Methods list:

Please notice that the full list of Matcher methods is available at [Matcher Service Swagger](https://matcher.wavesplatform.com/api-docs/index.html#/matcher) and [Test Matcher Service Swagger](https://pool.testnet.wavesnodes.com/api-docs/index.html#/matcher)

### Orderbook Matcher micro-service:
* createOrder()
```swift
    /**
      Place a new limit order (buy or sell)
     */
    func createOrder(query: MatcherService.Query.CreateOrder) -> Observable<Bool>
```
* cancelOrder()
```swift
    /**
      Cancel previously submitted order if it's not already filled completely
     */
    func cancelOrder(query: MatcherService.Query.CancelOrder) -> Observable<Bool>
```
* myOrders()
```swift
    /**
      Get OrderResponse History for a given Asset Pair and Public Key
     */
    func myOrders(query: MatcherService.Query.GetMyOrders) -> Observable<[MatcherService.DTO.Order]>
```
* orderBook()
```swift
    /**
      Get the all open trading markets along with trading pairs meta data
     */
    func orderBook() -> Observable<MatcherService.DTO.MarketResponse>
```
* orderBook()
```swift
    /**
      Get orderbook for a given Asset Pair
      */
    func orderBook(amountAsset: String, priceAsset: String) -> Observable<MatcherService.DTO.OrderBook>
```
### PublicKey Matcher micro-service:
* matcherPublicKey()
```kotlin
    /**
      Get matcher public key
     */
    func matcherPublicKey() -> Observable<String>
```
### BalanceMatcher micro-service:
* balanceReserved()
```swift
    /**
      Get non-zero balance of open orders
     */
    func balanceReserved(query: MatcherService.Query.ReservedBalances) -> Observable<[String: Int64]>
```