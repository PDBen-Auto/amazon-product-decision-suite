# Amazon 商品判断ゲートウェイ

<!-- product-guide:20261209:start -->

## このワークフローを選ぶ理由

### `amazon-product-decision-gateway`

許可済みの専用サービスを持つチーム向け。チャットの意見に加え、匿名化した要求と実際の応答を検証します。

**事例の結果と制約.** 収納品500個の合成要求で匿名化引継ぎを示します。専用エンジンには実際の設定・権限が必要で、判定は捏造しません。

[正式な Skill 入口](https://github.com/PDBen-Auto/amazon-product-decision-suite/blob/main/SKILL.md) · [英語の事例](https://pdben-auto.github.io/skillhub-cases/amazon-product-decision-gateway/en.html) · [中国語の事例](https://pdben-auto.github.io/skillhub-cases/amazon-product-decision-gateway/zh-CN.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

ユーザーが明示した言語で出力し、指定がなければ依頼文の言語に従います。コマンド、スキル ID、JSON キー、列挙値、単位、引用原文は保持します。翻訳と原文を分け、言語から国・通貨・法域を推定しません。詳細仕様の該当資料を読み、既存の検証と権限確認を適用します。

## 導入と利用

リポジトリを取得し、下記のスキルディレクトリを既存の references、scripts、assets などと一緒にホストのスキル用ディレクトリへコピーします。名前と SKILL.md は変更しません。説明言語を変えるだけなら再導入は不要です。導入用コマンドの掲載は、導入済みや有効化済みを意味しません。

```sh
git clone https://github.com/PDBen-Auto/amazon-product-decision-suite.git
```

## Amazon 商品判断ゲートウェイ

`amazon-product-decision-gateway`

最小限の根拠を別途運用される非公開判断エンジンへ送り、署名付き結果を検証します。公開クライアントにエンジン本体は含まれません。

スキルディレクトリ: `.`

**実装の根拠と依存関係**

Python 3.9+、cryptography、HTTPS サービス、環境変数のトークン、信頼できる Ed25519 公開鍵が必要です。運用・保持・料金は提供者が管理します。接続できなければローカル準備のみ行います。

**入力**

必須：decision_request JSON、商品、市場、通貨、根拠日。企業固有の GO には事業条件が必要です。送信先と送信範囲への個別許可が必要で、トークンをファイルに入れません。

**出力**

request_validation.json、許可後の decision_response.json と要約。要求・結果ハッシュ、署名、エンジン版を照合し、事実、モデル値、不足、条件を区別します。

[実行手順 · 制約と停止条件 · 依頼例](references/i18n/ja.md)

> 次のスキルを使用してください： `$amazon-product-decision-gateway` — 米国向けスマホホルダーの根拠要求を準備し、指定サービスへの送信許可後に検証済み結果を返します。日本語で回答し、根拠、不明点、操作権限を維持してください。

## 言語対応と検証

本書は目的、前提、入出力、手順、例、制約をまとめた日本語運用ガイドです。全参考資料の逐語訳ではありません。詳細技術資料、過去事例、スクリプトのエラー、サンプル画面、画像は原言語のままです。必要に応じて日本語で説明できます。構造・リンク・重要制約を確認していますが、各言語の母語話者による校閲は未実施です。

納品前に入力、根拠、欠損、出力ファイルと元の完了条件を照合します。未実行の工程は未検証とし、終了コードの成功を業務上の検証成功と混同しません。
