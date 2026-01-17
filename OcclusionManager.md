# OcclusionManager

オクルージョン（遮蔽）処理を管理するクラス。

## ファイル

`ydevARApp/AR/OcclusionManager.swift`

## 概要

```swift
@MainActor
class OcclusionManager: ObservableObject
```

人物オクルージョンとシーンオクルージョン（LiDAR）を管理します。

## Published プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `isPeopleOcclusionEnabled` | `Bool` | 人物オクルージョンが有効か |
| `isSceneOcclusionEnabled` | `Bool` | シーンオクルージョンが有効か |

## デバイス対応状況

```swift
var isPeopleOcclusionAvailable: Bool {
    ARWorldTrackingConfiguration.supportsFrameSemantics(.personSegmentationWithDepth)
}

var isLiDARAvailable: Bool {
    ARWorldTrackingConfiguration.supportsSceneReconstruction(.meshWithClassification)
}
```

| 機能 | 対応デバイス |
|------|-------------|
| 人物オクルージョン | iPhone 12以降、iPad Pro (2020以降) |
| シーンオクルージョン | LiDAR搭載デバイス（iPhone 12 Pro以降、iPad Pro） |

## 主要メソッド

### configureOcclusion(in:)

```swift
func configureOcclusion(in configuration: ARWorldTrackingConfiguration)
```

AR設定にオクルージョンを追加します。

```swift
// 人物オクルージョン
if isPeopleOcclusionAvailable {
    configuration.frameSemantics.insert(.personSegmentationWithDepth)
}

// シーンオクルージョン（LiDAR）
if isLiDARAvailable {
    configuration.sceneReconstruction = .meshWithClassification
}
```

### createOcclusionMaterial()

```swift
func createOcclusionMaterial() -> OcclusionMaterial
```

オクルージョン用のマテリアルを作成します。このマテリアルを適用したメッシュは、3Dオブジェクトを遮蔽します。

## オクルージョンの仕組み

### 人物オクルージョン

```
カメラ映像
    │
    ▼
人物セグメンテーション（A14以降のNeural Engine）
    │
    ▼
深度情報付きマスク生成
    │
    ▼
3Dオブジェクトと人物の前後関係を計算
    │
    ▼
人物の後ろにあるオブジェクトを非表示
```

### シーンオクルージョン（LiDAR）

```
LiDARセンサー
    │
    ▼
シーンメッシュ生成（ARMeshAnchor）
    │
    ▼
OcclusionMaterialを適用
    │
    ▼
メッシュの後ろにあるオブジェクトを遮蔽
```

## 使用例

```swift
let configuration = ARWorldTrackingConfiguration()
occlusionManager.configureOcclusion(in: configuration)
arView.session.run(configuration)

// LiDARメッシュにオクルージョンマテリアルを適用
func session(_ session: ARSession, didAdd anchors: [ARAnchor]) {
    for anchor in anchors {
        if let meshAnchor = anchor as? ARMeshAnchor {
            let entity = ModelEntity()
            entity.model = ModelComponent(
                mesh: try! MeshResource.generate(from: meshAnchor),
                materials: [occlusionManager.createOcclusionMaterial()]
            )
            // ARViewに追加
        }
    }
}
```

## 視覚的な効果

**オクルージョンなし:**
```
┌─────────────────┐
│     🧑          │
│    ┌──┐         │  ← 人物の前に3Dオブジェクト
│    │▢│         │    が常に表示される
│    └──┘         │
└─────────────────┘
```

**オクルージョンあり:**
```
┌─────────────────┐
│     🧑          │
│                 │  ← 人物の後ろにあるオブジェクト
│                 │    は人物で隠れる
└─────────────────┘
```

## パフォーマンス考慮

- 人物オクルージョン: Neural Engineを使用、バッテリー消費増
- シーンオクルージョン: LiDAR + メッシュ処理、メモリ使用量増

## 関連

- [[ObjectDetectionManager]] - オブジェクト検知
- [[ARViewContainer]] - ARViewでの統合
