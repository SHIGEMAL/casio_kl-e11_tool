# KL-E11 WSL Label CLI

Windows 11 + WSL2/Ubuntu から CASIO KL-E11 を `pegg` 経由で使うための補助ファイルです。

開発記事：[Windows 11で20年前のCASIO KL-E11を蘇らせる](https://note.com/jiroumaru_6301/n/n30791ce839e0)

## このリポジトリの位置づけ

- `pegg` 本体は同梱しません。上流の ec1oud/pegg を取得してビルドしてください。
- このリポジトリは、文字列から XBM/CRW を生成して `pegg` に渡す `label` CLI と、WSL2 + usbipd-win で連続印刷を安定させるために実機で確認した `usb_reset()` 無効化パッチを提供します。
- KL-E11 実機で 3.5 mm / 12 mm / 18 mm テープの印刷を確認しています。6 mm / 9 mm はプロファイル値を用意していますが、公開時点では実機確認前です。

## 上流 pegg

https://github.com/ec1oud/pegg

上流 README では KL-E11 を対応機種として挙げ、64 pixel 幅 XBM -> xbm2crw -> raw -> pegg の経路を説明しています。

## 必要パッケージ（Ubuntu/WSL2）

```bash
sudo apt update
sudo apt install build-essential git libusb-dev imagemagick fontconfig fonts-noto-cjk usbutils
```

`pegg` 0.23 は旧 libusb 0.1 API (`usb.h`, `-lusb`) を使います。

## ソースの取得と pegg の準備

```bash
git clone https://github.com/SHIGEMAL/casio_kl-e11_tool.git ~/casio_kl-e11_tool
git clone https://github.com/ec1oud/pegg.git ~/pegg
cd ~/pegg/pegg
make
```

WSL2 + usbipd-win 環境では、印刷終了時の `usb_reset()` が次回アクセスを不安定にする現象を KL-E11 実機で確認しました。本リポジトリのパッチを適用する場合:

```bash
cd ~/pegg
git apply ~/casio_kl-e11_tool/patches/pegg-wsl2-no-usb-reset.patch
cd pegg
make clean
make
sudo mkdir -p /usr/local/share/man/man1
sudo make install
```

## label のインストール

```bash
sudo install -m 0755 ~/casio_kl-e11_tool/label /usr/local/bin/label
```

標準の日本語フォントは `fc-match` で `Noto Sans CJK JP` を解決します。

## 使用例

```bash
label "ATtiny13A ICSP"
label -t 18 -m 16 "電子サイコロ"
label -t 12 -d 4 "書込み端子"
label -t 3.5 -m 4 "5V"
```

### オプション

- `-t`: テープ幅 `3.5`, `6`, `9`, `12`, `18` mm
- `-d`: 印刷濃度 `0..4`
- `-m`: 印字方向の前後余白。単位は dot、両側に同じ値を追加
- `-f`: ImageMagickへ渡すフォント名またはフォントファイル

## KL-E11 プロファイル

200 dpi では 1 dot = 0.127 mm です。KL-E11/pegg の64 dot印字面に対し、12/18 mmでは文字実体を60 dotへ合わせます。60 dotの理論値は7.62 mmで、18 mmテープで約7.2 mmの文字高を実測しました。

| Tape | PRINT_DOTS | 状態 |
|---|---:|---|
| 3.5 mm | 16 | 実機印刷確認済み |
| 6 mm | 31 | 初期プロファイル |
| 9 mm | 55 | 初期プロファイル |
| 12 mm | 60 | 実機印刷確認済み |
| 18 mm | 60 | 実機印刷確認済み |

## 重要な実装点

1. 文字列を描画した後 `-trim +repage` し、フォント由来の白余白を除去します。
2. 字形をテーププロファイルの dot 数へ拡大します。
3. 64 dotキャンバス中央へ配置します。
4. `-m` の余白は trim 後に追加します。
5. XBM の実際の `_height` を読み、必ず `pegg -w<height>` として渡します。KL-E11実機で、これによりラベル先頭欠けが解消しました。

## USBについて

WSL2から物理USBを利用するには、Windows側で usbipd-win などを使ってKL-E11をWSLへattachする必要があります。手元のKL-E11は Windows側で `07cf:4001` として確認しました。環境ごとに `usbipd list` / `lsusb` で確認してください。

## ライセンス

`label` とこのリポジトリ固有の文書・パッチは MIT License とします。ただし `pegg` 本体は上流プロジェクトの GPL-2.0 ライセンスに従います。パッチを適用した `pegg` バイナリまたは改変ソースを再配布する場合は、上流ライセンスの条件を確認してください。
