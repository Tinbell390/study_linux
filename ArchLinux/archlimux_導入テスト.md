---
tags:
  - archlinux
  - archlinux/install
  - troubleshooting
aliases:
  - Arch Linux 導入テスト記録
---
> 親ノート: [[ArchLinux]] | 前の手順: [[起動ディスク作成]] | 次の手順: [[COSMIC の導入・設定記録]] / [[Arch Linux アプリケーション導入手順]]

# **2026-11-02 Arch Linux 導入テスト記録**

外付けSSDへのArch Linux手動インストール・トラブルシューティング・起動確認

## **1. 概要**

2026年11月2日に実施した、外付けSSDへのArch Linux導入テストについて、実施手順・使用コマンド・発生した問題・対応内容をまとめる。

今回のテストでは、Arch Linuxを外付けSSDに手動インストールし、別環境でも起動可能な構成を目指した。主に以下の作業を実施した。

- Arch Linuxインストール用USBの準備
    
- UEFI設定の変更（Secure Boot無効化）
    
- 外付けSSDのパーティション作成
    
- ファイルシステムのフォーマットとマウント
    
- `pacstrap` による基本システムの導入
    
- `arch-chroot` によるシステム設定
    
- ロケール・ユーザー・ネットワーク設定
    
- GRUBブートローダの導入
    
- 起動およびログイン確認
    
- パーティション作成時のエラーとログイン時の問題の解決
    

## **2. インストール環境・構成**

|項目|内容|
|---|---|
|OS|Arch Linux|
|インストール方式|手動インストール|
|インストール先|外付けSSD|
|パーティション形式|GPT|
|EFIパーティション|512 MiB|
|EFIファイルシステム|FAT32|
|ルートパーティション|残りの容量|
|ルートファイルシステム|ext4|
|ブートローダ|GRUB|
|ブート方式|UEFI|
|タイムゾーン|Asia/Tokyo|
|ホスト名|arch-ssd|
|ネットワーク管理|NetworkManager|
|ユーザー管理|wheelグループ + sudo|

注意：以下の `/dev/sda` は実験時の外付けSSDを指す。デバイス名は接続状況によって変化するため、再実施時には必ず確認する。

## **3. インストール前の準備**

### **3.1 インストール用USBの作成**

Arch Linux公式サイトからISOイメージを取得し、USBメモリへ書き込んでインストール用メディアを作成する。（詳細手順: [[起動ディスク作成]]）

USBから起動するため、UEFI設定でSecure Bootを無効化した。

### **3.2 USBからの起動**

UEFI設定を保存して再起動後、起動直後にBoot Menuを開き、USBメモリのUEFIエントリを選択する。

起動時の流れは以下のとおり。

1. UEFI設定画面でSecure Bootを無効化
    
2. 設定を保存して再起動
    
3. Boot Menuを開く
    
4. USBメモリのUEFIエントリを選択
    
5. Arch Linuxインストールメディアを起動
    
6. ライブ環境のrootプロンプトに入る
    

### **3.3 ネットワーク確認**

インストール環境からネットワーク接続を確認した。

```
ping -c 3 archlinux.org
```

ネットワーク接続が確認できた後、ストレージの確認に進んだ。

## **4. 外付けSSDの認識・調査**

### **4.1 デバイスの確認**

外付けSSDのデバイス名とファイルシステム情報を確認するため、以下のコマンドを実行した。

```
lsblk -f
```

その後、対象デバイスを `/dev/sda` として作業を進めた。

デバイスの詳細確認には、以下を使用した。

```
lsblk /dev/sda
```

### **4.2 セクタサイズと容量の確認**

パーティション作成時にアライメント関連の警告やエラーが発生したため、デバイスのセクタサイズと容量を調査した。

```
blockdev --getss --getpbsz --getsize64 /dev/sda
```

実際の出力：

```
512
512
256060514304
```

この結果から、次のことが確認できた。

|項目|値|
|---|---|
|論理セクタサイズ|512 bytes|
|物理セクタサイズ|512 bytes|
|総容量|256,060,514,304 bytes|
|容量の目安|約256 GB（約238 GiB）|

なお、`blockdev --getlbsz` を使用した際には、オプションが認識されなかった。その後、論理セクタサイズを取得する方法として `--getss` を使用することで正常に確認できた。

## **5. パーティション作成**

### **5.1 当初の構成案**

当初、`parted` を使用して以下のパーティション構成を作成する予定だった。

|パーティション|用途|サイズ|
|---|---|---|
|`/dev/sda1`|EFI System Partition|512 MiB|
|`/dev/sda2`|Linux root|残りすべて|

### **5.2** `parted` **による作成**

最初にGPT形式のパーティションテーブルを作成し、EFIパーティションを作成した。

```
parted -s /dev/sda mklabel gpt

parted -s /dev/sda mkpart ESP fat32 1MiB 513MiB

parted -s /dev/sda set 1 esp on
```

しかし、パーティション作成時に以下の警告が発生した。

```
Warning: The resulting partition is not properly aligned for best performance:
2048 ÷ 65535s != 0
```

単位表記を `MiB` に統一しても警告が解消されなかったため、セクタ単位での指定を試みた。

```
parted -s /dev/sda unit s print
```

その後、パーティション情報を消去し、GPTを再作成した。

```
wipefs -a /dev/sda
parted -s /dev/sda mklabel gpt
```

続いて、セクタ単位でEFIパーティションを作成した。

```
parted -s /dev/sda mkpart ESP fat32 2048s 1050624s
parted -s /dev/sda set 1 esp on
```

それでもパーティション作成時の問題が解消されず、別のツールを用いて作成する方針へ変更した。

## **6.** `sfdisk` **によるパーティション作成の試行**

### **6.1 EFIパーティションの作成**

`parted` での問題を回避するため、`sfdisk` を使用してパーティションを作成した。

まず、パーティション情報を消去しGPTを作成した。

```
wipefs -a /dev/sda

echo 'label: gpt' | sfdisk /dev/sda
```

次に、EFIパーティションを作成した。

```
echo 'start=2048, size=1048576, type=C12A7328-F81F-11D2-BA4B-00A0C93EC93B' \
| sfdisk --append /dev/sda
```

EFIパーティションの開始位置は2048セクタ、サイズは1,048,576セクタとした。

論理セクタサイズが512 bytesであるため、以下のようになる。

- 開始位置：2048セクタ（1 MiB）
    
- サイズ：1,048,576セクタ（512 MiB）
    
- 終了位置：1,050,623セクタ
    

### **6.2 ルートパーティションの作成**

続いて、残りの領域をLinuxファイルシステム用として確保した。

```
echo 'start=1050624, type=0FC63DAF-8483-4772-8E79-3D69D8477DE4' \
| sfdisk --append /dev/sda

partprobe /dev/sda
```

しかし、以下のエラーが発生した。

```
/dev/sda2: Failed to add #2 partition: Invalid argument
```

### **6.3** `cfdisk` **による作成**

`parted` と `sfdisk` のコマンドによる作成で問題が発生したため、対話型パーティション管理ツールの `cfdisk` を使用することにした。

```
cfdisk /dev/sda
```

操作内容：

1. GPTを選択
    
2. 空き領域からNewを選択
    
3. EFIパーティションを512 MiBで作成
    
4. EFI Systemのパーティションタイプを設定
    
5. 残りの空き領域からNewを選択
    
6. サイズを変更せず全領域をルート用に割り当て
    
7. Linux filesystemのタイプを設定
    
8. Writeを選択
    
9. `yes` と入力して書き込みを確定
    
10. Quitで終了
    

パーティションテーブルの書き込み時には以下のメッセージが表示された。

```
The partition table has been altered.
```

これはエラーではなく、パーティションテーブルが変更されたことを示すメッセージである。

### **6.4 パーティション作成結果の確認**

以下のコマンドを実行してパーティション構成を確認した。

```
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT /dev/sda
```

最終的に、以下の2つのパーティションが認識される構成とした。

|デバイス|用途|サイズ|
|---|---|---|
|`/dev/sda1`|EFI|約512 MiB|
|`/dev/sda2`|root|SSD残り容量|

## **7. ファイルシステムの作成とマウント**

### **7.1 フォーマット**

作成したパーティションを、それぞれ用途に応じてフォーマットした。

```
mkfs.fat -F 32 /dev/sda1
mkfs.ext4 -F /dev/sda2
```

- `/dev/sda1`：EFI用のFAT32
    
- `/dev/sda2`：ルート用のext4
    

### **7.2 マウント**

ルートパーティションを `/mnt` に、EFIパーティションを `/mnt/boot` にマウントした。

```
mount /dev/sda2 /mnt
mount --mkdir /dev/sda1 /mnt/boot
```

### **7.3 確認**

```
lsblk -f /dev/sda
```

このコマンドによって、以下の状態が確認できた。

- `/dev/sda1` が `vfat`
    
- `/dev/sda2` が `ext4`
    
- `/dev/sda2` が `/mnt` にマウントされている
    
- `/dev/sda1` が `/mnt/boot` にマウントされている
    

この段階でパーティション構成およびマウントに関する問題は解決した。

## **8. ベースシステムのインストール**

### **8.1 ミラーサーバの設定**

パッケージのダウンロード速度改善を目的として、日本国内のミラーサーバを選択した。

```
reflector --country Japan --latest 5 --sort rate --save /etc/pacman.d/mirrorlist
```

### **8.2 ベースシステムの導入**

以下のコマンドを使用して、Arch Linuxの基本システムと必要なツールをインストールした。

```
pacstrap -K /mnt base linux linux-firmware networkmanager sudo vim
```

導入した主なパッケージは以下のとおり。

|パッケージ|用途|
|---|---|
|`base`|基本システム|
|`linux`|Linuxカーネル|
|`linux-firmware`|各種ハードウェア向けファームウェア|
|`networkmanager`|ネットワーク管理|
|`sudo`|管理者権限の実行|
|`vim`|テキスト編集|

## **9.** `fstab` **の生成と** `arch-chroot`

### **9.1** `fstab` **の生成**

UUIDを使用したマウント設定を生成した。

```
genfstab -U /mnt >> /mnt/etc/fstab
```

内容を確認する。

```
cat /mnt/etc/fstab
```

UUIDを使用することで、デバイス名が変更された場合でも、識別子に基づいてマウントできるようにする。

### **9.2** `arch-chroot` **への移行**

インストールしたシステムの内部環境に切り替えた。

```
arch-chroot /mnt
```

これ以降のコマンドは、基本的にインストール先のArch Linux環境に対して実行した。

## **10. ロケール・タイムゾーン・ホスト名の設定**

### **10.1 タイムゾーン設定**

日本時間を使用するため、タイムゾーンを設定し、システムクロックを同期した。

```
ln -sf /usr/share/zoneinfo/Asia/Tokyo /etc/localtime
hwclock --systohc
```

- `ln -sf`：タイムゾーンファイルへのシンボリックリンクを作成
    
- `hwclock --systohc`：システム時刻をハードウェアクロックへ反映
    

### **10.2 ロケール設定**

英語および日本語のUTF-8ロケールを使用できるように設定した。

```
sed -i 's/^#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
sed -i 's/^#ja_JP.UTF-8 UTF-8/ja_JP.UTF-8 UTF-8/' /etc/locale.gen

locale-gen
```

システムの標準ロケールは英語に設定した。

```
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

英語ロケールを標準とすることで、コンソール環境での表示・操作時に文字化けや対応状況に関する問題を抑えることを意図した。

### **10.3 ホスト名の設定**

ホスト名を `arch-ssd` に設定した。

```
echo "arch-ssd" > /etc/hostname
```

## **11. ユーザー作成と権限設定**

### **11.1 rootパスワードの設定**

rootアカウントのパスワードを設定した。

```
passwd
```

コマンド実行後、設定するパスワードを2回入力した。

### **11.2 一般ユーザーの作成**

一般ユーザー `user` を作成し、`wheel` グループへ所属させた。

```
useradd -m -G wheel -s /bin/bash user
passwd user
```

各オプションの意味は以下のとおり。

|オプション|内容|
|---|---|
|`-m`|ホームディレクトリを作成|
|`-G wheel`|wheelグループへ追加|
|`-s /bin/bash`|ログインシェルをBashに設定|

### **11.3 sudoの有効化**

`visudo` を使用してsudoの設定ファイルを編集した。

```
EDITOR=vim visudo
```

以下の行を探す。

```
# %wheel ALL=(ALL:ALL) ALL
```

先頭のコメント記号 `#` を削除して、以下のように変更した。

```
%wheel ALL=(ALL:ALL) ALL
```

これによりwheelグループのユーザーがsudoを使用できるようにした。

## **12. ネットワーク設定**

再起動後もネットワーク管理ができるよう、NetworkManagerを自動起動に設定した。

```
systemctl enable NetworkManager
```

有効化状態の確認：

```
systemctl is-enabled NetworkManager
```

`enabled` と表示されれば、自動起動が設定されている。

## **13. GRUBブートローダの導入**

### **13.1 GRUB関連パッケージの導入**

GRUBとUEFI関連の管理ツールをインストールした。

```
pacman -S grub efibootmgr
```

- `grub`：ブートローダ
    
- `efibootmgr`：UEFIブートエントリ管理
    

### **13.2 外付けSSD向けGRUBのインストール**

外付けSSDを別のPCやUSBポートでも起動できるよう、UEFIの標準的なリムーバブルメディア向けブートパスにGRUBを配置する構成とした。

```
grub-install \
  --target=x86_64-efi \
  --efi-directory=/boot \
  --removable \
  --bootloader-id=GRUB
```

`--removable` を指定することで、通常のUEFIブートエントリに依存しにくい構成を意図している。なお、他のPCでの起動可否はハードウェア・UEFI設定・Secure Boot設定などにも依存する。

### **13.3 GRUB設定ファイルの生成**

GRUBの設定ファイルを生成した。

```
grub-mkconfig -o /boot/grub/grub.cfg
```

生成後、ファイルの存在を確認した。

```
ls /boot/EFI/BOOT/BOOTX64.EFI /boot/grub/grub.cfg
```

### **13.4 GRUB導入時に発生した問題**

#### **問題1：**`modinfo.sh` **が存在しない**

最初の実行時に、以下のエラーが発生した。

```
grub-install: error: /usr/lib/grub/x86_64-efi/modinfo.sh doesn't exist.
```

当初、入力コマンドやパスの誤りを疑い、正しい綴りで実行していることを確認した。

```
grub-install --target=x86_64-efi --efi-directory=/boot --removable --bootloader-id=GRUB
```

しかし、必要なファイルが存在しない場合にはGRUBパッケージ自体の問題も考えられるため、GRUBの再インストールを行う手順を採用した。

```
pacman -S --noconfirm grub efibootmgr
```

その後、GRUBのインストールと設定ファイルの生成を再実行した。

```
grub-install --target=x86_64-efi --efi-directory=/boot --removable --bootloader-id=GRUB

grub-mkconfig -o /boot/grub/grub.cfg
```

#### **問題2：**`os-prober` **に関する警告**

`grub-mkconfig` の実行時に以下の警告が表示された。

```
Warning: os-prober is not installed.
EFI BootNext entries will not be filtered against detected OSes,
so non-OS entries (e.g. firmware updaters) may appear in menu.
```

これはGRUBの設定生成そのものが失敗したことを示すものではない。

`os-prober` が導入されていないため、他のOSの検出・判定に関する機能が制限されることを示す警告である。

今回の構成では外付けSSD単体でArch Linuxを起動することが目的であったため、必須の対応とはせず、そのまま進めた。

## **14. インストール完了と再起動**

GRUBの設定生成まで完了した後、chroot環境を抜けてアンマウント・再起動した。

```
exit
umount -R /mnt
reboot
```

再起動時には、インストール用USBを取り外し、外付けSSDを起動デバイスとして選択した。

## **15. 起動後のログインとトラブル対応**

### **15.1 ログイン方法**

再起動後、以下のログインプロンプトが表示された。

```
arch-ssd login:
```

ここでは、インストール時に作成したユーザー名を入力する。

```
user
```

続いてパスワードを入力する。

ログイン成功時には、以下のようなシェルが表示される。

```
[user@arch-ssd ~]$
```

### **15.2** `Login incorrect` **の発生**

ユーザー名・パスワードを入力したところ、以下のメッセージが表示された。

```
Login incorrect
```

原因として、パスワード入力時のキーボード配列が想定と異なっている可能性を考えた。

Arch Linuxのインストールライブ環境および初期状態のコンソールでは、キーボード配列がUS配列として扱われる場合がある。JIS配列キーボードを使用している場合、記号の入力位置が刻印と異なる可能性がある。

特に、パスワードに `*` が含まれていたため、アスタリスクの入力方法を確認した。

### **15.3 US配列におけるアスタリスクの入力**

US配列では、アスタリスク `*` は以下の操作で入力する。

# **Shift + 8**

上段数字キーの 8 を Shift キーと同時に押す

JIS配列キーボードをUS配列として扱っている場合、物理キーの刻印と実際の入力文字が異なることがある。

このため、パスワードに記号を使用している場合には、配列の違いを考慮して入力する必要がある。

## **16. キーボード配列の変更**

ログイン時の問題を踏まえ、コンソールのキーボード配列を日本語配列に変更する方法を確認した。

ログイン後、以下のコマンドで変更する方針とした。

```
sudo localectl set-keymap jp106
```

設定状態の確認：

```
localectl status
```

`VC Keymap` に `jp106` が設定されていることを確認する。

この設定はログイン後に実行する必要があるため、ログイン自体ができない場合はインストール用USBから起動し、chroot環境でパスワードを再設定する必要がある。

## **17. ログインできない場合のパスワード再設定**

ログインに失敗した場合の復旧方法として、インストール用USBから起動し、外付けSSDを再マウントしてパスワードを再設定する手順を確認した。

### **17.1 外付けSSDのマウント**

ライブ環境で以下を実行する。

```
mount /dev/sda2 /mnt
mount --mkdir /dev/sda1 /mnt/boot
```

### **17.2 chrootへの移行**

```
arch-chroot /mnt
```

### **17.3 パスワードの再設定**

rootと一般ユーザーのパスワードをそれぞれ再設定する。

```
passwd root
passwd user
```

パスワード入力時の配列差異を切り分けるため、必要に応じて記号を含まない英数字のパスワードで試す。

ユーザーの存在確認：

```
id user
```

ユーザーが存在しない場合に作成するコマンド：

```
useradd -m -G wheel -s /bin/bash user
passwd user
```

再設定後、chrootを抜けてアンマウントし、再起動する。

```
exit
umount -R /mnt
reboot
```

# **18. 使用コマンド一覧**

今回の導入テストで使用したコマンドおよび検討・トラブル対応時に使用したコマンドを用途別に整理する。

## **18.1 ストレージ調査**

|コマンド|用途|
|---|---|
|`lsblk -f`|ディスク・パーティション・ファイルシステムの確認|
|`lsblk /dev/sda`|対象ディスクの構成確認|
|`lsblk -o NAME,SIZE,TYPE,MOUNTPOINT /dev/sda`|サイズ・種類・マウント状態の確認|
|`lsblk -o NAME,SIZE,PHY-SEC,LOG-SEC,MODEL /dev/sda`|セクタサイズ・モデルの確認|
|`blockdev --getss --getpbsz --getsize64 /dev/sda`|論理・物理セクタサイズと容量の確認|
|`parted -s /dev/sda print`|パーティションテーブルの確認|
|`parted -s /dev/sda unit s print`|セクタ単位でのパーティション情報の確認|
|`sfdisk -l /dev/sda`|パーティション情報の確認|
|`sfdisk -uS -l /dev/sda`|セクタ単位でのパーティション一覧表示|
|`ls -l /dev/sda*`|デバイスノードの確認|

## **18.2 パーティション操作**

|コマンド|用途|
|---|---|
|`wipefs -a /dev/sda`|ディスク上のファイルシステム署名の消去|
|`parted -s /dev/sda mklabel gpt`|GPTパーティションテーブルの作成|
|`parted -s /dev/sda mkpart ...`|パーティションの作成|
|`parted -s /dev/sda set 1 esp on`|EFIパーティションフラグの設定|
|`sfdisk /dev/sda`|パーティションテーブルの作成・編集|
|`sfdisk --append /dev/sda`|既存パーティションテーブルへの追加|
|`partprobe /dev/sda`|カーネルにパーティションテーブルの再読み込みを促す|
|`cfdisk /dev/sda`|対話型パーティション管理|

## **18.3 フォーマット・マウント**

|コマンド|用途|
|---|---|
|`mkfs.fat -F 32 /dev/sda1`|EFIパーティションをFAT32でフォーマット|
|`mkfs.ext4 -F /dev/sda2`|ルートパーティションをext4でフォーマット|
|`mount /dev/sda2 /mnt`|rootパーティションのマウント|
|`mount --mkdir /dev/sda1 /mnt/boot`|EFIパーティションのマウント|
|`umount -R /mnt`|マウント階層を再帰的にアンマウント|

## **18.4 Arch Linuxインストール**

|コマンド|用途|
|---|---|
|`ping -c 3 archlinux.org`|ネットワーク接続確認|
|`reflector --country Japan --latest 5 --sort rate --save /etc/pacman.d/mirrorlist`|ミラーサーバの選定|
|`pacstrap -K /mnt base linux linux-firmware networkmanager sudo vim`|基本システムのインストール|
|`genfstab -U /mnt >> /mnt/etc/fstab`|UUIDベースのfstab生成|
|`cat /mnt/etc/fstab`|fstabの内容確認|
|`arch-chroot /mnt`|インストール先環境への移行|

## **18.5 システム設定**

|コマンド|用途|
|---|---|
|`ln -sf ... /etc/localtime`|タイムゾーン設定|
|`hwclock --systohc`|ハードウェアクロックの設定|
|`sed -i ... /etc/locale.gen`|ロケール設定の有効化|
|`locale-gen`|ロケールの生成|
|`echo ... > /etc/locale.conf`|標準ロケールの設定|
|`echo ... > /etc/hostname`|ホスト名設定|
|`passwd`|rootパスワード設定|
|`useradd -m -G wheel -s /bin/bash user`|一般ユーザー作成|
|`passwd user`|一般ユーザーのパスワード設定|
|`EDITOR=vim visudo`|sudo権限の設定|
|`systemctl enable NetworkManager`|NetworkManagerの自動起動設定|
|`systemctl is-enabled NetworkManager`|サービス有効状態の確認|

## **18.6 GRUB関連**

| コマンド | 用途 |  
|---|---|  
| `pacman -S grub efibootmgr` | GRUB・UEFI管理ツールの導入 |  
| `grub-install --target=x86_64-efi --efi-directory=/boot --removable --bootloader-id=GRUB` | UEFI用GRUBのインストール |  
| `grub-mkconfig -o /boot/grub/grub.cfg` | GRUB設定ファイルの生成 |  
| `grep -E "menuentry|submenu" /boot/grub/grub.cfg` | 起動エントリの確認 |  
| `ls /boot/EFI/BOOT/BOOTX64.EFI /boot/grub/grub.cfg` | ブートファイルの確認 |  
| `pacman -S --noconfirm grub efibootmgr` | GRUB関連パッケージの再インストール |

## **18.7 ログイン・復旧**

|コマンド|用途|
|---|---|
|`whoami`|現在のユーザー確認|
|`nmcli device status`|ネットワークデバイス状態の確認|
|`id user`|ユーザー・グループ情報の確認|
|`localectl set-keymap jp106`|コンソールキーマップ設定|
|`localectl status`|ロケール・キーマップ設定の確認|
|`exit`|chroot環境から退出|
|`reboot`|システム再起動|

# **19. 発生した問題と対応の総括**

## **トラブル対応一覧**

今回の導入テストで遭遇した主要な問題

|No.|発生した問題|原因・考察|対応|
|---|---|---|---|
|1|`parted` のアライメント警告|セクタ境界・アライメント計算の不整合が疑われた|単位をMiBに統一、セクタ指定を試行|
|2|`parted` の警告が解消しない|ツールのアライメント計算またはデバイス側の報告情報が影響している可能性|`sfdisk`・`cfdisk` に切り替え|
|3|`/dev/sda1` 作成時の `Invalid argument`|パーティション情報・セクタ指定などに問題があった可能性|パーティション作成方式を変更|
|4|`/dev/sda2` 作成時の `Invalid argument`|追加時の指定・パーティション境界・状態の不整合などが疑われた|`cfdisk` による対話型作成|
|5|`blockdev --getlbsz` が認識されない|使用したオプションが環境で受け付けられなかった|`--getss` を利用して論理セクタサイズを確認|
|6|GRUBの `modinfo.sh` が見つからない|GRUB関連ファイルの欠損・パッケージ状態の問題が疑われた|GRUBパッケージの再導入|
|7|`os-prober` 未導入の警告|他OSの検出機能が未導入|Arch Linux単体利用のため、そのまま進行|
|8|`Login incorrect`|パスワード誤入力、キーボード配列の差異などが疑われた|US配列での記号入力を確認、パスワード再設定手順を検討|

# **20. 今回のテストで得られた知見**

### **20.1 パーティション操作は単一ツールに依存しない**

今回、`parted` によるパーティション作成でアライメント警告が発生し、さらに `sfdisk` でパーティション追加時のエラーが発生した。

その結果、パーティション操作には複数の方法が存在し、状況に応じて使い分けることが重要であると確認できた。

特に、今回のようにパーティション作成時にエラーが発生した場合には、無理に同じ操作を繰り返すのではなく、現在のパーティション状態を確認してから別のツールへ切り替えることが有効である。

### **20.2 ストレージの物理情報を確認する重要性**

パーティション作成時の問題に対して、デバイスの容量や論理・物理セクタサイズを確認した。

今回のSSDは512 bytesの論理・物理セクタサイズであることを確認できたため、少なくともセクタサイズを把握せずに作業を進める状況は回避できた。

ストレージ操作では、デバイス名だけでなく容量・セクタサイズ・既存パーティション状態などを総合的に確認する必要がある。

### **20.3 Arch Linuxの手動インストールでは各工程の理解が重要**

Arch Linuxの手動インストールでは、パーティション作成・フォーマット・マウント・パッケージ導入・システム設定・ブートローダ導入を個別に実行する。

そのため、インストール作業を単に手順として実行するだけでなく、それぞれのコマンドがどの領域に対して何を変更しているか理解することが重要である。

### **20.4 ブートローダは外付け環境を考慮して設定する必要がある**

今回、外付けSSDからの起動を目的としてGRUBを導入し、`--removable` オプションを使用した。

これにより、特定のPCのUEFIブートエントリだけに依存しない構成を意図した。ただし、実際に複数のPCで起動できるかは別途検証が必要である。

### **20.5 キーボード配列は初期設定時の重要な要素である**

インストール直後のログインで `Login incorrect` が発生したことから、パスワード自体が正しい場合でも、キーボード配列の違いによって正しく入力できない可能性があることを認識した。

特に、記号を含むパスワードを使用する場合には、US配列・JIS配列の違いを考慮する必要がある。

# **21. 今後やること**

- デスクトップ環境として[[COSMIC の導入・設定記録|COSMIC]]を導入する
- 日本語入力としてFcitx5とMozcを導入する（→ [[Arch Linux アプリケーション導入手順]]）
- ブラウザにchromeを導入する（→ [[Arch Linux アプリケーション導入手順]]）

| PC   | GPU                            | GPUベンダー |
| ---- | ------------------------------ | ------- |
| PC 1 | Radeon 780M（Ryzen 7 8700G内蔵）   | AMD     |
| PC 2 | UHD Graphics 730（Alder Lake内蔵） | Intel   |