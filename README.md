# CookieRouteReceipt / 架空Web設定Cookieの経路監査

[配布ZIPをダウンロード](./CookieRouteReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A free, local, offline preflight for ordinary preference cookie naming and scope during a web UI migration. Multiple active records with the same preference name but different path/domain scopes can appear together in a request. A decoder can then select a different record after a path or hostname change, even though the application still asks for the same preference name.

**Fictional .test hosts, pref_ names and metadata only.** The tool never imports a browser cookie jar, accepts a cookie value or credential, opens a website, issues a network request, creates a real user cookie, or changes server/browser state. It uses unique synthetic markers in memory and reports stable record keys only. It is a preference-scope design aid, not an authentication/security, exploit, privacy-policy or browser conformance tool.

## Quick start

Python 3.10+ standard library (tested CPython 3.12 and 3.13). No extra package, server, account, API or network.

~~~text
python cookie_route_receipt.py inspect examples/preference-before.json
python cookie_route_receipt.py compare examples/preference-before.json examples/preference-after.json --summary
python cookie_route_receipt.py compare examples/preference-before.json examples/preference-after.json -o report.json
~~~

UTF-8 JSON on stdout or new exclusive output file. Existing outputs and input files cannot be overwritten. Exit 0 means report generated, not that a design is approved; exit 2 means invalid/unsupported input or file/output error.

### Describe already-active fictional preference records

~~~json
{
  "schema": "cookie-route-receipt.manifest.v1",
  "cookies": [
    {"key": "portal-layout", "name": "pref_layout",
     "domain": "portal.example.test", "host_only": true, "path": "/", "secure": false},
    {"key": "group-layout", "name": "pref_layout",
     "domain": "example.test", "host_only": false, "path": "/reports", "secure": true}
  ],
  "requests": [
    {"key": "reports", "scheme": "https", "host": "portal.example.test", "path": "/reports"}
  ]
}
~~~

Use distinct stable keys for hypothetical records and request scenarios. Keep each key for the same logical entity in before/after manifests even if scope or name changes. Cookies are in declared creation order (oldest first). This declares already-active records; it does not model setting/acceptance/history, expiry or replacement. Duplicate canonical (name, domain, path) tuples are refused under the RFC6265 baseline storage assumption.

Anonymize layout information: substitute fictional lower-case DNS names ending .test while preserving parent/child relationships, and remap preference names to pref_ names consistently. No values, raw headers, real URLs, expiry times or credentials can appear in the schema. Host-only/secure are JSON booleans. Paths are canonical absolute ASCII paths, no query, fragment, percent encoding, repeated slash or dot segments. Each request is a hypothetical HTTP/HTTPS GET without a port.

### Three separate modeled outputs

- rfc6265_baseline: bounded RFC6265 selection. Host-only records require exact host; domain records require equal host or dot-delimited suffix; path requires exact match or the RFC slash-separated prefix condition; secure records require HTTPS. Eligible records are ordered by descending path length and then declared creation order (the RFC recommended ordering, not a universal browser guarantee). Per-record exclusion reasons are supplied.
- native_default: actual Python stdlib http.cookiejar.CookieJar with default version-zero policy, using in-memory markers and a urllib.request.Request object only, not a network request.
- native_host_only_strict: same native mechanism with DefaultCookiePolicy.DomainStrictNonDomain to enforce the host-only restriction. Equal-length path order can still differ due to store traversal. This does not make it a general RFC or browser policy implementation.

Each result lists ordered record keys, candidates per preference name, duplicate-name groups and the selected key observed by actual Python http.cookies.SimpleCookie on the internal synthetic header. That decoder retained the last repeated name in the tested pref_ subset. This is one decoder observation, not a claim about any particular server. RFC6265 cautions that servers should not rely on duplicate-name order. No raw header or marker value is included in the output.

The native-comparison section distinguishes membership differences, same-members/different-order requests and SimpleCookie selection differences. Before/after comparison uses stable request keys, records scenario additions/removals/changes, record metadata and declared creation order changes, candidate membership/order changes, record gains/losses and the synthetic decoder's selected-key changes. Added/removed scenarios are reported separately, rather than as comparable before/after routes.

The fictional portal example includes six scenarios, five changed, including a similar but nonmatching path prefix and fictional child host. Under the baseline and strict host-only model, two simulated decoder selections change; the ordinary Python policy shows three. Review duplicate-name warnings and keep ordinary preference names unambiguous in the design. This tool does not remove or manipulate cookies.

### Boundaries

UTF-8 JSON without BOM, up to 1 MB, 256 active preference records, 128 request scenarios, stable keys 1–80 ASCII letters/digits/dot/underscore/colon/hyphen, names pref_ plus 1–48 ASCII letters/digits/underscore/hyphen, fictional DNS hosts under .test, canonical paths up to 256 characters. No real requests, authentication or session records; unsupported inputs refused.

This is the RFC6265 2011 bounded selection/order model, not full modern behavior. Out of scope: parsing real Set-Cookie, acceptance/history/expiry/eviction, public suffix lists, IDNA/IP/ports, SameSite, HttpOnly non-HTTP contexts, partitioning, modern prefixes, cross-origin policies, percent normalization, browsers/servers, redirects and authentication. The native strict flag addresses only one host-only policy dimension. Tests use FakeResponse and Request objects entirely in memory; no urlopen, sockets, network or browser. Review supplied fictional metadata before sharing reports.

## Reproduce

~~~text
python tests/fixtures.py
python tests/oracle.py
python tests/native_responses.py
python tests/guards.py
~~~

See SOURCES.md and verification/README.md. MIT license.

---

## 日本語

業務Webの表示設定など、同名の設定Cookieが異なるPath/Domainに残った場合を想定する無料のローカル経路監査CLIです。移行前後で同じ名前の候補が変わる、複数候補になる状態を確認します。

**架空.testドメイン・pref_の設定名・メタデータのみ**。実Cookie値、認証情報、ブラウザCookie一覧、実URL、ヘッダーは入力不可。ネットワーク通信、実HTTP要求、実サイト操作、Cookie変更は行いません。内部では合成識別子だけを用い、出力は安定キーです。認証、セキュリティやブラウザ適合の保証ではありません。

### 実行

Python 3.10以上の標準ライブラリのみ。

~~~text
python cookie_route_receipt.py inspect examples/preference-before.json
python cookie_route_receipt.py compare examples/preference-before.json examples/preference-after.json --summary
python cookie_route_receipt.py compare examples/preference-before.json examples/preference-after.json -o report.json
~~~

出力先省略は標準出力、指定時は新規JSONのみ。既存ファイル上書きは禁止。終了コード0は解析成功、2は入力・出力エラーまたは範囲外です。

### 入力準備

英語部の例や合成JSONを参照。cookies は有効と仮定した架空設定記録を作成順（古い順）に列挙し、安定key、name、domain、host_only、path、secure のみ指定。requests は安定keyとscheme、host、pathのみ。改訂後も同一論理記録・シナリオには同じkeyを維持してください。現実の構成を検討する場合も、ホスト親子関係を保った架空.testへ置換し、設定名も一貫してpref_へ置換してください。実値・ログ・ユーザー情報は不要です。基準の同一name/domain/path組は重複不可です。

### 結果

- RFC6265限定基準：host-onlyの完全一致、domainのドット境界一致、Pathのスラッシュ境界一致、SecureとHTTPSの条件を判定。長いPath優先、同長なら作成順（仕様上の推奨順で全ブラウザの保証ではありません）。
- 実Python CookieJar 通常ポリシーとhost-only厳格ポリシー。それぞれの候補相当を架空Requestオブジェクトで観測し、後者も順序を含む全RFC準拠を保証しません。
- 同名候補・順序、基準との差、合成ヘッダーに対する実SimpleCookieの選択キーを表示。これは調査した一消費経路の挙動で、他のサーバーで同じ選択になるとは限りません。RFC6265は同名Cookieの順序依存を避けるよう求めています。原ヘッダーや内部合成値は返しません。
- 安定要求キーで前後の候補・順序・選択キーを比較、要求追加/削除は独立に報告。合成例は6要求中5要求が変化し、基準/厳格host-onlyで2、通常ポリシーで3の模擬デコーダ選択キー変化を再現。

### 制約

1MB UTF-8 JSON、256設定記録、128要求、keyは1〜80文字のASCII英数字・ドット・下線・コロン・ハイフン、pref_以下1〜48文字、架空.testの小文字ホスト、正規化済みASCIIパス256文字まで。クエリー・断片・パーセント符号・連続スラッシュ・ドットセグメントは不可。

2011年RFC6265の限定的な候補選択・並び順モデルのみ。実Cookieの受入・置換・有効期限・消去、公開サフィックス、IDNA/IP/ポート、SameSite、HttpOnly非HTTP文脈、Partitioned、最新の接頭辞、実ブラウザやサーバー、リダイレクト、認証は対象外。実通信なしのFakeResponseとRequestによるPythonライブラリ検証のみ。日英README、合成例、独立検証、MITライセンス付き。
