# AvatarManager

参加者アバターを管理するクラス。他の参加者の位置を簡易アバター（球体）で表示します。

## ファイル

`ydevARApp/AR/AvatarManager.swift`

## 概要

```swift
@MainActor
class AvatarManager: ObservableObject
```

## Published プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `participants` | `[String: ParticipantInfo]` | 参加者情報の辞書 |
| `myParticipantId` | `String` | 自分の参加者ID |
| `myDisplayName` | `String` | 自分の表示名（デバイス名） |

## コールバック

```swift
var onPositionBroadcast: ((ParticipantPositionUpdate) -> Void)?
```

自分の位置を送信する時に呼ばれます。

## 主要メソッド

### startBroadcastingPosition(arView:)

```swift
func startBroadcastingPosition(arView: ARView)
```

自分の位置を定期送信（約10Hz）します。ARViewからカメラ位置を取得して送信。

### broadcastMyPosition(cameraTransform:)

```swift
func broadcastMyPosition(cameraTransform: simd_float4x4)
```

カメラのトランスフォームから位置を抽出して送信します。

```swift
let position = SIMD3<Float>(
    cameraTransform.columns.3.x,
    cameraTransform.columns.3.y,
    cameraTransform.columns.3.z
)
```

**解説:** `columns.3`にはトランスフォーム行列の位置成分（x, y, z, w）が格納されています。

### addParticipant(_:)

```swift
func addParticipant(_ participant: ParticipantInfo)
```

新しい参加者を追加します。自分自身は追加されません。

### updateParticipant(id:position:)

```swift
func updateParticipant(id: String, position: SIMD3<Float>)
```

参加者の位置を更新し、アバターエンティティの位置も同時に更新します。

### createAvatarEntity(for:)

```swift
func createAvatarEntity(for participant: ParticipantInfo) -> Entity
```

参加者用のアバターエンティティを作成します。

**構成:**
- 球体（半径: 0.08m）
- 名前ラベル（球体の上に配置）
- 参加者ごとに異なる色

```
    ┌─────────────┐
    │  田中さん   │  ← 名前ラベル
    └─────────────┘
         │
        ┌┴┐
       (   )  ← 球体アバター（0.08m）
        └─┘
```

### removeStaleParticipants(timeout:)

```swift
func removeStaleParticipants(timeout: TimeInterval = 10.0)
```

タイムアウトした参加者を削除します。一定時間更新がない参加者は切断とみなします。

## アバターの作成詳細

```swift
// 球体メッシュ
let sphereMesh = MeshResource.generateSphere(radius: 0.08)

// マテリアル（参加者の色）
var material = SimpleMaterial()
material.color = .init(tint: UIColor(participant.color))
material.roughness = 0.3
material.metallic = 0.1

// 名前ラベル
let textMesh = MeshResource.generateText(
    name,
    extrusionDepth: 0.002,
    font: .boldSystemFont(ofSize: 0.04),
    alignment: .center
)
```

## 使用例

```swift
// 初期化
@StateObject private var avatarManager = AvatarManager()

// 位置送信設定
avatarManager.onPositionBroadcast = { update in
    let data = try? JSONEncoder().encode(update)
    multipeerManager.send(data)
}

// 位置受信処理
multipeerManager.onDataReceived = { data, peer in
    if let update = try? JSONDecoder().decode(ParticipantPositionUpdate.self, from: data) {
        avatarManager.updateParticipant(id: update.participantId, position: update.position)
    }
}

// ブロードキャスト開始
avatarManager.startBroadcastingPosition(arView: arView)
```

## 関連

- [[Models]] - ParticipantInfo, ParticipantPositionUpdate
- [[MultipeerManager]] - P2P通信
- [[SpatialSharingManager]] - 空間共有
