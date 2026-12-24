# hako@linux for Raspberry Pi 400

Boots from USB. Runs from RAM. A Linux desktop for the Raspberry Pi 400,
with a Rust kernel growing underneath it.

![The desktop running on a Raspberry Pi 400, 2026-12-22](images/pi400-desktop-2026-12-22.jpg)

| | |
|---|---|
| Verified on | Raspberry Pi 400 (BCM2711, 4 GB RAM) |
| Kernel | Written in Rust, about 794 KB, boots from USB into RAM |
| Desktop | labwc with a Rust bar, on the Rust kernel |
| Apps | Official Zed ARM64 running with a real Vulkan window |
| CPU | All 4 cores online on the real board |
| Updates | Kernel updates over SSH, no USB removal |
| Input | 533 of 533 inputs taken, 0 overflows, measured on the board |
| Screen copy | About 36 ms to about 19 ms with parallel scanout |

## What runs today

Two tracks are being built and measured on the same board.

**The desktop track** is Debian 13 arm64 booted from a USB stick into RAM.
The internal storage is not touched. On a real Pi 400 it has booted to a
labwc desktop, joined Wi-Fi, synced the clock, taken an SSH login with a
Rust SSH server, played Firefox video with HDMI audio, and kept running
over SSH after the USB stick was physically removed. Vulkan sees the
VideoCore VI GPU (V3D 4.2.14, Mesa 25.0.7).

**The kernel track** is the current main line: a kernel written in Rust,
about 794 KB, booting the same Pi 400 from USB into RAM. All 4 cores run
on the real board, labwc and a Rust bar draw the desktop, and the
official Zed ARM64 build runs with a real Vulkan window and saves files.
Kernel updates arrive over SSH without removing the USB stick. On
2026-12-24, text input in Zed on the real board became usable after
fixing how the kernel reports process memory maps, parallel scanout
brought a screen copy from about 36 ms to about 19 ms, and input was
measured at 533 of 533 taken with 0 overflows.

## Progress

- **2026-12-21** — The Debian desktop booted on a real Pi 400 from USB:
  Wi-Fi, clock sync, Rust SSH, HDMI audio, Firefox video, Vulkan GPU
  detection, and continued SSH operation after physically removing the
  USB stick were all measured on the board.
- **2026-12-22** — The Rust kernel booted the same Pi 400 from USB, drew
  an unmodified Alpine Weston desktop on HDMI, and passed SSH over the
  wired LAN.
- **2026-12-24** — On the Rust kernel, Zed text input became usable on
  the real board, and parallel scanout brought a screen copy from about
  36 ms to about 19 ms.
- **Next** — Save-and-restore verification, Pi 4 and Pi 5 measurements,
  and arranging the source and redistribution terms for a public image.

The earlier Debian desktop track, measured on the same board on
2026-12-21, is still part of the picture:

| | |
|---|---|
| Desktop | Debian 13 arm64, labwc, Firefox ESR, Fcitx5/Mozc |
| Image | 876 MiB preview image, not yet public |
| Desktop ready | about 55 s on the real board |
| Memory | 3777.6 MiB total, 1029.6 MiB used at the desktop |
| Network | Wi-Fi and NTP verified on the board, SSH by public key |
| After unplugging USB | SSH and the CLI keep running from RAM |

## Downloads

Not yet public. The preview image bundles Debian, the Linux kernel, and
Raspberry Pi firmware, so the source and redistribution terms are being
arranged before any public download. This page will carry the image, its
SHA-256, and the writing steps when that is ready.

## What's inside

- A Rust kernel (about 794 KB) with labwc and a Rust bar on top
- Official Zed ARM64, unmodified desktop parts (Weston, Waybar, Foot, Thunar)
- Debian 13 arm64 with a Wayland desktop (labwc, Waybar, Foot, Thunar)
- Firefox ESR with Japanese input (Fcitx5/Mozc)
- A Rust SSH server: public-key only, off by default
- zram compressed swap in RAM, no swap on physical storage
- Save to the USB stick on request; the running system lives in RAM

## Not yet

- Verified on Pi 400 only. Pi 4 and Pi 5 are next, not yet measured.
- Save-and-restore after removing the USB stick is not yet verified.
- Firefox once exited on its own; the cause is not yet identified.
- A 3D client reached the GPU but stopped on a texture-size limit
  (4096×7168 atlas against a 4096×4096 GPU limit). No frames yet.
- The Rust kernel still sees only part of the 4 GB RAM, and disk
  filesystems, audio, and a full browser are unfinished there.

---

# Raspberry Pi 400 用 hako@linux

USBから起動して、RAMだけで動く。Raspberry Pi 400 用の Linux デスクトップで、
その下では Rust 製カーネルが育っています。

| | |
|---|---|
| 実機確認 | Raspberry Pi 400（BCM2711、RAM 4GB） |
| カーネル | Rust製、約794KB、USBからRAMへ起動 |
| デスクトップ | Rustカーネル上でlabwcとRust製バー |
| アプリ | 公式Zed ARM64が本物のVulkanウィンドウで動作 |
| CPU | 実機で4コアすべて稼働 |
| 更新 | USBを抜かずにSSH経由でカーネル更新 |
| 入力 | 実機計測で入力533件中533件を取り込み、溢れ0件 |
| 画面コピー | 並列scanoutで約36msから約19ms |

## 今動いているもの

同じ基板の上で、2つの系統を作って測っています。

**デスクトップ系統**は、USBメモリーからRAMへ読み込んで起動する
Debian 13 arm64 です。内蔵ストレージには触りません。Pi 400 実機で
labwc のデスクトップ表示、Wi-Fi接続、時刻同期、Rust製SSHサーバーへの
ログイン、HDMI音声付きのFirefox動画再生を確認し、USBメモリーを物理的に
抜いた後もSSHとCLIが動き続けることを確認しました。Vulkanからは
VideoCore VI GPU（V3D 4.2.14、Mesa 25.0.7）が見えています。

**カーネル系統**が今の本線です。Rustで書いた約794KBのカーネルが、
同じ Pi 400 をUSBからRAMへ起動します。実機で4コアすべてが稼働し、
labwcとRust製バーがデスクトップを描き、公式Zed ARM64が本物の
Vulkanウィンドウで動いて保存もできます。カーネルの更新はUSBを抜かずに
SSH経由で届きます。2026-12-24には、カーネルがプロセスのメモリー配置を
返す方法を直して実機のZedで文字入力が使えるようになり、並列scanoutで
画面コピーが約36msから約19msになり、入力は533件中533件を取り込み
溢れ0件と測れました。

## 進行状況

- **2026-12-21** — DebianデスクトップがPi 400実機でUSBから起動。
  Wi-Fi、時刻同期、Rust SSH、HDMI音声、Firefox動画、Vulkan GPU検出、
  USBを物理的に抜いた後のSSH継続を、すべて実機で測りました。
- **2026-12-22** — Rustカーネルが同じPi 400をUSBから起動し、未改変の
  Alpine WestonデスクトップをHDMIに描き、有線LAN経由のSSHが通りました。
- **2026-12-24** — Rustカーネル上でZedの文字入力が実機で使えるように
  なり、並列scanoutで画面コピーが約36msから約19msになりました。
- **次** — 保存と復元の確認、Pi 4とPi 5の測定、公開イメージの
  ソース提供と再配布条件の整理。

同じ基板で2026-12-21に測った、前のDebianデスクトップ系統も残っています。

| | |
|---|---|
| デスクトップ | Debian 13 arm64、labwc、Firefox ESR、Fcitx5/Mozc |
| イメージ | 876 MiB のプレビュー版、まだ公開していません |
| デスクトップ表示まで | 実機で約55秒 |
| メモリー | 全体3777.6 MiB、デスクトップ表示時点で使用1029.6 MiB |
| ネットワーク | 実機でWi-Fi接続と時刻同期を確認、SSHは公開鍵認証 |
| USBを抜いた後 | SSHとCLIはRAM上で動き続けます |

## ダウンロード

まだ公開していません。プレビューイメージにはDebian、Linuxカーネル、
Raspberry Piのファームウェアが含まれるため、公開前にソース提供と
再配布の条件を整理しています。準備ができたら、イメージとSHA-256、
書き込み手順をここに公開します。

## 入っているもの

- Rustカーネル（約794KB）と、その上のlabwcとRust製バー
- 公式Zed ARM64、未改変のデスクトップ部品（Weston、Waybar、Foot、Thunar）
- Waylandデスクトップ付きDebian 13 arm64（labwc、Waybar、Foot、Thunar）
- 日本語入力付きFirefox ESR（Fcitx5/Mozc）
- Rust製SSHサーバー。公開鍵認証のみ、既定ではOFF
- RAM内の圧縮swap（zram）。物理ストレージにswapは作りません
- 保存は指示した時にUSBメモリーへ。動いているシステムはRAM上にあります

## まだのもの

- 実機確認は Pi 400 のみです。Pi 4 と Pi 5 は次で、まだ測っていません。
- USBを抜いた後の保存と復元は、まだ確認できていません。
- Firefoxが一度自然に終了しました。原因はまだ特定できていません。
- 3DクライアントはGPUまで届きましたが、テクスチャ上限
  （4096×7168のアトラスに対してGPU上限4096×4096）で止まりました。
  描画はまだ0フレームです。
- Rustカーネルはまだ4GB RAMの一部しか見えておらず、ディスクの
  ファイルシステム、音声、本物のブラウザーは未完成です。
