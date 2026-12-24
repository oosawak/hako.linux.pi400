# The earlier Debian build

Before the Rust kernel, the same board ran a Debian desktop from USB,
entirely in RAM. Debian booting on a Pi 400 is expected, so this page
is the record of how it was put together and what was measured — the
preview image itself is not published.

## Shape

| | |
|---|---|
| System | Debian 13 arm64, labwc, Firefox ESR, Fcitx5/Mozc |
| Boot | Raspberry Pi firmware directly, no UEFI |
| Image | 876 MiB preview, not published |
| Desktop ready | About 55 seconds on the board |
| Memory | 3777.6 MiB total, 1029.6 MiB used at desktop |
| Network | Wi-Fi and time sync confirmed on the board; SSH by public key |
| After pulling the USB stick | SSH and CLI keep running from RAM |

## Notes from the board

- The Pi 400 Wi-Fi firmware is not in stock Debian; it came from the
  official Raspberry Pi package.
- Time sync has to be included explicitly. Without it the clock is
  wrong and Firefox complains, and a RAM-only system cannot lean on a
  battery-backed clock.
- HDMI audio was silent because the default output pointed at a
  headphone device that does not exist on this board. Switching the
  output to HDMI brought the sound back.
- The GPU was detected as V3D 4.2 with Vulkan. Its texture limit is
  4096×4096, which a 4096×7168 shared atlas does not fit — device
  detection succeeding and actually drawing are different things.
- Saving needs the boot stick back in; after removal the system keeps
  running but has nowhere to save.

The Rust kernel in this repository is the successor to this build:
same USB-boot, RAM-resident shape, with the kernel itself rewritten.

---

# 先に作ったDebian系統

Rustカーネルの前に、同じ基板でDebianのデスクトップをUSBから全部RAMで
動かしていました。Pi 400でDebianが起動するのは当然のことなので、この
ページは作り方と実測の記録です。プレビューイメージ自体は公開しません。

## 形

| | |
|---|---|
| システム | Debian 13 arm64、labwc、Firefox ESR、Fcitx5/Mozc |
| 起動 | Raspberry Piファームウェア直起動、UEFIなし |
| イメージ | 876 MiBのプレビュー版、公開しません |
| デスクトップ表示まで | 実機で約55秒 |
| メモリー | 全体3777.6 MiB、デスクトップ表示時点で使用1029.6 MiB |
| ネットワーク | 実機でWi-Fi接続と時刻同期を確認、SSHは公開鍵認証 |
| USBを抜いた後 | SSHとCLIはRAM上で動き続けます |

## 実機からの覚え書き

- Pi 400のWi-FiファームウェアはDebian標準に無く、Raspberry Pi公式
  パッケージから持ってきました。
- 時刻同期は明示的に入れる必要があります。無いと時計が合わずFirefoxが
  問題を出しますし、RAM専用のシステムは電池付き時計に頼れません。
- HDMI音声が出なかったのは、既定出力がこの基板に実在しないヘッドホン
  デバイスを指していたためでした。HDMIへ切り替えると音が出ました。
- GPUはV3D 4.2、Vulkan付きで検出されました。テクスチャ上限は
  4096×4096で、4096×7168の共有アトラスは入りません。デバイスが
  見えることと、実際に描けることは別です。
- 保存には起動USBの再挿入が必要です。抜いた後もシステムは動き続け
  ますが、保存先がありません。

このリポのRustカーネルはこの系統の後継です。USB起動でRAM常駐という
形は同じで、カーネル自体を作り直しています。
