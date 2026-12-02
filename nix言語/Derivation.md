---
tags:
  - nix
  - nix/concept
---
> 親ノート: [[Nix]] | 関連: [[Nixストア]] / [[Nix言語]] / [[バイナリキャッシュ]] / [[Flakes]]

ビルドシステムに与える入力や，出力先のストアパスなどが情報として含まれている．NixのビルドシステムはDerivationを基本単位としている．

## store derivation
Nixストアに格納されたdrvファイルのこと．store derivationも，パッケージと同様にストアオブジェクトとして，一意なストアパスが与えられる．

## inputDrvs
ビルド入力のDerivationです．ここで指定されたDerivationからビルドされた成果物だけがサンドボックス環境で利用可能になる．

stdenvやbash，プログラムのソースコードなど，ビルドシステムに導入されるすべてのファイルはストアオブジェクトとしてNixストアに格納される．

## outputs
ビルドの成果物の出力先．ストアパスは予めDerivationに登録されている．

## builder
ビルドを実行するシェルの実行可能ファイルのファイルパスです．

## env
サンドボックス環境に与えられる環境変数が指定されている．ビルド環境では指定された環境変数のみが有効となる．

## Closures
ストアパスから直接・間接的に到達可能なストアパスの集合．パッケージの完全な依存関係ツリーを表す．

## Realisation
store derivationからパッケージをビルドするプロセスをRealisation(実体化)と呼ぶ．
Realisationの手順は次の通りです。

1. `.drv`を読み取る
2. そのClosures内のストアオブジェクトが存在するか確認
    1. Substituterからストアオブジェクトを探す
    2. 存在しなければ、そのストアオブジェクトのstore derivationをRealise
3. ビルド実行
4. ビルド成果物をNixストアに配置

Closuresが全てrealiseされるまで、Realisationは再帰的に続けられます。

