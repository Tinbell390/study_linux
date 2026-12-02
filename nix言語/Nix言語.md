---
tags:
  - nix
  - nix/language
---
> 親ノート: [[Nix]] | 関連: [[Derivation]] / [[Flakes]] / [[Nixストア]]

Nix言語には以下の用途が存在する．

1. パッケージ定義
2. 開発環境の定義
3. OS環境の設定
4. その他

## Instantiation
Nix式からstore derivationを生成することをInstantiation(インスタンス化)という．Nix式をinstantiateするとき，NixはNix式がDerivationを返すことを期待する．DerivationはNix言語のビルトイン関数derivationを使って生成する．

1. Nix式を評価
2. Nix式が返すDerivationからstore derivationを生成（Instantiation）
3. store derivationからストアオブジェクトをビルド（Realisation）

## 特徴
- 純粋関数型言語
- 遅延評価
- ドメイン特化の機能
- 動的型付け

## データ型
- プリミティブ型
	- 文字列
	- 数値
	- **パス**
	- 論理値
	- Null
- リスト
- **Attribute Set**

#### 文字列

```
"string"
```


`''`で複数行の文字列を記述できます。

```
''
string
string
string
''
```

`${}`で変数の埋め込みができます。

```
# x = 1;
"x is ${x}" # -> x is 1
```

#### 数値

整数

```
123
```

小数

```
3.14
```

#### パス

Nix言語はファイルパスを文字列ではなく1つのデータ型としてサポートしています。

`./`から始まるパスは、このパスが記述されたNix言語ファイルからの相対パスです。

```
./example.txt
```


UNIXのファイルパスと同じように扱えます。

```
../example.txt
```

#### 論理値

```
true
```

```
false
```

#### Null

```
null
```

### リスト

リストは要素をスペースで区切ります。

```
[ "foo" "bar" "baz" ]
```

```
[ 1 2 3]
```
### Attribute Set

**Attribute Set**（略称: **AttrSet**）は、直訳すると「属性の集合」を意味し、名前と値のペア（attribute）の集合です。他のプログラミング言語における構造体やオブジェクト型に近いデータ型です。

名前と値がイコールで結ばれ、各attributeはセミコロンで閉じる必要があります。

```
{
  x = 1;
  y = 2;
}
```

recursiveを意味する`rec`キーワードを付けるとAttrSet内の値を参照できます。

```
rec {
  x = 1;
  y = x;
}
```

`.`でフィールドにアクセスできます。

```
# a = { x = 1; y = 2; };
a.x # -> 1
```

## 関数

Nix言語では1ファイルが1つの関数になっている必要があります。

引数と返り値をコロンで区切ります。

```
引数: 返り値
```

```
# number = 1だった場合、返り値は2
number: number + 1
```

関数を評価するには関数名にスペースを空けて引数を指定すればよいです。

```
# add = number: number + 1
add 1 # -> 2
```

### 分割代入

```
# args = { x = 1; y = 2; }だった場合、返り値は{ x = 2; y = 1; }
args: {
  x = args.y;
  y = args.x;
}
```


引数がAttrSetだった場合は分割代入ができます。

```
# args = { x = 1; y = 2; }だった場合、返り値は{ x = 2; y = 1; }
{ x, y }: {
  x = y;
  y = x;
}
```

引数に与えられたAttrSetの内、一部のattributeだけを使いたい時は、`...`キーワードで無視できます。

```
# 引数が{ x = 1; y = 2; }だった場合、返り値は{ y = 1; }
{ x, ... }: {
  y = x;
}
```

### let-in構文

let-in構文を使うことで関数内で変数を宣言できます。関数型言語ではよくある構文です。

```
# 引数が{ x = 1; y = 2; }だった場合、返り値は{ a = 2; b = 3; }
{ x, y }: let
  add = number: number + 1;
  a = add x;
  b = add y;
in {
  a = a;
  b = b;
}
```


### 定数

引数がない場合は定数ファイルになります。

```
# 常に123を返す
123
```


```
# 常に{ x = 1; y = 2; }を返す
{
  x = 1;
  y = 2;
}
```

## ビルトイン関数

### readFile

`readFile`はファイルを文字列として読み込む関数です。引数にはパス型を指定します。

```
readFile <パス>
```

一方、`writeFile`のような関数は存在しません。Nix言語のビルトイン関数は基本的に読み取り専用であり、書き込み系の関数は存在しません．
### fetchurl

`fetchurl`は最も原始的なFetcherです。

```
fetchurl {
  url = "<URL>";
  sha256 = "<ダウンロード予定のコンテンツのSHA256ハッシュ>";
}
```
### fromJSON/fromTOML/toJSON/toXML

よく使うデータフォーマットについて、文字列からAttribute SetまたはAttribute Setから文字列への変換を行う関数が用意されています。

## import関数

`import`関数は外部のNixファイルの関数を呼び出すビルトイン関数です。

以下のようなファイル構成があったとします。

```
./
├─main.nix
└─sub/
  ├─default.nix
  └─imported.nix
```

`imported.nix`が以下のような関数だったとして、`main.nix`から`imported.nix`を呼び出すことを考えます。

imported.nix

```
{ x, y }: {
  a = x;
  b = y;
}
```

`import`の引数にパスを与えてインポートします。

main.nix

```
let
  f = import ./sub/imported.nix;
in
f { x = 1; y = 2; } # -> { a = 1; b = 2; }
```

以下は上のコードと等価です。

main.nix

```
import ./sub/imported.nix { x = 1; y = 2; }; # -> { a = 1; b = 2; }
```

### default.nix

`default.nix`という特別なファイルがあります。

`imported.nix`を`default.nix`としてコピーします。

```
./
├─main.nix
└─sub/
  ├─default.nix
  └─imported.nix
```

`import`でディレクトリのパスを指定すると、`import`はそのディレクトリに含まれる`default.nix`をインポートします。

main.nix

```
import ./sub { x = 1; y = 2; }; # -> { a = 1; b = 2; }
```

ちょうどNode.jsの`index.js`やRustの`mod.rs`と同じ使い方ができます。

## derivation関数

`derivation`関数はNix言語の最も重要なビルトイン関数です。この関数はAttribute Setを返し、副作用としてstore derivationを生成します。副作用を持つためNix言語の純粋性が損なわれるように思えますが、NixストアとNix言語によって内部動作が巧妙に隠蔽されているため、見かけ上は純粋に保たれています。

```
derivation {
  name = "<パッケージ名>";
  system = "<システムアーキテクチャ>";
  builder = "<ビルドを実行する実行可能ファイルのパス>";
}
```


`derivation`はプリミティブな関数なので、実際にパッケージをビルドする時は次章で解説するNixpkgsから提供されているライブラリを利用します。