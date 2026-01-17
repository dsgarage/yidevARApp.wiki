# MultipeerManager

P2P通信を管理するクラス。MultipeerConnectivityによる近距離デバイス間通信を担当します。

## ファイル

`ydevARApp/Networking/MultipeerManager.swift`

## 概要

```swift
@MainActor
class MultipeerManager: NSObject, ObservableObject
```

## Published プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `connectedPeers` | `[MCPeerID]` | 接続中のピアリスト |
| `connectionState` | `ConnectionState` | 接続状態 |
| `discoveredPeers` | `[MCPeerID]` | 発見したピア（未接続） |
| `errorMessage` | `String?` | エラーメッセージ |

## ConnectionState

```swift
enum ConnectionState: String {
    case disconnected = "未接続"
    case connecting = "接続中..."
    case connected = "接続完了"
    case hosting = "ホスト中"
}
```

## コールバック

| コールバック | 説明 |
|-------------|------|
| `onDataReceived` | データ受信時 |
| `onPeerConnected` | ピア接続時 |
| `onPeerDisconnected` | ピア切断時 |

## 主要コンポーネント

### MCPeerID

デバイスを識別するID。デバイス名から作成。

```swift
let myPeerID = MCPeerID(displayName: UIDevice.current.name)
```

### MCSession

ピア間の通信セッション。

```swift
session = MCSession(
    peer: myPeerID,
    securityIdentity: nil,
    encryptionPreference: .required  // 暗号化必須
)
```

### MCNearbyServiceAdvertiser

自分のサービスを広告（ホスト側）。

### MCNearbyServiceBrowser

近くのサービスを検索（クライアント側）。

## 主要メソッド

### startHosting()

```swift
func startHosting()
```

ホスティングを開始します。自動的にブラウジングも開始し、他のデバイスを発見・接続します。

### invitePeer(_:)

```swift
func invitePeer(_ peerID: MCPeerID)
```

発見したピアに接続を要求します。

### send(_:)

```swift
func send(_ data: Data)
```

接続中の全ピアにデータを送信します。

```swift
try session.send(data, toPeers: connectedPeers, with: .reliable)
```

**送信モード:**
- `.reliable`: TCP的（順序保証、再送あり）
- `.unreliable`: UDP的（高速、再送なし）

### send(_:to:)

```swift
func send(_ data: Data, to peer: MCPeerID)
```

特定のピアにのみデータを送信します。

## サービスタイプ

```swift
private let serviceType = "ar-collab"
```

**命名規則:**
- 15文字以内
- 小文字とハイフンのみ

## Info.plist設定

```xml
<key>NSLocalNetworkUsageDescription</key>
<string>近くのデバイスとAR空間を共有します</string>

<key>NSBonjourServices</key>
<array>
    <string>_ar-collab._tcp</string>
    <string>_ar-collab._udp</string>
</array>
```

## 接続フロー

```
デバイスA (Host)                    デバイスB (Browser)
     │                                    │
     │ startHosting()                     │
     │ [Advertiser開始]                   │
     │                                    │ startBrowsing()
     │◄────────────────────────────────── │ [Browser開始]
     │         ピア発見                    │
     │                                    │
     │ ─────────────────────────────────► │
     │         招待送信                    │
     │                                    │
     │◄────────────────────────────────── │
     │         招待受諾                    │
     │                                    │
     │═══════════════════════════════════│
     │         接続確立                    │
```

## 使用例

```swift
@StateObject private var multipeerManager = MultipeerManager()

// データ受信設定
multipeerManager.onDataReceived = { data, peer in
    // 受信データを処理
}

// ピア接続時
multipeerManager.onPeerConnected = { peer in
    print("接続: \(peer.displayName)")
}

// ホスティング開始
multipeerManager.startHosting()

// データ送信
let data = try JSONEncoder().encode(message)
multipeerManager.send(data)
```

## 関連

- [[SpatialSharingManager]] - 空間共有データの送受信
- [[AvatarManager]] - 位置情報の送受信
- [[ObjectPlacementManager]] - オブジェクト配置の共有
