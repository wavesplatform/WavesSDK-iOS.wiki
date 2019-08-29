It's easy to start using Waves iOS SDK. This page contains a QuickStart tutorial that will help you to build your first app with the SDK integrated. <br>
The source code of the application that's used as an example is available in the [examples directory](https://github.com/wavesplatform/WavesSDK-iOS/tree/develop/WavesSDKExamples). You can run it via XCode after installing the WavesSDK using pods: run <code>pod install</code> in Terminal.

## 1. SDK installation

We use cocoapods for the dependency linking. To use Waves SDK in your Xcode workspace please add the "WavesSDK" pod into your Podfile:
```ruby
platform :ios, '10.0'
use_frameworks!(true)
 
target 'WavesSDKExample' do
  pod 'WavesSDK'
end
```

Check [this page](https://cocoapods.org/) to learn more about cocoapods.<br>
Please use [this instruction](https://guides.cocoapods.org/using/using-cocoapods.html) to start using Podfile.


## 2. Library initialization

Add library initialization to application() method in your AppDelegate class by editing 'AppDelegate.swift' file. <br>After that you will be able to use Waves SDK features in the app.
```swift
import UIKit
import WavesSDK
 
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    var window: UIWindow?
    
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
         
        WavesSDK.initialization(servicesPlugins: .init(data: [],
                                                       node: [],
                                                       matcher: []),
                                enviroment: .init(server: .testNet, timestampServerDiff: 0))
        return true
    }
 
}
```


## 3. Basic crypto example

Now the application is ready to work with Waves Platform. Let's test it by implementing WavesCrypto functionality. For example, we could try creating a new seed-phrase and getting the blockchain address for it. 
```swift
// importing WavesCrypto part of SDK
import WavesSDKCrypto

// creating a WavesCrypto object
let crypto = WavesCrypto()

// generating the seed-phrase
let newSeed: Seed = crypto.randomSeed()
// getting address of this seed-phrase
// provide chosen network byte in the chainId field ("T" for the Testent, "W" for the Mainnet)
let address: String = crypto.address(seed: newSeed, chainId: "T")!
```
You can check the full list of WavesCrypto methods on [this page](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Waves-Crypto).


## 4. Blockchain integration

Now let's see how iOS SDK can be associated with the blockchain.<br>
A real case solution is accessible in the [example directory](https://github.com/wavesplatform/WavesSDK-iOS/tree/develop/WavesSDKExamples) and here are the important code parts of it:
```swift
// getting current account balances using its address
WavesSDK.shared.services
            .nodeServices
            .assetsNodeService
            .assetsBalances(address: "SomeAddressInBase58")
            .observeOn(MainScheduler.asyncInstance)
            .subscribe(onNext: { [weak self] (balances) in
                self?.balances = balances
                self?.tableView.reloadData()
            })
            .disposed(by: disposeBag)
    }
}
```

```swift
// signing and sending a transaction using account's seed
func sendTransaction() {
    
    let seed = "My seed"
    guard let chainId = WavesSDK.shared.enviroment.scheme else { return }
    guard let address = WavesCrypto.shared.address(seed: seed, chainId: chainId) else { return }
    guard let senderPublicKey = WavesCrypto.shared.publicKey(seed: seed) else { return }
     
    let recipient = "someAddressOrAlias"
    let fee: Int64 = 100000
    let amount: Int64 = 100000
    let feeAssetId = ""
    let assetId = ""
    let attachment = "Some comment to transaction"
    let timestamp = Int64(Date().timeIntervalSince1970) * 1000
     
    var queryModel = NodeService.Query.Broadcast.Transfer(recipient: recipient,
                                                          assetId: assetId,
                                                          amount: amount,
                                                          fee: fee,
                                                          attachment: attachment,
                                                          feeAssetId: feeAssetId,
                                                          timestamp: timestamp,
                                                          senderPublicKey: senderPublicKey)
    // sign transfer transaction using seed
    queryModel.signing(seed: seed, chainId: chainId)
     
    let send = NodeService.Query.Broadcast.transfer(queryModel)
     
    WavesSDK.shared.services
        .nodeServices // You can choose different Waves services: node, matcher and data service
        .transactionNodeService // Here methods of service
        .broadcast(query: send)
        .observeOn(MainScheduler.asyncInstance)
        .subscribe(onNext: { [weak self] (tx) in
            print(tx) // Do something on success, now we have wavesBalance.balance in satoshi in Long
        })
        .disposed(by: disposeBag)
}
```
Other transactions examples are available [in tests](https://github.com/wavesplatform/WavesSDK-iOS/blob/develop/WavesSDKTests/WavesServicesBroadcastTransactionsTest.swift). 
<br><br>
In this tutorial there is just a simple demonstration of Node Service features. In your cases you can also use [Data](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Data-Service), [Matcher](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Matcher-Service) and [Node](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Node-Service) services.

## 5. Application running
To run your application you will need a Waves Testnet account. Please create it in a [Waves Keeper](https://wavesplatform.com/products-keeper). After creating you have to add tokens to your Testnet account's balance using [Faucet](https://wavesexplorer.com/testnet/faucet): just insert account's address and get your 10 Waves 💰<br> 
After that you can insert the account data to the code everywhere it's needed and run the app.

## 6. Testing and observing
Each transaction has an ID ("txId" property). So you can check if your transaction was successfully sent in the [Explorer](https://wavesexplorer.com/testnet) by inserting txId value into the search field on the top of the screen.

## 7. Well done!
Now you have your first iOS application associated with Waves platform 😎<br>
To make it more powerful learn more about [transactions](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Waves-Models), [Node-Service](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Node-Service), [Matcher-Service](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Matcher-Service) and [Data-Service](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Data-Service) methods!<br><br>
Have fun developing applications with Waves features!