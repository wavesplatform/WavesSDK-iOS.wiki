All SDK source codes are available [here](https://github.com/wavesplatform/WavesSDK-iOS)

## 1. SDK installation

We use cocoapods for the dependency linking. To use Waves SDK in your Xcode workspace please add the "WavesSDK" pod into your Podfile:
```ruby
platform :ios, '10.0'
use_frameworks!(true)
 
target 'WavesSDKExample' do
  pod 'WavesSDK'
end
```

Check [this page](https://cocoapods.org/) to learn more about cocoapods.
Please use [this instruction](https://guides.cocoapods.org/using/using-cocoapods.html) to start using Podfile.


## 2. Library initialization

Add library initialization to application() method in your AppDelegate class by editing 'AddDelegate.swift' file. After that you will be able to use Waves SDK features in the app.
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

Now the application is ready to work with Waves Platform. Let's test it by implementing WavesCrypto functionality. For example, we could try creating a new seed-phrase and getting blockchain address for it. 
```swift
// importing WavesCrypto part of SDK
import WavesSDKCrypto

// creating a WavesCrypto object
let crypto = WavesCrypto()

// generating the seed-phrase
let newSeed: Seed = crypto.randomSeed()
// getting address of this seed-phrase
let address: String = crypto.address(seed: newSeed, chainId: nil)!
```
You can check the full list of WavesCrypto methods on [this page](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Waves-Crypto).


## 4. Blockchain integration

Now let's see how we can work with the blockchain.
```swift
//
//  ViewController.swift
//  WavesSDK
//
//  Created by rprokofev on 03/04/2019.
//  Copyright © 2019 Waves. All rights reserved.
//
 
import UIKit
import WavesSDK
import WavesSDKCrypto
import RxSwift
 
final class AssetCell: UITableViewCell {
     
    @IBOutlet var nameLabel: UILabel!   
    @IBOutlet var balanceLabel: UILabel!
}
 
final class AssetListViewController: UIViewController {
 
    @IBOutlet var tableView: UITableView!
     
    private var balances: NodeService.DTO.AddressAssetsBalance?
    private var disposeBag: DisposeBag = DisposeBag()
     
    override func viewDidLoad() {
        super.viewDidLoad()
         
        // Now you can get Waves balance from Node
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
 
// MARK: UITableViewDataSource
extension AssetListViewController: UITableViewDataSource {
     
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return balances?.balances.count ?? 0
    }
     
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
         
        let cell = tableView.dequeueReusableCell(withIdentifier: "AssetCell") as! AssetCell
         
        let balance = self.balances?.balances[indexPath.row]
         
        cell.nameLabel.text = balance?.issueTransaction.name
         
        let balanceValue = balance?.balance ?? 0
        let decimals = Int(balance?.issueTransaction.decimals ?? 0)
         
        let value = Decimal(balanceValue) / pow(10, decimals)
         
        cell.balanceLabel.text = "\(value)"
         
        return cell
    }
}
```
You can change service to [Data](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Data-Service), [Matcher](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Matcher-Service) or [Node](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Node-Service)

Signing and sending a transaction:
```swift
func sendTransaction() {
     
    // Creation Transfer transaction and fill it with parameters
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
    // Sign transfer transaction with seed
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
Other examples of transactions available [here](https://github.com/wavesplatform/WavesSDK-iOS/blob/develop/WavesSDKTests/WavesServicesBroadcastTransactionsTest.swift) in tests

## 5. Observing 
You can find your transaction in [Explorer](https://wavesexplorer.com) by txId.

## 6. Testing
You can use [Explorer Testnet](https://wavesexplorer.com/testnet) for testing your app with libs. You can add test-Waves to your balance at the explorer in side menu from [Faucet](https://wavesexplorer.com/testnet/faucet). And you can check any sent transactions on Wavesexplorer in Main or Test Net

## 7. Well done!
Basically that's it 😎You can find other [transactions](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Waves-Models), [Node-Service methods](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Node-Service), [Matcher-Service methods](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Matcher-Service) and [Data-Service methods](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Data-Service) for your beautiful app starts work with Waves 🤝