# ydevARApp Wiki

ydevARAppのクラス別リファレンスです。

## 概要

ARKit + RealityKit + MultipeerConnectivityを使った空間共有ARアプリのサンプル実装です。

## クラス一覧

### AR機能

| クラス | 説明 |
|-------|------|
| [[PlaneDetectionManager]] | 平面検知と可視化 |
| [[SpatialRecognitionManager]] | 空間認識（ワールドマッピング） |
| [[SpatialSharingManager]] | 空間共有（Collaborative Session） |
| [[AvatarManager]] | 参加者アバター管理 |
| [[ObjectPlacementManager]] | 3Dオブジェクト配置・物理演算 |
| [[OcclusionManager]] | オクルージョン（遮蔽）処理 |
| [[ObjectDetectionManager]] | 実世界オブジェクト検知 |

### 通信

| クラス | 説明 |
|-------|------|
| [[MultipeerManager]] | P2P通信（MultipeerConnectivity） |

### UI

| クラス | 説明 |
|-------|------|
| [[ARViewContainer]] | ARView統合コンポーネント |

### モデル

| クラス | 説明 |
|-------|------|
| [[Models]] | ParticipantInfo, SharedObject |

## アーキテクチャ図

![アーキテクチャ図](images/architecture.png)

### Graphvizソース

<details>
<summary>architecture.dot</summary>

```dot
digraph ydevARApp {
    rankdir=TB;
    node [shape=box, style="rounded,filled", fontname="Helvetica"];
    edge [fontname="Helvetica"];

    // UI Layer
    subgraph cluster_ui {
        label="UI Layer";
        style="rounded";
        bgcolor="#BBDEFB";

        ContentView [label="ContentView\n(メインUI)", fillcolor="#90CAF9"];
        ConnectionStatusView [label="ConnectionStatusView\n(接続状態)"];
        ObjectPaletteView [label="ObjectPaletteView\n(オブジェクト選択)"];
        ShutterButtonView [label="ShutterButtonView\n(写真撮影)"];
    }

    // AR Container
    subgraph cluster_arcontainer {
        label="AR Container";
        style="rounded";
        bgcolor="#C8E6C9";

        ARViewContainer [label="ARViewContainer\n(UIViewRepresentable)", fillcolor="#81C784"];
        ARView [label="ARView\n(RealityKit)"];
        Coordinator [label="Coordinator\n(ARSessionDelegate)"];
    }

    // AR Managers
    subgraph cluster_ar {
        label="AR Managers";
        style="rounded";
        bgcolor="#FFF9C4";

        PlaneDetectionManager [label="PlaneDetectionManager\n(平面検知)", fillcolor="#FFF176"];
        SpatialRecognitionManager [label="SpatialRecognitionManager\n(空間認識)"];
        SpatialSharingManager [label="SpatialSharingManager\n(空間共有)", fillcolor="#FFF176"];
        AvatarManager [label="AvatarManager\n(アバター管理)"];
        ObjectPlacementManager [label="ObjectPlacementManager\n(オブジェクト配置)", fillcolor="#FFF176"];
        OcclusionManager [label="OcclusionManager\n(オクルージョン)"];
        ObjectDetectionManager [label="ObjectDetectionManager\n(オブジェクト検知)"];
    }

    // Networking
    subgraph cluster_network {
        label="Networking";
        style="rounded";
        bgcolor="#FFCCBC";

        MultipeerManager [label="MultipeerManager\n(P2P通信)", fillcolor="#FF8A65"];
    }

    // Models
    subgraph cluster_models {
        label="Models";
        style="rounded";
        bgcolor="#E1BEE7";

        ParticipantInfo [label="ParticipantInfo"];
        SharedObject [label="SharedObject"];
    }

    // Connections
    ContentView -> ARViewContainer;
    ContentView -> ConnectionStatusView;
    ContentView -> ObjectPaletteView;
    ContentView -> ShutterButtonView;

    ARViewContainer -> ARView;
    ARViewContainer -> Coordinator;

    Coordinator -> PlaneDetectionManager;
    Coordinator -> SpatialRecognitionManager;
    Coordinator -> SpatialSharingManager;
    Coordinator -> ObjectPlacementManager;
    Coordinator -> OcclusionManager;
    Coordinator -> ObjectDetectionManager;

    SpatialSharingManager -> MultipeerManager [label="協調データ"];
    AvatarManager -> MultipeerManager [label="位置情報"];
    ObjectPlacementManager -> MultipeerManager [label="配置情報"];

    AvatarManager -> ParticipantInfo [style=dashed];
    ObjectPlacementManager -> SharedObject [style=dashed];
}
```

</details>

## 関連リンク

- [GitHub リポジトリ](https://github.com/dsgarage/ydevARApp)
- [TestFlight](https://testflight.apple.com/join/P8zMe1u3)
- [yidev 第五十二回勉強会](https://yidev4.connpass.com/event/377507/)
