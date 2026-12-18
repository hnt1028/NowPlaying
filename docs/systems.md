# 設計のルール

クリーンアーキテクチャにもとづく、層構成、Domain層、命名のルールを定める。

## 層構成と依存の向き

```
Presentation → UseCase → Interface(Domain) ← Repository(Data)
```

| 層 | 責務 | 依存してよいもの |
|---|---|---|
| Presentation(ユーザーインターフェース層) | SwiftUI の View、`@Observable` の ViewModel | UseCase、Domain、SwiftUI |
| UseCase(ユースケース層) | アプリの処理の流れ、共有する内容の組み立て。外部との入出力は、Interface を呼んで行う | Domain、Foundation |
| Domain(ドメイン層) | Entity、Value、Interface | Foundation のみ |
| Data(データ層) | Repository。Interface を実装し、その処理(MusicKit の呼び出し、結果の変換)を行う。データの保存を導入した場合は、SwiftData の処理と、`@Model` と Entity の変換も行う | Domain、Foundation、MusicKit(保存を導入した場合は SwiftData) |

1. Domain は、MusicKit、SwiftUI、UIKit、SwiftData に依存しない。
2. MusicKit の型は Data 層に閉じ込め、Domain の Entity、Value に変換して上位に渡す。データの保存を導入した場合は、`@Model`(SwiftData)も Data 層に閉じ込める。
3. UseCase は、Interface を呼ぶ。Repository の実装には、直接依存しない。
4. ViewModel は UseCase だけに依存し、Interface や Repository を直接使わない。
5. 依存の組み立て(DI)は、アプリターゲットの Composition Root だけで行い、UseCase に Repository(Interface の実装)を渡す。DIライブラリは使わない。
6. 共有シート(`ShareLink` など)は、Presentation で扱う。共有する内容(文面、画像)の組み立ては、UseCase で行う。

## Domain層

1. Domain 層には、**メソッドの実装を置かない**。型の定義(プロパティ、イニシャライザ)と、Interface(プロトコル)の宣言だけを置く。
2. Domain 層の型は、次の2種類に分ける。

| 種類 | 内容 |
|---|---|
| Entity | 識別子を持ち、同一性で区別するもの(例: `Track`) |
| Value | 値そのもので区別するもの。**Enum 型は、すべて Value として扱う**(例: `PlaybackStatus`) |

3. Interface は、外部との入出力の契約をプロトコルとして宣言したもので、Domain 層に置く。Repository は、Data 層で Interface を実装する。

## 設計書

設計書の種類、ID、置き場所、テンプレートは、[設計書のルール](systems-document.md)に従う。実装中に設計を変更したときは、同じPRで設計書も更新する。

## 命名

| 種類 | 名前の形式 | 例 |
|---|---|---|
| UseCase | 動詞で始め、末尾に `UC` を付ける | `GetNowPlayingUC` |
| Interface | 末尾に `IF` を付ける | `NowPlayingIF` |
| Repository | 末尾に `Repo` を付ける | `NowPlayingRepo` |

1. Interface と、それを実装する Repository は、末尾を除いた部分を共通にする(`NowPlayingIF` と `NowPlayingRepo`)。
2. 1つの Repository は、1つの Interface を実装する。Interface が別なら、名前の共通部分も別にする(例: `MusicAuthorizationIF` と `MusicAuthorizationRepo`)。
3. データの保存を導入した場合、SwiftData のモデルは、`〜Record` とする(例: `ShareHistoryRecord`)。Entity と区別する。
