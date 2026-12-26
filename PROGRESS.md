# Progress / 進行状況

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
- **2026-12-25** — The board ran about 10 hours continuously with labwc,
  the Rust bar, and Zed up. The tenth round of Linux-compatibility work
  (file range allocation) went onto the real board over SSH and passed
  its on-board test, and a synthetic Save layout passed a 25/25
  round-trip including recovery from a damaged newest copy.

- **2026-12-25** — Linux-compatibility work reached round 31 on the real
  board. The official Chrome 159 ARM64 build ran its version command on
  the board from temporary RAM; showing a page is still to come, without
  disabling its safety features. Save synthetic tests grew; real media
  is next.
- **2026-12-26** — Rounds 32–39 went onto the real board (hard links,
  append mode, range zeroing, splice, tee, extra mouse buttons, poll
  watch count, pipe end notification). 162 of 296 yardstick calls
  recognised (54.7%), 67 with on-board records. Kernel about 956 KB.
- **2026-12-26** — Rounds 40–82 went onto the real board, stacking up
  small compatibility fixes around pipes, memfd, inotify, and Unix
  sockets. 171 of 296 yardstick calls recognised (57.8%), 77 with
  on-board records. Kernel about 993 KB. Audio reached a virtual PCM
  transfer prototype; real sound on the board is next. Chrome still
  stops at its version command; showing a page is next.

- **2026-12-26** — The board reached v144 by the evening. The rest of
  the day was practical finishing rather than new entry points: RAM
  growth about 1.8–2.0x faster in the slow case, large writev about
  19% shorter, PTY input handling, synthetic Save integration across
  four generations, and editor saves checked against Debian with the
  same binary. 171 of 296 yardstick calls recognised (57.8%), 98 with
  on-board records. Kernel about 1,013 KB. Against the desktop
  checklist: 5 items basically there, 5 partly there, 2 not yet
  (Chrome page display and real sound); that is not a completion rate.

---

- **2026-12-21** — DebianデスクトップがPi 400実機でUSBから起動。
  Wi-Fi、時刻同期、Rust SSH、HDMI音声、Firefox動画、Vulkan GPU検出、
  USBを物理的に抜いた後のSSH継続を、すべて実機で測りました。
- **2026-12-22** — Rustカーネルが同じPi 400をUSBから起動し、未改変の
  Alpine WestonデスクトップをHDMIに描き、有線LAN経由のSSHが通りました。
- **2026-12-24** — Rustカーネル上でZedの文字入力が実機で使えるように
  なり、並列scanoutで画面コピーが約36msから約19msになりました。
- **2026-12-25** — labwc、Rust製バー、Zedを上げたまま約10時間連続稼働。
  Linux互換の第10弾（ファイルの範囲確保）がSSH経由で実機に入り、
  実機試験に合格。Saveの合成レイアウトも、最新が壊れた時の旧世代復元を
  含めて25/25の往復試験に合格しました。
- **2026-12-25** — 基礎ABI改修が第31弾まで実機反映。公式Chrome 159 ARM64を
  一時RAM配置で実機実行しversion確認、ページ表示は未達（安全機能は無効化しない）。
  Saveは合成試験を積み増し、実媒体はこれから。
- **2026-12-26** — 第32〜39弾を実機反映（ハードリンク、追記モード、範囲ゼロ化、
  splice、tee、追加マウスボタン認識、poll監視数、pipe終了通知）。
  認識162/296（54.7%）、実機確認の記録67/296。カーネル約956KB。
- **2026-12-26** — 第40〜82弾を実機反映。pipe・memfd・inotify・
  Unixソケットまわりの細かい互換の積み上げ。認識171/296（57.8%）、
  実機確認の記録77/296。カーネル約993KB。音声は仮想PCM転送の試作までで、
  実機の音はこれから。Chromeはversion実行までで、ページ表示はこれから。
- **2026-12-26** — 夕方に実機がv144まで進みました。残りの分は新しい
  入口より実用側の詰めで、RAM拡張が遅い条件で約1.8〜2.0倍、大きな
  writevが約19%短縮、PTY入力、Saveの4世代の合成統合、同じバイナリでの
  エディタ保存のDebianとの照合です。認識171/296（57.8%）、実機確認の
  記録98/296。カーネル約1,013KB。デスクトップの達成条件では基本達成5、
  部分達成5、未達2（Chromeのページ表示と実機の音）で、完成率では
  ありません。
