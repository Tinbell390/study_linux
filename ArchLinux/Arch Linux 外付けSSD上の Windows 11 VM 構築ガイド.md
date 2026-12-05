# Arch Linux 外付けSSD上の Windows 11 VM 構築ガイド

*KVM/QEMU + libvirt + virt-manager ／ 構築日 2026-12-03 ／ ChatGPTとの作業ログ(memo.txt)を再構成*

## はじめに

本書は、Arch Linux上にWindows 11の仮想マシン(VM名: `VM_win11`)を構築した際の作業ログを、後から再現・参照できるよう「手順」と「障害対応」の形に整理したものである。ログ中の試行錯誤は省き、**最終的に動いた構成**と**ハマった点の原因・対処**を中心に記す。

結果として、Secure Boot・TPM 2.0 を満たしたWindows 11が起動し、NAT経由でインターネットに接続できた。一方、**CPU使用率が常時100%になる問題**と**ディスク性能の逼迫**は経過観察中である(第9章)。

## クイックスタート: 仮想マシン起動までの手順

最短ルートの要約。詳細と障害対応は各章を参照。

1. **仮想化の確認・パッケージ導入・サービス有効化**(第2章)

   ```bash
   LC_ALL=C lscpu | grep Virtualization              # VT-x / AMD-V
   sudo modprobe kvm && sudo modprobe kvm_intel      # AMDは kvm_amd
   sudo pacman -Syu
   sudo pacman -S qemu-desktop libvirt virt-manager edk2-ovmf swtpm dnsmasq virt-firmware
   sudo systemctl enable --now virtqemud.socket virtnetworkd.socket virtlogd.socket virtstoraged.socket
   sudo usermod -aG libvirt $USER                    # 実行後、再ログイン
   sudo virsh net-start default && sudo virsh net-autostart default
   ```
2. **ISOを配置**(3.1): `sudo cp ~/ダウンロード/Windows11_*.iso /var/lib/libvirt/images/`
3. **virt-managerでVMを作成**(第4章): 8192MiB・4CPU・80GiB qcow2(`default` プール)。「インストール前に設定をカスタマイズする」にチェックし、Q35、UEFI x86\_64 secboot、TPM(CRB・疑似・2.0)、CPU `Haswell-noTSX`、ディスク SATA、NIC `default`(NAT)を設定して完了。
4. **Secure Boot用NVRAMを作成して差し替え**(5.2):

   ```bash
   virt-fw-vars --input /usr/share/edk2/x64/OVMF_VARS.4m.fd \
     --output /tmp/VM_win11_SECURE_VARS.fd --enroll-microsoft --secure-boot
   sudo install -o libvirt-qemu -g libvirt-qemu -m 600 /tmp/VM_win11_SECURE_VARS.fd \
     /var/lib/libvirt/qemu/nvram/VM_win11_SECURE_VARS.fd
   sudo EDITOR=/usr/bin/vim virsh -c qemu:///system edit VM_win11   # nvram を上記に、起動順を cdrom → hd に
   ```
5. **起動してインストール**(第6章): `sudo virsh start VM_win11`。Boot Managerで止まったら一度シャットオフして再起動する。
6. **ネットワークが通らない場合**(第7章): Dockerを使っているなら `DOCKER-USER` に許可ルールを追加し、systemdサービスで永続化する。

**2回目以降の起動**:

```bash
sudo virsh net-list --all                           # default が実行中・自動起動か
systemctl status libvirt-docker-firewall.service    # active (exited) か
sudo virsh start VM_win11                           # 起動後、virt-managerで画面を開く
```

## 第1章 環境と設計方針

### 1.1 環境

| 項目 | 内容 |
| --- | --- |
| ホストOS | Arch Linux(COSMIC DE)。外付けM.2 NVMe SSD(USB接続、約238.5GiB)に導入 |
| パーティション | `sda1` EFI 512MB(vfat, `/boot`) / `sda2` ext4 約234GB(`/`)。内蔵 `nvme0n1` は作業対象外 |
| 使用PC | 研究室: Core i5-13400 / RAM 16GB(本構築を実施)、自宅: Ryzen 7 8700G / RAM 32GB(未検証) |
| 主なバージョン | libvirt 12.10.0 / QEMU 11.1.3 / edk2-ovmf 202608-1 / virt-firmware 26.10-2 |
| ゲスト | Windows 11(`Windows11_Client_x64_ja-jp_26300_9457.iso`、Microsoft公式サイトから取得) |
| 用途 | MS Office、BOOTH配布のWindows向け2Dゲーム |
| 併用 | Docker(今後も使用) |

### 1.2 設計判断

- **KVMを採用**(VirtualBoxは使わない)。
- **CPUモデルを固定**: IntelとAMDの両PCで同じVMを使うため `host-passthrough` を避け、名前付きモデル `Haswell-noTSX` を指定した。当初候補の `x86-64-v2` は、この環境の `virsh cpu-models x86_64` の一覧に出なかった。
- **TPMはエミュレータ(swtpm)**: パススルーはホストの物理TPMに依存するため、複数PC共用には不向き。
- **初期は互換性優先**: ディスクはSATA、NICは e1000e、ビデオは QXL + SPICE。VirtIOは後から導入する方針。
- **リソース**: 最少メモリのPC(16GB)に合わせ、4vCPU / 8GB / 80GiB(qcow2・可変容量)。
- **ストレージ**: パーティションは変更せず、ルート `/` 配下にVMデータを置く。

### 1.3 最終的なVM構成

| 項目 | 設定 |
| --- | --- |
| チップセット / マシンタイプ | Q35 / `pc-q35-11.1` |
| CPU | 4 vCPU、カスタム `Haswell-noTSX` |
| メモリ | 8192 MiB |
| ディスク | 80GiB qcow2、SATA |
| ファームウェア | OVMF `OVMF_CODE.secboot.4m.fd`(Secure Boot有効) + 鍵登録済みNVRAM |
| TPM | CRB、エミュレータ、2.0 |
| ネットワーク | libvirt `default`(NAT)、e1000e |
| ディスプレイ | SPICE、QXL |

## 第2章 ホストの準備

### 2.1 仮想化機能の確認

```bash
lscpu | grep -E 'Virtualization|仮想化'   # 日本語ロケールでは 'Virtualization' だけだと何も出ない
grep -E -m1 'vmx|svm' /proc/cpuinfo        # Intel: vmx / AMD: svm
sudo modprobe kvm
sudo modprobe kvm_intel                    # AMDは kvm_amd
lsmod | grep kvm
ls -l /dev/kvm
```

実機では `lscpu | grep -E 'Vendor ID|Virtualization|Model name'` が空になったが、原因はロケールが日本語で項目名が `ベンダー ID` / `仮想化` と表示されていたこと。`LC_ALL=C lscpu` でも確認できる。

### 2.2 パッケージ

```bash
sudo pacman -Syu
sudo pacman -S qemu-desktop libvirt virt-manager edk2-ovmf swtpm dnsmasq
```

| パッケージ | 役割 |
| --- | --- |
| qemu-desktop | VMの実行 |
| libvirt / virt-manager | VM管理 / GUI |
| edk2-ovmf | 仮想マシン用UEFI |
| swtpm | 仮想TPM 2.0 |
| dnsmasq | 仮想ネットワークのDHCP・DNS |

### 2.3 libvirtサービス(モジュラー構成)

```bash
sudo systemctl enable --now virtqemud.socket virtnetworkd.socket virtlogd.socket virtstoraged.socket
```

> **注意**: 当初 `virtstoraged.socket` を有効化し忘れ、第3章でISOの検証に失敗した。**ストレージ用ソケットも必須**。

### 2.4 ユーザー権限

```bash
sudo usermod -aG libvirt $USER
```

反映にはログアウト・再ログインが必要(直後の `groups` には `libvirt` が出ない)。

### 2.5 仮想ネットワーク `default`

```bash
virsh -c qemu:///system net-list --all     # 初期状態は「停止状態・自動起動なし」
sudo virsh net-start default
sudo virsh net-autostart default
```

> **接続先の違い**: `sudo` なしの `virsh` は `qemu:///session`、`sudo virsh` は `qemu:///system`(`virsh uri` で確認)。VMは system 側にあるため、`virsh -c qemu:///system ...` か `sudo virsh ...` を使う。

## 第3章 ISOとストレージの準備

### 3.1 ISOの配置

ISOは `~/ダウンロード/` に保存したが、virt-managerで次のエラーになった。

> エミュレータはパスを検索する権限を持っていません

原因はホームディレクトリの権限が `drwx------`(700)で、QEMU側のプロセスが到達できないこと。ホーム全体の権限を緩めず、libvirt標準のイメージ置き場へコピーして解決した。

```bash
sudo cp ~/ダウンロード/Windows11_Client_x64_ja-jp_26300_9457.iso /var/lib/libvirt/images/
sudo chown root:root /var/lib/libvirt/images/Windows11_*.iso
sudo chmod 644 /var/lib/libvirt/images/Windows11_*.iso
```

### 3.2 仮想ディスクの作成

ウィザードの「カスタムストレージ」でディレクトリ(`~/VirtualMachines/Windows11/`)を指定すると、`qemu-img` がそれをバッキングファイルと解釈して失敗する(`Could not open backing image`)。**バッキングストアは空欄**にし、`default` プールに作成する。

| 項目 | 設定 |
| --- | --- |
| プール | default(`/var/lib/libvirt/images/`) |
| 名前 / 容量 / 形式 | `windows11.qcow2` / 80GiB / qcow2 |

結果として、VMのデータはすべて `/var/lib/libvirt/` 配下(=外付けSSDの `/` 上)にある。`~/VirtualMachines/Windows11/` は空のまま未使用。

## 第4章 virt-managerでのVM作成

1. 接続先が `QEMU/KVM` であることを確認(一覧が空なのは正常)。
2. 「ローカルのインストールメディア」→ ISOを指定。OSが自動認識されなければ **Microsoft Windows 11** を手動選択。
3. メモリ 8192 MiB、CPU 4。
4. ストレージは第3章の `windows11.qcow2`(80GiB)。
5. 最後の画面で **「インストール前に設定をカスタマイズする」にチェック**して完了。
6. 設定画面で以下を確認・変更する。

| 項目 | 設定 |
| --- | --- |
| Chipset | Q35 |
| Firmware | UEFI x86\_64(**secboot付き**を選択) |
| TPM | モデル CRB、種類 **疑似**(エミュレータ)、バージョン 2.0(初期表示は `TPM vNone`) |
| CPU | `host-passthrough` をやめ、カスタムで `Haswell-noTSX` |
| ディスク / NIC | SATA / ネットワークソース `default`(NAT) |

## 第5章 UEFI・Secure Boot・TPMの設定

### 5.1 問題の構造

Archの `edk2-ovmf` には Secure Boot対応のコード(`OVMF_CODE.secboot.4m.fd`)が含まれるが、**鍵は登録されていない**(NVRAMテンプレート `OVMF_VARS.4m.fd` は空)。そのため次の2つの失敗が起きた。

- secboot版のままではISOから起動できず、Boot Managerに戻り続けた(Secure Bootは Disabled のまま)。
- 通常版 `OVMF_CODE.4m.fd` に切り替えると起動はできたが、Windowsセットアップが「Secure Boot非対応」で要件エラーになった。

**解決策**: `virt-fw-vars` でMicrosoft鍵を登録したNVRAMを自作し、secboot版ファームウェアと組み合わせる。

### 5.2 手順

VMをシャットオフした状態で行う(`sudo virsh domstate VM_win11`)。

```bash
sudo pacman -S virt-firmware

# 1. 鍵登録済みNVRAMを /tmp に生成
virt-fw-vars \
  --input /usr/share/edk2/x64/OVMF_VARS.4m.fd \
  --output /tmp/VM_win11_SECURE_VARS.fd \
  --enroll-microsoft --secure-boot

# 2. 内容確認(PK / KEK / db / dbx があり SecureBootEnable が ON)
virt-fw-vars --input /tmp/VM_win11_SECURE_VARS.fd --print

# 3. 既存NVRAMをバックアップし、新NVRAMを配置
sudo cp -a /var/lib/libvirt/qemu/nvram/VM_win11_VARS.fd /var/lib/libvirt/qemu/nvram/VM_win11_VARS.fd.bak
sudo install -o libvirt-qemu -g libvirt-qemu -m 600 \
  /tmp/VM_win11_SECURE_VARS.fd /var/lib/libvirt/qemu/nvram/VM_win11_SECURE_VARS.fd
```

続いてXMLを編集する。Arch環境には `vi` が無いため、エディタを明示する。

```bash
sudo EDITOR=/usr/bin/vim virsh -c qemu:///system edit VM_win11
```

### 5.3 動作したXML(`<os>` 部分)

```xml
<os firmware='efi'>
  <type arch='x86_64' machine='pc-q35-11.1'>hvm</type>
  <firmware>
    <feature enabled='no' name='enrolled-keys'/>
    <feature enabled='yes' name='secure-boot'/>
  </firmware>
  <loader readonly='yes' secure='yes' type='pflash' format='raw'>/usr/share/edk2/x64/OVMF_CODE.secboot.4m.fd</loader>
  <nvram template='/usr/share/edk2/x64/OVMF_VARS.4m.fd' templateFormat='raw' format='raw'>/var/lib/libvirt/qemu/nvram/VM_win11_SECURE_VARS.fd</nvram>
  <boot dev='cdrom'/>
  <boot dev='hd'/>
</os>
```

要点は次の3つ。

- `loader` が `OVMF_CODE.secboot.4m.fd`(`secure='yes'`)であること。
- `nvram` が鍵登録済みの `VM_win11_SECURE_VARS.fd` を指していること。
- 起動順に `cdrom` を先頭で含めること(初期値は `hd` のみで、インストーラが起動しない)。

> **`firmware='efi'` と `<firmware>` ブロックは消さなくてよい。** `virsh define` するとlibvirtが保存時に再生成する。ログでは「消そうとして何度も反映されない」状況に時間を使ったが、実際には `loader` と `nvram` が正しければそのまま動作した。

### 5.4 補足

- `virsh domcapabilities` は **マシンタイプを指定しないと** secureBoot が `no` と表示される。確認時は `--virttype kvm --arch x86_64 --machine pc-q35-11.1` を付ける。
- 設定変更後の最初の起動で `Please select boot device` から進めなかったが、**一度シャットオフして起動し直す**とセットアップ画面に進めた(原因は未特定)。
- セットアップ画面が要件エラーなく進めば、Secure BootとTPM 2.0の判定は通過している。判定に迷う場合は、セットアップ中に Shift + F10 でコマンドプロンプトを開き `reg query HKLM\SYSTEM\CurrentControlSet\Control\SecureBoot\State /v UEFISecureBootEnabled` が `0x1` か確認する。

## 第6章 Windows 11のインストール

1. 起動順が `cdrom` 優先なら、仮想DVDからセットアップが起動する。言語・キーボードを選び「今すぐインストール」へ。
2. エディション選択後に「Secure Bootをサポートしていない」と出る場合は、第5章のファームウェア設定が未完了。
3. インストール先は、仮想ディスクの**約80GBの未割り当て領域**(ドライブ 0)を選ぶ。これは `windows11.qcow2` の内部であり、ホストの物理ディスクではない。
4. 完了後、ネットワーク接続画面で止まる場合は第7章へ。(ログでは `OOBE\BYPASSNRO` による回避も案内されたが、今回は使わずネットワークを直した。)

## 第7章 ネットワーク: Dockerとlibvirt(NAT)の共存

### 7.1 症状

Windows側では次のとおり、**ゲートウェイとDNSまでは正常、外部だけ不通**だった。

| 確認 | 結果 |
| --- | --- |
| `ipconfig /all` | IP `192.168.122.91`、GW/DNS/DHCP `192.168.122.1`(正常) |
| `ping 192.168.122.1` | 成功 |
| `nslookup www.microsoft.com` | 成功 |
| `ping 8.8.8.8` / `curl -I https://www.microsoft.com` | タイムアウト |

ホスト側は `curl` 成功、`net.ipv4.ip_forward = 1`、`default` ネットワークも起動中で、ホスト自体には問題がなかった。

### 7.2 原因

Dockerが `FORWARD` チェーンの既定ポリシーを `DROP` にしており、転送パケットは `DOCKER-USER` → `DOCKER-FORWARD` を通る。libvirtのNAT設定(nftablesの `libvirt_network` テーブル)は別に存在するが、VMからの転送がDocker側で破棄されていた。

```bash
sudo iptables -S FORWARD
# -P FORWARD DROP
# -A FORWARD -j DOCKER-USER
# -A FORWARD -j DOCKER-FORWARD
```

### 7.3 一時対処(再起動で消える)

Dockerのルールには触れず、`DOCKER-USER` にlibvirt用の許可ルールを2つ追加する。外部IFは `ip route get 8.8.8.8` で確認(今回は `wlp2s0`)。

```bash
sudo iptables -I DOCKER-USER 1 -i virbr0 -o wlp2s0 -s 192.168.122.0/24 -j ACCEPT
sudo iptables -I DOCKER-USER 2 -i wlp2s0 -o virbr0 -d 192.168.122.0/24 \
  -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

この直後、Windowsから `curl -I https://www.microsoft.com` が `200 OK` を返した。

### 7.4 永続化(systemd oneshot)

外付けSSDを複数PCで使うため、外部IF名は固定せず**デフォルトルートから起動時に検出**する。

`/usr/local/sbin/libvirt-docker-firewall`(権限 755):

```bash
#!/bin/bash
set -euo pipefail

BRIDGE="virbr0"
SUBNET="192.168.122.0/24"
WAN_IF=$(ip -4 route show default | awk 'NR==1 {print $5}')

if [[ -z "$WAN_IF" ]]; then
    echo "外部インターフェースを検出できません"; exit 1
fi
if ! ip link show "$BRIDGE" >/dev/null 2>&1; then
    echo "$BRIDGE が存在しません"; exit 1
fi
iptables -nL DOCKER-USER >/dev/null

# 重複を避けつつ登録
iptables -C DOCKER-USER -i "$BRIDGE" -o "$WAN_IF" -s "$SUBNET" -j ACCEPT 2>/dev/null ||
iptables -I DOCKER-USER 1 -i "$BRIDGE" -o "$WAN_IF" -s "$SUBNET" -j ACCEPT

iptables -C DOCKER-USER -i "$WAN_IF" -o "$BRIDGE" -d "$SUBNET" \
    -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT 2>/dev/null ||
iptables -I DOCKER-USER 2 -i "$WAN_IF" -o "$BRIDGE" -d "$SUBNET" \
    -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

echo "libvirt firewall rules configured: $BRIDGE -> $WAN_IF"
```

`/etc/systemd/system/libvirt-docker-firewall.service`:

```ini
[Unit]
Description=Allow libvirt VM forwarding through Docker firewall
Requires=docker.service
After=docker.service NetworkManager.service
Wants=NetworkManager.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/libvirt-docker-firewall
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo chmod 755 /usr/local/sbin/libvirt-docker-firewall
sudo systemctl daemon-reload
sudo systemctl enable --now libvirt-docker-firewall.service
systemctl status libvirt-docker-firewall.service   # active (exited) なら正常
sudo iptables -S DOCKER-USER                       # 許可ルールが2つ、重複なし
```

> **落とし穴**: 初回は `status=203/EXEC` / `Exec format error` で失敗した。原因はスクリプトの**先頭に空行**があり、`#!/bin/bash` が1行目でなかったこと。`sudo xxd -l 16 <ファイル>` の先頭が `23 21`(`#!`)で始まることを確認する。

### 7.5 通信経路と制約

```text
Windows 11 VM (192.168.122.91)
   │ 仮想NIC (e1000e)
virbr0 (192.168.122.1) ── libvirt NAT
   │
DOCKER-USER ── 許可ルール(本章で追加)
   │
wlp2s0 (192.168.11.42) ── ルーター ── Internet
```

- 起動時にネットワークが未確立、またはデフォルトルートが複数あると、意図したIFを選べない可能性がある。
- `virbr0` が存在しないとスクリプトは失敗する(`default` ネットワークの起動が前提)。

## 第8章 トラブルシューティング集

| 症状 | 原因 | 対処 |
| --- | --- | --- |
| `lscpu \| grep` が空 | 日本語ロケールで項目名が違う | `LC_ALL=C lscpu` か日本語の項目名で検索(2.1) |
| `groups` に `libvirt` が出ない | 再ログイン前 | ログアウト・再ログイン(2.4) |
| ISO検証で `virtstoraged-sock` に接続できない | ストレージ用ソケット未起動 | `sudo systemctl enable --now virtstoraged.socket`(2.3) |
| 「エミュレータはパスを検索する権限を持っていません」 | ホームが700 | ISOを `/var/lib/libvirt/images/` へ(3.1) |
| `Could not open backing image` | ディスク作成でディレクトリをバッキングに指定 | バッキング空欄、`default` プールに作成(3.2) |
| `virsh edit` で「`vi` が見つからない」 | Archに `vi` が無い | `sudo EDITOR=/usr/bin/vim virsh edit ...`(5.2) |
| インストーラが起動せずBoot Managerに戻る | 起動順が `hd` のみ / 鍵未登録のsecboot版 | `cdrom` を先頭に、NVRAMを作成(第5章)、一度シャットオフして再起動 |
| 「Secure Bootをサポートしていない」要件エラー | 通常版OVMFを使用 | secboot版 + 鍵登録済みNVRAM(第5章) |
| `firmware='efi'` / `<firmware>` が消えない | libvirtが保存時に再生成 | 消さなくてよい(5.3) |
| `domcapabilities` で secureBoot が `no` | マシンタイプ未指定で照会 | `--machine pc-q35-11.1` を付ける(5.4) |
| VMから外部IPに出られない(GW・DNSは可) | Dockerの `FORWARD` が `DROP` | `DOCKER-USER` に許可ルール(第7章) |
| systemdで `status=203/EXEC` | スクリプト先頭に空行 | 空行を削除し `xxd` で `23 21` を確認(7.4) |

## 第9章 運用と今後の課題

### 9.1 ファイルの場所

| 対象 | パス |
| --- | --- |
| 仮想ディスク | `/var/lib/libvirt/images/windows11.qcow2` |
| ISO | `/var/lib/libvirt/images/Windows11_Client_x64_ja-jp_26300_9457.iso` |
| NVRAM(使用中) | `/var/lib/libvirt/qemu/nvram/VM_win11_SECURE_VARS.fd` |
| NVRAM(旧・バックアップ) | `.../nvram/VM_win11_VARS.fd` と `VM_win11_VARS.fd.bak` |
| TPM状態 | `/var/lib/libvirt/swtpm/<VMのUUID>/tpm2` |
| ファイアウォール設定 | `/usr/local/sbin/libvirt-docker-firewall`、`/etc/systemd/system/libvirt-docker-firewall.service` |
| VM定義のバックアップ | `sudo virsh dumpxml VM_win11 > ~/win11.xml` |

### 9.2 運用ルール(ログの指針)

- SSDを外す前に、VMを**完全にシャットダウン**し、virt-managerで停止を確認してからArch Linuxを終了する。サスペンドしたまま外さない。
- SSDはPCに直結し、USBハブを介さない。VM稼働中の切断は仮想ディスク破損の恐れがある。発熱にも注意する。
- qcow2・NVRAM・TPM状態・XMLは**組で扱う**。TPMを作り直すとBitLockerなどに影響する可能性がある。
- PCを変えると仮想ハードウェア情報が変わり、Windowsの再認証を求められる場合がある。
- メモリ割り当ては、最も少ないPC(16GB)を基準にする。

### 9.3 未解決の課題

構築後、VMのCPU使用率が常時100%に張り付き、ディスクにも余裕がない状態になった。利用者の見立てと確認方法は次のとおり。

- **ディスク**: SATA(エミュレート)接続のため性能が出ていない、との見立て。USB接続SSDも重なる。VirtIOドライバーを導入してディスクバスをVirtIOへ変えると改善する可能性がある(筆者注)。ただし起動ディスクは、ドライバー導入前に切り替えると起動できなくなる。負荷の確認は `sudo virsh domblkstat VM_win11`。
- **CPU**: スタートアップで不要な処理(初回起動後の更新、インデックス作成、Defenderなど)が走り続けているため、との見立て。1時間ほど放置して徐々に下がるかを見る。
- **メモリ**: 使用率は約50%で、スワップは発生していない。

ログで挙がっていたその他の調査観点:

- **CPU**: Windows UpdateやDefenderの負荷、vCPU割り当て、ホスト側のQEMUプロセスのCPU使用状況。
- **ストレージ**: qcow2の実使用量(`qemu-img info`、`sudo du -sh /var/lib/libvirt/images`)とホストの空き(`df -h`)。
- **性能**: VirtIOドライバー(ディスク・NIC)の導入、ディスクI/O、メモリ割り当て。現状はSATA・e1000e・QXLの互換構成。

## 付録A 日常操作の早見表

```bash
sudo virsh list --all                      # VM一覧と状態
sudo virsh start VM_win11                  # 起動
sudo virsh shutdown VM_win11               # 正常終了(SSDを外す前に)
sudo virsh domstate VM_win11               # 停止状態の確認
sudo virsh net-list --all                  # default が実行中・自動起動か
systemctl status libvirt-docker-firewall.service
sudo iptables -S DOCKER-USER
```

## 付録B 未検証事項と補足

以下は、ログ上で未確認だった点と、ログを整理する中で気づいた点。**検証前の注記**として扱うこと。

- **AMDホスト(Ryzen 7 8700G)での起動は未検証。** IntelモデルのHaswell-noTSXをAMDで使えるかを含め、実機確認が必要。
- **再起動後の動作は未確認。** ファイアウォールのサービス自動実行と、VMの外部通信を再起動後に確かめる手順は示されたが、結果はログにない。
- **hyperv設定に注意(筆者注・推測)。** VMのXMLに `evmcs`(Intel向け)と `avic`(AMD向け)が含まれていた。ホストCPU依存の設定のため、AMDで警告やエラーが出たら外す候補になる。
- **Boot Managerに戻る件(筆者注・推測)。** Windows ISOの「Press any key to boot from CD or DVD」でキーを押さないと、次の起動デバイスへ進んでメニューに戻る場合がある。ログでは検証しておらず、解決は「シャットオフして再起動」だった。
- **`virtnodedevd` の警告。** libvirtのログに `virtnodedevd-sock` への接続失敗が出ていたが、VMの動作に影響はなかった。未対処。
