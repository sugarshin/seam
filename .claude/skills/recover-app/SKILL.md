---
name: recover-app
description: Seam が iPhone 実機で「このAppは利用できなくなりました」と表示されて開けなくなったときの復旧 runbook。無料 Apple ID 署名の約7日失効で SideStore 本体ごと開けなくなった状態を、Mac の iloader で SideStore を入れ直し → Seam を再署名して復旧する（データは保持される）。対話形式で、Claude が環境チェックを自動実行し、手作業の各ステップを案内・確認しながら進める。「Seam が開けない」「アプリが使えなくなった」「このAppは利用できなくなりました」「SideStore が開けない」「Seam が EXPIRED のまま Refresh できない」「Could not locate signing certificate」「Your session has expired」等で起動。
user-invocable: true
---

# Recover app skill

iPhone 実機の Seam が **「このAppは利用できなくなりました」** と表示されて開けなく
なった状態を復旧する対話型 runbook。

このスキルは **Claude が実機・iloader を直接操作することはできない**（USB 接続・GUI
認証・iPhone 側の信頼操作は物理操作）。Claude の役割は次の 2 つ:

1. **自動でできる確認は Bash で代行**する（iloader の有無/version、`source.json` の
   live 配信、最新 Release の有無、ローカル `app.json` の version など）。
2. **手作業の各ステップを 1 つずつ提示し、ユーザーの「できた」を待ってから次へ進む**。
   勝手に全ステップを一気に表示しない。失敗の兆候（MinimuxerError 27 等）が出たら
   Troubleshooting の該当項目だけを提示する。

## 対象とする症状 / 対象外（最初に切り分ける）

| 症状 | 原因 | 対応 |
|---|---|---|
| **iPhone で Seam を開くと「このAppは利用できなくなりました」**。SideStore 自体も開けない or 同じ表示 | **無料 Apple ID 署名が約7日で失効**。SideStore 本体ごと失効しているので SideStore からは Refresh できない | **このスキル**（Mac の iloader で入れ直し） |
| SideStore は開ける。Browse で最新 version を認識しているのに、ボタンが **UPDATE ではなく OPEN** でアップデートできない | SideStore の update 検出バグ / source DB cache mismatch（[[sidestore_open_button_stuck]]） | **別物**。Sources から Seam の Source を Remove → 再追加 → SideStore を完全 kill → 再起動（初回 install は fail し 2 回目で成功することがある）。詳細は下の「別症状: OPEN ボタン stuck」 |

ユーザーの説明が曖昧なときは「**SideStore アプリ自体は開けますか？**」を最初に聞いて
切り分ける。SideStore も開けない → このスキル。SideStore は開けるが Seam が UPDATE
できない → OPEN ボタン stuck の方。

## 背景（なぜこうなるか）

- Seam の実機配布は GitHub Releases の **unsigned IPA を SideStore 経由**で入れている。
  SideStore **本体**を Mac から入れているツールは **iloader**（SideStore 公式インス
  トーラ、AltServer 相当、jitterbugpair 内包、bundle id `me.nabdev.iloader`）。
- 無料 Apple ID の署名は **約7日で失効**する。放置すると Seam だけでなく SideStore
  本体も失効して「このAppは利用できなくなりました」になる。
- **2026-05 に実機でこの手順での復旧・データ無傷を確認済み**。Seam のローカル
  SQLite データは再署名後も保持される（アンインストールしない限り消えない）。
- **2026-09 にも実機で復旧**。このとき iloader が入れた SideStore は 0.7.0-alpha で、
  Step 5 の Refresh が `Could not locate signing certificate` で失敗した。長押し →
  Certificate → Reset Certificate で解消した（Troubleshooting 参照）。
- **2026-11 にも実機で復旧**（SideStore は同じ 0.7.0-alpha、iloader は 2.4.2）。今回は
  Step 5 の Refresh が `Your session has expired. Please log in. (-1)` で失敗した。
  2026-11-20 以降、Apple が SideStore の既定 Client Info（`macOS;`）からのサインインを
  503 で拒否するようになったため。Anisette 設定を書き換えて再サインインし、Refresh
  したら解消した（Troubleshooting 参照）。Reset Certificate は不要だった。

## Procedure

### Step 0: 症状を確認して切り分ける

ユーザーに「SideStore アプリ自体は開けますか？」を確認。

- SideStore も開けない（or 同じ表示） → このまま Step 1 へ。
- SideStore は開けるが Seam が UPDATE できない → 「別症状: OPEN ボタン stuck」へ誘導
  して、このスキルを終了。

### Step 1: 環境を自動チェック（Claude が Bash で実行）

以下をまとめて実行し、結果をユーザーに要約して伝える。失敗があっても即 abort せず、
該当する Troubleshooting を案内する。

```bash
# 1. iloader 本体の有無と version
ls -d /Applications/iloader.app >/dev/null 2>&1 \
  && echo "iloader: $(defaults read /Applications/iloader.app/Contents/Info.plist CFBundleShortVersionString)" \
  || echo "iloader: NOT FOUND"

# 2. iloader が無い場合に備えて DMG の場所も確認
ls -la ~/Downloads/P/P/iloader-darwin-universal.dmg 2>/dev/null || echo "DMG not at recorded path"

# 3. source.json が GitHub Pages で live 配信されているか（配信側は基本問題ない前提の裏取り）
curl -s --max-time 8 https://sugarshin.github.io/seam/source.json \
  | node -e "let s='';process.stdin.on('data',d=>s+=d).on('end',()=>{const j=JSON.parse(s);const a=(j.apps||[])[0]||{};const v=(a.versions||[])[0]||{};console.log('source.json live: '+a.name+' '+(a.version||v.version)+' ('+v.date+')')})" \
  || echo "source.json: fetch/parse failed"

# 4. 最新 Release（参考）
gh release list --limit 1 2>/dev/null || echo "gh: unavailable"

# 5. ローカル app.json の version（参考）
node -p "const a=require('$PWD/packages/app/app.json').expo; 'local app.json: '+a.version+' (build '+a.ios.buildNumber+')'" 2>/dev/null || true

# 6. iloader の「SideStore (Stable)」が入れる版の目安 = SideStore の GitHub Latest release
gh release view --repo SideStore/SideStore --json tagName,publishedAt \
  --jq '"SideStore GitHub Latest: \(.tagName) (\(.publishedAt[:10]))"' 2>/dev/null \
  || echo "SideStore release: unavailable"

# 7. iloader の最新版（手元が古いかの参考）
gh release view --repo nab138/iloader --json tagName --jq '"iloader latest: \(.tagName)"' 2>/dev/null \
  || echo "iloader release: unavailable"
```

判断:

- **iloader が NOT FOUND** → Troubleshooting「iloader が無い / 古い」へ。インストール
  し終えてから Step 2 へ。
- iloader があれば version を伝えて Step 2 へ進む（DMG / source.json / Release は
  「配信側は正常」を裏取りする参考情報。これ自体が原因になることは稀）。
  手元の iloader が latest より古くても手動更新は不要。iloader は起動時に自動更新する
  （tauri updater。2026-09 は起動直後に 2.3.1 → 2.3.3 に上がり、その版で復旧できた）。
- **SideStore GitHub Latest が 0.6.4 以降**なら、Step 5 の Refresh が
  `Could not locate signing certificate` で失敗しうると把握しておく。Step 5 では
  Troubleshooting の対処を先回りして案内する。
  - GitHub の `Latest` は alpha のこともある（2026-09-19 時点では `0.7.0-alpha` が
    Latest で、`0.6.4` のタイトルは「DO NOT USE」）。

### Step 2: iPhone を Mac に USB 接続（ユーザーが実行）

ユーザーに依頼し、完了を待つ:

1. iPhone を **USB ケーブルで Mac に接続**
2. iPhone に「このコンピュータを信頼しますか？」が出たら **信頼** をタップ
   （パスコード入力を求められたら入力）

「接続して信頼した」を確認してから Step 3 へ。

### Step 3: iloader で SideStore を入れ直す（ユーザーが実行、Claude が起動を補助）

Claude は GUI アプリの起動だけ補助できる:

```bash
open -a /Applications/iloader.app
```

ユーザーに案内:

1. iloader が開いたら **Apple ID で認証**する。
   - ⚠ **生パスワードは不可**。[appleid.apple.com](https://appleid.apple.com) で発行した
     **App 用パスワード（app-specific password）** を使う。
2. デバイスが認識されたら、インストール対象の一覧から **「SideStore (Stable)」**
   （stable チャンネル）を選んで実行する。
   - iloader には **SideStore (Stable) / SideStore (Nightly) / SideStore + LiveContainer**
     の 3 つがある（取得先はそれぞれ `SideStore.ipa` / `SideStore-Nightly.ipa` /
     `LiveContainer+SideStore.ipa`）。Seam の実機配布は plain な SideStore
     (`com.SideStore.SideStore`) 前提なので **必ず Stable**。Nightly / LiveContainer は
     選ばない（別系統の SideStore が入り、Seam の Source / 署名と噛み合わなくなる）。
   - 画面上の正確な文言は version で多少ブレることがあるが、**「stable の SideStore」を
     選ぶ**という判断で固定。
   - iloader の「Stable」で入るのは SideStore の **GitHub Latest release**。2026-09 の
     実機では `0.7.0-20260911.328+6032424a`（= tag `0.7.0-alpha`）が入った。末尾の
     `+<commit>` が tag の commit と一致する。
3. iloader が **Pairing File + SideStore.ipa を iPhone に書き込む**のを待つ
   （= SideStore 本体の再署名・再インストール）。`Installing: 100%` まで進めば成功。
4. 完了したら iPhone のホーム画面に **SideStore が復活**しているはず。

ここで `MinimuxerError 27 (AFC invalid pairing)` が出たら →
Troubleshooting「MinimuxerError 27」へ。

「SideStore が入った」を確認してから Step 4 へ。

### Step 4: iPhone 側で開発者プロファイルを信頼（ユーザーが実行）

ユーザーに案内:

1. iPhone で **設定 → 一般 → VPN とデバイス管理**
2. 自分の **Apple ID の開発元プロファイル**を選んで **信頼** する

「信頼した」を確認してから Step 5 へ。

### Step 5: SideStore で Seam を再署名（ユーザーが実行）

ユーザーに案内:

1. **先に LocalDevVPN（または StosVPN）を起動して Connect しておく**。
   SideStore は再署名時にこのループバック VPN 経由でデバイスに到達して UDID を読む。
   VPN が切れていると次の Refresh が `OperationError 1006 (could not determine
   UDID)` で失敗する。⚠ **この VPN 接続が一番踏みやすい落とし穴なので必ず先に案内する**。
2. **SideStore を開く**
3. **My Apps** タブ → **Seam を再署名する**。
   - 署名失効時は行のボタンが **Update / Refresh All ではなく `EXPIRED`** と表示される
     ことが多い（2026-07 実機確認）。まず Seam の行のボタン（`EXPIRED` / `Update`）
     または `Refresh All` をタップしてもらう。
   - ⚠ SideStore **0.6.4 以降**では、`EXPIRED` / Refresh All は再署名をせず、**前回の
     署名証明書を検証するだけ**になった。iloader で SideStore を入れ直した直後は
     `Could not locate signing certificate for 'Seam'` で失敗しやすい（2026-09 実機で
     発生）。Step 1 で 0.6.4 以降と分かっているなら、「失敗したら長押し → Certificate →
     Reset Certificate」を最初から一緒に伝える。
   - 再署名されれば、**ローカルデータは保持されたまま**開けるようになる。

ここで出たエラーに応じて Troubleshooting へ:

- `OperationError 1006 (could not determine UDID / replace your pairing using
  iloader)` → 「OperationError 1006」
- `Invalid parameters: Could not locate signing certificate for 'Seam'.` →
  「Could not locate signing certificate」
- `Your session has expired. Please log in. (-1)` → 「Your session has expired」
  （**いきなり再サインインさせない**。先に Anisette 設定を書き換える）

### Step 6: 起動確認（ユーザーが実行）

1. iPhone のホームから **Seam を起動**
2. 「このAppは利用できなくなりました」が消え、通常起動すれば復旧完了。
3. データ（アイテム / 候補 / 設定）が残っていることを確認。

完了したら、下の「予防策」を一言添えて終了する。

## Troubleshooting

### OperationError 1006 (could not determine UDID)

Step 5 の Refresh / Update で
`SideStore.OperationError 1006 — SideStore could not determine this device's
UDID. Please replace your pairing using iloader.` が出るケース。

エラー文言は「iloader で pairing を入れ直せ」と言うが、**根本原因の大半は
SideStore 用ループバック VPN（LocalDevVPN / StosVPN）が起動・接続されていない**
こと。VPN が無いと SideStore がデバイスに到達できず UDID を読めない。手間が
少なく効きやすいので、まず VPN から試す。

1. **LocalDevVPN（または StosVPN）を起動して Connect**（無ければ App Store で
   LocalDevVPN を入れる）。「VPN 構成を追加しますか？」→ 許可 + パスコード。
2. iPhone 設定 → 一般 → VPN とデバイス管理 → **VPN** に当該プロファイルが出て
   **接続済み**（画面上部に VPN アイコン）になっていることを確認。
3. **VPN を Connect したまま** SideStore に戻り **Seam を Refresh / Update** を再試行。
   - **2026-06 実機で、これだけ（LocalDevVPN を Connect → Refresh）で 1006 が解消**。
4. それでも 1006 なら、エラー文言どおり **iloader で pairing を入れ直す**
   （USB 接続 + ロック解除のまま、iloader の Manage Pairing File → Place In All
   Apps で SideStore に再配置）→ VPN Connect → Refresh。
5. なお深掘りは `MinimuxerError 27` と同根（AFC / pairing 系）。下記
   deep-dive 参照。

### Could not locate signing certificate

Step 5 で `EXPIRED` / Refresh All をタップすると、次のトーストが出て Seam が
`EXPIRED` のまま残るケース（`SideStore.OperationError 3`）。

> Failed to Refresh Seam
> Invalid parameters: Could not locate signing certificate for 'Seam'.

SideStore 本体は `7 DAYS` で正常。iloader 側も成功していて、ログに
`Found matching certificate` → `Injecting certificate for SideStore` → `App signed!`
が並ぶ。

**原因**: SideStore 0.6.4 以降、Refresh（`EXPIRED` ボタン / Refresh All）は
**再署名しない検証専用モード**で動く（`PipelineExecutor.swift` で `.refresh` のときは
`VerifyCertificateOperation(willResign: false)`）。このモードでは Seam を前回署名した
証明書を取り出して検証するが、取り出せないとこの invalidParameters で止まる。
0.6.4 / 0.7.0-alpha は app bundle の Mach-O から、main 以降は App Group の
キャッシュから取り出す。2026-09 は、iloader で SideStore を入れ直した直後
（Seam は入れ直し前の SideStore が署名したまま）に発生した。

**対処**（2026-09 実機でこれで解消。SideStore issue
[#1510](https://github.com/SideStore/SideStore/issues/1510) のメンテナ回答と同じ）:

1. **LocalDevVPN を Connect したまま**にする。
2. SideStore の **My Apps で Seam の行を長押し** → **Certificate → Reset Certificate**。
   - `Reset Certificate` は記録済みの証明書 serial があるときだけ表示される。無ければ
     同じ長押しメニューの **`Resign`** をタップする（同じ再署名処理を通る）。
3. Seam の行が `EXPIRED` から **`7 DAYS` などの残り日数**に変われば成功。Step 6 へ。

`Reset Certificate` は serial をクリアしてから **Resign** を実行する
（`MyAppsViewController.resetCertificate`）。Resign は iloader が SideStore に注入した
現在の証明書で署名し直して上書きインストールする。同じ bundle ID への上書きなので
**データは保持される**。

### Your session has expired (-1)

Step 5 で `EXPIRED` をタップすると、次のトーストが出て Seam が `EXPIRED` のまま残る
ケース。SideStore 本体は `7 DAYS` で正常。iloader 側のサインインとインストールも
成功している。

> Failed to Refresh Seam
> Your session has expired. Please log in. (-1)

**原因**: SideStore の中の Apple ID セッションが切れている。しかも端末上での
再サインインが失敗する状態になっている。**2026-11-20 以降、Apple のサインイン
サーバー（`gsa.apple.com/grandslam/GsService2`）は、ヘッダ `X-Mme-Client-Info` に
`macOS;` を含む要求を、認証情報を見る前に HTTP 503 で拒否する**。`Mac OS X;` に
すれば通常の認証に進む。SideStore 0.7.0-alpha / nightly は、どの anisette サーバーを
使っても `macOS;` を送るので失敗する（SideStore issue
[#1745](https://github.com/SideStore/SideStore/issues/1745) /
[#1646](https://github.com/SideStore/SideStore/issues/1646)）。なお
`Mac OS X;10.12.6;16G29` のような古い OS を名乗ると、今度は Apple ID 側で
`-22410` / `-23782`（macOS 10.13 以降が必要）として拒否される。iloader は 2.4.2 で
同じ修正が入っているので Mac 側は成功する。

**対処**（2026-11-28 実機でこれで解消。SideStore `0.7.0-20260911.328+6032424a`。
項目名は 0.7.0-alpha の `AnisetteDataView.swift` / `UserCustomizationsView.swift` で
確認済み）:

**先に設定を書き換え、サインインはその後にする。** `macOS;` のまま試すと 503 で失敗する。
issue では、失敗したサインインを繰り返さないよう注意されている（失敗のたびに Apple に
要求が飛ぶ）。

1. SideStore **Settings → User Customizations → `On-Device Anisette` を OFF**
   （再起動を求められたら従う）。
2. **Settings → Anisette Servers** で **`mac-ani.jkcoxson.com`**（jkcoxson）を選び、
   一番下の **`Auto Rotation` を OFF**。Android ADI 系のサーバーは
   `finishMachineProvisioning` で -29003 になるという報告がある。
3. **User Customizations → Anisette Client Configuration** → **Remote Server Sync →
   `Fetch`** → **`Save as Overrides`**（保存しないと反映されない）。
4. **Client Info** を次の値に書き換えて **`Save Overrides`**。User Agent は Fetch で
   入った値のままにする。
   `<MacBookPro13,3> <Mac OS X;26.6;25F84> <com.apple.AuthKit/1 (com.apple.akd/1.0)>`
5. App スイッチャーで SideStore を完全に終了して開き直し、Client Info に `Mac OS X;` が
   残っていることを確認する。
6. **LocalDevVPN を Connect** → SideStore **Settings の Apple ID 欄からサインイン**
   （パスワードは iloader で使ったもの。2FA コードを入力）。
7. My Apps で Seam の **`EXPIRED`** をタップ → **`7 DAYS`** になれば成功。Step 6 へ。
   - 2026-11 の実機では、ここで `Could not locate signing certificate` は出なかった。
     同じ版でも出たという報告はある。出たら「Could not locate signing certificate」の
     対処（長押し → Certificate → Reset Certificate）へ。

⚠ 注意（issue の報告より）:

- **`Reset to Defaults` を押さない**。`macOS;` に戻り、また 503 になる。
- サインイン失敗後に **証明書を取り消す（revoke）か聞かれたら、取り消さない方**を選ぶ。
  失敗したサインイン画面を閉じると SideStore の署名証明書が消えることがある。
- `-45061` / `-22410` が出たら、**User Customizations → `Reset adi.pb`** を実行する。
  確認ダイアログの **keep headers にチェックを入れたまま** `Reset & Sign Out` を押す。
  チェックを外すと header 設定が既定に戻り、`macOS;` で 503 になる。少し時間を
  置いてから SideStore を開き直してサインインする。Reset adi.pb は Apple ID から
  サインアウトするが、署名証明書は残る（`keepCertificate: true`）。
- Client Info を保存しても `macOS;` のままのときは、Anisette Client Configuration の
  **Raw JSON** を直接書き換えて `Save Raw JSON` すると直ったという報告がある。

### MinimuxerError 27 (AFC invalid pairing)

iOS 26 系で起きやすい pairing の問題。

1. App Store の **LocalDevVPN を起動して Connect**（または StosVPN）
2. その状態で **Step 3 の iloader 認証をやり直す**

それでも直らない深掘りは
[`plan/20260426_sidestore-distribution/sidestore-error-27-deep-dive.md`](../../../plan/20260426_sidestore-distribution/sidestore-error-27-deep-dive.md)
を参照（root cause 候補と切り分け）。

### iloader が無い / 古い

- 最新版: <https://github.com/nab138/iloader/releases>（`SideStore/iloader` という
  リポジトリは存在しない）
- 手元の DMG（あれば）: `~/Downloads/P/P/iloader-darwin-universal.dmg`
- インストール後 `/Applications/iloader.app` に配置されたら Step 2 へ戻る。
- ログ確認先: `~/Library/Application Support/me.nabdev.iloader/logs/`
- Homebrew でも `/Applications` の名前検索（side/alt/stos 等）でもヒットしない。
  「**iloader**」で直接探すこと。

### 別症状: OPEN ボタン stuck（このスキルの対象外）

SideStore は開けるが、最新 version を認識しているのに **OPEN しか出ず UPDATE できない**
場合は署名失効ではなく SideStore の update 検出バグ。手順:

1. SideStore **Settings** 最下部で SideStore 本体の version 確認。`0.6.0` を踏んで
   いたら `0.6.2+` か `0.5.10` へ更新（0.6.0 は broken release）。
2. **Sources タブ → Seam の Source を Remove → 再追加 → SideStore を完全 kill → 再起動**
   （初回 install は fail し、2 回目で成功することがある）。
3. それでもダメなら、Seam の **Settings → JSON エクスポート**でデータ退避 → Seam を
   Uninstall → Browse から再 install → JSON インポートで復元。

詳細は [[sidestore_open_button_stuck]]。

### runbook に無いエラーが出たとき（調査手順）

SideStore はリリースが速く、エラーや挙動が version ごとに変わる。推測で手順を
足さず、次の順で事実を集める（2026-09 の証明書エラーはこの手順で特定できた）。

1. iloader のログから、**実際に入った SideStore の version と iloader の処理結果**を
   確認する:

   ```bash
   LOG=$(ls -t ~/Library/Application\ Support/me.nabdev.iloader/logs/*.log | head -1)
   awk '/CFBundleDisplayName: "SideStore"/{f=1} f&&/CFBundleShortVersionString/{print "installed SideStore: " $2; f=0}' "$LOG" | tail -1
   grep -E "^[0-9T:.-]+Z +(INFO|WARN|ERROR)" "$LOG" | grep -v "Installing: " | tail -30
   ```

2. **SideStore の issue をエラー文言で検索**する（メンテナの回答に回避策があることが多い）:

   ```bash
   gh search issues "<エラー文言>" --repo SideStore/SideStore --limit 10
   ```

3. **1 で分かった version の tag でエラー文言を grep** し、発生条件を読む。clone 先は
   scratchpad にする。zsh では `$T:A...` のような書き方が修飾子として展開されるので、
   変数は `"${T}:path"` と書く。

   ```bash
   git clone --depth 1 https://github.com/SideStore/SideStore.git <scratchpad>/sidestore-src
   cd <scratchpad>/sidestore-src && git fetch --depth 1 origin tag <tag>
   git grep -n "<エラー文言>" <tag> -- '*.swift'
   ```

解決したら、その対処をこの Troubleshooting に項目として追記する。

### 入れ直しても Seam のデータが消えていた

通常は再署名で消えないが、万一消えていたら **Settings → JSON インポート**で
事前にエクスポートしてあった JSON から復元する（`merge` / `replace` 両対応）。
iCloud Backup に `documentDirectory` が含まれるため、端末バックアップからの復元でも
戻る可能性がある。

## 予防策（復旧後にユーザーへ伝える）

- SideStore の **Background Refresh** と **LocalDevVPN / StosVPN を常時 ON** にして、
  7日ごとの自動再署名を効かせる。
- **こまめに SideStore を開く**（フォアグラウンドでの Refresh 機会を作る）。
- 失効前に **Settings → JSON エクスポート**でデータ退避しておくと万一でも安心。

## 参照

- README「## SideStore で実機配布・復旧」（同じ runbook）
- メモリ [[sidestore_install_tool_and_recovery]]（iloader / 復旧手順、2026-05 実機確認）
- メモリ [[sidestore_open_button_stuck]]（OPEN ボタン stuck の別症状）
- `plan/20260426_sidestore-distribution/sidestore-error-27-deep-dive.md`
- SideStore issue [#1510](https://github.com/SideStore/SideStore/issues/1510)
  （`Could not locate signing certificate` → Reset Certificate）

## Constraints

- Claude は USB 接続・iloader の GUI 認証・iPhone 側の信頼操作・SideStore 操作を
  **代行できない**。自動化できるのは Bash で叩ける確認系のみ。手作業は 1 ステップ
  ずつ案内し、ユーザーの完了報告を待つ。
- Apple ID 認証は **App 用パスワード必須**（生パスワード不可）。これを必ず明示する。
- 「このAppは利用できなくなりました」=署名失効（このスキル）と、OPEN ボタン stuck
  =update 検出バグ（別対応）を**混同しない**。曖昧なら Step 0 で切り分ける。
