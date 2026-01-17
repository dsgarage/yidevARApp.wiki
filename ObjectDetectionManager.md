# ObjectDetectionManager

実世界オブジェクト検知を管理するクラス。

## ファイル

`ydevARApp/AR/ObjectDetectionManager.swift`

## 概要

```swift
@MainActor
class ObjectDetectionManager: ObservableObject
```

ARKitの平面分類とメッシュ分類を使用して、実世界のオブジェクト（床、壁、テーブル等）を検知します。

## Published プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `detectedObjects` | `[DetectedObject]` | 検知されたオブジェクトのリスト |
| `isDetectionEnabled` | `Bool` | 検知が有効か |

## 検知可能なオブジェクト

### ARPlaneAnchor.Classification

| 分類 | 説明 |
|------|------|
| `.floor` | 床 |
| `.ceiling` | 天井 |
| `.wall` | 壁 |
| `.table` | テーブル |
| `.seat` | 座席・椅子 |
| `.door` | ドア |
| `.window` | 窓 |

### ARMeshClassification（LiDAR）

| 分類 | 説明 |
|------|------|
| `.floor` | 床 |
| `.ceiling` | 天井 |
| `.wall` | 壁 |
| `.table` | テーブル |
| `.seat` | 座席 |
| `.door` | ドア |
| `.window` | 窓 |

## 主要メソッド

### processPlaneAnchor(_:)

```swift
func processPlaneAnchor(_ anchor: ARPlaneAnchor)
```

平面アンカーから分類情報を取得し、検知オブジェクトリストに追加します。

### processMeshAnchor(_:)

```swift
func processMeshAnchor(_ anchor: ARMeshAnchor)
```

LiDARメッシュアンカーから分類情報を取得します。

**注意:** LiDARデバイスでのみ動作します。

### getClassificationName(for:)

```swift
func getClassificationName(for classification: ARPlaneAnchor.Classification) -> String
```

分類の日本語名を返します。

```swift
switch classification {
case .floor: return "床"
case .ceiling: return "天井"
case .wall: return "壁"
case .table: return "テーブル"
case .seat: return "座席"
case .door: return "ドア"
case .window: return "窓"
default: return "不明"
}
```

## DetectedObject

```swift
struct DetectedObject: Identifiable {
    let id: UUID
    let classification: String
    let position: SIMD3<Float>
    let timestamp: Date
}
```

## 検知の仕組み

```
ARKit
  │
  ├─► ARPlaneAnchor（平面検知）
  │     │
  │     └─► classification: .floor, .table, etc.
  │
  └─► ARMeshAnchor（LiDARメッシュ）
        │
        └─► ARMeshClassification: .floor, .wall, etc.
              │
              ▼
        ObjectDetectionManager
              │
              ▼
        detectedObjects リスト
```

## 使用例

```swift
func session(_ session: ARSession, didAdd anchors: [ARAnchor]) {
    for anchor in anchors {
        if let planeAnchor = anchor as? ARPlaneAnchor {
            objectDetectionManager.processPlaneAnchor(planeAnchor)
        }
        
        if let meshAnchor = anchor as? ARMeshAnchor {
            objectDetectionManager.processMeshAnchor(meshAnchor)
        }
    }
}
```

## UI表示

ConnectionStatusViewで検知されたオブジェクトの数を表示:

```
床: 2 | 壁: 4 | テーブル: 1
```

## デバイス要件

| 機能 | 要件 |
|------|------|
| 平面分類 | iOS 12以降 |
| メッシュ分類 | LiDAR搭載デバイス |

## 関連

- [[PlaneDetectionManager]] - 平面検知
- [[OcclusionManager]] - オクルージョン
