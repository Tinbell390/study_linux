---
tags:
  - archlinux
  - archlinux/setup
  - application
---
> 親ノート: [[ArchLinux]] | アプリ一覧: [[アプリケーション]] | 関連: [[archlimux_導入テスト|Arch Linux 導入テスト記録]] / [[COSMIC の導入・設定記録]]

# **Arch Linux アプリケーション導入手順**

## **1. 導入状況**

今回の導入対象を以下のように分類します。

|アプリケーション|導入元|状態|
|---|---|---|
|Google Chrome|AUR|導入済み|
|Fcitx5|pacman|導入済み|
|Mozc|pacman|導入済み|
|Discord|pacman|未導入|
|Thunderbird|pacman|未導入|
|Python|pacman|未導入|
|Git|pacman|未導入|
|Docker|pacman|未導入|
|LibreOffice|pacman|未導入|
|TeX Live|pacman|未導入|
|Zotero|pacman|未導入|
|Okular|pacman|未導入|
|Inkscape|pacman|未導入|
|Krita|pacman|未導入|
|libwacom|pacman|未導入|
|Steam|pacman|未導入|
|Visual Studio Code|AUR|未導入|
|Obsidian|AUR|未導入|
|Karukan|要確認|未導入|
|Antigravity|要確認|未導入|
|Claude Desktop|AUR等|未導入|

## **2. 事前準備**

まず、システム全体を更新します。

```
sudo pacman -Syu
```

Steamを使用する場合は、multilibリポジトリを有効化します。

```
sudo nano /etc/pacman.conf
```

以下の部分のコメントアウトを解除します。

```
[multilib]
Include = /etc/pacman.d/mirrorlist
```

設定変更後、パッケージデータベースを更新します。

```
sudo pacman -Syu
```

## **3. 公式リポジトリからの導入**

### **3.1 基本アプリケーション**

```
sudo pacman -S \
  discord \
  thunderbird \
  python \
  python-pip \
  git
```

### **3.2 開発環境・コンテナ環境**

```
sudo pacman -S \
  docker \
  docker-compose
```

Dockerのサービスを有効化します。

```
sudo systemctl enable --now docker
```

一般ユーザーからDockerを操作できるようにします。

```
sudo usermod -aG docker "$USER"
```

グループ変更を反映するには、一度ログアウトして再ログインします。

動作確認：

```
docker info
docker compose version
```

### **3.3 文書作成・論文執筆環境**

```
sudo pacman -S \
  libreoffice-fresh \
  texlive-basic \
  texlive-latex \
  texlive-latexrecommended \
  texlive-latexextra \
  texlive-fontsrecommended \
  texlive-fontsextra \
  texlive-langjapanese \
  texlive-bibtexextra
```

TeX Liveは全パッケージを導入せず、必要な機能に絞ります。

### **3.4 研究・資料閲覧環境**

```
sudo pacman -S \
  zotero \
  okular
```

### **3.5 画像編集・ペンタブレット関連**

```
sudo pacman -S \
  inkscape \
  krita \
  libwacom
```

Wacom One 14を使用するため、libwacomも導入対象に含めます。

### **3.6 ゲーム環境**

```
sudo pacman -S steam
```

Steamはmultilibを有効化してから導入します。

## **4. AURからの導入**

### **4.1 yayの導入**

AURヘルパーとしてyayを使用します。

まず、ビルドに必要なパッケージを導入します。

```
sudo pacman -S --needed base-devel git
```

yayのソースを取得します。

```
git clone https://aur.archlinux.org/yay.git /tmp/yay
```

ビルド・インストールします。

```
cd /tmp/yay
makepkg -si
```

導入確認：

```
yay --version
```

### **4.2 Visual Studio Code・Obsidian**

```
yay -S visual-studio-code-bin obsidian
```

導入確認：

```
code --version
obsidian
```

### **4.3 その他のアプリケーション**

以下のアプリケーションは、AURでパッケージの存在を確認してから導入します。

- Karukan
    
- Antigravity
    
- Claude Desktop
    

検索コマンド：

```
yay -Ss karukan antigravity claude-desktop
```

検索結果から適切なパッケージ名を確認し、個別に導入します。

```
yay -S パッケージ名
```

AURがサポートしていないので、導入は一旦見送った。

## **5. 導入後の動作確認**

以下のコマンドで主要なアプリケーションの導入状況を確認できます。

```
# パッケージ確認
pacman -Q discord thunderbird python git docker

# Docker
docker info
docker compose version

# Python
python --version
pip --version

# Git
git --version

# yay
yay --version

# VS Code
code --version
```

GUIアプリケーションについては、実際に起動して動作を確認します。

## **6. 導入時の注意事項**

|項目|注意点|
|---|---|
|TeX Live|全パッケージを導入すると容量が大きくなるため、必要なものに限定する|
|Docker|グループ変更後は再ログインが必要|
|Steam|multilibの有効化が必要|
|AUR|PKGBUILDの内容を確認してからビルドする|
|Zotero|pacmanでの提供状況を導入時に確認する|
|Claude Desktop|Arch向けパッケージの提供状況・保守状況を確認する|
|Wacom|libwacomだけでなく、入力デバイスの認識・動作も確認する|

## **7. 推奨する導入順序**

256GBの外付けSSDを使用することを考慮すると、以下の順序がよいと考えられます。

1. **基本環境**
    
    pacmanの更新、Git、Python、yay
    
2. **開発環境**
    
    Docker、Docker Compose、Visual Studio Code
    
3. **日常利用環境**
    
    Discord、Thunderbird、Obsidian
    
4. **研究・文書作成環境**
    
    LibreOffice、TeX Live、Zotero、Okular
    
5. **画像編集環境**
    
    Inkscape、Krita、libwacom
    
6. **その他**
    
    Steam、Karukan、Antigravity、Claude Desktop
    

**補足：** 実際の導入前に、各パッケージが現在のArch Linux公式リポジトリに存在するか確認してください。特にZoteroなどはパッケージの提供元が変わる可能性があります。

この構成を基準にすれば、Arch Linuxの再インストール時にも同じアプリケーション環境を再構築しやすくなります。