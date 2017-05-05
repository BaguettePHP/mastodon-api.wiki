# パッケージの依存関係

## PHP

PHP 5.5以上。 ([PHP 5.5.xの新機能](http://php.net/manual/ja/migration55.new-features.php)に依存してるからですね)

そこまで鞏固に5.5に依存してるわけではないのでちょっとがんばればPHP 5.4系にも対応できますけど、あんまり推奨しません。 ([5.5も5.4もとっくに終了済みですからね…](http://php.net/supported-versions.php))

## Composer

[Composer](https://getcomposer.org/)を使って依存関係を解決します。別にComposerがなくても動かす方法はありますけど、めんどくさいのであんまり推奨しません。

## Guzzle

[Guzzle](https://github.com/guzzle/guzzle)はHTTPリクエストを良い感じに抽象化してくれるHTTPクライアントライブラリです。内部的にはcurlがあればcurlを、なければ[ストリームラッパー](http://php.net/manual/ja/wrappers.php)を使って取得しに行ってくれます。(これらは内部で自動的に選択されるので、通常は利用者が意識する必要はありません)

このクライアントではHTTPリクエストをモック化するためにも、curlやストリームラッパー(`file_get_contents()`)を直接利用するのではなく、Guzzleに依存します。

## Teto Objectsystem

[BaguettePHP/ObjectSystem](https://github.com/BaguettePHP/objectsystem)はクラスのプロパティに型付けをするためのライブラリです。

## PHPUnit

PHP 5.5をサポートしようと思ったら[PHPUnit](https://phpunit.de/)のバージョンは必然的に`^4.8`になります。2017年2月にサポートは打ち切られました。うーん。
