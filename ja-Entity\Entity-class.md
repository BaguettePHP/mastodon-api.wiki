# Entity\Entity

よくわからんけど、構造体に名前がついた

## Entityとは何か

わからん。

いや、[実体関連モデル(ERM)](https://ja.wikipedia.org/wiki/%E5%AE%9F%E4%BD%93%E9%96%A2%E9%80%A3%E3%83%A2%E3%83%87%E3%83%AB)に端を発する用語だってことはわかる。

[Mastodon/API.md](https://github.com/tootsuite/documentation/blob/master/Using-the-API/API.md#entities)に`Entities`って名前でずらずらーっと並んでるから、それに対応するクラスを実装していっただけ。

## Entityの実装

単純な構造体クラスにするつもりだったので、[Teto Objectsystem (`zonuexe/objectsystem`)](https://github.com/BaguettePHP/objectsystem)をラップして使ってる。これの概念的な説明は[objectsystem/ポエム集](https://github.com/BaguettePHP/objectsystem/blob/master/poem.ja.md)にある。

正直なところ、SDKのやることなんてAPIリクエストで得られたJSONをPHPのオブジェクトにマッピングできれば勝ち確定である。そのあたりのことがあってコンストラクタに配列を投げ付けてやれば、それだけで再帰的にオブジェクトにマッピングされるようにした。具体的には[`Entity\helpers` functions](ja-Entity-helpers)に書く。ああ、お手軽。

あと、それぞれ再帰的に機能する`toArray()`メソッドを持たせたので、JSONのような汎用のシリアライズ形式にも用意に変換できる。こっちにも「再帰的」ってフレーズが出てきてるけど、再帰的マッピングに比べれば再帰的シリアライズはどちらかと言ったらおまけ。
