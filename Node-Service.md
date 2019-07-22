It is the main SDK part and the most important service for Waves platform integration.

## How does the blockchain work? 
Miners deploy their nodes that process requests, store all information about the network including transactions data, check compliance of new transactions to the network rules and confirm or reject tries to add a transaction to a new block. The network rewards miners for this with network tokens (MRT).

For users, an application built using the Waves service looks like a normal Internet platform built on the client-server principle. Each node is a synchronized full or partial copy of the main chain of blocks. The cloud infrastructure distributes requests from users and makes their experience easy and usual.

## Methods list

You can integrate Waves platform features to your iOS application using this collection of SDK methods.<br>
The full list of node methods is available at [Node Service Swagger](https://nodes.wavesnodes.com/api-docs/index.html) and [Test Node Service Swagger](https://pool.testnet.wavesnodes.com/api-docs/index.html#/assets).

### Transaction micro-service:
* broadcast() – sends transaction request, that contains transaction body with type (like Transfer, Data, Invoke etc.)
```swift
    /**
      Broadcast transaction one of type = [0; 16]
     */
    public func broadcast(query: NodeService.Query.Broadcast) -> Observable<NodeService.DTO.Transaction> {
```
* transactionsAddress()
```swift
    /**
      Get list of transactions where specified address has been involved
      - Parameter: address Address
      - Parameter: limit Number of transactions to be returned. Max is last 1000.
      */
    public func list(address: String, offset: Int, limit: Int) -> Observable<NodeService.DTO.TransactionContainers> {
```
### Address micro-service:
* addressBalance()
```swift
    /**
      Account's Waves balance
      - Parameter: address Address
     */
    public func addressBalance(address: String) -> Observable<NodeService.DTO.AddressBalance> {
```
* scriptInfo()
```swift
    /**
      Account's script additional info
      - Parameter: address Address
      */
    public func scriptInfo(address: String) -> Observable<NodeService.DTO.AddressScriptInfo> {
```
### Assets micro-service:
* assetsBalances()
```swift
    /**
      Account's balances for all assets by address
      - Parameter: address Address
      */
    public func assetsBalances(address: String) -> Observable<NodeService.DTO.AddressAssetsBalance> {
```
* addressBalance()
```swift
    /**
      Account's balances for all assets by address
      - Parameter: address Address
     */
    public func addressBalance(address: String) -> Observable<NodeService.DTO.AddressBalance> {
```
* assetDetails()
```swift
    /**
     * Provides detailed information about given asset
     * @param assetId Asset Id
     */
    @GET("/assets/details/{assetId}")
    fun assetDetails(@Path("assetId") assetId: String): Observable<AssetsDetailsResponse>
```
### Blocks micro-service:
* height()
```swift
    /**
      Get current Waves block-chain height
      - Parameter: address Address of account
     */
    public func height(address: String) -> Observable<NodeService.DTO.Block> {
```
### Leasing micro-service:
* leasingActive()
```swift
    /**
      Active leasing transactions of account
      address Address
     */
    public func leasingActive(by address: String) -> Observable<[NodeService.DTO.LeaseTransaction]> {
```
### Utils micro-service:
* utilsTime()
```swift
    /**
      Current Node time (UTC)
      */
    public func time() -> Observable<NodeService.DTO.Utils.Time> {
```
