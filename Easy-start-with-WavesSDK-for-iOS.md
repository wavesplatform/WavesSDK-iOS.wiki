All source-code available [here](https://github.com/wavesplatform/WavesSDK-iOS)

We use the cocoapods for linking dependecy

You need add the source 'https://github.com/wavesplatform/Specs.git' and also you add the pod WavesSDK into Podfile
```
source 'https://github.com/wavesplatform/Specs.git'
source 'https://github.com/CocoaPods/Specs.git'
 
platform :ios, '10.0'
use_frameworks!(true)
 
target 'WavesSDKExample' do
  pod 'WavesSDK'
end
```

Add library initialization to application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?)  method in your AppDelegate-class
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
Now everything is ready to start using Waves. For example, we want to create a new seed-phrase and get address for blockchain. It is available in WavesCrypto.
```swift
    // Generate or add your seed-phrase
    val newSeed: String = WavesCrypto.randomSeed()
    // Get address by seed-phrase
    val address: String = WavesCrypto.addressBySeed(newSeed)
```
You can see about other methods in WavesCrypto.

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
         
        WavesSDK.shared.services
            .nodeServices
            .assetsNodeService
            .assetsBalances(address: "3NAa6cgmVisNRzsSaaCudJPif1dMF4btbJ5")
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

Signing and sending a transaction:
```swift
func sendTransaction() {
     
    let seed = "My seed"
    guard let chainId = WavesSDK.shared.enviroment.scheme else { return }
    guard let address = WavesCrypto.shared.address(seed: seed, chainId: chainId) else { return }
    guard let senderPublicKey = WavesCrypto.shared.publicKey(seed: seed) else { return }
     
     
    let recipient = address
    let fee: Int64 = 100000
    let amount: Int64 = 100000
    let feeAssetId = ""
    let assetId = ""
    let attachment = ""
    let timestamp = Int64(Date().timeIntervalSince1970) * 1000
     
    var queryModel = NodeService.Query.Broadcast.Transfer(recipient: recipient,
                                                          assetId: assetId,
                                                          amount: amount,
                                                          fee: fee,
                                                          attachment: attachment,
                                                          feeAssetId: feeAssetId,
                                                          timestamp: timestamp,
                                                          senderPublicKey: senderPublicKey)
    queryModel.signing(seed: seed, chainId: chainId)
     
    let send = NodeService.Query.Broadcast.transfer(queryModel)
     
     
    WavesSDK.shared.services
        .nodeServices
        .transactionNodeService
        .broadcast(query: send)
        .observeOn(MainScheduler.asyncInstance)
        .subscribe(onNext: { [weak self] (tx) in
            print(tx)
        })
        .disposed(by: disposeBag)
}
```
7. You can find your transaction in [Explorer](https://wavesexplorer.com) by id.

8. Basically that's it 😎You can find other [transactions](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Waves-Crypto), [Node-Service methods](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Node-Service), [Matcher-Service methods](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Matcher-Service) and [Data-Service methods](https://github.com/wavesplatform/WavesSDK-iOS/wiki/Data-Service) for your beautiful app starts work with Waves 🤝