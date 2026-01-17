# SpatialSharingManager

空間共有（Collaborative Session）を管理するクラス。

## ファイル

`ydevARApp/AR/SpatialSharingManager.swift`

## 概要

```swift
@MainActor
class SpatialSharingManager: ObservableObject
```

ARKitのCollaborative Session機能を使用して、複数デバイス間でAR空間をリアルタイム共有します。

## Published プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `isSharingEnabled` | `Bool` | 共有機能が有効か |
| `isCollaborationEstablished` | `Bool` | 協調が確立されたか |
| `dataSentBytes` | `Int` | 送信データ量（バイト） |
| `dataReceivedBytes` | `Int` | 受信データ量（バイト） |

## コールバック

```swift
var onCollaborationDataReady: ((Data) -> Void)?
```

協調データが送信可能になった時に呼ばれます。このデータを[[MultipeerManager]]で他のデバイスに送信します。

## 主要メソッド

### enableCollaboration(in:)

```swift
func enableCollaboration(in configuration: ARWorldTrackingConfiguration)
```

ARConfigurationで協調機能を有効化します。

```swift
configuration.isCollaborationEnabled = true
```

**重要:** この設定を有効にすると、ARSessionDelegateの`session(_:didOutputCollaborationData:)`が呼ばれるようになります。

### handleCollaborationData(_:)

```swift
func handleCollaborationData(_ data: ARSession.CollaborationData) -> Data?
```

ARSessionからの協調データをシリアライズします。

```swift
func session(_ session: ARSession, didOutputCollaborationData data: ARSession.CollaborationData) {
    if let encodedData = spatialSharingManager.handleCollaborationData(data) {
        multipeerManager.send(encodedData)
    }
}
```

### applyCollaborationData(_:to:)

```swift
func applyCollaborationData(_ data: Data, to session: ARSession)
```

受信した協調データをARSessionに適用します。

```swift
multipeerManager.onDataReceived = { data, peer in
    spatialSharingManager.applyCollaborationData(data, to: arView.session)
}
```

## CollaborationData.Priority

協調データには優先度があります。

| 優先度 | 説明 | 例 |
|--------|------|-----|
| `.critical` | 必須データ | 新しいアンカー、重要な空間情報 |
| `.optional` | オプション | 空間の詳細情報、最適化データ |

**実装のポイント:**
- `.critical`データは必ず送信
- `.optional`データは帯域に余裕がある時のみ送信

## データフロー

```
デバイスA                              デバイスB
    │                                     │
    │  ARSession                          │  ARSession
    │     │                               │     │
    │     ▼                               │     ▼
    │  CollaborationData                  │  CollaborationData
    │     │                               │     ▲
    │     ▼                               │     │
    │  SpatialSharingManager              │  SpatialSharingManager
    │     │                               │     ▲
    │     ▼                               │     │
    │  MultipeerManager ──────────────────│─────┘
    │     │              (P2P送信)        │
    │     └─────────────────────────────► │
```

## 使用例

```swift
// 設定
let configuration = ARWorldTrackingConfiguration()
spatialSharingManager.enableCollaboration(in: configuration)

// 送信設定
spatialSharingManager.onCollaborationDataReady = { data in
    multipeerManager.send(data)
}

// 受信設定
multipeerManager.onDataReceived = { data, peer in
    spatialSharingManager.applyCollaborationData(data, to: arView.session)
}
```

## 注意点

1. **同じ空間にいる必要がある**: デバイス同士が物理的に近い場所にいないと協調が確立されません
2. **初期化時間**: 協調が確立されるまで数秒〜数十秒かかります
3. **帯域消費**: 継続的にデータを送受信するため、Wi-Fi環境推奨

## 関連

- [[MultipeerManager]] - P2P通信
- [[AvatarManager]] - 参加者アバター
- [[SpatialRecognitionManager]] - 空間認識
