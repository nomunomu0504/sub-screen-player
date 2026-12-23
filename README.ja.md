# sub-screen-player

[![CI](https://github.com/nomunomu0504/sub-screen-player/actions/workflows/ci.yml/badge.svg)](https://github.com/nomunomu0504/sub-screen-player/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/nomunomu0504/sub-screen-player)](https://github.com/nomunomu0504/sub-screen-player/releases/latest)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#ライセンス)

[English](README.md) · **Web サイト: [subscreen.dev](https://subscreen.dev/ja/)**（ダウンロード、1行インストール、ドキュメント）

![システムダッシュボード、時計・動画・CI のパネルを並べたレイアウト、天気、時計に重ねた Claude Code の通知、世界時計](docs/images/overview.png)

USB 接続の小型サブディスプレイ（モニター下や PC ケース内に置く横長のバー型ディスプレイ）を、
macOS・Linux・Windows から操作するためのツールです。単一バイナリの `ssp` が常駐デーモンとして
ディスプレイとの接続を保ち、時計、自分の数値も並べられるシステムダッシュボード、画像・アニメーション・
動画・Web ページ、最大 60fps のライブ映像を表示します。HTTP / WebSocket API を通して、他のプログラムからも
自由に描画できます。

> **ステータス: 初期段階**。D92 は macOS（Apple Silicon）と、ARM64 版の Linux（Ubuntu 24.04）・
> Windows 11 で、`ssp selftest` による動作確認が取れています。x86_64 版の Linux と Windows は CI でビルドを
> 確認していますが、実機ではまだ試していません。報告を歓迎します。

## 対応ディスプレイ

| ディスプレイ | パネル | USB ID | 状況 |
|---|---|---|---|
| upHere D92 / MiraBox D92 (9.2 インチ) | 1920x462 | `2100:0006` (HID) | macOS・Linux・Windows（ARM64）で確認済み: 最大 60fps のライブ表示、保存画像、明るさ、電源（[詳細](docs/devices/d92.ja.md#確認済みの環境)） |
| MiraBox D69 (6.9 インチ) | 1280x480 | `2100:0027` (HID) | macOS で確認済み: 最大 56fps のライブ表示、電源（[詳細](docs/devices/d69.ja.md#確認済みの内容)） |

ほかの機種を使いたい場合は [機種の追加方法](docs/adding-a-device.ja.md) を参照してください。
書く必要があるのは機種固有のプロトコル部分だけで、それ以外は共通です。

## 主な機能

- **最大 60fps のライブ表示**: エンコードと送信を別スレッドで並行して行います。デバイスが受け取れる
  速さを超えてフレームが届いた場合は、最新のものだけを送ります。ディスプレイが対応していれば（D92 は対応）、
  フレームの変わった部分だけを送ります。時計なら1秒あたり 50 KB ではなく約 4 KB です。
- **時計を内蔵**: 表示形式と色を設定できます。日本語の日付も表示できます。
- **システムダッシュボード**: 時刻と、CPU・メモリ・ネットワーク・ディスクの使用状況を、直近1分のグラフ付きで
  並べて表示します。
- **自分の数値もダッシュボードに**: CI の状態、キューの長さ、天気など、どんなスクリプトからでも `ssp metric set` や
  API で値を送れば、グラフ付きのパネルとして表示されます。
- **Claude Code の使用量パネル**: 今の5時間ブロックと今日のトークン数を、Claude Code が手元に残すログから表示します
  （外部には何も送りません）。
- **画像・アニメーションの表示**: PNG・JPEG・GIF・WebP に対応し、`contain` / `cover` / `stretch` でパネルに合わせます。
  アニメーション GIF・APNG・WebP は繰り返し再生します。
  電源を切っても残るようにデバイスへ保存することもできます。
- **動画の再生**: [ffmpeg](https://ffmpeg.org/) が入っていれば、MP4・MOV・WebM・MKV など ffmpeg が読める動画を、
  最大 60fps で繰り返し再生します。
- **Web ページの表示**: HTML・CSS・JavaScript のページや URL を、ヘッドレス Chrome（初回にダウンロード）で描き、
  描き変わるたびに送ります。
- **通知**: `ssp notify` で、表示中の内容の上にメッセージをしばらく重ねて出し、そのあと元に戻します。
  `ssp claude-code hooks --install` で、Claude Code が入力を待つときと作業を終えたときに通知が出るようになります。CI の
  ジョブからも呼べます。
- **レイアウト**: 時計・動画・メトリクスのパネルなどを並べて表示します。領域ごとに別々に動き、ブラウザは使いません。
- **スケジュール**: 時刻で表示・明るさ・画面の点灯を切り替えたり、複数の画面を順番に表示したりできます。
- **HTTP + WebSocket API**: どの言語のスクリプトやアプリからでも描画できます。
- **抜き差しに追従**: 挿し直すと、それまでの表示内容を再開します。
- **ログイン時の自動起動**: launchd / systemd ユーザーユニット / Windows の `Run` キー
- **安全な初期設定**: API は既定で localhost のみ待ち受け、Web ページからのリクエストは拒否します。
  ネットワークに公開する場合はトークンが必須です。`ssp` が自分から外部に問い合わせるのは、`ssp status` が
  1 日に 1 回まで新しい版を確かめることだけで、これは止められます（[詳しく](docs/cli.ja.md#ssp-を最新に保つ)）。

## 表示のパターン

組み込みの画面の例です。TOML で書いた設定は設定ファイルに書きます（`ssp config init` で作成できます。編集したら
`ssp config reload` で反映します）。

**時計**（`ssp clock`）。起動時の既定の表示です。

![組み込みの時計](docs/images/clock.png)

**日本語の日付**。OS に入っているフォントで描きます。

![日本語の日付の時計](docs/images/clock-ja.png)

```toml
[clock]
date_format = "%Y年%m月%d日（%a）"
weekdays = ["日", "月", "火", "水", "木", "金", "土"]
```

**時刻だけを大きく、好きな色で。**

![アンバー色の時刻だけの表示](docs/images/clock-big.png)

```toml
[clock]
seconds = false
date_format = ""
color = "#FFD080"
```

**ダッシュボード**（`ssp dashboard`）。時刻と、CPU・メモリ・ネットワーク・ディスクの使用状況を、直近1分のグラフ付きで
並べます。

![ダッシュボード](docs/images/dashboard.png)

**パネルを絞る**。例: `ssp dashboard --widgets clock,cpu,network`（`[clock]` で `seconds = false`）

![時計・CPU・ネットワークだけのダッシュボード](docs/images/dashboard-compact.png)

**色を変える**（時計なし）。

![濃紺の背景に青のダッシュボード](docs/images/dashboard-colors.png)

```toml
[dashboard]
widgets = ["cpu", "memory", "network", "disk"]
color = "#E8EEF8"
accent = "#60A5FA"
background = "#0B1220"
```

**自分の数値を並べる**。どんなスクリプトからでも `ssp metric set` で値を送り、`metric:<id>` のパネルを並べます
（[使い方](docs/cli.ja.md#自分の数値を表示するci-の状態キュー天気など)）。

![CI の状態・デプロイ・キューのパネル](docs/images/dashboard-metrics.png)

```sh
ssp metric set ci --value 2 --label CI --unit failed --detail "main · 39 of 41 jobs passed"
ssp dashboard --widgets clock,metric:ci,metric:deploy,metric:queue
```

**Claude Code の使用量**。今の5時間ブロックと今日のトークン数を、Claude Code が PC に残すログから表示します
（[詳しく](docs/cli.ja.md#claude-code-の使用量を表示する)）。

![時計・CPU・メモリと並んだ Claude Code のパネル](docs/images/dashboard-claude-code.png)

```sh
ssp dashboard --widgets clock,claude-code,cpu,memory
```

**Web ページで作った画面**。ヘッドレス Chrome で描きます（[使い方](docs/cli.ja.md#web-ページを表示する)）。
すぐ使える画面は[画面ギャラリー](https://subscreen.dev/ja/screens/)にあります。

![時刻と、1日のうちどれだけ過ぎたかを表示する Web ページ](docs/images/web-day.png)

```sh
ssp web contrib/web/day.html
ssp web https://subscreen.dev/screens/system/
```

**動画**。PC に入っている [ffmpeg](https://ffmpeg.org/) で、最大 60fps でループ再生します
（[使い方](docs/cli.ja.md#動画を再生する)）。

![マンデルブロ集合を拡大していく動画の1コマ](docs/images/video.jpg)

```sh
ssp show clip.mp4 --fit cover
```

ほかにも、`ssp show` で画像を表示したり、自作のプログラムからフレームを送ったり（[後述](#自作プログラムから描画する)）
できます。

## インストール

### 1行インストール

```sh
curl -fsSL https://subscreen.dev/install.sh | sh              # macOS・Linux
powershell -c "irm https://subscreen.dev/install.ps1 | iex"   # Windows
```

お使いの環境向けの最新リリースをダウンロードし、SHA-256 チェックサムを確認してから `ssp` を `PATH` の通った場所に置きます。
`SSP_VERSION` を指定すると、最新ではなく指定したリリースをインストールします（スクリプトで更新するときに、確認済みの版に
固定するなど）。`SSP_INSTALL_DIR` でインストール先を変えられます。

```sh
curl -fsSL https://subscreen.dev/install.sh | SSP_VERSION=v0.7.1 sh
```

```powershell
$env:SSP_VERSION = "v0.7.1"; irm https://subscreen.dev/install.ps1 | iex
```

### Homebrew（macOS・Linux）と Scoop（Windows）

```sh
brew install nomunomu0504/tap/ssp
```

```powershell
scoop bucket add nomunomu0504 https://github.com/nomunomu0504/scoop-bucket
scoop install nomunomu0504/ssp
```

リリースと同じバイナリをインストールします。どの方法で入れた場合も、`ssp update` で `ssp` を更新し、デーモンを再起動できます
（Scoop の場合は実行するコマンドを表示します。[ssp を最新に保つ](docs/cli.ja.md#ssp-を最新に保つ)を参照）。

### ビルド済みバイナリ

[最新のリリース](https://github.com/nomunomu0504/sub-screen-player/releases/latest)から使っている環境のアーカイブを
ダウンロードして展開し、`ssp`（Windows では `ssp.exe`）を `PATH` の通った場所に置いてください。

| 環境 | アーカイブ |
|---|---|
| macOS（Apple Silicon・Intel 共通） | `ssp-<version>-universal-apple-darwin.tar.gz` |
| Linux x86_64 / arm64（静的リンク。ディストリビューションを問いません） | `ssp-<version>-x86_64-unknown-linux-musl.tar.gz` / `...-aarch64-unknown-linux-musl.tar.gz` |
| Windows x64 / ARM64 | `ssp-<version>-x86_64-pc-windows-msvc.zip` / `...-aarch64-pc-windows-msvc.zip` |

チェックサムは `SHA256SUMS.txt` にあります。バイナリはまだコード署名をしていないため、次の対応が必要な場合があります。

- **macOS**: ダウンロードした `ssp` の実行が拒否されることがあります。一度だけ隔離属性を外してください:
  `xattr -d com.apple.quarantine ssp`
- **Windows**: 初回起動時に SmartScreen の警告が出ることがあります。「詳細情報」→「実行」を選んでください。

### ソースからビルドする

ソースからビルドします。Rust のバージョンは [mise](https://mise.jdx.dev) で固定しています。macOS では
Xcode Command Line Tools（`xcode-select --install`）、Windows では Rust がもともと使う Visual Studio の C++ ビルドツールも
必要です（同梱の hidapi ライブラリのコンパイルに使います）。

```sh
git clone https://github.com/nomunomu0504/sub-screen-player.git
cd sub-screen-player
mise install            # mise.toml に書かれた Rust を導入
mise run build          # target/release/ssp ができます
```

Rust がすでに入っている場合は `cargo install --path crates/cli --locked` でも構いません。

### Linux のアクセス権

一般ユーザーがディスプレイにアクセスできるよう udev ルールを入れてから、ディスプレイを挿し直してください。ルールファイルは
Linux 向けアーカイブと、ソースの `contrib/linux/` に入っています。

```sh
sudo cp contrib/linux/70-sub-screen-player.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger --action=add --subsystem-match=hidraw   # 挿し直す代わりに
```

このルールは、PC の画面の前でログインしている人と、`plugdev` グループにディスプレイを使わせます。`plugdev` は、
デスクトップにログインせずに使う PC（SSH で使う Raspberry Pi など）のためです。Debian・Ubuntu・Raspberry Pi OS では
最初のユーザーが `plugdev` に入っています（`id` で確認できます）。ルールが効くと、`ls -l /dev/hidraw*` でディスプレイの
グループが `plugdev` になります。こうした PC では `sudo loginctl enable-linger $USER` も実行してください。実行しないと、
`ssp service install` で起動したデーモンが SSH の切断で止まります。

Web ページを表示するには、`ssp web --install` でダウンロードするヘッドレス Chrome に、一般的なブラウザ用のライブラリが
必要です。[Web ページを表示する](docs/cli.ja.md#web-ページを表示する)を参照してください。

## 使い方

```sh
ssp serve                      # デーモンを起動（Ctrl-C で終了）。時計が表示されます
```

別のターミナルで:

```sh
ssp devices                    # ディスプレイ一覧
ssp show photo.jpg --fit cover # 画像を表示
ssp clock --no-seconds         # 秒なしの時計に戻す
ssp dashboard                  # 時刻と CPU・メモリ・ネットワーク・ディスクを並べて表示
ssp brightness 60              # 明るさ（%）
ssp off                        # 画面を消す（`ssp on` で点灯）
ssp status                     # フレーム数や処理時間
ssp selftest                   # ディスプレイを検査（デーモンを止めて実行）
ssp service install            # ログイン時にデーモンを自動起動
```

ディスプレイが複数ある場合は `--display <id>` で選びます（ID は `ssp devices` で確認できます）。
すべてのオプションや、夜間に暗くする・別の PC から操作するといった使い方は [コマンドラインガイド](docs/cli.ja.md) にまとめています。

## 設定

`ssp config init` でコメント付きの設定ファイルを作成できます。場所は `ssp config path` で確認できます。
どの項目も省略可能です。

```toml
listen = "127.0.0.1:7920"

[display]
brightness = 80          # 接続時に設定する明るさ
rotate = 0               # 上下逆に付けたディスプレイは 180
on_exit = "leave"        # 終了時: "leave" / "save-last" / "clear" / "sleep"

[startup]
show = "clock"           # 接続時の表示: "clock" / "dashboard" / "image" / "nothing"

[clock]
seconds = true
date_format = "%Y-%m-%d %a"
```

## 自作プログラムから描画する

WebSocket でフレームを送ります。バイナリメッセージ1つが1フレーム（PNG や JPEG などの画像、または生ピクセル）です。

```python
import asyncio, io, websockets
from PIL import Image, ImageDraw

async def main():
    url = "ws://127.0.0.1:7920/api/v1/displays/default/stream"
    async with websockets.connect(url) as ws:
        for n in range(600):
            img = Image.new("RGB", (1920, 462))
            ImageDraw.Draw(img).text((40, 200), f"frame {n}", fill="white")
            buf = io.BytesIO()
            img.save(buf, "JPEG")
            await ws.send(buf.getvalue())
            await asyncio.sleep(1 / 30)

asyncio.run(main())
```

画像を1枚送るだけなら HTTP でも送れます。

```sh
curl --data-binary @photo.png "http://127.0.0.1:7920/api/v1/displays/default/image?fit=cover"
```

すべてのエンドポイントは [docs/api.ja.md](docs/api.ja.md) にまとめています。

## 注意点

- `ssp show --persist` と `on_exit = "save-last"` は、画像をデバイスのフラッシュメモリに書き込みます。
  たまに使う分には問題ありませんが、毎フレーム使うのは避けてください。
- D92 は、デーモンからのキープアライブが止まると約 8 秒後に自動で再起動し、最後に保存された画像を表示します。
- D92 の公式アプリにある「拡張スクリーン」モード（`SCREEN` コマンド）を送ると、抜き差しするまで操作を
  受け付けなくなります。このプロジェクトでは送信しません。

## ドキュメント

どのドキュメントも日本語版と英語版があります（各ページ冒頭のリンクで切り替えられます）。

- [コマンドラインガイド](docs/cli.ja.md): ユースケースと全コマンドの説明
- [アーキテクチャ](docs/architecture.ja.md): 全体の構成と、どこに何を書くか
- [機種の追加方法](docs/adding-a-device.ja.md)
- [HTTP / WebSocket API](docs/api.ja.md)
- [D92 プロトコルメモ](docs/devices/d92.ja.md)
- [D69 プロトコルメモ](docs/devices/d69.ja.md)
- [コントリビュートの手引き](CONTRIBUTING.ja.md)

## ライセンス

[Apache License 2.0](LICENSE-APACHE) と [MIT License](LICENSE-MIT) のデュアルライセンスで、
どちらかを選んで利用できます。同梱の Go フォントは独自の BSD 系ライセンスです
（[crates/server/assets/fonts/LICENSE-Go-fonts.txt](crates/server/assets/fonts/LICENSE-Go-fonts.txt)）。

本プロジェクトは upHere・MiraBox などのディスプレイメーカーとは関係がなく、承認も受けていません。
各機種のプロトコルは相互運用のために調べたものです。
