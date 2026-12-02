---
tags:
  - archlinux
  - archlinux/setup
  - desktop-environment
  - cosmic
  - troubleshooting
---
> 親ノート: [[ArchLinux]] | 関連: [[デスクトップ環境]] / [[archlimux_導入テスト|Arch Linux 導入テスト記録]] / [[Arch Linux アプリケーション導入手順]]

# Arch LinuxにCOSMIC の導入・設定記録

## COSMIC Greeter の起動問題とキーボード配列の修正

## 1. 発生した問題

Arch Linux に COSMIC デスクトップ環境を導入し、`cosmic-greeter` をログイン画面として使用する構成を構築した。

しかし、導入時に以下の問題が発生した。

1. `cosmic-greeter` が正常に起動しない。
    
2. `cosmic-greeter.service` ではログイン画面が表示されるものの、正しいパスワードを入力してもログインできない。
    
3. 調査の結果、ログイン画面だけが US 配列として動作しており、JIS 配列で入力したパスワードと実際の入力文字が一致していないことが判明した。
    

最終的には、Greeter 専用の `xkb_config` を作成することで、ログイン画面にも日本語配列を適用できた。

---

## 2. Greeter の起動失敗

### 2.1 発生した症状

`greetd` を有効化したところ、`cosmic-greeter` が正常に起動せず、再起動を繰り返していた。

ログには以下のエラーが出力されていた。

```
error: check_children: greeter exited without creating a session
```

その後、短時間に再起動を繰り返した結果、`start-limit-hit` によってサービスが停止した。

### 2.2 原因調査

最初に、インストールされている COSMIC Greeter のファイル構成を確認した。

実行コマンド：

```
pacman -Ql cosmic-greeter 2>/dev/null || pacman -Ql | grep -E "greeter|cosmic-comp"
```

確認できた主なファイル：

- `/usr/bin/cosmic-greeter-start`
    
- `/usr/bin/cosmic-greeter-daemon`
    
- `/usr/lib/systemd/system/cosmic-greeter.service`
    
- `/etc/greetd/cosmic-greeter.toml`
    

次に、Greeter を単独で実行した。

```
sudo -u greeter cosmic-greeter
```

その結果、以下のエラーが確認された。

```
neither WAYLAND_DISPLAY nor WAYLAND_SOCKET nor DISPLAY is set.
```

これは、`cosmic-greeter` が単独で起動する GUI アプリケーションではなく、Wayland 環境を必要とすることを示している。

### 2.3 対応

`cosmic-greeter` を単独で起動する構成をやめ、パッケージに含まれている systemd サービスを使用することにした。

実行コマンド：

```
sudo systemctl disable --now greetd
sudo systemctl enable --now cosmic-greeter.service
systemctl status cosmic-greeter.service --no-pager
```

結果：

- `cosmic-greeter.service` による起動に成功。
    
- VT1 に COSMIC のログイン画面が表示された。
    

これにより、Greeter 自体の起動問題は解決した。

---

## 3. ログインできない問題の調査

### 3.1 発生した症状

COSMIC Greeter のログイン画面は表示されるようになったが、正しいパスワードを入力してもログインできなかった。

最初は PAM 認証や COSMIC セッションの起動失敗を疑った。

### 3.2 ログの確認

別の仮想コンソール（Ctrl + Alt + F3）へ移動し、ログを確認した。

実行コマンド：

```
journalctl -b -n 60 --no-pager | grep -iE "pam|greeter|cosmic|auth|fail|error"
```

あわせて PAM 設定とユーザー情報を確認した。

```
ls -la /etc/pam.d/greetd* /etc/pam.d/system-auth 2>/dev/null
cat /etc/pam.d/greetd 2>/dev/null || cat /etc/pam.d/system-login
id user
```

COSMIC セッションの構成も確認した。

```
ls -la /usr/share/wayland-sessions/
which start-cosmic cosmic-session
```

確認結果から、PAM 設定や COSMIC セッションの存在については大きな問題が見つからなかった。

### 3.3 DRM 権限の調査

ログには次のエラーも確認された。

```
Unable to clear state: DRM access error:
Failed to commit on clear_state on device
'Some("/dev/dri/card1")': Permission denied (os error 13)
```

GPU デバイスへのアクセス権限が原因である可能性を考え、以下を確認した。

```
systemctl is-active systemd-logind seatd 2>/dev/null || true
ls -la /dev/dri/
groups user
```

さらに、ユーザーに必要なデバイスアクセス権限を追加するため、以下を実行した。

```
sudo usermod -aG video,render,input user
sudo usermod -aG video,render,input greeter 2>/dev/null || true
```

ただし、後の調査でログイン失敗の直接的な原因はキーボード配列の違いであることが判明した。

したがって、DRM エラーとログイン失敗が直接関係していたとは断定できない。

---

## 4. キーボード配列の問題を特定

### 4.1 問題の切り分け

COSMIC デスクトップにログインした後は、日本語キーボードが正常に動作していた。

一方、ログイン画面では JIS 配列ではなく US 配列として入力されていた。

そのため、記号を含むパスワードを入力すると、意図した文字と実際に入力される文字が異なり、認証に失敗していた。

実際に US 配列を考慮してパスワードを入力したところ、正常にログインできた。

これにより、ログイン失敗の原因をキーボード配列の不一致と特定した。

### 4.2 システム全体のキーボード設定を確認

以下のコマンドを実行した。

```
localectl status
cat /etc/vconsole.conf 2>/dev/null || true
```

確認結果：

- システム側のキーボード設定は日本語配列。
    
- `/etc/vconsole.conf` にも `jp` / `jp106` が設定されていた。
    
- COSMIC デスクトップ側も日本語配列だった。
    

つまり、システム全体や一般ユーザーの設定ではなく、Greeter 側の設定に問題があると考えられた。

---

## 5. Greeter 専用設定の調査

### 5.1 Greeter ユーザーの確認

最初に、Greeter が使用しているユーザーを確認した。

```
getent passwd greeter
```

結果から、当初確認していた Greeter ユーザーのホームディレクトリは `/var/lib/greeter` であることが分かった。

その後、別の解決事例から `cosmic-greeter` という専用ユーザーの設定を利用する方法を発見した。

ユーザーの確認には以下を使用する。

```
getent passwd cosmic-greeter
```

また、COSMIC 関連パッケージのバージョンを確認するコマンドは以下のとおり。

```
pacman -Q | grep -E 'cosmic-(greeter|comp|session)'
```

### 5.2 既存の設定方法を試す

最初に、システム全体の X11 キーマップを変更する方法を試した。

```
sudo localectl set-x11-keymap jp jp106
```

その後、設定を確認した。

```
localectl status
```

しかし、この方法では Greeter のキーボード配列は変更されなかった。

次に、Greeter ユーザーのホームディレクトリへ、一般ユーザーの COSMIC 設定をコピーする方法を試した。

```
sudo mkdir -p /var/lib/greeter/.config
sudo cp -r ~/.config/cosmic /var/lib/greeter/.config/
sudo chown -R greeter:greeter /var/lib/greeter/.config
```

その後、再起動した。

```
sudo reboot
```

しかし、この方法でも Greeter のキーボード配列は変更されなかった。

### 5.3 GitHub Issues から解決事例を発見

追加調査によって、COSMIC Greeter でログイン画面だけ US 配列になる問題が複数報告されていることが分かった。

特に以下の Issue が関連していた。

|Issue|内容|
|---|---|
|#519|起動時に US 配列になる問題|
|#463|Greeter のキーボード配列管理に関する議論|
|#424|OS アップグレード後に US 配列になる問題|
|#380|ログイン画面のキーボード配列選択に関する問題|

Issue #519 では、Greeter 専用の `xkb_config` を作成する方法による解決事例が報告されていた。

この設定方法を日本語配列向けに適用することにした。

---

## 6. 最終的な解決方法

### 6.1 Greeter 専用の xkb_config を作成

設定ファイルの配置先：

```
/var/lib/cosmic-greeter/.config/cosmic/com.system76.CosmicComp/v1/xkb_config
```

まず、設定ディレクトリを作成する。

```
sudo mkdir -p /var/lib/cosmic-greeter/.config/cosmic/com.system76.CosmicComp/v1
```

次に、設定ファイルを作成する。

```
sudo tee /var/lib/cosmic-greeter/.config/cosmic/com.system76.CosmicComp/v1/xkb_config <<'EOF'
(
    rules: "",
    model: "jp106",
    layout: "jp",
    variant: "",
    options: None,
)
EOF
```

設定ファイルの所有者を変更する。

```
sudo chown -R cosmic-greeter:cosmic-greeter \
/var/lib/cosmic-greeter/.config
```

### 6.2 設定内容

`xkb_config` の各項目は以下の意味を持つ。

|項目|設定値|意味|
|---|---|---|
|rules|`""`|XKB ルールの指定|
|model|`jp106`|日本語106キーボード|
|layout|`jp`|日本語配列|
|variant|`""`|配列の追加バリエーションなし|
|options|`None`|追加オプションなし|

この設定によって、Greeter 側のコンポジターに日本語キーボード配列を指定する。

### 6.3 設定の反映

設定を反映するため、システムを再起動した。

```
sudo reboot
```

### 6.4 動作確認結果

再起動後、COSMIC Greeter のログイン画面でキーボード配列を確認した。

**結果：ログイン画面でも JIS 配列が正常に適用された。**

これにより、今回発生していたキーボード配列の問題は解決した。

---

## 7. 今回の調査で分かったこと

今回の問題は、システム全体のキーボード配列設定と Greeter のキーボード配列設定が独立していることに起因していた。

具体的には、以下の違いがあった。

|環境|キーボード配列|
|---|---|
|システム全体|日本語配列|
|COSMIC デスクトップ|日本語配列|
|COSMIC Greeter|US 配列（初期状態）|
|COSMIC Greeter|日本語配列（修正後）|

`localectl` による設定変更や、一般ユーザーの COSMIC 設定のコピーでは解決しなかった。

一方、Greeter 専用の `xkb_config` を適切な場所に作成することで解決できた。

このことから、COSMIC Greeter のキーボード配列は、一般ユーザーのデスクトップ設定とは別に管理されていることが分かった。

## 8. 今後の注意点

- COSMIC Greeter の設定を変更する場合は、Greeter が実際に使用するユーザーとホームディレクトリを確認する。
    
- `greeter` と `cosmic-greeter` は同一のユーザーとは限らないため、`getent passwd` で確認する。
    
- システム全体のキーボード配列が正しくても、Greeter 側で同じ配列になるとは限らない。
    
- COSMIC のアップデート後には、Greeter の設定が維持されているか確認する。
    
- 今回の解決方法は、既存の GitHub Issue で報告された設定方法を日本語配列向けに適用したものである。
    

---

## 9. 最終的に使用した重要コマンド一覧

### パッケージ・実行ファイルの確認

```
pacman -Ql cosmic-greeter
pacman -Q | grep -E 'cosmic-(greeter|comp|session)'
```

### Greeter ユーザーの確認

```
getent passwd greeter
getent passwd cosmic-greeter
```

### サービスの管理

```
sudo systemctl disable --now greetd
sudo systemctl enable --now cosmic-greeter.service
systemctl status cosmic-greeter.service --no-pager
```

### ログの確認

```
journalctl -b -n 60 --no-pager | grep -iE "pam|greeter|cosmic|auth|fail|error"
```

### キーボード配列の確認

```
localectl status
cat /etc/vconsole.conf
```

### Greeter 専用設定の作成

```
sudo mkdir -p /var/lib/cosmic-greeter/.config/cosmic/com.system76.CosmicComp/v1

sudo tee /var/lib/cosmic-greeter/.config/cosmic/com.system76.CosmicComp/v1/xkb_config <<'EOF'
(
    rules: "",
    model: "jp106",
    layout: "jp",
    variant: "",
    options: None,
)
EOF

sudo chown -R cosmic-greeter:cosmic-greeter \
/var/lib/cosmic-greeter/.config
```

### 再起動

```
sudo reboot
```

## 10. 結論

Arch Linux に COSMIC デスクトップ環境を導入した際、COSMIC Greeter の起動とログイン時のキーボード配列に問題が発生した。

起動問題については、`cosmic-greeter.service` を利用することで解決した。

キーボード配列については、システム全体や一般ユーザーの COSMIC 設定を変更しても改善しなかったが、Greeter 専用の `xkb_config` を作成し、日本語106キーボードを指定することで解決した。

最終的に、**COSMIC Greeter のログイン画面でも JIS 配列が適用され、日本語配列で正常にログインできることを確認した。**