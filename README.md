# PowerPlatform-PowerApps-CanvasApp-Functions-Details

Power Apps のキャンバスアプリで使用する関数の実行例を、一覧で表示するアプリです。式と、その式を実行した結果を並べて確認できます。

![関数の実行例の一覧](Images/App03.png)

## 構成

最新のソリューションは `Solutions/FunctionsDetails_1_1_0_0.zip` (アンマネージド) です。展開したファイルは `Solutions/src` にあります。

| 種類 | 名前 | 内容 |
|---|---|---|
| キャンバスアプリ | Is | 関数の実行例の一覧 |

テーブル、クラウドフロー、接続は使用しません。

改善前のアプリは `Apps/Is_20221026035543.zip` (アプリのパッケージ) です。画面は [App01.png](Images/App01.png) と [App02.png](Images/App02.png) にあります。

## 前提

- Microsoft Dataverse がある環境と、ソリューションをインポートできる権限
- アプリを使用するユーザーの、Power Apps を利用できるライセンス

## 導入手順

1. [Power Apps](https://make.powerapps.com/) で環境を選択し、[ソリューション] > [ソリューションをインポート] を選択します。
2. `Solutions/FunctionsDetails_1_1_0_0.zip` を指定してインポートします。
3. [すべてのカスタマイズの公開] を選択します。
4. アプリ Is を、使用するユーザーと共有します。

## 使い方

- 左側の目次で分類を選択すると、その分類の例だけが表示されます。
- 検索欄に語句を入力すると、関数、式、説明のいずれかに語句を含む例だけが表示されます。目次の分類と組み合わせて絞り込めます。

| 分類 | 主な関数 |
|---|---|
| 空とエラー | Blank、IsBlank、IsBlankOrError、IfError、Coalesce、IsEmpty |
| 型の変換 | Boolean、Value、Text |
| 日付と時刻 | Date、Today、Now、DateAdd、DateDiff、Weekday、DateValue |
| 文字列 | Left、Mid、Find、Substitute、Trim、IsMatch、Split |
| 表 | Filter、LookUp、Sort、Sum、CountIf、Sequence、ForAll |

結果の `(空)` は、空の値または長さ 0 の文字列を表します。`(エラー)` は、式がエラーになったことを表します。

## 例を追加する

例は、アプリの `App` オブジェクトの `Formulas` にある `Examples` という表で管理しています。Power Apps Studio で `Examples` に行を追加すると、一覧、目次の件数、検索に反映されます。

| 列 | 内容 |
|---|---|
| `No` | 番号 |
| `Category` | 分類。`Categories` にある名前を指定する |
| `Function` | 関数の名前 |
| `Formula` | 画面に表示する式の文字列 |
| `Result` | `Formula` と同じ式を実行した結果。ほかの行と同じ形で `IfError` と `Coalesce` の中に式を書く |
| `Note` | 説明 |

`Formula` は文字列なので、式を変更する場合は `Formula` と `Result` の両方を変更してください。

## 改善前からの変更点

- 式と結果のラベルを 1 つずつ配置した 2 つの画面を、表のデータから作成する 1 つの一覧にまとめました。
- `IsBlankOrError` の例で、表示する式と実行する式のメッセージが異なっていた点を修正しました。
- 日付と時刻、文字列、表の関数の例を追加しました。型の変換には、`App02.png` にあり、アプリのパッケージには含まれていなかった例も追加しました。
- 目次と検索を追加しました。
- アプリ単体のパッケージを、ソリューションに変更しました。

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
