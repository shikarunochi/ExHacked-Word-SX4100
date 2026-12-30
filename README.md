# EX-word XD-SX4100（DY897）Linux インストールガイド

[ExHacked-Word](https://github.com/RPbeee/ExHacked-Word)を
カシオの電子辞書 EX-word XD-SX4100 にインストールして Linux を起動したい方へ向けた手順書です。
対象機種の確認から、SD カードイメージの用意、初回起動、日常の使い方まで、順に案内します。

各種調査、バイナリ作成などの作業は、全て Muse に依頼して進めました。ローカルPCにビルド環境は作っていないです。
このインストールガイドもその前提で記載しています。

## 0. はじめに

### 0.1 何ができるようになるか

- microSD カードから Linux 6.12.0（armv7l）が起動します。
- Alpine Linux 3.25.1 が使えます。設定やファイルは microSD カードに記録します。
- 電子辞書本体のフラッシュメモリ内容には手を加えないため、リセットすればいつでも元の電子辞書に戻ります。
- Xorg と i3wm による GUI デスクトップが使えます。
- Wi-Fi（2.4GHz）に接続できます。SSH でパソコンから操作できます。
- 軽量ブラウザと日本語フォントが使えます。
- 電源付き USB ハブ経由で、USB キーボードと USB マウスが使えます。

<img src="https://pbs.twimg.com/media/HaTjGqBbAAAImcv?format=jpg&name=large" width="400"> <img src="https://pbs.twimg.com/media/HaWF03zasAA-JSD?format=jpg&name=large" width="400">
<img src="https://pbs.twimg.com/media/Halfe_yaoAAdAqG?format=jpg&name=large" width="400">
<img src="https://pbs.twimg.com/media/HajZXglbgAA4KHa?format=jpg&name=large" width="400">

### 0.2 前提

- Linuxで使用するのは microSD カードの中身だけです。本体内蔵メモリ（eMMC）には
  書き込みません。Linux起動時、内蔵 eMMC は Device Tree で無効化されています。
- Linux は、後述する TEST MENU の「16. OS UPDATE」を実行したときだけ起動します。
- リセットボタンや再起動で、通常の電子辞書に戻ります。
- ただし、Linux 動作中にリセットボタンを押すと、書き込み中だった場合に
  ファイルシステムが壊れる可能性があります。終了は正規の手順で行ってください。
- ここに書く内容は、実機 1 台（MODEL NO. DY897 Rev.B）での確認に
  基づきます。
  同じ XD-SX4100 でも、内部名やリビジョン、ファームウェアの版数が異なる場合は
  動作しない可能性があります。
- 作業者は Linux の基本的な操作が可能であることを前提に書いています。

### 0.3 情報源と現在の対応状況

ベースは、RPbeee 氏の ExHacked-Word です。

- ExHacked-Word（GitHub）: https://github.com/RPbeee/ExHacked-Word
- 作者による解説記事（Zenn）: https://zenn.dev/rpbeee/articles/ff21403eb4a2e0
  - ライセンスは MIT です。完成済みバイナリの配布はありませんので、自分でビルドする必要があります。
    このガイドでは、インストールする方が Muse の使用者であることを前提にして、
    Muse 指示文一式  [EXword_DY897_Muse_Instructions.zip](/scripts/EXword_DY897_Muse_Instructions.zip)  の指示文を
    Muse へ渡し、生成してもらう方法で案内します。

- Brain Wiki「EX-word」: https://brain.fandom.com/ja/wiki/EX-word
  - Linux 起動はハードウェア依存が強く、類似機種でも非互換な場合があるため、
    内部名単位で確認するよう注意を呼びかけています。同ページでは ExHacked-Word の
    対象を「CH (DY890)」としています。

いずれもカシオ公式の情報ではありません。コミュニティの調査と実装に基づく
情報です。XD-SX4100 の公式仕様（microSD および microSDHC 対応、無線 LAN は
Wi-Fi 対応 IEEE802.11b/g/n 2.4GHz など）はカシオの公表情報ですが、Linux 起動に
関する部分はすべて非公式です。

DY897 に関する公開情報は、2026-12-24 の検索では見つかりませんでした。
DY897 に関する記述は、実機での診断と動作確認に基づきます。


## 1. 対象機種と内部名の確認

### 1.1 対象機種

- カシオ EX-word XD-SX4100
- 内部名（MODEL NO.）: DY897
- 確認済みの個体: DY897 Rev.B、KEY: QW、SND: USE、WLAN: SUPPORTED
  - BIOS Ver 01.00（2021/10/20 17:42）
  - OS Ver 01.00（2021/10/25 18:47）
  - APL Ver 01.00（2021/10/26 10:16）
  - DATA1 Ver 01.00（2021/10/26 10:16）

内部名が DY897 でない場合は、この手順をそのまま使わないでください。
DY890 向けの ExHacked-Word がそのまま使える機種もありますが、それは
このガイドの対象外です。

[EX-word歴代機種と、Linux化できそうな機種について](EXword_History_and_Linux_Models.md)

### 1.2 内部名の確認方法

MODEL NO. は本体の外側に表示がありません。TEST MENU で確認してください。

TEST MENU への入り方は次のとおりです。

1. 通常通り電源ボタンで電源を切ります。
2. 左キー、戻るキー、削除キーを押しながら、電源ボタンを 5 秒間押します。
   削除キーは不要な機種もあるようです。
3. Model/BIOS/OS 情報のポップアップが表示されます。
4. ポップアップが消える前に、右、右、決定を入力します。
5. ビープ音が 2 回鳴り、TEST MENU に入ります。

入らない場合は、戻るキーとページ送り上キーを押しながら電源ボタンを
5 秒間押し、以後は同じ入力をする方法もあります。

手順 3 のポップアップ、または TEST MENUの VERSION で、次の表示を確認できます。

- MODEL NO.（確認済みの個体では DY897 Rev.B）
- KEY（確認済みの個体では QW）
- SND（確認済みの個体では USE）
- WLAN（確認済みの個体では SUPPORTED）
- BIOS、OS、APL、DATA1 の各バージョンとビルド日時

MODEL NO. が DY897 であれば対象です。

あわせて、TEST MENU の項目の 16 番目に「OS UPDATE」があることを
確認してください。OS UPDATE がない場合は、この方式では起動できません。
TEST MENU の項目と注意は第 3 章を参照してください。

本体裏のリセットボタンで再起動することで辞書画面へ戻れます。

## 2. 必要なもの

- XD-SX4100 本体（DY897）
- microSD カード
  - 公式仕様では microSD および microSDHC 対応です。
  - 確認済みの構成は 32GB カードに 8GiB イメージを書き込んだものです。
    残りの領域は、後から拡張できます。
  - カードの中身は書き込みで消えますので、大切なデータが入っていないカードを
    使ってください。
- Muse
  - 完成済みイメージの配布はありません。ブートローダ、カーネル、DTB、
    SD カードイメージは、Muse 指示文一式
    [EXword_DY897_Muse_Instructions.zip](/scripts/EXword_DY897_Muse_Instructions.zip) の指示文を番号順に
    Muse へ渡して生成します。
  - 指示文の渡し方と生成物の受け取り方は、同梱の `README.md` を
    参照してください。
  - それぞれの環境でエラーが出ることはあると思いますので、各自の Muse と相談しながら進めてください。
- SD カードイメージの書き込み手段
  - Windows の場合は balenaEtcher または Rufus が使えます。
  - Muse から受け取った img ファイルを書き込んでください。
    Rufus の場合は DD イメージモードで書き込んでください。
- USB 給電ケーブル
  - 初回起動時は給電しながら行うことをおすすめします。
- Wi-Fi 環境（2.4GHz）
  - パッケージ追加や SSH に必要です。5GHz 帯には対応していません。
- パソコン（任意）
  - SSH 接続やファイル転送に使います。本体キーボードだけでも操作できますが、
    早めに SSH を使えるようにすることをおすすめします。
    元記事では、USB接続でシリアルポートからログインできるようになっていましたが、USB HOSTを有効にしているため、シリアルポートからの接続は使えなくなっています。
- 電源付き USB ハブ、USB キーボード、USB マウス（任意）
  - USB HOST を使う場合に必要です。第 13 章を参照してください。

## 3. TEST MENU の項目と注意

Linux の起動は、TEST MENU の「16. OS UPDATE」から行います。
TEST MENU への入り方と、辞書画面へ戻る方法は 1.2 を参照してください。

### 3.1 TEST MENU の項目

手元の個体では、次の項目が表示されました。

<img src="images/testmode.jpg" width="600">

1. MANUAL CHECK
2. ARM PATTERN MANUAL CHECK
3. ARM PATTERN AUTO CHECK
4. FIRST FINAL ASSY FUNC CHECK
5. SECOND FINAL ASSY FUNC CHECK
6. SECOND FINAL ASSY CURRENT CHECK
7. FFT TEST
8. WLAN AUTO TEST
9. FINISHING CHECK
10. RESET
11. TOUCH PANEL PRESET
12. LCD UNIT CHECK
13. E2 PATTERN CHECK
14. JK PATTERN CHECK
15. VERSION
16. OS UPDATE
17. WRITE CUSTOMIZE
18. CHECK CUSTOMIZE

使うのは 16. OS UPDATE だけです。特に 10. RESET、11. TOUCH PANEL PRESET、
17. WRITE CUSTOMIZE は触らないでください。本体の設定を壊す可能性があります。

## 4. SD カードイメージの書き込み

### 4.1 イメージの構成

[Muse 指示文一式](/scripts/EXword_DY897_Muse_Instructions.zip) の指示で
生成するイメージは全体 8GiB で、次の 2 パーティション構成です。
指示文の渡し方は同梱の `README.md` を参照してください。
root の初期パスワードは、03 の指示文へ自分で書いて指定します。

- 第 1 パーティション: FAT32、512MiB、ボリュームラベル `EXWORD_BOOT`
  - `UPDADN_Z.BIN`: ブートローダ
  - `ZIMAGE`: Linux カーネル
  - `EXWORD.DTB`: Device Tree（ハードウェア構成情報）
- 第 2 パーティション: ext4、約 7.5GiB、ラベル `EXWORD_ROOT`
  - Alpine Linux 3.25.1（armv7）
  - Xorg、i3wm、Mesa、フォント、ALSA など GUI 一式を事前導入済みです。

第 2 パーティションがない場合は、内蔵 BusyBox initramfs のシェルで起動します。
第 2 パーティションに Alpine の `/sbin/init` がある場合、initramfs から
自動で switch_root します。

### 4.2 書き込み手順

1. Muse 指示文一式 `EXword_DY897_Muse_Instructions.zip` を展開し、
   同梱の `README.md` の手順で指示文を番号順に Muse へ渡して、
   SD カードイメージ（`DY897_Linux_GUI_8GiB.img`）を受け取ります。
2. balenaEtcher の場合は受け取った img ファイルと microSD カードを選択して
   書き込みます。Rufus の場合は DD イメージモードで書き込みます。
3. 書き込み後、Windows がフォーマット確認を表示した場合はキャンセルして
   ください。フォーマットすると中身が消えます。
4. カードを本体へ挿入します。

### 4.3 パーティションの拡張

インストール完了後、必要であればパーティションの拡張を行ってください。（ある程度使った後で行っても良いと思います）
SD カードイメージは 8GiB です。32GB のカードへ書き込んでも、残りの領域は
未使用のままです。第 2 パーティションを拡張すると、カード全体を使えます。
手元の 32GB カードでは、拡張後にルートが約 29GB になりました。

作業前にバックアップを取ってください。`/tmp` は容量が小さいため、
ホームディレクトリへ保存します。tar の「removing leading '/'」は正常な
表示です。

```sh
tar czf /root/backup.tar.gz --exclude=/root/backup.tar.gz /root /etc/wifi.conf /etc/X11/xorg.conf.d/10-exword.conf /etc/init.d/rcS /boot/UPDADN_Z.BIN /boot/ZIMAGE /boot/EXWORD.DTB
ls -lh /root/backup.tar.gz
```

バックアップファイルは、WinSCP や scp でパソコンへコピーしておいてください。

まず、パーティションを広げます。

```sh
apk add e2fsprogs-extra parted
parted /dev/mmcblk0 print
parted /dev/mmcblk0 resizepart 2 100%
```

`parted` で確認画面が出た場合は、`Yes` と入力してください。

次にファイルシステムを広げます。マウント中の `resize2fs` は
「Resource busy」で使えません。そのため、initramfs 側でマウントしていない
状態で拡張します。

拡張ツール一式を起動用パーティションへコピーします。

```sh
cp /usr/sbin/resize2fs /boot/
cp /usr/lib/libe2p.so.2 /usr/lib/libext2fs.so.2 /usr/lib/libcom_err.so.2 /boot/
cp /lib/ld-musl-armhf.so.1 /boot/
sync
```

Alpine へ移行しないよう、一時的に `init` の名前を変えて再起動します。

```sh
mv /sbin/init /sbin/init.bak
sync
reboot
```

電子辞書へ戻りましたら、再度 Linux を起動してください。initramfs の
BusyBox シェルで止まります。そこで次を実行します。

```sh
mkdir -p /mnt/boot /mnt/root
mount -t vfat /dev/mmcblk0p1 /mnt/boot
/mnt/boot/ld-musl-armhf.so.1 --library-path /mnt/boot /mnt/boot/resize2fs /dev/mmcblk0p2
```

拡張が終わりましたら、`init` を戻して再起動します。

```sh
mount -t ext4 /dev/mmcblk0p2 /mnt/root
mv /mnt/root/sbin/init.bak /mnt/root/sbin/init
umount /mnt/root
umount /mnt/boot
sync
reboot
```

initramfs では `reboot` が効かない場合があります。その場合は `reboot -f` を
試してください。それでも戻らない場合は、本体裏のリセットボタンで再起動して
ください。

再度 Linux を起動し、次で容量を確認します。

```sh
df -h /
```

拡張後は、起動用パーティションへコピーしたツールを削除して構いません。

```sh
rm /boot/resize2fs /boot/libe2p.so.2 /boot/libext2fs.so.2 /boot/libcom_err.so.2 /boot/ld-musl-armhf.so.1
sync
```

## 5. 初回起動とログイン

1. USB 給電を接続します。
2. TEST MENU に入り、16. OS UPDATE を実行します。
3. ブートローダの表示の後、Linux が起動します。Tux ロゴとログイン画面が
   表示されます。
4. root でログインします。初期パスワードでログインし、ログイン後は
   `passwd` で必ず変更してください。

注意点は次のとおりです。

- Alpine の初期状態では root アカウントがロックされており、パスワードなしでは
  ログインできません。生成したイメージでは、03 の指示文で指定した
  初期パスワードが設定されています。
- 初期パスワードのまま使い続けないでください。SSH を有効化する前に
  変更することをおすすめします。
- ログインできない場合は第 14 章を参照してください。

起動確認として、次を実行してください。

```sh
uname -a
cat /proc/meminfo | head -3
ls /sys/class/net
```

確認済みの個体では、`uname -a` は Linux 6.12.0、armv7l を表示し、
MemTotal は 122,904 kB（メモリ 128MB）でした。ネットワークには `lo`、
`sit0`、`wlan0` が表示され、Wi-Fi モジュールが認識されています。

### 5.1 一般ユーザーの作成と移行

root のまま使うと、Mousepad などで root の警告が出ます。誤操作の防止にも
なりますので、一般ユーザーを作成します。
ただ、動作のための権限設定がいろいろ必要ですので、少し遊ぶだけなら root のまま使用するのもアリと思います。

ユーザー名は英数字が
扱いやすいです。次は `user1` の例です。

```sh
adduser user1
apk add doas
echo "permit persist user1" > /etc/doas.conf
```

root で作成したファイルは、`/root` フォルダごと移行できます。

```sh
cp -a /root/. /home/user1/
chown -R user1:user1 /home/user1
ls -la /home/user1 | head
```

移行後は、そのユーザーでログインして `startx -- vt1` を実行してください。
管理者作業は `doas` を使います。例えば、パッケージの導入は
`doas apk add パッケージ名` です。

一般ユーザーで X を起動すると、i3 のステータス表示で
「Error: status_command is not executable (exit 126)」が出る場合が
あります。原因は、`/usr/local/bin/exword-status` の権限が
`rwxrwx--x` で、一般ユーザーに読み取り権限がないことです。スクリプトは
実行権限と読み取り権限の両方が必要です。次で権限を付けてください。

```sh
doas chmod 755 /usr/local/bin/exword-status
ls -l /usr/local/bin/exword-status
```

X を再起動すると、ステータス表示が出るようになります。確認済みです。

一般ユーザーだと、音が鳴らなくなる場合があります。音声デバイスの権限と、
所属グループは次で確認できます。

```sh
ls -l /dev/snd/
id
```

対処は、ユーザーを audio グループへ追加することです。

```sh
doas addgroup user1 audio
```

ログアウトして入り直すと、音が出るようになります。

一般ユーザーでは、Shift+F5 と Shift+F6 のバックライト暗/明と、
Ctrl+Shift+p の CPU モード切替が反応しない場合があります。原因は、
`/usr/local/bin/brightness` と `/usr/local/bin/cpu-mode` の権限が
`rwxrwx---` で一般ユーザーが実行できないことと、スクリプトが
root 権限の sysfs ファイルを書くことです。

まず、スクリプトへ実行権限と読み取り権限を付けてください。

```sh
doas chmod 755 /usr/local/bin/cpu-mode /usr/local/bin/brightness
ls -l /usr/local/bin/cpu-mode /usr/local/bin/brightness
```

次に、`/etc/doas.conf` へ、パスワードなしで実行できる設定を追加して
ください。次は `user1` の例です。

```sh
echo "permit nopass user1 cmd /usr/local/bin/brightness" | doas tee -a /etc/doas.conf
echo "permit nopass user1 cmd /usr/local/bin/cpu-mode" | doas tee -a /etc/doas.conf
```

最後に、`~/.config/i3/config` の該当する `bindsym` を、`doas` 経由で
実行する形へ変更してください。

```sh
sed -i 's|exec --no-startup-id /usr/local/bin/brightness|exec --no-startup-id doas /usr/local/bin/brightness|; s|exec --no-startup-id /usr/local/bin/cpu-mode|exec --no-startup-id doas /usr/local/bin/cpu-mode|' ~/.config/i3/config
grep -n -E "brightness|cpu-mode" ~/.config/i3/config
```

その後、i3wm を再起動してください。

## 6. Wi-Fi 接続

Wi-Fi は 2.4GHz 帯のみです。接続には `wifi` コマンドを使います。

```sh
wifi scan
wifi save "SSID" "パスワード"
wifi connect "SSID" "パスワード"
wifi status
```

- `wifi scan`: 周囲の 2.4GHz アクセスポイントをスキャンします。
- `wifi save`: 接続設定を保存します。保存先は `/etc/wifi.conf` で、
  パスワードは平文で保存されます。取り扱いに注意してください。
- `wifi connect`: 接続し、リンクアップ後に自動で DHCP を実行します。
- `wifi status`: 状態と IP アドレスを表示します。
- `wifi disconnect`: 切断します。

引用符は Fn+Shift+J で入力できます。Fn と Ctrl の定義は第 9 章を参照して
ください。

保存済みアクセスポイントへ手動で接続する専用コマンドはありません。
次で接続できます。

```sh
. /etc/wifi.conf
wifi connect "$WIFI_SSID" "$WIFI_PASS"
```

起動時には、保存済み設定で自動接続します。接続できたら NTP で時刻も合います。


## 7. SSH 接続

本体キーボードでは操作しにくいため、SSH 接続をおすすめします。

本体側で次を実行します。

```sh
apk add openssh
ssh-keygen -A
sed -i 's/^#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
grep PermitRootLogin /etc/ssh/sshd_config
/usr/sbin/sshd
ip addr show wlan0
```

Windows 側では PowerShell で次を実行します。

```powershell
ssh root@<IPアドレス>
```

注意点は次のとおりです。

- root のパスワードログインを許可する設定です。自宅 LAN 内での利用を
  前提にしてください。初期パスワードは必ず変更してください。
- 次回起動時からは自動で sshd が起動する設計です。
- SSH 接続そのものは、記録では明示的に確認できていません。
  WinSCP を使ったことから接続できている可能性は高いですが、
  断定はできません。未確認として扱ってください。
- WinSCP でドットディレクトリ（隠しファイル）を表示するには Ctrl+Alt+H で
  切り替えます。恒常化はオプション、環境設定、パネルの順に開き、
  「隠しファイルを表示する」を有効にします。

## 8. GUI（Xorg と i3wm）

### 8.1 起動方法

コンソールで次を実行します。

```sh
startx -- vt1
```

`-- vt1` を付けないと、仮想コンソール切替で止まる場合があります。
必ず付けてください。

起動すると i3wm デスクトップが表示されます。ステータスバーには
CPU クロック、メモリ使用量、Wi-Fi 状態、電池、時刻などが表示されます。

### 8.2 i3wm の基本操作

辞典キー 6 個は F1 から F6 として割り当てられています。i3wm の操作は
次のとおりです。

| 操作 | 動作 |
|---|---|
| 辞典キー1〜3（F1〜F3） | ワークスペース 1〜3 へ切替 |
| Shift+辞典キー1〜3 | ウィンドウをワークスペース 1〜3 へ移動 |
| 辞典キー4（F4） | レイアウト切替（分割／タブ） |
| Shift+辞典キー4 | 全画面切替 |
| 辞典キー5（F5） | xterm 新規起動 |
| 辞典キー6（F6） | dmenu（アプリ起動メニュー） |
| Shift+辞典キー5／6 | 輝度調整 |
| Ctrl+Shift+q | ウィンドウを閉じる |
| Ctrl+Shift+e | i3wm 終了 |
| Ctrl+Shift+p | CPU モード切替（720MHz ターボとの切替、発熱注意） |

F1 から F6 はすべて i3wm が使用しています。アプリ側で F6 などをメニューに
割り当てると競合します。

ポインタはタッチパネルで操作します。カーソルを動かすと軌跡がゴミとして
残ることがあります。ソフトウェアカーソルへ切り替えても軌跡は残りました。
動作への影響は大きくないため、対応なしとしています。既知の問題として
扱ってください。

#### CPUモード切替の注意

Ctrl+Shift+pで720MHzとeco(327MHz～475MHz動的)を切り替えられますが、この時にOSが固まる現象が発生することがありました。
その場合は、toggleの下げ先を`eco`から`low`（327MHz固定）へ変更してください。

​```sh
doas sed -i 's/exec "$0" eco/exec "$0" low/' /usr/local/bin/cpu-mode
​```

固まってしまった場合は、本体裏のリセットボタンで再起動してください。

### 8.3 X11 アプリ

Xorg が動作しているため、通常の X11 アプリが使えます。Alpine には
xeyes、xclock、xcalc、xmessage、twm、xev、xprop、xwininfo、xdpyinfo、
xfontsel、xkill などがあります。

```sh
apk add xeyes xclock xcalc xmessage
xeyes &
xclock &
```
i3wmでは、ウィンドウではなく、パネルで表示されます。

## 9. キーボード対応表

まず定義です。

- 前見出しキー = Fn キー
- 履歴キー = Ctrl キー

以降は Fn+削除、Ctrl+M のような表記を使います。

Fn は純正辞書と違い、押して離すのではなく、押したまま他のキーを押します。
Fn キー自体の押下はプログラムへ渡りません。Fn 層で変換されるキーは、
ドライバが変換してから送ります。

### 9.1 特殊キー

| 本体のキー | Linux |
|---|---|
| ホームキー | Esc |
| 次見出しキー | Tab |
| 戻るキー | Alt |
| 決定キー | Enter |
| 削除キー | Backspace |
| 辞典キー（6個） | F1〜F6 |
| 矢印キー | 上下左右 |
| シフトキー | Shift |
| 履歴キー | Ctrl |
| 前見出しキー | Fn（記号・数字層） |
| 音量＋キー | - |
| 音量－キー | / |
| スペースー記号キー | Space |

キー割り当てはカーネルドライバで直接変更しています。xmodmap は使いません。

### 9.2 Fn 層

| キー | Fn | Fn+Shift |
|---|---|---|
| Q | 1 | ! |
| W | 2 | @ |
| E | 3 | # |
| R | 4 | $ |
| T | 5 | % |
| Y | 6 | ^ |
| U | 7 | & |
| I | 8 | * |
| O | 9 | ( |
| P | 0 | ) |
| A | - | _ |
| S | = | + |
| D | [ | { |
| F | ] | } |
| G | \ | \| |
| H | ; | : |
| J | ' | " |
| K | , | < |
| L | . | > |
| Z | ` | ~ |
| X | / | ? |
| 削除 | Delete | — |
| 上 | PageUp | — |
| 下 | PageDown | — |
| 左 | Home | — |
| 右 | End | — |

数字の 0 は直接入力できません。Fn+P で入力します。

Fn+C、Fn+V、Fn+B、Fn+N、Fn+M、Fn+SPACE は変換表にないため、Fn を押しても
変化せず、C、V、B、N、M、スペースとして入力されます。Fn+C/V/B/N/M/SPACE
への F7 から F12 の割り当ては入れていません。F8 から F12 は、液晶右横の
タッチキーへ割り当てています（第 9.5 節）。

覚えられないので、4mmのテプラでキーボードに記号を追加しました。
<img src="https://pbs.twimg.com/media/HadUxsQacAA3R5D?format=jpg&name=large" width="600">


### 9.3 よく使う入力

| 入力したいもの | 操作 |
|---|---|
| \| | Fn+Shift+G |
| " | Fn+Shift+J |
| ' | Fn+J |
| Tab（補完） | 次見出しキー |
| Esc | ホームキー |
| Alt | 戻るキー |
| Ctrl+C（中断） | Ctrl+C（履歴キーを押しながら C） |
| 大文字 | Shift+文字キー |
| コマンド履歴 | 上矢印キー |


### 9.4 決定キーとスペースキーの入れ替えについて

スペースを押そうとして決定キーを押してしまう場合、X 環境では xmodmap で
入れ替えられます。

```sh
apk add xmodmap
xmodmap -e "keycode 36 = space" -e "keycode 65 = Return"
```

恒常化は次のとおりです。

```sh
cat > ~/.Xmodmap <<'EOF'
keycode 36 = space
keycode 65 = Return
EOF
sed -i '/^exec i3/i xmodmap ~/.Xmodmap' ~/.xinitrc
```

注意点として、物理キーコードを直接読むアプリでは競合します。そのような
アプリでは、決定キーもスペースキーもスペースになり、Enter が入力できない
場合があります。物理キーコードを読むアプリを使う場合は、入れ替えをしない
方が無難です。戻す手順は次のとおりです。

```sh
xmodmap -e "keycode 36 = Return" -e "keycode 65 = space"
sed -i '/xmodmap/d' ~/.xinitrc
rm ~/.Xmodmap
```

### 9.5 液晶右横のタッチキー（F8〜F12）

液晶右横のタッチキー 5 個は、F8 から F12 へ割り当てています。

| タッチキー | Linux |
|---|---|
| ホーム | F8 |
| トレジム | F9 |
| 音声 | F10 |
| 戻る | F11 |
| 機能メニュー | F12 |

このタッチキーは、抵抗膜タッチパネルの右側延長部分です。元記事のドライバは
右側のアイコン帯は対象外でしたが、追加で対応しています。
各キーの raw 座標の実測値は、上から順に次のとおりです。

- ホーム: raw=(3775, 631)
- トレジム: raw=(3830, 1322)
- 音声: raw=(3772, 2100)
- 戻る: raw=(3768, 2906)
- 機能メニュー: raw=(3775, 3536)

ドライバでは、raw_x が 3600 以上のタッチをアイコン帯として扱い、raw_y の
範囲で変換します。raw_y の境界は 976、1711、2503、3221 です。通常の液晶
範囲内のタッチは従来どおり使えます。

ターミナルでタッチキーを押すと、`^[[19~` から `^[[24~` が入力されます。

## 10. タイムゾーン

日本時間にする場合は次を実行します。

```sh
apk add tzdata
cp /usr/share/zoneinfo/Asia/Tokyo /etc/localtime
echo Asia/Tokyo > /etc/timezone
date
```

## 11. Webブラウザと日本語表示

メモリ 128MB のため、Firefox や Chromium は Alpine 3.25 armv7 に
パッケージがなく、現実的ではなさそうです。軽量ブラウザを使うのがよいでしょう。

### 11.1 NetSurf

```sh
apk add netsurf font-ipaex
netsurf-gtk3
```

- `font-ipaex` は日本語表示用です。ダウンロード約 9MiB、展開後約 13MiB です。
- 実機で動作し、日本語も表示されることを確認しました。
- JavaScript 対応は限定的です。複雑な Web アプリは動きません。

### 11.2 Dillo

Dillo は NetSurf よりさらに軽量です。初期設定では日本語フォントが
指定されていないため、日本語が表示されません。次を設定してください。

```sh
apk add dillo font-ipaex
mkdir -p ~/.dillo
cat >> ~/.dillo/dillorc <<'EOF'
font_serif="IPAexMincho"
font_sans_serif="IPAexGothic"
font_cursive="IPAexGothic"
font_fantasy="IPAexGothic"
font_monospace="IPAexGothic"
EOF
LANG=ja_JP.UTF-8 dillo
```

フォント名の確認は `fc-list | grep -i ipa` です。
この設定で日本語表示が可能になったことを実機で確認しました。

### 11.3 テキストブラウザ

テキスト表示のみですが、日本語表示と表のレイアウトが比較的得意で
軽量です。

```sh
apk add w3m
w3m https://example.com
```

矢印キーで移動し、決定キーでリンクを開き、q で終了します。
他の候補として elinks（タブやブックマークなど機能が多い）、links
（軽くて速い、グラフィックモードあり）、lynx（古典的で安定、表示は素朴）
があります。JavaScript が必要なサイトはどれもほぼ動きません。
その場合は NetSurf や Dillo が向いています。


### 11.4 日本語入力とテキスト編集

日本語入力には、軽量な uim と Anthy がおすすめです。テキストエディタ
Mousepad と合わせて使用できます。

```sh
apk add uim uim-anthy mousepad font-ipaex
```

X 起動時に有効化するため、`~/.xinitrc` の `exec i3` の前に次を追加します。

```sh
export GTK_IM_MODULE=uim
export QT_IM_MODULE=uim
export XMODIFIERS=@im=uim
uim-xim &
```

追加コマンドは次のとおりです。

```sh
sed -i '/^exec i3/i export GTK_IM_MODULE=uim\nexport QT_IM_MODULE=uim\nexport XMODIFIERS=@im=uim\nuim-xim \&' ~/.xinitrc
```

既定の入力メソッドを Anthy にする設定も必要です。`~/.uim` に次を書きます。

```sh
cat > ~/.uim <<'EOF'
(define default-im-name 'anthy)
EOF
```

その後 X を再起動して `mousepad &` を起動します。Mousepad の編集画面で
Shift+Space を押すと日本語入力になります。変換は、入力後に Space で候補を選ぶ形です。

コンソールでは日本語表示と入力に制約があるため、
日本語メモには Mousepad が向いています。

背景色は、Mousepad の Edit → Preferences → View で、Color scheme を
暗いテーマに変更できます。

設定の保存には dbus と dbus-x11 が必要です。dbus がないと dconf の警告が
出続け、背景色などの設定が保存されません。

```sh
apk add dbus dbus-x11
sed -i '/^exec i3/i eval $(dbus-launch --sh-syntax)' ~/.xinitrc
```

追加後は X を再起動してください。

フォントサイズは、設定ダイアログのボタンが重なって押せない場合があります。
その場合は、ターミナルで次を実行して変更できます。数字がフォントサイズです。

```sh
gsettings set org.xfce.mousepad.preferences.view font-name 'Monospace 14'
```

Mousepad にツールバーを追加しようとすると、アイコンが読み込めずに
エラーで終了する場合があります。表示例は次のとおりです。

```text
Gtk-WARNING: Could not load a pixbuf from icon theme.
Bail out!
```

ツールバー表示には、アイコン関係のパッケージが必要です。
次を入れてください。

```sh
doas apk add adwaita-icon-theme gdk-pixbuf shared-mime-info hicolor-icon-theme librsvg
```

root以外でログインしている場合、権限が無くエラーになります。
`/usr/local/lib/libglycin_fix.so` の権限が `rwxrwx--x` で、
一般ユーザーに読み取り権限がありません。
このファイルは `~/.xinitrc` で `LD_PRELOAD` に指定されています。

対処として、次で権限を変更してください。

```sh
doas chmod 755 /usr/local/lib/libglycin_fix.so
ls -l /usr/local/lib/libglycin_fix.so
```

その後、X を再起動すると、Mousepad のツールバーが出るようになります。


## 12. 終了方法と CPU モード

### 12.1 終了方法

現在の完成形では、通常の `poweroff` と `reboot` が使えます。

- `poweroff`: 電源が切れます。電源ボタンで再び起動できます。
- `reboot`: 再起動し、通常の電子辞書画面へ戻ります。

X を使っている場合は、Ctrl+Shift+e で i3wm を終了し、コンソールへ戻ってから
終了コマンドを実行してください。xterm や SSH からでも実行できますが、
開いているアプリの未保存データは失われます。

短時間の離席では、画面だけ消す方法もあります。

```sh
brightness sleep
brightness wake
```

短時間の離席では、次のコマンドでサスペンドが使えます。電源ボタンで復帰できます。

```sh
doas sh -c 'echo mem > /sys/power/state'
```

サスペンドはメモリへ退避する方式ですので、電源は完全には切れていません。
消費電力は未確認です。長く置く場合は `poweroff` の方が確実です。

電源ボタンは SNVS の ONOFF ボタンではなく、キーボードマトリクスの 1 キー
（casio=0x80）です。元記事のドライバは、誤って電源が切れないようこのキーを
意図的に無効化していたのですが、KEY_POWER へ割り当てるようにしました。

以下の`powerkey-suspend.sh`を使って、電源ボタンを押したときにサスペンドさせることが可能です。

```sh
doas apk add evtest
chmod +x powerkey-suspend.sh
doas ./powerkey-suspend.sh &
```

起動後、電源ボタンを押すとサスペンドし、もう一度押すと復帰します。
常時使う場合は、`/usr/local/bin` へ置いて起動スクリプトへ追加してください。

```sh
doas cp powerkey-suspend.sh /usr/local/bin/
doas chmod +x /usr/local/bin/powerkey-suspend.sh
echo '/usr/local/bin/powerkey-suspend.sh &' | doas tee -a /etc/init.d/rcS
```
次回起動から自動で始まります。

### 12.2 720MHz ターボ

通常の CPU クロックは 327MHz から 475MHz です。実験的な設定で
720MHz（1.125V、HSRUN）まで上げられます。

```sh
cpu-mode turbo
cpu-mode status
cpu-mode normal
```

- `cpu-mode status` で `max=720000kHz` になれば有効です。
- i3wm では Ctrl+Shift+p でも切り替えられます。
- DTB に実験的設定が入っていないと、`cpu-mode turbo` を実行しても
  475MHz のまま変わりません。現在の DTB には設定が含まれています。
- 720MHz は電圧も上げる実験的設定です。発熱に注意してください。
  不安定な場合は `cpu-mode normal` で戻してください。
- 実機で 720MHz 表示になることを確認しました。長時間の安定性は
  未確認です。

## 13. USB HOST

USB 端子は ChipIdea USB OTG です。現在の完成形では、DTB の入れ替えで
ホストモードとデバイスモードを切り替えます。

### 13.1 接続方法

- 電源付き USB ハブ経由で接続してください。実機では、電源付きハブ経由で
  USB キーボードの入力ができることを確認しました。
- 本体から USB 機器へ VBUS 5V を供給できるかは未確認です。供給できない
  可能性が高く、電源付きハブが必須になる見込みです。
- 実機では、電源付きハブからの電源逆流と思われる再起動が
  かかったことがあります。接続時に再起動する場合は、すぐ外してください。
- PC とハブを同時に接続しないでください。
- ホストモード中は USB シリアルコンソール（ttyGS0）は使えません。
  コントローラが 1 つしかないため排他です。

### 13.2 モードの切り替え

microSD 第 1 パーティションの `EXWORD.DTB` を入れ替えて再起動します。
カーネル（`ZIMAGE`）は同じものを使えます。

- ホストモード: `dr_mode="host"` の DTB
- デバイスモード（従来）: `dr_mode="peripheral"` の DTB

普段はホストモードで使い、USB シリアルコンソールが必要なときだけ
従来版 DTB へ入れ替える運用がおすすめです。

起動中に切り替える方法（OTG モードと sysfs からの役割切替）も仕組みとしては
存在しますが、ID ピンの配線が不明なため動作するか未確認です。

デバイスモードでは、PC へデータ通信対応 USB ケーブルで接続すると、
シリアルコンソールとして使える見込みです。Windows のデバイスマネージャーで
COM ポートを確認し、Tera Term や PuTTY で 115200bps で開き、Enter を押すと
ログイン画面が出る設計です。

### 13.3 Xorg での動的追加

初期状態の Xorg 設定では、入力デバイスが本体キーボード（`event0`）と
タッチパネル（`event1`）に固定されており、USB 機器は X に入ると使えなく
なります。毎回接続するわけではないため、動的に追加される設定にします。

eudev を導入し、手動で udev を起動します。この環境は OpenRC ではなく
専用の起動スクリプトを使っているため、`setup-devd` は使えません。

```sh
apk add eudev
mkdir -p /run/udev
/sbin/udevd --daemon
udevadm trigger --action=add
udevadm settle
ps | grep udev
```

次に Xorg の自動追加を有効化します。

```sh
cp /etc/X11/xorg.conf.d/10-exword.conf /etc/X11/xorg.conf.d/10-exword.conf.bak
sed -i 's/Option "AutoAddDevices" "false"/Option "AutoAddDevices" "true"/' /etc/X11/xorg.conf.d/10-exword.conf
grep AutoAddDevices /etc/X11/xorg.conf.d/10-exword.conf
```

あわせて、udev が起動時に自動で始まるよう起動スクリプトへ追加します。

```sh
cat >> /etc/init.d/rcS <<'EOF'

# udev for Xorg USB input hotplug
if [ -x /sbin/udevd ]; then
    mkdir -p /run/udev
    /sbin/udevd --daemon 2>/dev/null || true
    udevadm trigger --action=add 2>/dev/null || true
    udevadm settle --timeout=5 2>/dev/null || true
fi
EOF
```

その後 X を再起動してください。この設定で、USB キーボードと USB マウスが
動的に使えることを実機で確認しました。

うまくいかない場合は、次で設定を元へ戻せます。

```sh
cp /etc/X11/xorg.conf.d/10-exword.conf.bak /etc/X11/xorg.conf.d/10-exword.conf
```

USB メモリの動作は、まだ確認していません。カーネルには
USB ストレージ対応が含まれていますが、未確認として扱ってください。

Bluetooth 機能はありません。無線は Wi-Fi のみで、Wi-Fi チップも
Bluetooth 非対応です。USB HOST が使えるため、USB Bluetooth アダプタを
接続して使う方法はありますが、動作は未確認です。

## 14. トラブルシューティング

### 14.1 ログインできない

- パスワードなしではログインできません。初期パスワードでログインし、
  `passwd` で変更してください。
- 入力した文字が見えないのは正常です。決定キーが Enter であることを
  確認してください。決定キーとスペースキーの入れ替えをしている場合は、
  その点も確認してください。

### 14.2 X が固まる

- `startx` だけではなく `startx -- vt1` と入力してください。
  `-- vt1` がないと仮想コンソール切替で止まる場合があります。
- 固まった場合は、まず Ctrl+C を試してください。プロンプトに戻れば
  `poweroff` できます。
- SSH 接続できれば、パソコン側からログインして `poweroff` できます。
- どちらもできない場合はリセットボタンで再起動してください。
  書き込み中である可能性が低い状態であれば、ファイルシステムが壊れる
  危険は小さいです。

### 14.3 プロンプトが `>` になる

引用符が閉じていないと、シェルプロンプトが `>` になり、コマンド入力を
受け付けない状態になります。閉じ引用符を入力するか、Ctrl+C で中断して
ください。引用符は Fn+Shift+J で入力できます。

### 14.4 カーソル軌跡が残る

既知の問題です。ソフトウェアカーソルへ切り替えても軌跡は残りました。
GPU 加速を切ると改善する可能性がありますが、描画が重くなります。
動作への影響は大きくないため、対応なしとしています。

### 14.5 Wi-Fi につながらない

- 2.4GHz 帯のアクセスポイントであることを確認してください。
- `wifi scan` で周囲のアクセスポイントが見えるか確認してください。
- SSID とパスワードの引用符が正しく入力できているか確認してください。
- `wifi status` で状態と IP アドレスを確認してください。

### 14.6 USB 機器が X で使えない

Xorg の入力デバイス固定が原因です。第 13.3 節の eudev 導入と
AutoAddDevices 有効化を行ってください。

### 14.7 USB 接続で再起動する

電源付きハブからの電源逆流の可能性があります。すぐ外してください。
ホストモード DTB で起動しているか、PC とハブを同時に接続していないかも
確認してください。

### 14.8 720MHz にならない

DTB に実験的設定が入っていないと変わりません。現在の DTB には設定が
含まれています。`cpu-mode status` で確認してください。

### 14.9 辞書に戻りたい

リセットボタンで再起動するか、`reboot` を実行してください。通常の
電子辞書画面に戻ります。Linux は TEST MENU の 16. OS UPDATE を実行した
ときだけ起動します。

## 15. 調査記録

ここからは、動作させるにあたり調査したことをまとめます。インストール
手順ではありません。背景を知りたい人向けの記録です。

### 15.1 DY890 と DY897 の関係

ExHacked-Word の作者の実機確認は XD-SX4810WE（内部名 DY890、Rev.F）です。
対象の XD-SX4100 は DY897 Rev.B で、ファームウェアは
2021 年 10 月のビルドです。

当初、そのまま進めなかった理由は次のとおりです。

良い点として、推奨方式である TEST MENU 直下の OS UPDATE は、平文
ブートローダ `UPDADN_Z.BIN`（約 7.3KB）を読み込む方式です。
ファームウェアダンプや AES 鍵抽出は不要とされています。平文ローダには
機種 ID 照合もチェックサムもありません。ヘッダのマジック文字列は
「CASIO DY3xx ADDIN MODULE FOR RELEASE ROM」という汎用のものです。
機種 ID 照合があるのは、従来方式の EXECUTE SECURE ADDIN と
`EXUPDATE.bin` の側です。ブートローダが microSD 第 1 パーティションの
FAT32 ルートから `ZIMAGE` と `EXWORD.DTB` を読み込み、Linux を起動します。

懸念点として、ExHacked-Word のブートローダ `boot.c` は、DY890 純正
ファームウェア内の固定アドレスを直接呼んでいます。

- 遅延関数: `0x60001F18`
- 液晶初期化関数: `0x60015238`
- 描画範囲設定関数: `0x6001537C`
- 液晶初期化表: `0x6015F48C`

ビルドが異なれば固定アドレスは一致しない可能性が高かったため、まず
診断用ペイロードで段階確認する方針になりました。

DY890 は NXP i.MX 7ULP、Cortex-A7 と Cortex-M4、128MiB LPDDR、
864x480 液晶、microSD、ATWINC1510 Wi-Fi などを備える構成として
解析されています。Linux 6.12 LTS と Alpine Linux armv7 を microSD から
起動し、内蔵 eMMC は Device Tree で無効化して改変しない設計だと
説明されています。液晶、物理キーボード、タッチ、Wi-Fi、USB シリアル、
オーディオ、電源監視、GPU、実験的 X11/i3wm まで実装されています。
ただし、蓋センサー、サスペンド、マイク録音など一部は実機未検証です。

### 15.2 診断用ペイロードによる段階確認

診断用ペイロード v1 から v3 で段階確認しました。

v1 は、純正ファームウェアの関数を一切呼ばない診断用ペイロードです。
遅延は自前のビジーループです。先に microSD 処理を行い、最後に液晶を
単色表示します。液晶書き込みで止まっても、microSD 側の証拠が残るように
するためです。microSD は DY890 と同じピン配置、電源 GPIO、uSDHC0
レジスタ前提です。FAT16/FAT32 ルートから `MARKER.BIN` を探し、先頭
セクタへ診断記録を書き込み、読み戻して検証します。内蔵 eMMC には
触れません。液晶は汎用 MIPI-DBI コマンド列を使いました。

画面色の意味は次のとおりでした。

- 緑: microSD 初期化、FAT 読み取り、書き込みと読み戻し検証まで成功
- 黄: microSD 初期化失敗
- 水色: FAT 読み取り失敗
- 紫: `MARKER.BIN` が見つからない
- 白: 書き込み、または読み戻し検証の失敗
- 黒のまま: ローダが実行しなかったか、途中で止まった可能性

実機では画面が黒いままでしたが、`MARKER.BIN` への記録書き込みは
成功していました。次を確認しました。

- DY897 の TEST MENU 16. OS UPDATE は、平文 `UPDADN_Z.BIN` を読み込んで
  実行します。
- ロード先と実行開始アドレスの前提は DY890 と同じです。
- microSD のピン配置、電源 GPIO、uSDHC0 レジスタ前提は DY890 と同じです。
- FAT32 マウント、ルートファイル検索、単一セクタ書き込み、読み戻し検証が
  成功しました。
- カードは SDHC として初期化されました。

残る問題は液晶経路に絞られました。

v2 は、RAM 上の純正ファームウェアを microSD へ書き出す診断用ペイロードです。
RAM `0x60000000` から 8MiB を `DUMP.BIN` へ書き出し、1MiB ごとに
`MARKER.BIN` へ進捗を記録します。内蔵 eMMC には触れません。ダンプには
純正ファームウェアのコードと表が含まれ、設定情報が含まれる可能性も
否定できないため、取り扱いには注意が必要です。

v3 は、純正液晶初期化を呼んで赤・白・青の帯を表示する診断用ペイロードです。
ExHacked-Word の `boot.c` と同じ電源投入手順で、遅延関数、液晶初期化関数、
描画範囲設定関数を呼びます。実機で赤・白・青の帯が全面に表示され、
液晶初期化も DY890 と同じ方法で動作することを確認しました。

### 15.3 RAM ダンプ解析

v2 の RAM ダンプを解析した結果、液晶まわりの配置が DY890 と
同一アドレスであることが分かりました。

- 先頭はベクタテーブルで、ダンプは有効でした。
- `CASIODICSPATCH01` が `0x60148F00` にありました。
- 「CASIO DY3xx ADDIN MODULE FOR RELEASE ROM」が `0x601490B0` に
  ありました。
- モデル名一覧として DY890、DY892、DY893、DY894、DY896、DY897、DY374 が
  `0x605DF92C` 付近にありました。
- 遅延関数は `0x60001F18` で、サンクです。`ldr pc,[pc,#-4]` で
  `0x20002090` へ跳びます。
- 液晶初期化関数は `0x60015238` で、初期化表プレイヤです。
- 描画範囲設定関数は `0x6001537C` です。
- 輝度表と思われる領域は `0x6015F474` 付近です。
- 液晶 ON 処理は `0x600158C4` 付近、液晶 OFF 処理は `0x60015D38` 付近です。
- OS UPDATE ローダは `0x6003905C`、`0x6003926C` 付近です。

初期化表は u16 エントリ列で、上位バイトがタグです。

- `0x00`: データバイト
- `0x01`: コマンドバイト
- `0x02`: 50ms 遅延
- `0x03`: 1200ms 遅延
- `0x04`: 10ms 遅延
- `0xFF`: 終端

初期化表は 186 エントリで、`0x6015F5FE` の `0xFFFF` で終わります。
先頭はコマンド `B9` にパラメータ `FF 52 98` で、Himax HX8398 系の
解錠コマンドとみられています。表中の CASET は 0 から 799、PASET は
0 から 479 です。その後、描画範囲設定で 864x480 を設定します。
初期化表アドレスへの参照はダンプ内 `0x6001681C` にありました。

v1 で画面が黒かった主因は、HX8398 系の解錠とパネル固有初期化を含む
完全な初期化表を送っていなかったことです。公開されている 1080x1920
パネル向け HX8398 初期化列は、864x480 のカシオ製パネルとはタイミングや
ガンマが合わない可能性が高く、推測で使うより実機ダンプから抽出する
方針を取りました。

最終的に、DY890 用ブートローダとカーネルが DY897 実機で動作しました。

### 15.4 液晶仕様

ExHacked-Word の文書から、DY890 では次が解析されています。DY897 でも
同じ方法で動作することを実機で確認しています。

- 液晶は FlexBus CS0 `0xB0000000` 接続のコマンドモード液晶です。
- パネルは Himax HX8398 系とされています。
- 解像度は 864x480、RGB565 です。
- D/C 切替は RGPIO1 bit16 です。PCOR `0x400F0008` で CMD、
  PSOR `0x400F0004` で DATA です。
- 液晶リセットは RGPIO1 bit19 です。LOW 10ms、HIGH 後 670ms 待機します。
- 液晶電源は RGPIO4 bit18 です。起動時は 2ms 間隔で 10 回トグル後、
  HIGH 維持します。
- バックライト電流レンジは RGPIO4 bit4 と `0x4100F044/48` bit11 です。
- 最大輝度ではコマンド `0x51 = 0xC6`、RGPIO4 bit4 を LOW、
  `0x4100F044` bit11 を HIGH にします。
- TE 入力は `0x400F00D0` bit9 です。
- パネル初期化表は純正ファームウェア内 `0x6015F48C` にあります。
  末尾で MADCTL `0x36 = 0x60` を設定し、横向き 864x480 になります。
- 純正の液晶電源 OFF 処理では、`0x51=0`、`0x28`、`0x10`、`0xB1=0x71`、
  電源ピン LOW を行うと記録されています。

### 15.5 キーボード割り当ての特定方法

キーボードドライバ `exword_mukbd.c` を確認し、Fn 層があることを
特定しました。実機では、キーを押してから `dmesg | tail -20` を実行し、
押した順番とログを照合して割り当てを確定しました。

確定した割り当ては次のとおりです。

- 前見出し: Fn（casio=0x9b）
- 次見出し: Tab（casio=0x9c、key=15）
- 音量＋: `-`（casio=0xdc、key=12）
- 音量－: `/`（casio=0xdd、key=53）
- 履歴: Ctrl（casio=0xd2、key=29）
- スペースー記号: Space（casio=0xa3、key=57）
- ホームキー: Tab（casio=0xc6）

その他の割り当ては第 9 章のとおりです。`.` キー（casio=0xd7）にあたる
物理キーは未特定です。無印キーの可能性があります。

Fn 層とホームキーの調査結果は次のとおりです。

- キーボードドライバの `fn_translate()` は、変換表にないキーについては
  元のキーコードをそのまま返します。Fn+C は C、Fn+SPACE はスペースとして
  入力されています。「未使用」というより「Fn を押しても変化しない」状態です。
- Fn キー自体は内部用の番兵コードとして扱われ、userspace へは送られて
  いません。そのため、アプリ側で Fn 単独や Fn との組み合わせを検出する
  ことはできません。
- 入力デバイスへ登録するキーコード一覧は、ドライバの probe 時に変換表から
  自動生成されます。変換表へ追加すれば、登録側の変更は不要です。
- 割り当て案として、Fn+C を F7、Fn+V を F8、Fn+B を F9、Fn+N を F10、
  Fn+M を F11、Fn+SPACE を F12 とする方法があります。i3wm は F1 から
  F6 までしか使っていないため競合しません。Shift を併用すれば
  Shift+F7 なども入力できます。
- ホームキーは casio コード `0xc6`（row 2）、次見出しキーは `0x9c`
  （row 4）で、物理的には別々のキーとして読み分けられています。
  どちらも `base_keymap` で `KEY_TAB` に割り当てられているため、
  userspace では区別できません。
- ホームキーの割り当てを `KEY_HOME` へ変更すれば分離できます。
  Fn+左キーも現在 `KEY_HOME` ですので、ホームキーと Fn+左キーが同じ
  コードになります。
- その後、ホームキーを Esc、戻るキーを Alt へ変更しました（第 9.1 節）。
  Fn+C/V/B/N/M/SPACE への F7 から F12 の割り当ては入れていません。

キー割り当てでは、実機に存在するキーと、i3wm や日本語変換など既存の
割り当てとの競合を必ず確認する必要があります。F11/F12 は本体で入力
できません。F6 は i3wm の dmenu と競合します。Ctrl+Space は日本語変換と
競合する可能性があります。

### 15.6 poweroff と reboot が固まる原因調査

当初は `poweroff`、`reboot`、`reboot -f` のいずれでも画面が固まりました。
SysRq の b 書き込みによる即時リセットでは、無事に電子辞書へ戻りました。
リセット自体は動作しており、固まるのは終了処理の側でした。

電源管理ドライバ `exword_power.c` の調査結果は次のとおりです。

- WDOG0 は `0x41025000`、PCC0 は `0x41026000`、WDOG1 は `0x403D0000`、
  PCC2 は `0x403F0000` です。
- 起動マジックは共有 SRAM `0x20007810` です。`0xca00` が通常、
  `0xca07` が TEST MENU です。
- 再起動ハンドラは SEMA42 GATE0 を保持し、起動マジックを書き、
  PCC0_WDOG0 のゲートを開け、WDOG0 をアンロックして武装し、
  MU_B_CR BIT(3) と SIM_M4 BIT(0) を立て、200ms 待つことを 5 回試みます。
  失敗した場合は A7 WDOG1 へフォールバックします。
- 電源 OFF 処理では、バックライトを消し、LCD パネルをスリープさせ、
  キーボードポーリングを止め、M4 電源ボタン復帰割り込みを復旧します。
  HSRUN からは直接 VLLS へ入れないため、A7 を 48MHz FIRC へ落とし、
  RUN へ入り、PMIC 電圧を下げます。MU コマンドで M4 へ電源 OFF を
  要求し、M4 は A7 が VLLS へ入るのを待ち、A7 PMIC 電源を切り、
  電源ボタンで LLWU0 を武装し、M4 ディープスリープへ入ります。

診断用カーネルで切り分けた結果、次の原因が分かりました。

- `poweroff` では、cpufreq_suspend と MMC 停止を通過し、USB chipidea の
  `ci_hdrc_remove_device` 開始直後で固まっていました。shutdown 時に USB の
  remove 全体を実行せず、割り込み停止とコントローラ停止だけを行う修正で、
  `busybox poweroff -f` と通常の `poweroff` の両方で電源が切れることが
  実機で確認しました。
- `reboot` では、シャットダウン処理の後に灰色画面のまま止まり、電源ボタンを
  含め何を押しても反応がなく、リセットで復帰しました。reboot 時だけ
  cpufreq の FIRC 駐機を省略し、リセット前にパネル復帰と SD 用 3.3V 電源の
  復帰を行う修正で、reboot 後に電子辞書へ戻れることを実機で
  確認しました。

診断表示を取り除いた通常版カーネルは、診断版との差分が診断表示の削除と
識別子だけですが、その通常版自体はまだ実機で確認していません。

### 15.7 USB HOST 可否調査

調査結果は次のとおりです。

- コントローラは ChipIdea USB OTG（USB0 `0x40330000`、USBPHY
  `0x40350000`）で、ホスト機能を持つデュアルロールコントローラです。
  Linux 6.12 の `ci_hdrc_imx` ドライバがそのまま使えています。
- 当初の DTB では `dr_mode = "peripheral"`、`srp-disable`、`hnp-disable`、
  `adp-disable` が指定されていました。
- 当初のカーネル設定では `USB_CHIPIDEA_UDC` と `USB_G_SERIAL` だけが
  有効で、ホスト側の `USB_EHCI_HCD`、`USB_CHIPIDEA_HOST`、HID、
  USB ストレージは有効化されていませんでした。
- DTB には VBUS 供給用のレギュレータや GPIO の記述がありません。
  VBUS については、PTB19 で「USB 給電中かどうか」を検出する入力だけが
  確認しました。
- Xorg 側には `xf86-input-evdev` が導入済みでした。
- 必要な変更は、DTB の `dr_mode = "host"` への変更と、カーネル設定への
  `USB_EHCI_HCD`、`USB_CHIPIDEA_HOST`、`USB_HID`、`HID_GENERIC` 追加です。
  USB メモリも使う場合は `USB_STORAGE`、`SCSI`、`BLK_DEV_SD` も必要です。
  カーネルの再ビルドが必要です。
- `USB_CHIPIDEA_UDC` と `USB_G_SERIAL` は残しておいて構いません。
  ただしコントローラは 1 つしかないため、ホストモード中は USB シリアル
  コンソールは使えなくなります。排他です。
- 切り替え方法は、microSD 第 1 パーティションの DTB を差し替えて再起動する
  方式が確実です。`dr_mode = "otg"` と `usb-role-switch` プロパティで
  sysfs から役割を切り替える方法もドライバ上は存在しますが、ID ピンの
  配線が不明なため、まずは固定モードの DTB 差し替えが安全です。
- 本体から VBUS 5V を供給できるかは未確認です。供給できない可能性が高く、
  その場合は電源付きハブが必須になります。実機では電源付きハブで
  再起動がかかったことがあるため、ホストモードでも同じ現象が起きる
  危険があります。
- ID ピンがコネクタまで配線されているかも未確認です。
- poweroff と reboot の修正は USB コントローラの終了処理に関係していたため、
  ホストモードでも電源 OFF と再起動の再確認が必要です。

実機では、電源付きハブ経由で USB キーボードの入力ができることと、
eudev 導入と AutoAddDevices 有効化で USB キーボードとマウスが動的に
使えることを確認しました。USB メモリ、ホストモードでの poweroff と
reboot の動作は、まだ確認していません。

### 15.8 その他の調査結果

- Bluetooth 機能はありません。無線は Wi-Fi のみです。Wi-Fi チップも
  Bluetooth 非対応です。
- 画面右側のホーム・トレジム・音声・戻る・機能メニューのタッチキーは、
  抵抗膜タッチパネルの右側延長部分でした。ドライバが右側のアイコン帯を
  意図的に除外していたためイベントが出ていませんでした。raw 座標の実測に
  より検出できることが分かり、F8 から F12 へ割り当てました（第 9.5 節）。
- 電源ボタンはキーボードマトリクスの 1 キー（casio=0x80）で、従来の
  ドライバが意図的に無効化していました。KEY_POWER へ割り当て、evtest で
  イベントが出ることを確認しました。長押しで強制電源 OFF になるかどうかは
  未確認です。長押しは避けてください。
- サスペンドは `echo mem > /sys/power/state` で入り、電源ボタンで復帰
  できることを確認しました。蓋センサーによる復帰は未確認です。
- カーソル軌跡は、ソフトウェアカーソルへ切り替えても残りました。
  GPU 加速まわりの問題と思われます。動作への影響は大きくないため、
  対応なしとしています。
- 720MHz ターボは、DTB に実験的 HSRUN 設定がないと有効化できませんでした。
  設定を追加した DTB で有効化できることを確認しました。
- メモリは 128MB、CPU は Cortex-A7 シングルコア 327MHz から 475MHz
  （実験的 720MHz）、画面は 864x480 です。Vim や nano、Python や Ruby、
  SSH、NetSurf や Dillo、軽量 X11 アプリ、SKK などは現実的です。
  Xfce、LibreOffice、Firefox、Chromium、重い Emacs 構成は難しい見込みです。

## 16. 未確認項目の一覧

次は、まだ確認していない項目です。

- USB メモリの動作
- 本体から USB 機器への VBUS 供給可否
- 蓋センサーによるサスペンド復帰
- サスペンド中の消費電力
- オーディオ再生とマイク録音の詳細

## 17. 参考

- ExHacked-Word: https://github.com/RPbeee/ExHacked-Word
- 作者記事: https://zenn.dev/rpbeee/articles/ff21403eb4a2e0
- Brain Wiki「EX-word」: https://brain.fandom.com/ja/wiki/EX-word
- バージョン変更履歴:[EXword_DY897_Changelog.md](EXword_DY897_Changelog.md)


以上です。
