# Models

データモデルの定義。

## ファイル

- `ydevARApp/Models/ParticipantInfo.swift`
- `ydevARApp/Models/SharedObject.swift`

---

## ParticipantInfo

参加者情報を表すモデル。

```swift
struct ParticipantInfo: Codable, Identifiable {
    let id: String
    let displayName: String
    var position: SIMD3<Float>
    var color: Color
    var lastUpdated: Date
}
```

### プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `id` | `String` | 参加者の一意識別子 |
| `displayName` | `String` | 表示名（デバイス名） |
| `position` | `SIMD3<Float>` | 現在位置 |
| `color` | `Color` | アバターの色 |
| `lastUpdated` | `Date` | 最終更新時刻 |

### 使用箇所

- [[AvatarManager]] - 参加者管理

---

## ParticipantPositionUpdate

参加者の位置更新情報。

```swift
struct ParticipantPositionUpdate: Codable {
    let participantId: String
    let position: SIMD3<Float>
    let timestamp: Date
}
```

### 使用箇所

位置情報の送受信に使用。

```swift
// 送信
let update = ParticipantPositionUpdate(
    participantId: myId,
    position: cameraPosition,
    timestamp: Date()
)
let data = try JSONEncoder().encode(update)
multipeerManager.send(data)

// 受信
let update = try JSONDecoder().decode(ParticipantPositionUpdate.self, from: data)
avatarManager.updateParticipant(id: update.participantId, position: update.position)
```

---

## SharedObject

共有オブジェクト情報。

```swift
struct SharedObject: Codable, Identifiable {
    let id: UUID
    let type: ObjectType
    var position: SIMD3<Float>
    var rotation: simd_quatf
    let placedBy: String
    let timestamp: Date
}
```

### プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `id` | `UUID` | オブジェクトの一意識別子 |
| `type` | `ObjectType` | オブジェクトタイプ |
| `position` | `SIMD3<Float>` | 配置位置 |
| `rotation` | `simd_quatf` | 回転（クォータニオン） |
| `placedBy` | `String` | 配置した参加者ID |
| `timestamp` | `Date` | 配置時刻 |

### 使用箇所

- [[ObjectPlacementManager]] - オブジェクト配置の共有

---

## ObjectType

オブジェクトの種類。

```swift
enum ObjectType: String, Codable, CaseIterable {
    case cube = "立方体"
    case sphere = "球体"
    case cylinder = "円柱"
    case cone = "コーン"
    
    var iconName: String {
        switch self {
        case .cube: return "cube.fill"
        case .sphere: return "circle.fill"
        case .cylinder: return "cylinder.fill"
        case .cone: return "cone.fill"
        }
    }
}
```

### 使用箇所

- [[ObjectPlacementManager]] - オブジェクト作成
- `ObjectPaletteView` - オブジェクト選択UI

---

## SwipeGestureData

スワイプジェスチャー情報。

```swift
struct SwipeGestureData {
    let startPoint: CGPoint
    let endPoint: CGPoint
    let velocity: CGPoint
}
```

### 使用箇所

- [[ARViewContainer]] - スワイプ投げ入れ処理

---

## MessageType

通信メッセージの種類。

```swift
enum MessageType: String, Codable {
    case participantInfo
    case positionUpdate
    case objectPlacement
    case collaborationData
}
```

### 使用箇所

受信データの種類判別に使用。

```swift
struct NetworkMessage: Codable {
    let type: MessageType
    let payload: Data
}
```

---

## SIMD3のCodable対応

`SIMD3<Float>`はデフォルトでCodableに対応していないため、カスタム実装が必要。

```swift
extension SIMD3: Codable where Scalar: Codable {
    public init(from decoder: Decoder) throws {
        var container = try decoder.unkeyedContainer()
        let x = try container.decode(Scalar.self)
        let y = try container.decode(Scalar.self)
        let z = try container.decode(Scalar.self)
        self.init(x, y, z)
    }
    
    public func encode(to encoder: Encoder) throws {
        var container = encoder.unkeyedContainer()
        try container.encode(x)
        try container.encode(y)
        try container.encode(z)
    }
}
```

## 関連

- [[AvatarManager]] - 参加者情報の使用
- [[ObjectPlacementManager]] - 共有オブジェクトの使用
- [[MultipeerManager]] - データの送受信
