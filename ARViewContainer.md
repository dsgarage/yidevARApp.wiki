# ARViewContainer

ARViewをSwiftUIに統合するコンテナコンポーネント。

## ファイル

`ydevARApp/Views/ARViewContainer.swift`

## 概要

```swift
struct ARViewContainer: UIViewRepresentable
```

UIViewRepresentableプロトコルを実装し、RealityKitのARViewをSwiftUIで使用可能にします。

## プロパティ

| プロパティ | 型 | 説明 |
|-----------|-----|------|
| `planeDetectionManager` | `PlaneDetectionManager` | 平面検知 |
| `spatialRecognitionManager` | `SpatialRecognitionManager` | 空間認識 |
| `spatialSharingManager` | `SpatialSharingManager` | 空間共有 |
| `avatarManager` | `AvatarManager` | アバター管理 |
| `objectPlacementManager` | `ObjectPlacementManager` | オブジェクト配置 |
| `multipeerManager` | `MultipeerManager` | P2P通信 |
| `occlusionManager` | `OcclusionManager` | オクルージョン |
| `objectDetectionManager` | `ObjectDetectionManager` | オブジェクト検知 |
| `tapLocation` | `Binding<CGPoint?>` | タップ位置 |
| `swipeGesture` | `Binding<SwipeGestureData?>` | スワイプデータ |
| `arViewReference` | `Binding<ARView?>` | ARView参照 |

## UIViewRepresentable

### makeUIView(context:)

```swift
func makeUIView(context: Context) -> ARView
```

ARViewを作成し、初期設定を行います。

**設定内容:**
1. ARViewの作成
2. AR設定の構成（平面検知、協調、オクルージョン）
3. ジェスチャー認識の追加
4. デリゲートの設定
5. データ送受信コールバックの設定

### updateUIView(_:context:)

```swift
func updateUIView(_ uiView: ARView, context: Context)
```

タップ・スワイプジェスチャーを処理します。

### makeCoordinator()

```swift
func makeCoordinator() -> Coordinator
```

ARSessionDelegateを実装するCoordinatorを作成します。

## Coordinator

```swift
class Coordinator: NSObject, ARSessionDelegate
```

### ARSessionDelegate メソッド

| メソッド | 処理内容 |
|---------|----------|
| `session(_:didAdd:)` | 新しいアンカー追加時の処理 |
| `session(_:didUpdate:)` | アンカー更新時の処理 |
| `session(_:didRemove:)` | アンカー削除時の処理 |
| `session(_:didUpdate:)` | フレーム更新時の処理 |
| `session(_:didOutputCollaborationData:)` | 協調データ出力時 |

## ジェスチャー処理

### タップ

```swift
@objc func handleTap(_ gesture: UITapGestureRecognizer)
```

平面上にオブジェクトを配置します。

### スワイプ

```swift
@objc func handlePan(_ gesture: UIPanGestureRecognizer)
```

オブジェクトを投げ入れます。

```swift
// スワイプ方向を計算
let velocity = gesture.velocity(in: arView)
let direction = normalize(SIMD3<Float>(Float(velocity.x), 0, Float(-velocity.y)))

// 投げ入れ
objectPlacementManager.throwObject(from: cameraPosition, direction: direction, in: arView)
```

## データフロー

```
ContentView
    │
    ▼
ARViewContainer
    │
    ├─► makeUIView() ──► ARView作成
    │                      │
    │                      ├─► ARSession設定
    │                      ├─► ジェスチャー追加
    │                      └─► コールバック設定
    │
    ├─► Coordinator ──► ARSessionDelegate
    │                      │
    │                      ├─► didAdd anchors
    │                      ├─► didUpdate frame
    │                      └─► didOutputCollaborationData
    │
    └─► updateUIView() ──► タップ/スワイプ処理
```

## AR設定の構成

```swift
func configureARSession() -> ARWorldTrackingConfiguration {
    let config = planeDetectionManager.configurePlaneDetection()
    spatialSharingManager.enableCollaboration(in: config)
    occlusionManager.configureOcclusion(in: config)
    return config
}
```

## 使用例

```swift
struct ContentView: View {
    @StateObject private var planeDetectionManager = PlaneDetectionManager()
    // ... 他のマネージャー
    
    var body: some View {
        ARViewContainer(
            planeDetectionManager: planeDetectionManager,
            // ... 他のマネージャー
            tapLocation: $tapLocation,
            swipeGesture: $swipeGesture,
            arViewReference: $arViewReference
        )
        .edgesIgnoringSafeArea(.all)
    }
}
```

## 関連

- [[PlaneDetectionManager]] - 平面検知
- [[SpatialSharingManager]] - 空間共有
- [[ObjectPlacementManager]] - オブジェクト配置
