---
tags:
  - nix
  - nix/flakes
---
> 親ノート: [[Nix]] | 関連: [[Nix言語]] / [[Derivation]] / [[Nixストア]]

Nixの依存関係管理システム．Nixの高レベル表現世界の依存関係管理システム．

Nixは他のビルドシステムよりも段階が一つ多い．Nixで依存関係の解決が行われるのはNix式を評価するときと，Derivationをrealiseするときである．このとき，一回目ではFlekesが，二回目はNixストアがDerivationの依存関係を解決する．

## Flake
FlakesではNix言語のパッケージに相当するものをFlakeと呼ぶ．Gitとの併用を前提としていて，Flakeの実態は`flake.nix`というファイルをルートに配置したGitリポジトリである．`flake.nix`はNix言語のエントリポイントとして振る舞う．

`flake.nix`の構造はシンプルで，プロジェクトが依存するFlake(inputs)とプロジェクトが出力するNix式(outputs)が記述されている．

## 依存関係の固定
`flake.lock`ファイルによってinputsのバージョン固定を行う．FlakesはGitのコミットハッシュによって依存関係を固定する．

## 利用可能なファイルの制限
FlakesがGitするのは依存関係の固定だけではなく，ファイルアクセスへの制限を行う．Nix言語はファイルの読み取りができるが，読み取り対象のファイルパスを無制限に指定可能であるため，リポジトリ外のファイルや`.gitignore`で除外されているファイルなどにアクセスしようとしてエラーが出てしまう．Flakesはこれを抑制する．

## inputs
inputsにはFlakeのURL，またはファイルパスを指定する

```
{
  inputs = {
    # GitHubリポジトリを指定
    example-github.url = "github:オーナー/リポジトリ/ブランチ";

    # Flakeのアーカイブを指定
    example-archive.url = "https://example.com/example.tar.gz";

    # Flakeのローカルディレクトリを指定
    example-directory.url = "path:/path/to/flake";
  };
}
```

基本的にGitHubリポジトリを指定するが，URLdeアーカイブを指定可能．Githubリポジトリを指定する場合は`flake.lock`がGitを利用して勝手にバージョン固定を行うが，アーカイブを指定する場合はURLに対してコンテンツが不変である必要がある．

## outputs
outputsは関数になっていて，Flakeの評価時にinputs二指定したFlakeのoutputsが引数に渡される．outputsはAttribute Setを返す．

```
{
  inputs = {
    # 依存するFlake
  };

  outputs = inputs: {
    packages."<システムアーキテクチャ>"."<パッケージ名>" = derivation;
    devShells."<システムアーキテクチャ>"."<devShellの名前>" = derivation;
    formatter."<システムアーキテクチャ>"."<パッケージの名前>" = derivation;
    templates."<テンプレートの名前>" = {
      path = "<ストアパス>";
      description = "テンプレートの説明";
    };

    # ...その他多数
  };
}
```

### packages
パッケージのDerivationを指定する．ここに指定したDerivationは`nix build`でビルド，`nix run`でビルド&実行可能

### devShells

devShellは宣言的な開発環境構築機能です。`nix develop`コマンドで利用することができます。

`nix develop`は、Flakeのoutputsの`devShells`に`mkShell`関数の返り値が来ることを期待します。`mkShell`はNixpkgsが提供する特別な関数です。

```
mkShell {
  packages = [
    # 利用したいパッケージ
  ];
  shellHook = ''
    # devShell起動時に実行したいシェルスクリプト
  '';
}
```

`mkShell`が返すDerivationをrealiseすると、シェルスクリプトが記述されたテキストがビルドされます。このシェルスクリプトは`mkShell`の引数に指定した`packages`をPATHに追加し、`shellHook`に記述したスクリプトをshellHook環境変数に代入します。

対して、`nix develop`は以下の順序で動作します。

1. Bashを起動
2. outputsのdevShellを読み取り、`mkShell`が返すDerivationをrealise
3. ビルドされたスクリプトを実行
4. shellHook環境変数の中身を実行
5. （`mkShell`で宣言したパッケージが導入された開発環境が完成！）

devShellでインストールしたパッケージはdevShell内でのみ有効化され、グローバルにはインストールされません。Pythonのvenvに近い機能ですが、devShellはあらゆるプログラミング言語で利用することができます。

devShellのいいところは、Dockerと違って仮想環境を使う必要がない上、既にホストシステムにインストールされているパッケージをそのまま利用できることです。これは非純粋な状態ですが、開発環境では純粋性よりも利便性を優先し、ビルドは純粋な環境で行うといった使い分けができます。

### formatter

Nix言語のフォーマッターのDerivationを指定します。大抵の場合、`nixfmt`, `alejandra`, `nixpkgs-fmt`が指定されます。`nix fmt`で実行できます。

### templates

templatesはディレクトリのテンプレートを定義できます。`nix flake init --template`で利用することができます。