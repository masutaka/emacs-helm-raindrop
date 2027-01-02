# helm-raindrop.el

[![melpa badge][melpa-badge]][melpa-link]
[![melpa stable badge][melpa-stable-badge]][melpa-stable-link]

[melpa-link]: https://melpa.org/#/helm-raindrop
[melpa-stable-link]: https://stable.melpa.org/#/helm-raindrop
[melpa-badge]: https://melpa.org/packages/helm-raindrop-badge.svg
[melpa-stable-badge]: https://stable.melpa.org/packages/helm-raindrop-badge.svg

<p>
  <a href="./README.md"><img alt="README in English" src="https://img.shields.io/badge/English-d9d9d9"></a>
  <a href="./README_ja.md"><img alt="日本語のREADME" src="https://img.shields.io/badge/日本語-d9d9d9"></a>
</p>

## Introduction

`helm-raindrop.el` は [Raindrop.io](https://raindrop.io/) の Helm インターフェースです。

- Helm の絞り込みで Raindrop.io のアイテムを検索できます
- 複数の collection と、その入れ子に対応しています
- アイテムを collection ごとの Helm ソースに分けて表示します
- 各アイテムのタイトル、URL、タグ、ノート、ハイライトを表示します
- Migemo による日本語検索に対応しています
- キャッシュは非同期で定期的に更新されます

## Demo

https://github.com/user-attachments/assets/291b762c-4a8c-4721-a188-db8900619d6c

## Requirements

- Emacs 29.1 以上
- Helm 4.0.4 以上
- request.el 0.3.2 以上

## Installation

[MELPA](https://melpa.org) から package.el でインストールできます（`M-x package-install helm-raindrop`）。

## Setup

### 基本の設定（collection が 1 つの場合）

```lisp
(setq helm-raindrop-access-token "Your app test token")
(setq helm-raindrop-collections '(("Tech" . "123456"))) ;; https://app.raindrop.io/my/123456 なら 123456
(helm-raindrop-initialize)
```

### collection が複数の場合

```lisp
(setq helm-raindrop-access-token "Your app test token")
(setq helm-raindrop-collections
      '(("未整理" . "-1")
        ("Tech" . "123456")
        ("Recipes" . "789012")))
(helm-raindrop-initialize)
```

helm-raindrop.el では、アクセストークンではなくテストトークンを使います。[公式ドキュメント](https://developer.raindrop.io/v1/authentication/token)に次の記載があるためです。

> [!NOTE]
> If you just want to test your application, or do not plan to access any data except yours account you don't need to make all of those steps.
>
> Just go to [App Management Console](https://app.raindrop.io/settings/integrations) and open your application settings. Copy Test token and use it as described in [Make authorized calls](https://developer.raindrop.io/v1/authentication/calls).

## Usage

### `helm-raindrop`

Raindrop.io のアイテムを検索するコマンドです。

```
M-x helm-raindrop
```

#### アクション

- Browse URL（デフォルト）: 選択したアイテムをブラウザで開く
- Copy ITEM: アイテムの情報を Markdown 形式でクリップボードにコピーする
- Show ITEM: アイテムの情報を Markdown 形式で専用バッファに表示する

#### キーバインド

- `RET`: デフォルトのアクションを実行する（Browse URL）
- `TAB`: アクションの一覧を表示する
- `C-j`: Helm を閉じずにプレビューする

### `helm-raindrop-sources`

collection ごとの Helm ソースをリストで返す関数です。自分の Helm 設定に組み込んだり、他のソースと組み合わせたりできます。

```lisp
;; Raindrop.io のソースだけを使う
(helm :sources (helm-raindrop-sources)
      :buffer "*helm raindrop*")

;; 他のソースと組み合わせる
(helm :sources (append (helm-raindrop-sources)
                       '(helm-source-bookmarks
                         helm-source-recentf))
      :buffer "*helm multi*")
```

## Customization

### 必須の設定

- `helm-raindrop-access-token`（デフォルト: `nil`）
    - Raindrop.io のテストトークン
    - https://app.raindrop.io/settings/integrations で作成できます
- `helm-raindrop-collections`（デフォルト: `nil`）
    - アイテムを取得する collection。`(名前 . ID)` の alist で指定します
    - Helm には、この順番で表示されます
    - 名前はソースの見出しに表示されます。重複しなければ、Raindrop.io 上の名前と違っていてもかまいません
    - 名前を変えると、次にキャッシュが更新されるまで、その collection のアイテムは表示されません
    - collection の URL が `https://app.raindrop.io/my/123456` なら、ID に `"123456"` を指定します
    - 特別な ID:
        - `"0"`: 全アイテム（ゴミ箱を除く）
        - `"-1"`: 未整理のアイテム
        - `"-99"`: ゴミ箱のアイテム

### 任意の設定

- `helm-raindrop-include-nested-collections`（デフォルト: `t`）
    - 入れ子になった collection のアイテムも取得するかどうか
    - 取得したアイテムは、設定した親 collection のソースに表示されます
- `helm-raindrop-file`（デフォルト: `~/.emacs.d/helm-raindrop`）
    - Raindrop.io のアイテムを保存するキャッシュファイルのパス
    - このファイルは一定間隔で自動的に更新されます
- `helm-raindrop-interval`（デフォルト: `10800` = 3 時間）
    - キャッシュを自動更新する間隔（秒）
    - Raindrop.io API からアイテムを取得し直します
- `helm-raindrop-debug-mode`（デフォルト: `nil`）
    - API リクエストのログ出力レベル
    - 指定できる値:
      - `nil`: 出力しない
      - `'info`: サマリーのみ
      - `'debug`: すべてのメッセージ

## Architecture

キャッシュファイルができるまでの流れは [docs/architecture_ja.md](./docs/architecture_ja.md) にまとめています。collection と page のループ、rate limit の 2 種類の待ち方、更新に失敗したときのキャッシュの扱いを説明しています。
