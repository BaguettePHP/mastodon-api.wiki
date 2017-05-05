# Requester

名前の妥当性はよくわからん。

## Requesterとは何か

APIリクエストするための手続きを静的メソッドとしてを集めたクラスです。いや、別にクラスではなくて名前空間入りの函数でも良いんですけど、クラスなら自動で遅延ロードできますからね。

## Requesterの実装

I'm a static guy.

```php
class Requester
{
    /**
     * Fetching an account
     *
     * @see https://github.com/tootsuite/documentation/blob/master/Using-the-API/API.md#fetching-an-account
     * @param  Client         $client
     * @param  SessionStorage $session
     * @param  int            $id
     * @return Entity\Account ← 返値の型(クラス名)を明示する
     */
    public static function getAccount(Client $client, SessionStorage $session, $id)
    {
        // check type ($id > 0)
        v::intVal()->min(0)->assert($id);

        // return 
        return static::map(
            Entity\Account::class, // ← クラス名文字列
            $client->requestAPI('GET', sprintf('/api/v1/accounts/%d', $id), [], $session)
        );
    }

    // ...
}
```

[`Mastodon\Client $client`](ja-Client-class)はGuzzle6の引数をそのまま受け付けるので、HTTPリクエストの構築方法を学ぶには[Request Options — Guzzle Documentation](http://docs.guzzlephp.org/en/latest/request-options.html)を読む必要があります。

さっき気付いたんですけど、全部のメソッドに`Client $client, SessionStorage $session`って書くのもそれはそれでめんどくさいので、コンストラクタに分けて、手続きはやっぱり`static`にしなくてもいいですね。どーしようかな。
