# 更新案内の通信検証用JSON

このディレクトリは、専用ビルドから更新案内の取得・判定・解除を確認するためのもの。一般配布版が取得する`../ios.json`とは別に管理する。

- 検証用URL: `https://yuu-sosu.github.io/course-progress-checker-support/updates/verification/ios.json`
- 対応アプリ: [study-recovery-planner PR #136](https://github.com/yuu-sosu/study-recovery-planner/pull/136)
- 検証Issue: [study-recovery-planner #124](https://github.com/yuu-sosu/study-recovery-planner/issues/124)
- アプリ側手順: [更新案内の通信検証](https://github.com/yuu-sosu/study-recovery-planner/blob/main/docs/update-policy-verification.md)

## 初期状態と公開確認

初期の最新版・最低対応版は`1.0.1`、必須化は`false`。この追加だけでは必須更新のテストを始めない。検証時は実際に入れたビルドの版に合わせる。一般配布用JSONは編集しない。

このPRのマージとGitHub Pagesの反映後、以下を確認する。

```sh
python3 -m json.tool updates/verification/ios.json
curl -i https://yuu-sosu.github.io/course-progress-checker-support/updates/verification/ios.json
curl -i https://yuu-sosu.github.io/course-progress-checker-support/updates/ios.json
```

検証用URLがHTTP 200で、本文がこのファイルと一致することを確認する。本番用URLの値が変わっていないことも確認する。`Cache-Control`を読み、Pagesデプロイ成功だけで反映済みとしない。
アプリは検証用URLの取得失敗・404でも本番URLに切り替えない。配信前の404はアプリの正常動作確認の代わりにはならない。

## 利用するビルド

アプリ側の`update-policy-verification`プロファイルで作成した配布ビルドを使う。通常画面と更新案内画面に検証用の表示が出る。
Expo Goでは自動取得・判定をしない。`update-verification`は固定画面のプレビュー用であり、このJSONを読まない。
ビルド作成・TestFlight配布・App Store公開はこのJSON追加の作業には含まない。検証用ビルドを一般公開しない。

## ケースを切り替える手順

以下のVはインストールした検証ビルドの実バージョン、Nはそれより大きな3成分の版番号を表す。文字のV・NをJSONに入力しない。例えばVが`1.0.1`なら、Nに`1.0.2`を使える。
架空のNを使うのはこのディレクトリのJSONだけ。本番JSONには未公開版を設定しない。

| ケース | latestVersion | minimumSupportedVersion | enforcementEnabled | 期待結果 |
| --- | --- | --- | --- | --- |
| 最新版 | V | V | false | 案内なし |
| 推奨 | N | V | false | 推奨表示。「あとで」で閉じる |
| 必須 | N | N | true | 必須表示。通常操作では閉じられない |
| 必須化解除 | N | N | false | 必須画面の「再確認」で推奨へ変わり、閉じられる |
| 終了時 | V | V | false | 案内なしへ戻す |

1. 管理者が検証用JSONだけを変更し、PRを確認・マージする。`minimumOsVersion`は対象端末で満たせる値とし、その他の固定項目は変えない。
2. Pages反映後、専用URLの本文が意図した値になったことを確認する。
3. テスターはアプリ側手順に沿って起動・復帰・「再確認」を操作し、結果を記録する。
4. 必須状態でストアへ移動して戻っただけでは、インストールした版は変わらず必須画面が残ることを確認する。架空のNはストアから取得できない。
5. 通信失敗は端末の機内モード等で確認する。必須状態で「再確認」を押し、通信失敗で通常利用へ戻ること、記録が残ることを確認する。
6. 終了時は検証用JSONを案内なし・必須化falseに戻し、配信本文とアプリで確認する。

推奨案内は同じ最新版について1セッション1回。繰り返す場合はアプリを完全終了する。通常の復帰確認は5分間隔、ストア往復後の復帰と「再確認」はその待ち時間を省く。CDNキャッシュの反映待ちは別に必要。

## 戻れなくなった場合

専用JSONで必須化をfalseにし、公開本文の反映後に「再確認」する。通信検証ビルドは、機内モードで「再確認」して取得失敗にする方法でも通常利用へ戻れる。記録を失うため、復旧のためにアプリを削除しない。

## 結果の記録（未確認）

現時点ではJSONと手順の準備のみ。公開後のHTTP確認・TestFlight実機確認は未実施。以下を確認後にIssue #124へ記録する。

- 配布経路、アプリ版・ビルド番号、iOS版
- 専用JSONの値・公開反映時点と、各ケースの合否
- 旧版へ上書きした場合の科目・チェック・メモ・画像の保持
- 検証終了後の必須化解除と本番JSONが変わっていないこと

個人の履修データ・画像・認証情報は記録しない。HTTP確認や自動テストの成功を、実機確認済みとして記載しない。
