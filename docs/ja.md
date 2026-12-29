# IKEA BILRESA — Amazon Alexa 操作マッピング

[English / README](../README.md)

2026年12月29日、Matter 経由で Alexa にペアリングした IKEA BILRESA スクロールホイール付きリモコン1台をテストしました。Alexa には番号付きのリモコンが10件表示され、実機操作で9件を特定しました。

| 選択グループ（LED） | 中央ボタン | 時計回り（上） | 反時計回り（下） |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

番号は Alexa が付けた順序番号で、Matter のエンドポイント ID ではありません。8番目の項目の機能は未特定です。このガイドを根拠に削除しないでください。

## Alexa の定型アクションを設定する

IKEA の説明書に従い Matter でペアリングします。グループを選択し LED を確認します。Alexa アプリの「その他」→「定型アクション」→「＋」から、実行条件として対応する番号のスマートホーム機器を選択します。利用できる場合はボタンの1回押しイベントを選択します。まず Alexa に番号を読み上げさせるなど無害な動作を設定します。中央を1回押すか、ホイールを1クリックだけ回します。待って再テストし、確認後に名前と目的の動作を設定します。

イタリア語の Alexa で確認済み：3番目のリモコン →「Pulsante Sinistra」（左ボタン）→「Pressione singola」（1回押し）はグループ3の中央ボタンに対応しました。他の8項目の詳細なメニュー名は記録していません。長押し、2回押し、連続調光は未検証です。

リモコン1台・Alexa 設定1件のみでの結果です。設置環境、再ペアリング、ファームウェア、アプリのバージョン（未記録）により順番が異なる可能性があります。ご自身の環境で確認してください。IKEA・Amazon 非公式の独立プロジェクトです。差異は Issues へ。ペアリングコード、シリアル番号、個人情報の投稿は避けてください。

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
