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

This is the current main line: a kernel written in Rust,
about 794 KB, booting the same Pi 400 from USB into RAM. All 4 cores run
on the real board, labwc and a Rust bar draw the desktop, and the
official Zed ARM64 build runs with a real Vulkan window and saves files.
Kernel updates arrive over SSH without removing the USB stick. On
2026-12-24, text input in Zed on the real board became usable after
fixing how the kernel reports process memory maps, parallel scanout
brought a screen copy from about 36 ms to about 19 ms, and input was
measured at 533 of 533 taken with 0 overflows.

## Progress

- **2026-12-22** — The Rust kernel booted the same Pi 400 from USB, drew
  an unmodified Alpine Weston desktop on HDMI, and passed SSH over the
  wired LAN.
- **2026-12-24** — On the Rust kernel, Zed text input became usable on
  the real board, and parallel scanout brought a screen copy from about
  36 ms to about 19 ms.
- **Next** — Save-and-restore verification, Pi 4 and Pi 5 measurements,
  and preparing a download that is ready to hand over.

## Downloads

Not yet public. The kernel and desktop are still being built and
measured on the real board; downloads will appear here when they are
ready to hand over.

## What's inside

- A Rust kernel (about 794 KB) with labwc and a Rust bar on top
- Official Zed ARM64, unmodified desktop parts (Weston, Waybar, Foot, Thunar)
- A Rust SSH server: public-key only, off by default

## Not yet

- Verified on Pi 400 only. Pi 4 and Pi 5 are next, not yet measured.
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

今の本線はカーネル系統です。Rustで書いた約794KBのカーネルが、
同じ Pi 400 をUSBからRAMへ起動します。実機で4コアすべてが稼働し、
labwcとRust製バーがデスクトップを描き、公式Zed ARM64が本物の
Vulkanウィンドウで動いて保存もできます。カーネルの更新はUSBを抜かずに
SSH経由で届きます。2026-12-24には、カーネルがプロセスのメモリー配置を
返す方法を直して実機のZedで文字入力が使えるようになり、並列scanoutで
画面コピーが約36msから約19msになり、入力は533件中533件を取り込み
溢れ0件と測れました。

## 進行状況

- **2026-12-22** — Rustカーネルが同じPi 400をUSBから起動し、未改変の
  Alpine WestonデスクトップをHDMIに描き、有線LAN経由のSSHが通りました。
- **2026-12-24** — Rustカーネル上でZedの文字入力が実機で使えるように
  なり、並列scanoutで画面コピーが約36msから約19msになりました。
- **次** — 保存と復元の確認、Pi 4とPi 5の測定、公開イメージの
  渡せる形のダウンロード準備。

## ダウンロード

まだ公開していません。カーネルとデスクトップは実機で作って測っている
最中で、渡せる形になったらここに公開します。

## 入っているもの

- Rustカーネル（約794KB）と、その上のlabwcとRust製バー
- 公式Zed ARM64、未改変のデスクトップ部品（Weston、Waybar、Foot、Thunar）
- Rust製SSHサーバー。公開鍵認証のみ、既定ではOFF

## まだのもの

- 実機確認は Pi 400 のみです。Pi 4 と Pi 5 は次で、まだ測っていません。
- 3DクライアントはGPUまで届きましたが、テクスチャ上限
  （4096×7168のアトラスに対してGPU上限4096×4096）で止まりました。
  描画はまだ0フレームです。
- Rustカーネルはまだ4GB RAMの一部しか見えておらず、ディスクの
  ファイルシステム、音声、本物のブラウザーは未完成です。
