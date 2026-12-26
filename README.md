# hako@linux for Raspberry Pi 400

Boots from USB. Runs from RAM. A Linux desktop for the Raspberry Pi 400,
with a Rust kernel growing underneath it.

![The desktop running on a Raspberry Pi 400, 2026-12-22](images/pi400-desktop-2026-12-22.jpg)

| | |
|---|---|
| Verified on | Raspberry Pi 400 (BCM2711, 4 GB RAM) |
| Kernel | Written in Rust, about 1,013 KB, boots from USB into RAM |
| Desktop | labwc with a Rust bar, on the Rust kernel |
| Apps | Official Zed ARM64 running with a real Vulkan window |
| CPU | All 4 cores online on the real board |
| Updates | Kernel updates over SSH, no USB removal |
| Input | 533 of 533 inputs taken, 0 overflows, measured on the board |
| Screen copy | About 36 ms to about 19 ms with parallel scanout |
| Linux compatibility | 171 of 296 fixed yardstick calls recognised (57.8%), 98 with on-board records; recognised is not fully compatible |

## What runs today

Two tracks are being built and measured on the same board.

**The desktop track** is Debian 13 arm64 booted from a USB stick into RAM.
The internal storage is not touched. On a real Pi 400 it has booted to a
labwc desktop, joined Wi-Fi, synced the clock, taken an SSH login with a
Rust SSH server, played Firefox video with HDMI audio, and kept running
over SSH after the USB stick was physically removed. Vulkan sees the
VideoCore VI GPU (V3D 4.2.14, Mesa 25.0.7).

**The kernel track** is the current main line: a kernel written in Rust,
about 1,013 KB, booting the same Pi 400 from USB into RAM. All 4 cores run
on the real board, labwc and a Rust bar draw the desktop, and the
official Zed ARM64 build runs with a real Vulkan window and saves files.
Kernel updates arrive over SSH without removing the USB stick. On
2026-12-24, text input in Zed on the real board became usable after
fixing how the kernel reports process memory maps, parallel scanout
brought a screen copy from about 36 ms to about 19 ms, and input was
measured at 533 of 533 taken with 0 overflows. Through 2026-12-26 the board reached v144. The day's work was less about the compatibility count and more about practical finishing: RAM growth and writev speed, PTY input, synthetic Save integration, and checking editor saves against Debian. Against the desktop checklist that is 5 items basically there, 5 partly there, and 2 not yet — the items are not equal in size, so that is not a completion rate. The official Chrome 159 ARM64 build ran its version command there; showing a page is planned next. Audio is at a virtual PCM transfer prototype; real sound on the board is planned next.

## Progress

Dated results live in [PROGRESS.md](PROGRESS.md).
What works today is in [CAPABILITY.md](CAPABILITY.md).
How it works is in [ARCHITECTURE.md](ARCHITECTURE.md), and the earlier
Debian build is in [DEBIAN.md](DEBIAN.md).
Wallpapers are in [WALLPAPERS.md](WALLPAPERS.md).

The earlier Debian desktop track, measured on the same board on
2026-12-21, is still part of the picture:

| | |
|---|---|
| Desktop | Debian 13 arm64, labwc, Firefox ESR, Fcitx5/Mozc |
| Image | 876 MiB preview image, not published |
| Desktop ready | about 55 s on the real board |
| Memory | 3777.6 MiB total, 1029.6 MiB used at the desktop |
| Network | Wi-Fi and NTP verified on the board, SSH by public key |
| After unplugging USB | SSH and the CLI keep running from RAM |

And the current main line, the Rust kernel track, measured on the same
board through 2026-12-26:

| | |
|---|---|
| Kernel | Written in Rust, about 1,013 KB, boots from USB into RAM |
| Desktop | labwc with a Rust bar; official Zed ARM64 with a real Vulkan window |
| CPU | All 4 cores online on the real board |
| Linux compatibility | 171 of 296 fixed yardstick calls recognised (57.8%), 98 with on-board records; recognised is not fully compatible |
| Updates | Kernel updates over SSH, no USB removal |
| Browser | Official Chrome 159 ARM64 runs its version command; showing a page is next |
| Audio | Virtual PCM transfer prototype; real sound on the board is next |

## Downloads

The Debian preview image is not published. It bundles Debian, the Linux
kernel, and Raspberry Pi firmware, and it stays a step in the story
rather than a download.

## What's inside

- A Rust kernel (about 1,013 KB) with labwc and a Rust bar on top
- Official Zed ARM64, unmodified desktop parts (Weston, Waybar, Foot, Thunar)
- Debian 13 arm64 with a Wayland desktop (labwc, Waybar, Foot, Thunar)
- Firefox ESR with Japanese input (Fcitx5/Mozc)
- A Rust SSH server: public-key only, off by default
- zram compressed swap in RAM, no swap on physical storage
- Save to the USB stick on request; the running system lives in RAM

## Planned next

- Make Zed editing fast and stable enough for daily use on the board.
- Bring Save-and-restore to real media, so data survives a reboot.
- Finish outward networking: DNS and Wi-Fi on the Rust kernel.
- Add HDMI and USB audio drivers.
- Launch a full browser (Chrome) on the Rust kernel.
- Get the 3D client drawing on the Pi 400 GPU.
- Measure the same setup on Pi 4 and Pi 5.

---

# Raspberry Pi 400 用 hako@linux

USBから起動して、RAMだけで動く。Raspberry Pi 400 用の Linux デスクトップで、
その下では Rust 製カーネルが育っています。

| | |
|---|---|
| 実機確認 | Raspberry Pi 400（BCM2711、RAM 4GB） |
| カーネル | Rust製、約1,013KB、USBからRAMへ起動 |
| デスクトップ | Rustカーネル上でlabwcとRust製バー |
| アプリ | 公式Zed ARM64が本物のVulkanウィンドウで動作 |
| CPU | 実機で4コアすべて稼働 |
| 更新 | USBを抜かずにSSH経由でカーネル更新 |
| 入力 | 実機計測で入力533件中533件を取り込み、溢れ0件 |
| 画面コピー | 並列scanoutで約36msから約19ms |
| Linux互換 | 固定比較296番号中171番号を認識（57.8%）、実機確認の記録98番号。認識数は完全互換率ではありません |

## 今動いているもの

同じ基板の上で、2つの系統を作って測っています。

**デスクトップ系統**は、USBメモリーからRAMへ読み込んで起動する
Debian 13 arm64 です。内蔵ストレージには触りません。Pi 400 実機で
labwc のデスクトップ表示、Wi-Fi接続、時刻同期、Rust製SSHサーバーへの
ログイン、HDMI音声付きのFirefox動画再生を確認し、USBメモリーを物理的に
抜いた後もSSHとCLIが動き続けることを確認しました。Vulkanからは
VideoCore VI GPU（V3D 4.2.14、Mesa 25.0.7）が見えています。

**カーネル系統**が今の本線です。Rustで書いた約1,013KBのカーネルが、
同じ Pi 400 をUSBからRAMへ起動します。実機で4コアすべてが稼働し、
labwcとRust製バーがデスクトップを描き、公式Zed ARM64が本物の
Vulkanウィンドウで動いて保存もできます。カーネルの更新はUSBを抜かずに
SSH経由で届きます。2026-12-24には、カーネルがプロセスのメモリー配置を
返す方法を直して実機のZedで文字入力が使えるようになり、並列scanoutで
画面コピーが約36msから約19msになり、入力は533件中533件を取り込み
溢れ0件と測れました。2026-12-26には実機がv144まで進みました。今日の分は互換の数より実用側の詰めで、RAM拡張とwritevの速度、PTY入力、Saveの合成統合、エディタ保存のDebianとの照合です。デスクトップの達成条件では基本達成5、部分達成5、未達2です。項目の大きさは同じではないので、完成率ではありません。公式Chrome 159 ARM64は実機でversion実行まで到達し、ページ表示はこれからです。音声は仮想PCM転送の試作までで、実機の音はこれからです。

## 進行状況

日付ごとの記録は [PROGRESS.md](PROGRESS.md) にあります。
今できることは [CAPABILITY.md](CAPABILITY.md) にあります。
仕組みは [ARCHITECTURE.md](ARCHITECTURE.md)、先に作ったDebian系統は
[DEBIAN.md](DEBIAN.md) にあります。
壁紙は [WALLPAPERS.md](WALLPAPERS.md) にあります。

同じ基板で2026-12-21に測った、前のDebianデスクトップ系統も残っています。

| | |
|---|---|
| デスクトップ | Debian 13 arm64、labwc、Firefox ESR、Fcitx5/Mozc |
| イメージ | 876 MiB のプレビュー版、公開しません |
| デスクトップ表示まで | 実機で約55秒 |
| メモリー | 全体3777.6 MiB、デスクトップ表示時点で使用1029.6 MiB |
| ネットワーク | 実機でWi-Fi接続と時刻同期を確認、SSHは公開鍵認証 |
| USBを抜いた後 | SSHとCLIはRAM上で動き続けます |

そして今の本線、Rustカーネル系統です。同じ基板で2026-12-26までに測った分です。

| | |
|---|---|
| カーネル | Rust製、約1,013KB、USBからRAMへ起動 |
| デスクトップ | labwcとRust製バー。公式Zed ARM64が本物のVulkanウィンドウで動作 |
| CPU | 実機で4コアすべて稼働 |
| Linux互換 | 固定比較296番号中171番号を認識（57.8%）、実機確認の記録98番号。認識数は完全互換率ではありません |
| 更新 | USBを抜かずにSSH経由でカーネル更新 |
| ブラウザー | 公式Chrome 159 ARM64がversion実行まで到達。ページ表示はこれから |
| 音声 | 仮想PCM転送の試作まで。実機の音はこれから |

## ダウンロード

Debianのプレビューイメージは公開しません。Debian、Linuxカーネル、
Raspberry Piのファームウェアを含む物で、ダウンロードではなく
話の経緯として残します。

## 入っているもの

- Rustカーネル（約1,013KB）と、その上のlabwcとRust製バー
- 公式Zed ARM64、未改変のデスクトップ部品（Weston、Waybar、Foot、Thunar）
- Waylandデスクトップ付きDebian 13 arm64（labwc、Waybar、Foot、Thunar）
- 日本語入力付きFirefox ESR（Fcitx5/Mozc）
- Rust製SSHサーバー。公開鍵認証のみ、既定ではOFF
- RAM内の圧縮swap（zram）。物理ストレージにswapは作りません
- 保存は指示した時にUSBメモリーへ。動いているシステムはRAM上にあります

## これから予定してるもの

- Zedの編集を、実機で日常に使える速さと安定さにする。
- Saveと復元を実媒体で動かし、再起動してもデータが残るようにする。
- Rustカーネルの外向きネットワーク、名前解決とWi-Fiを仕上げる。
- HDMIとUSBの音声ドライバを入れる。
- Rustカーネルで本物のブラウザー（Chrome）を起動する。
- 3DクライアントをPi 400のGPUで描けるようにする。
- 同じ構成をPi 4とPi 5でも測る。
