# ObjectPlacementManager

3Dオブジェクトの配置と物理演算を管理するクラス。

## ファイル

`ydevARApp/AR/ObjectPlacementManager.swift`

## 概要

```swift
@MainActor
class ObjectPlacementManager: ObservableObject
```

平面上へのオブジェクト配置、物理演算による投げ入れ、オブジェクトの共有を担当します。

## Published プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `placedObjects` | `[SharedObject]` | 配置されたオブジェクトのリスト |
| `selectedObjectType` | `ObjectType` | 選択中のオブジェクトタイプ |
| `objectCount` | `Int` | 現在のオブジェクト数 |

## その他のプロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `placerId` | `String` | 配置者ID（AvatarManagerから取得） |
| `throwStrength` | `Float` | 投げる強さ（デフォルト: 1.0） |

## コールバック

```swift
var onObjectPlaced: ((SharedObject) -> Void)?
```

オブジェクトが配置された時に呼ばれます。他のデバイスへの共有に使用。

## 主要メソッド

### placeObject(at:in:)

```swift
func placeObject(at position: SIMD3<Float>, in arView: ARView) -> ModelEntity
```

指定位置にオブジェクトを配置します。

### throwObject(from:direction:in:)

```swift
func throwObject(from startPosition: SIMD3<Float>, direction: SIMD3<Float>, in arView: ARView)
```

物理演算を使ってオブジェクトを投げます。

**物理設定:**
```swift
// 物理ボディ（衝突判定）
let physicsBody = PhysicsBodyComponent(
    shapes: [.generateSphere(radius: size/2)],
    mass: 0.5,
    material: .generate(friction: 0.5, restitution: 0.3)  // 摩擦・反発
)

// 初速度を設定
let physicsMotion = PhysicsMotionComponent(
    linearVelocity: direction * throwStrength * 3.0
)
```

### createObjectEntity(type:)

```swift
func createObjectEntity(type: ObjectType) -> ModelEntity
```

オブジェクトタイプに応じたエンティティを作成します。

| タイプ | メッシュ | サイズ |
|--------|---------|--------|
| `.cube` | `generateBox` | 0.1m |
| `.sphere` | `generateSphere` | 半径0.05m |
| `.cylinder` | `generateCylinder` | 半径0.04m × 高さ0.1m |
| `.cone` | `generateCone` | 半径0.05m × 高さ0.1m |

### receivePlacement(_:in:)

```swift
func receivePlacement(_ object: SharedObject, in arView: ARView)
```

他のデバイスから受信した配置情報を反映します。

### scheduleAutoDeletion(for:in:)

```swift
func scheduleAutoDeletion(for entity: Entity, in arView: ARView)
```

オブジェクトを5秒後に自動削除します。

```swift
Task {
    try? await Task.sleep(nanoseconds: 5_000_000_000)  // 5秒
    entity.removeFromParent()
}
```

## ObjectType

```swift
enum ObjectType: String, Codable, CaseIterable {
    case cube = "立方体"
    case sphere = "球体"
    case cylinder = "円柱"
    case cone = "コーン"
}
```

## 物理演算の仕組み

RealityKitの物理エンジンを使用しています。

```
投げ入れ
    │
    ▼
PhysicsBodyComponent（質量・形状）
    +
PhysicsMotionComponent（初速度）
    │
    ▼
RealityKit Physics Engine
    │
    ▼
重力・衝突・摩擦の計算
    │
    ▼
オブジェクトの動き
```

## 使用例

```swift
// タップで配置
let position = raycastResult.worldTransform.position
let entity = objectPlacementManager.placeObject(at: position, in: arView)

// スワイプで投げ入れ
let direction = normalize(endPoint - startPoint)
objectPlacementManager.throwObject(from: cameraPosition, direction: direction, in: arView)
```

## 関連

- [[Models]] - SharedObject, ObjectType
- [[ARViewContainer]] - ジェスチャー処理
- [[PlaneDetectionManager]] - 平面検知
