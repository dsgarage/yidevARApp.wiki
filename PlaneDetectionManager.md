# PlaneDetectionManager

平面検知を管理するクラス。ARKitによる水平面・垂直面の検出と可視化を担当します。

## ファイル

`ydevARApp/AR/PlaneDetectionManager.swift`

## 概要

```swift
@MainActor
class PlaneDetectionManager: ObservableObject
```

## Published プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `detectedPlanes` | `[UUID: ARPlaneAnchor]` | 検出された平面アンカー |
| `isDetectionEnabled` | `Bool` | 平面検出の有効/無効 |
| `horizontalPlaneCount` | `Int` | 水平面の数 |
| `verticalPlaneCount` | `Int` | 垂直面の数 |

## 主要メソッド

### configurePlaneDetection()

```swift
func configurePlaneDetection() -> ARWorldTrackingConfiguration
```

平面検出用のAR設定を作成します。

**設定内容:**
- `planeDetection = [.horizontal]` - 水平面のみ検出
- `environmentTexturing = .none` - 環境テクスチャ無効（パフォーマンス向上）
- `sceneReconstruction = []` - シーン再構築無効

### didAdd(anchor:)

```swift
func didAdd(anchor: ARAnchor)
```

新しいアンカーが追加された時の処理。ARPlaneAnchorの場合のみ処理します。

### createPlaneVisualization(for:)

```swift
func createPlaneVisualization(for anchor: ARPlaneAnchor) -> ModelEntity
```

平面の可視化用エンティティを作成します。

**特徴:**
- 半透明（opacity: 0.5）
- 影なし（SimpleMaterial使用）
- 青色のプレート

```swift
var material = SimpleMaterial()
material.color = .init(tint: UIColor.systemBlue.withAlphaComponent(0.5))
material.metallic = 0
material.roughness = 1
```

### optimizePlaneDisplay()

```swift
func optimizePlaneDisplay()
```

平面表示を最適化します。

**最適化ルール:**
- 最小サイズ: 0.3m × 0.3m 未満は非表示
- 最大表示数: 5枚まで
- 高さ統合: ±0.1m以内の平面は同一とみなす

### setVisualizationVisible(_:)

```swift
func setVisualizationVisible(_ visible: Bool)
```

平面可視化の表示/非表示を切り替えます。写真撮影時に平面を非表示にするために使用。

## 使用例

```swift
@StateObject private var planeDetectionManager = PlaneDetectionManager()

// ARSessionDelegateで使用
func session(_ session: ARSession, didAdd anchors: [ARAnchor]) {
    for anchor in anchors {
        planeDetectionManager.didAdd(anchor: anchor)
        
        if let planeAnchor = anchor as? ARPlaneAnchor {
            let entity = planeDetectionManager.createPlaneVisualization(for: planeAnchor)
            // ARViewに追加
        }
    }
}
```

## ARPlaneAnchorについて

ARPlaneAnchorはARKitが検出した平面を表します。

### Classification（分類）

| 値 | 説明 |
|----|------|
| `.floor` | 床 |
| `.ceiling` | 天井 |
| `.wall` | 壁 |
| `.table` | テーブル |
| `.seat` | 座席 |
| `.door` | ドア |
| `.window` | 窓 |

### 主要プロパティ

- `alignment`: `.horizontal` または `.vertical`
- `planeExtent`: 平面の大きさ（width, height）
- `center`: 平面の中心位置（ローカル座標）
- `transform`: ワールド座標でのトランスフォーム

## 関連

- [[SpatialRecognitionManager]] - 空間認識
- [[ARViewContainer]] - ARViewでの統合
