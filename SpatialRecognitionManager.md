# SpatialRecognitionManager

空間認識（ワールドマッピング）を管理するクラス。

## ファイル

`ydevARApp/AR/SpatialRecognitionManager.swift`

## 概要

```swift
@MainActor
class SpatialRecognitionManager: ObservableObject
```

ARKitのワールドマッピング機能をラップし、空間認識の状態を管理します。

## Published プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `mappingStatus` | `ARFrame.WorldMappingStatus` | 現在のマッピング状態 |
| `statusDescription` | `String` | 状態の日本語説明 |

## WorldMappingStatus

ARKitが空間をどの程度認識しているかを表します。

| 状態 | 説明 | UI表示 |
|------|------|--------|
| `.notAvailable` | 利用不可 | 空間認識: 利用不可 |
| `.limited` | 限定的 | 空間認識: 限定的 |
| `.extending` | 拡張中 | 空間認識: 拡張中 |
| `.mapped` | マップ完了 | 空間認識: 完了 |

## 主要メソッド

### updateMappingStatus(from:)

```swift
func updateMappingStatus(from frame: ARFrame)
```

ARFrameからマッピング状態を更新します。ARSessionDelegateの`session(_:didUpdate:)`で呼び出します。

```swift
func session(_ session: ARSession, didUpdate frame: ARFrame) {
    spatialRecognitionManager.updateMappingStatus(from: frame)
}
```

### getCurrentWorldMap()

```swift
func getCurrentWorldMap() async throws -> ARWorldMap
```

現在のワールドマップを非同期で取得します。空間共有や永続化に使用。

**注意:** マッピング状態が`.mapped`または`.extending`の時のみ有効なマップが取得できます。

### loadWorldMap(_:to:)

```swift
func loadWorldMap(_ worldMap: ARWorldMap, to session: ARSession)
```

保存されたワールドマップを読み込み、ARセッションを再構成します。

## ワールドマップの活用

### 空間の永続化

```swift
// 保存
let worldMap = try await spatialRecognitionManager.getCurrentWorldMap()
let data = try NSKeyedArchiver.archivedData(withRootObject: worldMap, requiringSecureCoding: true)
// dataをファイルに保存

// 読み込み
let worldMap = try NSKeyedUnarchiver.unarchivedObject(ofClass: ARWorldMap.self, from: data)
spatialRecognitionManager.loadWorldMap(worldMap, to: arView.session)
```

### 空間共有への利用

ワールドマップを他のデバイスに送信することで、同じ空間を共有できます。ただし、Collaborative Session（[[SpatialSharingManager]]）の方がリアルタイム共有に適しています。

## 状態遷移

```
起動
  │
  ▼
notAvailable ──→ limited ──→ extending ──→ mapped
                    │                         │
                    └─────────────────────────┘
                         (動き回ると拡張)
```

## 関連

- [[SpatialSharingManager]] - 空間共有
- [[PlaneDetectionManager]] - 平面検知
