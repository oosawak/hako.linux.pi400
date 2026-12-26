# What the Rust kernel can do today

Updated 2026-12-26. Measured on a real Raspberry Pi 400.

The kernel is written in Rust, about 1,013 KB, and boots from USB into RAM.
All 4 cores run, labwc and a Rust bar draw the desktop, and the official
Zed ARM64 build runs with a real Vulkan window. The board ran about
10 hours continuously with the desktop and Zed up, and kernel updates
arrive over SSH without removing the USB stick.

Against the 296 ARM64 Linux 5.10 system calls used as a fixed yardstick,
171 are recognised (57.8%), and 98 have on-board test records. That is a
count of recognised entry points, not a compatibility percentage: many
recognised calls are partial, and the work so far also fixed the meaning
and speed of calls that already existed. The board reached v144 on
2026-12-26. The day's work was practical finishing rather than new
entry points: RAM growth and writev speed, PTY input, synthetic Save
integration, and checking editor saves against Debian. Against the
checklist below that is 5 items basically there, 5 partly there, and
2 not yet; the items are not equal in size, so that is not a
completion rate.

## Desktop checklist

| | Item | State |
|---|---|---|
| ● | Boot from USB into RAM, update the kernel over SSH | Works on the board |
| ● | All 4 CPU cores and ordinary RAM | Works on the board |
| ● | GPU drawing and desktop display | V3D/Vulkan, labwc, Rust bar |
| ● | SSH and a management shell | Works on the board |
| ● | Terminal and Files | Alacritty and Files, operated on the board |
| ◐ | Zed editing and saving | Runs and saves; speed and long-run stability are next |
| ◐ | Linux compatibility for ordinary apps | v144 on the board; 171/296 recognised, 98 with on-board records |
| ◐ | Save data to USB and restore it next boot | Synthetic round-trip 25/25; real media next |
| ◐ | Networking | Wired LAN and SSH work; outward traffic, DNS, Wi-Fi next |
| ◐ | Input and daily operation | Keyboard and mouse work; wheel and hotplug next |
| ○ | Chrome in its standard safe configuration | Version command verified on the board; showing a page is planned next |
| ○ | HDMI and USB audio | Virtual PCM transfer prototype; real sound on the board is planned next |

● basically there　◐ partly there　○ not yet

## Areas

| Area | Working | Planned next |
|---|---|---|
| Processes and threads | ELF, fork/clone basics, wait, 4-core scheduling, shell | Full signal and job-control behaviour |
| Memory | Lazy anonymous memory, mprotect, shared memfd | Full virtual-memory bookkeeping, page locking |
| Files | RAM filesystem, inotify, range allocation | Persistent filesystem on real media |
| IPC and events | Unix sockets, pipes, epoll, timers | Remaining socket options and event edges |
| Network | Ethernet, IPv4, SSH | Outward traffic, DNS, Wi-Fi |
| Display | V3D GPU, GLES/Vulkan, desktop, Zed window | Direct scanout, async flip |
| Input | Keyboard and mouse | Wheel, hotplug |
| Audio | — | HDMI and USB audio |

## How to read this

"Works on the board" means measured on the real Pi 400, within the
tested range. QEMU results are kept separate from board results, and
recognised system calls are not claimed as fully compatible.

---

# Rustカーネルで今できること

更新：2026-12-26。Raspberry Pi 400 実機で測っています。

カーネルはRust製で約1,013KB、USBからRAMへ起動します。4コアすべてが
稼働し、labwcとRust製バーがデスクトップを描き、公式Zed ARM64が
本物のVulkanウィンドウで動きます。デスクトップとZedを上げたまま
約10時間連続稼働し、カーネルの更新はUSBを抜かずにSSH経由で届きます。

物差しにしているARM64 Linux 5.10のシステムコール296番号のうち、
171番号を認識（57.8%）し、実機確認の記録が98番号あります。これは
入口の数で、完全互換率ではありません。認識している物にも部分的な物が
多く、これまでの仕事には既にあった呼び出しの意味と速さの修正も多く
含まれます。実機は2026-12-26にv144まで進みました。今日の分は新しい入口より実用側の詰めで、RAM拡張とwritevの速度、PTY入力、Saveの合成統合、エディタ保存のDebianとの照合です。下の達成条件では基本達成5、部分達成5、未達2です。項目の大きさは同じではないので、完成率ではありません。

## デスクトップの達成条件

| | 項目 | 状態 |
|---|---|---|
| ● | USB起動・RAM起動・SSHでカーネル更新 | 実機で動作 |
| ● | 4コアCPUと通常RAMの利用 | 実機で動作 |
| ● | GPU描画とデスクトップ表示 | V3D/Vulkan、labwc、Rust製バー |
| ● | SSHと管理シェル | 実機で動作 |
| ● | TermとFiles | AlacrittyとFilesを実機で操作 |
| ◐ | Zedの編集と保存 | 動いて保存もできる。速さと長時間の安定さが次 |
| ◐ | 一般アプリ向けLinux互換 | 実機v144。認識171/296、実機記録98 |
| ◐ | SaveでUSBへ保存して次回復元 | 合成往復25/25。実媒体が次 |
| ◐ | ネットワーク | 有線LANとSSHは動作。外向き通信・名前解決・Wi-Fiが次 |
| ◐ | 入力と日常操作 | キーボードとマウスは動作。wheelとhotplugが次 |
| ○ | Chromeを通常の安全な構成で起動 | version実行まで実機確認。ページ表示はこれから |
| ○ | HDMI／USB音声 | 仮想PCM転送の試作まで。実機の音はこれから |

● 基本達成　◐ 部分達成　○ 未達

## 分野ごと

| 分野 | 動いているもの | これから |
|---|---|---|
| プロセスとスレッド | ELF、fork/cloneの基本、wait、4コアスケジューリング、シェル | シグナルとジョブ制御の完全な振る舞い |
| メモリー | 遅延割り当ての匿名メモリー、mprotect、共有memfd | 仮想メモリー管理の完成、ページロック |
| ファイル | RAMファイルシステム、inotify、範囲確保 | 実媒体の永続ファイルシステム |
| IPCとイベント | Unixソケット、パイプ、epoll、タイマー | 残りのソケットオプションとイベントの端 |
| ネットワーク | Ethernet、IPv4、SSH | 外向き通信、名前解決、Wi-Fi |
| 表示 | V3D GPU、GLES/Vulkan、デスクトップ、Zedウィンドウ | 直接scanout、非同期flip |
| 入力 | キーボードとマウス | wheel、hotplug |
| 音声 | — | HDMIとUSB音声 |

## 読み方

「実機で動作」は、測った範囲でPi 400実機で確認したという意味です。
QEMUの結果は実機の結果と分け、認識しているシステムコールを
完全互換とは言いません。
