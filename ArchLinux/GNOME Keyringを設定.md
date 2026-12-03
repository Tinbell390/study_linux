# Arch Linux（COSMIC）でGNOME Keyringを設定する手順まとめ

外付けSSD上の Arch Linux を COSMIC デスクトップ環境で使用し、VS Code 起動時に表示される以下の警告を解消した手順です。

> GNOME 環境で実行していますが、OS キーリングを暗号化に使用できません。gnome-keyring または別の libsecret 互換実装がインストールされ、実行されていることを確認してください。

## 1. 原因

VS Code は、アクセストークンや認証情報を安全に保存するために `libsecret` を利用します。

今回の原因は、Arch Linux 側で GNOME Keyring のシークレットサービスが利用できず、認証情報を安全に保存できなかったことです。

今回の環境は以下の構成です。

- OS：Arch Linux
- インストール先：外付けSSD
- デスクトップ環境：COSMIC
- ログインマネージャ：cosmic-greeter
- 認証サービス：greetd
- エラーが発生したアプリ：Visual Studio Code

## 2. 必要なパッケージをインストール

Arch Linux 側のターミナルで以下を実行します。

bash

```bash
sudo pacman -S gnome-keyring libsecret seahorse
```

各パッケージの役割は以下のとおりです。

| パッケージ | 役割 |
| --- | --- |
| gnome-keyring | 認証情報を暗号化して管理する |
| libsecret | アプリケーションからキーリングを利用するためのライブラリ |
| seahorse | キーリングのGUI管理ツール |

インストール確認：

bash

```bash
which gnome-keyring-daemon
```

## 3. ログイン方式を確認

今回の環境では cosmic-greeter を使用しています。

以下のコマンドで確認します。

bash

```bash
systemctl is-enabled greetd
systemctl is-enabled cosmic-greeter
```

実行結果：

text

```text
disabled
enabled
```

調査の結果、実際に PAM 設定の対象となるファイルは `/etc/pam.d/greetd` でした。

## 4. PAM設定を変更する

ログイン時に GNOME Keyring を自動起動・自動解除するため、PAM（Pluggable Authentication Modules）の設定を変更します。

### 4-1. 設定ファイルのバックアップ

bash

```bash
sudo cp /etc/pam.d/greetd /etc/pam.d/greetd.bak
```

バックアップ確認：

bash

```bash
ls -l /etc/pam.d/greetd.bak
```

### 4-2. PAM設定に2行追加

以下を実行します。

bash

```bash
printf '\nauth       optional     pam_gnome_keyring.so\nsession    optional     pam_gnome_keyring.so auto_start\n' | sudo tee -a /etc/pam.d/greetd
```

追加する設定の意味：

| 設定 | 役割 |
| --- | --- |
| `auth optional pam_gnome_keyring.so` | 認証時にキーリングの解除を試みる |
| `session optional pam_gnome_keyring.so auto_start` | セッション開始時にキーリングを自動起動する |

`optional` を指定することで、キーリング側の問題が通常のログイン認証を妨げないようにします。

追加内容の確認：

bash

```bash
tail -n 5 /etc/pam.d/greetd
```

以下の2行が追加されていればOKです。

text

```text
auth       optional     pam_gnome_keyring.so
session    optional     pam_gnome_keyring.so auto_start
```

## 5. 再ログインして動作確認

設定を反映するため、一度 COSMIC からログアウトし、再度 cosmic-greeter からログインします。

ログイン後、以下を実行します。

bash

```bash
pgrep -a gnome-keyring
```

`gnome-keyring-daemon` のプロセスが表示されれば、起動していることを確認できます。

その後、VS Code を起動し、キーリングに関する警告が表示されないことを確認します。

動作確認済み 今回の環境では、この設定によって VS Code の警告が解消しました。

## 6. 運用時の注意点

### PAM設定のバックアップ

今回作成したバックアップは残しておいて問題ありません。

text

```text
/etc/pam.d/greetd
/etc/pam.d/greetd.bak
```

Arch Linux のアップデートなどで `.pacnew` ファイルが作成された場合は、現在の設定との差分を確認します。

bash

```bash
diff -u /etc/pam.d/greetd /etc/pam.d/greetd.pacnew
```

### ログインパスワードとキーリングパスワード

GNOME Keyring の自動解除には、基本的に以下のパスワードを一致させておく必要があります。

- Arch Linux のユーザーログインパスワード
- GNOME Keyring の Login キーリングのパスワード

ユーザーのログインパスワードを変更した場合、キーリングのパスワードと不一致になる可能性があります。

その場合は `seahorse`（パスワードと鍵）を起動し、Login キーリングのパスワードを変更してください。

キーリングのデータは通常、以下に保存されています。

text

```text
~/.local/share/keyrings/
```

## 7. 今回の設定内容の要約

| 項目 | 設定内容 |
| --- | --- |
| OS | Arch Linux |
| デスクトップ | COSMIC |
| ログインマネージャ | cosmic-greeter |
| PAM設定ファイル | `/etc/pam.d/greetd` |
| キーリング | gnome-keyring |
| ライブラリ | libsecret |
| GUI管理ツール | seahorse |
| 自動起動 | PAM の `session` 設定 |
| 自動解除 | PAM の `auth` 設定 |
| バックアップ | `/etc/pam.d/greetd.bak` |

最終的に実行した重要なコマンド

bash

```bash
# パッケージのインストール
sudo pacman -S gnome-keyring libsecret seahorse

# PAM設定のバックアップ
sudo cp /etc/pam.d/greetd /etc/pam.d/greetd.bak

# PAM設定の追加
printf '\nauth       optional     pam_gnome_keyring.so\nsession    optional     pam_gnome_keyring.so auto_start\n' | sudo tee -a /etc/pam.d/greetd
```

今回のポイントは、COSMIC環境では GNOME Keyring の導入だけでなく、実際のログイン認証に使用される `/etc/pam.d/greetd` に PAM 設定を追加することでした。

これにより、外付けSSD上の Arch Linux でも、ログイン時にキーリングを自動起動・解除し、VS Code の認証情報を暗号化して保存できる環境になりました。



# 技術報告書

## Arch Linux + COSMIC DEにおけるChromeのGNOME Keyring自動解除問題

**作業日：** 2026年12月3日  
**OS：** Arch Linux  
**デスクトップ環境：** COSMIC DE  
**ディスプレイマネージャー：** COSMIC Greeter（greetd）  
**対象アプリケーション：** Google Chrome  
**関連コンポーネント：** GNOME Keyring / PAM / systemd

---

# 1. 発生した問題

Google Chromeを起動すると、GNOME Keyringに関するパスワード入力ダイアログが表示された。

表示されたメッセージは、ChromeがKeyringにアクセスしようとしたものの、Keyringがロックされているという内容だった。

Linuxへのログイン時には毎回パスワードを入力しており、GNOME KeyringにもLinuxのログインパスワードと同じパスワードを設定していた。

そのため、本来はログイン時にKeyringが自動解除されることが期待される。

しかし、Chrome起動時に毎回パスワードの入力を求められていた。

# 2. 原因

調査の結果、原因はPAM（Pluggable Authentication Modules）の設定不足だった。

当初、`/etc/pam.d/greetd` にGNOME Keyringの設定が存在していた。

しかし、実際のCOSMIC Greeterの構成を調べると、ユーザーのログイン認証には `login` というPAMサービスが使用されていた。

つまり、設定していた `/etc/pam.d/greetd` ではなく、`/etc/pam.d/login` にGNOME Keyringの認証設定を追加する必要があった。

# 3. 調査の過程

## 3.1 GNOME Keyringのインストール確認

実行コマンド：

```
pacman -Qs gnome-keyring
```

結果：

```
local/gnome-keyring 1:51.1-1 (gnome)
    Stores passwords and encryption keys
```

GNOME Keyringはすでにインストールされていた。

念のため再インストールも実施した。

```
sudo pacman -S gnome-keyring
```

## 3.2 GNOME Keyringデーモンの確認

実行コマンド：

```
systemctl --user status gnome-keyring-daemon
```

結果：

- GNOME Keyring daemon：active (running)
    
- Secret Service：初期化済み
    
- PKCS#11：初期化済み
    

デーモン自体は正常に起動していた。

## 3.3 Keyringファイルの確認

実行コマンド：

```
ls -la ~/.local/share/keyrings/
```

当初の状態：

```
Default_keyring.keyring
default
user.keystore
```

Seahorseを導入してKeyringを管理できるようにした。

```
sudo pacman -S seahorse
```

```
seahorse
```

Seahorseを使用して新しい `Login` Keyringを作成し、デフォルトに設定した。

パスワードにはLinuxのログインパスワードと同じものを設定した。

その後、さらに `login` という名前のKeyringも作成した。

ただし、Keyringを作成するだけでは自動解除の問題は解決しなかった。

## 3.4 PAM設定の確認

まず、greetdのPAM設定を確認した。

```
cat /etc/pam.d/greetd
```

設定には次の2行が存在していた。

```
auth       optional     pam_gnome_keyring.so

session    optional     pam_gnome_keyring.so auto_start
```

続いて、PAMの認証経路を確認した。

```
cat /etc/pam.d/system-local-login
```

```
cat /etc/pam.d/system-login
```

さらに、認証処理の中心となる設定も確認した。

```
cat /etc/pam.d/system-auth
```

`system-auth` には次の設定があった。

```
auth [success=1 default=bad] pam_unix.so try_first_pass nullok
```

Linuxのユーザー認証自体は正常に動作していた。

## 3.5 COSMIC Greeterの実際の構成を確認

次のコマンドで設定を確認した。

```
cat /etc/greetd/config.toml
```

その後、サービスの状態を調査した。

```
systemctl status greetd.service cosmic-greeter.service
```

重要な結果：

```
greetd.service
Active: inactive (dead)

cosmic-greeter.service
Active: active (running)
```

COSMIC Greeterは独自のsystemdサービスとして起動していた。

さらに、ログには次の情報があった。

```
service: "login"
```

ユーザー認証時のログにも次の記述があった。

```
pam_unix(login:session): session opened for user user(uid=1000)
```

これにより、実際のユーザーログインには `/etc/pam.d/login` が使用されていることが分かった。

# 4. 実施した修正

## 4.1 変更前の設定をバックアップ

PAM設定を変更する前にバックアップを作成した。

```
sudo cp /etc/pam.d/login /etc/pam.d/login.bak
```

## 4.2 `/etc/pam.d/login` の修正

最初はnanoを使用しようとしたが、インストールされていなかった。

```
sudo: nano: コマンドが見つかりません
```

そのため、`tee` を使用して設定ファイルを書き換えた。

実行したコマンド：

```
sudo tee /etc/pam.d/login > /dev/null <<'EOF'
#%PAM-1.0

auth       requisite    pam_nologin.so
auth       include      system-local-login
auth       optional     pam_gnome_keyring.so

account    include      system-local-login

password   include      system-local-login

session    include      system-local-login
session    optional     pam_gnome_keyring.so auto_start
EOF
```

## 4.3 修正後の設定

最終的な `/etc/pam.d/login` は次のとおり。

```
#%PAM-1.0

auth       requisite    pam_nologin.so
auth       include      system-local-login
auth       optional     pam_gnome_keyring.so

account    include      system-local-login

password   include      system-local-login

session    include      system-local-login
session    optional     pam_gnome_keyring.so auto_start
```

追加した設定は2行。

**認証処理：**

```
auth       optional     pam_gnome_keyring.so
```

**セッション開始処理：**

```
session    optional     pam_gnome_keyring.so auto_start
```

認証処理の後にKeyringの認証を行い、セッション開始時にKeyringデーモンを自動起動する構成にした。

# 5. 解決結果

PAM設定を変更した後、COSMIC DEからログアウトして再ログインした。

その後、Google Chromeを起動したところ、Keyringのパスワード入力ダイアログが表示されなくなった。

**結果：問題解決。**

Linuxへのログイン時に入力したパスワードを利用して、GNOME Keyringが自動解除されるようになった。

# 6. 今回学んだLinuxの仕組み

## 6.1 GNOME Keyring

Linux上でパスワードや秘密情報を管理する仕組み。

Chromeなどのアプリケーションが認証情報を安全に保存するために利用する。

## 6.2 PAM

Pluggable Authentication Modulesの略。

Linuxの認証処理をモジュール化する仕組み。

今回の問題では、PAMの設定ファイルにGNOME Keyringのモジュールを追加することで、ログイン時の自動解除を実現した。

## 6.3 greetd

軽量なディスプレイマネージャー。

今回はCOSMIC Greeterがgreetdを利用してログイン画面を提供していた。

重要なのは、実際に使用されるPAMサービス名を確認すること。

greetdという名前のサービスを利用していても、必ずしも `/etc/pam.d/greetd` がユーザー認証に使用されるとは限らない。

## 6.4 systemd

Linuxのサービスやプロセスを管理する仕組み。

今回使用したコマンド：

```
systemctl status
systemctl cat
systemctl --user status
```

これらを使ってサービスの起動状態や設定内容を調査した。

# 7. 今回使用した主なコマンド一覧

|コマンド|用途|
|---|---|
|`pacman -Qs`|インストール済みパッケージの検索|
|`sudo pacman -S`|パッケージのインストール・再インストール|
|`systemctl status`|サービスの状態確認|
|`systemctl cat`|systemdユニットファイルの確認|
|`cat`|ファイル内容の表示|
|`grep -Rni`|ディレクトリ内の文字列検索|
|`ls -la`|ファイルと権限の確認|
|`journalctl -b`|現在の起動セッションのログ確認|
|`pacman -Ql`|パッケージが配置したファイルの確認|
|`cp`|ファイルのバックアップ|
|`tee`|標準入力からファイルへの書き込み|
|`diff -u`|ファイル間の差分確認|
|`which`|コマンドの実行ファイルの場所を確認|

# 8. 今後のトラブルシューティングで意識すること

今回の問題から、次のことを学んだ。

1. パッケージがインストールされていることと、正常に動作していることは別である。
    
2. systemdでサービスが起動していても、アプリケーションとの連携が正常とは限らない。
    
3. PAMはサービスごとに設定ファイルが異なる。
    
4. 実際に使用されているPAMサービス名をログから特定することが重要。
    
5. 設定変更前には必ずバックアップを作成する。
    
6. 設定ファイルの編集には、nanoがなくても `tee` を利用できる。
    
7. 原因が特定できるまでは、既存の認証情報やKeyringを削除しない。
    

---

# 9. 最終結論

今回の問題は、Google ChromeやGNOME Keyringの再インストールでは解決しなかった。

根本的な原因は、COSMIC Greeterが使用していたPAMサービス名が `login` であり、実際に使用される `/etc/pam.d/login` にGNOME Keyringの認証設定が不足していたことだった。

`/etc/pam.d/login` に以下の2行を追加することで解決した。

```
auth       optional     pam_gnome_keyring.so
session    optional     pam_gnome_keyring.so auto_start
```

今回のトラブルシューティングを通じて、Arch LinuxにおけるPAM、systemd、greetd、GNOME Keyringの連携について理解を深めることができた。