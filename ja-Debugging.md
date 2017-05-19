# デバッグ

## VarDumper

このような簡易的なスクリプトを用意することで、CLI上であっても色彩豊かに表示することができます。

```php
<?php

use Baguette\Mastodon as m;
use Symfony\Component\VarDumper\VarDumper;
use Symfony\Component\VarDumper\Dumper\AbstractDumper;
use Symfony\Component\VarDumper\Dumper\CliDumper;
use Symfony\Component\VarDumper\Cloner\VarCloner;

require_once __DIR__ . '/vendor/autoload.php';

VarDumper::setHandler(call_user_func(function () {
    $cloner = new VarCloner([
        m\Entity\Entity::class => new m\EntityCaster,
    ]);
    $dumper = new CliDumper(null, null, AbstractDumper::DUMP_STRING_LENGTH | AbstractDumper::DUMP_LIGHT_ARRAY);
    return function ($var) use ($cloner, $dumper) {
        $dumper->dump($cloner->cloneVar($var));
    };
}));
```

### 表示サンプル

![](https://github.com/BaguettePHP/mastodon-api/blob/master/docs/picture/preview_vardumper_caster_entity.png)