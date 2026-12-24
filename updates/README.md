# iOS更新案内の運用

アプリの更新確認機能は以下のJSONを取得します。

- 配信先: https://yuu-sosu.github.io/course-progress-checker-support/updates/ios.json
- 管理元: このリポジトリの`updates/ios.json`
- 公開方法: `docs/support-site`へのPRを管理者が確認・マージし、GitHub Pagesのデプロイ成功を確認する
- 管理・必須化解除: リポジトリ管理者が同じJSONを変更する。秘密情報・利用者情報は保存しない

## 初期値

初期の最新版・最低対応版は公開済みの1.0.1、必須化は`false`。
これは更新必須化を開始するPRではない。更新確認機能のない1.0.0・1.0.1へ遡及表示もされない。
アプリ側の導入版を公開したら、実際の公開版に合わせて最新版を更新する。

## 項目

| 項目 | 意味 |
| --- | --- |
| schemaVersion | 形式の版。現在は1 |
| platform / distribution | ios / app-store固定 |
| bundleIdentifier | com.yuusosu.courseprogresschecker固定 |
| latestVersion | 日本のApp Storeで取得可能な最新版。3つの数値で指定 |
| minimumSupportedVersion | 利用継続できる最低版。latestVersion以下 |
| minimumOsVersion | latestVersionをインストールできる最低iOS版。例: 16.4 |
| enforcementEnabled | trueかつ最低対応版未満の利用者に必須更新を表示 |
| storeUrl | https://apps.apple.com/jp/app/id6817348846 固定 |
| message | 更新理由。300文字以内。個人情報や秘密情報を含めない |

最低iOS版に届かない端末には、インストール不可能な版への更新案内を表示しない。
OS要件を上げる更新で、その端末の利用可否を変える場合は別途設計する。
TestFlight専用版・未承認版・架空のテスト版をこのJSONへ設定しない。

## 新版公開時

1. 日本のApp Storeで対象版が取得できることを確認する。TestFlightの配信完了だけでは変更しない。
2. `latestVersion`と`minimumOsVersion`、更新理由を実際の公開版へ合わせる。
3. 必須更新が必要なら`minimumSupportedVersion`を対象版まで上げ、`enforcementEnabled: true`にする。
4. JSONの構文・形式を確認し、PRをレビュー・マージする。
5. GitHub Pagesのデプロイ完了後、配信URLの本文とレスポンスヘッダーを確認する。
6. 仕組み導入済みの旧版で、起動・復帰後の案内を確認する。利用者の実機確認は管理者が行う。

## 誤設定時の必須化解除

1. `enforcementEnabled`を`false`へ戻す。最新版も誤っていれば実際の公開版へ戻す。
2. PRをマージしてGitHub Pagesの再デプロイ完了を確認する。
3. 配信URLの本文が更新されたことを確認し、必須画面の「再確認」で解除を確認する。

2026-12-20に既存サポートページのHTTPヘッダーは`Cache-Control: max-age=600`だった。
Pagesではこの設定をアプリから制御できない。配信後もCDNキャッシュで古い情報が約10分残る可能性がある。
アプリの通常復帰チェック間隔は5分なので、デプロイ後の反映にはさらに待ちが発生しうる。
「再確認」とストアからの復帰は5分の制限を待たないが、CDNの反映待ちをなくす保証はない。
更新情報を取得できない場合、アプリは通常利用を続け、古い必須判定を端末へ永続保存しない。

## 確認コマンド

```sh
python3 -m json.tool updates/ios.json
curl -i https://yuu-sosu.github.io/course-progress-checker-support/updates/ios.json
```

配信前はURLが404になる。配信後にHTTP 200・JSON本文・Cache-Controlを確認する。
強制案内の画面テストにはアプリの開発用プレビューまたは検証用配信元を使い、一般公開JSONは使わない。

実際の取得・判定・必須化解除は、[通信検証用JSONの手順](verification/README.md)に従って専用パスと専用ビルドで確認する。
