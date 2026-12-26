# How it works

Updated 2026-12-26.

## The loop

```text
USB stick ──boot──▶ Rust kernel in RAM ──▶ desktop (labwc, Rust bar, Zed)
                          │
                          └── SSH over wired LAN
                                log in, measure, send the next kernel,
                                reboot — the USB stick stays in the board
```

The board boots from USB, and everything after that lives in RAM.
The kernel itself is about 1,013 KB of Rust with no external crates.
While it runs from RAM, the next kernel is written to the USB stick
over SSH, the board reboots, and the new kernel is what you measure.
That loop is what made development fast: no re-imaging, no swapping
sticks, and the previous working kernel is kept for recovery.

## Pieces

| Piece | What it is |
|---|---|
| Kernel | Rust, `no_std`, no external crates, about 1,013 KB |
| Boot | Raspberry Pi firmware loads the kernel from USB; no UEFI |
| Userland | Ordinary Linux programs, unmodified: labwc, Alacritty, Files, Zed |
| Compatibility | Linux system calls implemented in the kernel, added in rounds measured on the board |
| Display | V3D GPU with GLES/Vulkan; the desktop is drawn for real, not emulated |
| Input | USB keyboard and mouse through the usual Linux input path |
| Network | Wired Ethernet; SSH with key authentication, non-root |
| Update | Next kernel over SSH, automatic reboot, old kernel kept |

## Why RAM

Running from RAM means the running system and the next system never
fight over the same files. The stick holds the boot files and, later,
saved data; the live system is memory. Pulling the stick out does not
stop the desktop, and a bad kernel cannot corrupt a running system —
rebooting with the previous kernel brings the board back.

## Measuring, not guessing

Every claim in [CAPABILITY.md](CAPABILITY.md) was measured on the real
board or is marked as QEMU-only. Input is counted inside the kernel,
screen copies are timed, and long runs are recorded — the desktop and
Zed stayed up about 10 hours continuously. Compatibility work proceeds
in rounds: each round adds or fixes system calls, passes its tests in
QEMU, then goes onto the board over SSH and is measured there.

---

# 仕組み

更新：2026-12-26。

## 回し方

```text
USBメモリー ──起動──▶ RAM上のRustカーネル ──▶ デスクトップ（labwc、Rust製バー、Zed）
                              │
                              └── 有線LANのSSH
                                    入って、測って、次のカーネルを送って、
                                    再起動。USBは基板に刺したまま
```

基板はUSBから起動し、その後は全部RAMの中で動きます。カーネル自体は
外部クレート無しのRustで約1,013KBです。RAMで動かしながら次のカーネルを
SSH経由でUSBへ書き、再起動すれば新しいカーネルをそのまま測れます。
イメージを作り直すことも、USBを差し替えることもありません。前の
動いていたカーネルは復旧用に残します。この回し方で開発が速くなりました。

## 部品

| 部品 | 中身 |
|---|---|
| カーネル | Rust、`no_std`、外部クレート無し、約1,013KB |
| 起動 | Raspberry PiファームウェアがUSBからカーネルを読み込む。UEFIなし |
| ユーザーランド | 無改変の普通のLinuxプログラム。labwc、Alacritty、Files、Zed |
| 互換性 | Linuxシステムコールをカーネル側に実装し、実機で測りながら弾ごとに足す |
| 表示 | V3D GPUでGLES/Vulkan。エミュレーションではなく本当に描く |
| 入力 | USBキーボードとマウスを通常のLinux入力経路で |
| ネットワーク | 有線Ethernet。SSHは公開鍵認証、非root |
| 更新 | 次のカーネルをSSHで送り、自動再起動。旧カーネルは保全 |

## なぜRAMか

RAMで動かすと、動いているシステムと次のシステムが同じファイルを取り合いません。
USBには起動ファイルと、後で保存データが入ります。動いている物はメモリーです。
USBを抜いてもデスクトップは止まらず、悪いカーネルが動いているシステムを
壊すこともありません。前のカーネルで再起動すれば基板は戻ります。

## 推測ではなく測定

[CAPABILITY.md](CAPABILITY.md) の主張は、実機で測った物か、QEMUのみと
明記した物です。入力はカーネルの中で数え、画面コピーは時間を測り、
長時間稼働も記録します。デスクトップとZedは約10時間連続で上がっていました。
互換性の仕事は弾ごとに進みます。各弾でシステムコールを足すか直し、
QEMUで試験を通してからSSHで実機へ入れ、実機で測ります。
