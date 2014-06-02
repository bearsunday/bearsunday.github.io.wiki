## アプリケーションのインストール

```
$ mkdir ~/bear-workshop
$ cd bear-workshop/
$ composer create-project bear/skeleton Koriym.Work
Installing bear/skeleton (0.10.0)
  - Installing bear/skeleton (0.10.0)
    Loading from cache
```

## フレームワークのインストール

`BEAR.Sunday`フレームワークを依存としてインストールします。
```
$ cd Koriym.Work
$ composer install

Loading composer repositories with package information
Installing dependencies (including require-dev)
  - Installing aura/installer-default (1.0.0)
    Loading from cache
 ...
Writing lock file
Generating autoload files
```

## アプリケーションリソースファイルの作成

**src/Resource/App/Add.php**
```php
<?php

namespace Koriym\Work\Resource\App;

use BEAR\Resource\ResourceObject;

class Add extends ResourceObject
{

    public function onGet($a, $b)
    {
        $this['result'] = $a + $b;

        return $this;
    }
}
```

## 作成したリソースにアクセスしてみる

### コンソールからアクセス

コンソールからアクセスしてみます。まずはエラー、必要な引き数を渡していません。

```
$ php bootstrap/contexts/api.php get 'app://self/add'
```

```
400 Bad Request
…
[BODY]
```

40Xのエラーはリクエストに問題があるエラーです。
次は引き数をつけて正しいリクエスト

```
$ php bootstrap/contexts/api.php get 'app://self/add?a=1&b=2'
````

```
200 OK
content-type: ["application\/hal+json; charset=UTF-8"]
cache-control: ["no-cache"]
date: ["Fri, 30 May 2014 15:16:49 GMT"]
[BODY]
result 3,

[VIEW]
{
    "result": 3,
    "_links": {
        "self": {
            "href": "http://localhost/app/add/?a=1&b=2"
        }
    }
}
```

計算結果が[BODY]に入りその表現が[VIEW]として表されてます。

### Web APIサービス化してRESTクライアントからアクセス

これをWeb APIサービスにしてみましょう。

```
$ php -S 0.0.0.0:8081 bootstrap/contexts/api.php 
```

RESTクライアントで確かめてみましょう。

> 例えば Chrome アプリの [Advanced REST client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo/) など

## Webサイトの確認

次はWebサイトです。最初から用意されているIndexページのスクリプトを使用します。

まずはコンソールでアクセスします。

```
$ php bootstrap/contexts/dev.php get /
```

```
200 OK
cache-control: ["no-cache"]
date: ["Fri, 30 May 2014 15:36:12 GMT"]
[BODY]
greeting Hello BEAR.Sunday,

[VIEW]
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="utf-8">
    <title>BEAR.Sunday</title>
    <link href="//netdna.bootstrapcdn.com/bootswatch/3.0.0/united/bootstrap.min.css" rel="stylesheet">
</head>
<body>
<div class="container">
    <h2>Hello BEAR.Sunday</h2>
    <p>template engine: twig</p>
</div>
</body>
</html>
```

同じスクリプトでWebサーバーを立てる事もできます。

```
$ php -S 0.0.0.0:8082 -t var/www/ bootstrap/contexts/dev.php
```

Webブラウザで0.0.0.0:8082にアクセスします。

## ページリソースファイルの作成

計算ページをつくるために、Addリソースにアクセスするページリソースを作成します。

**src/Resource/Page/Calc.php**
```php
<?php

namespace Koriym\Work\Resource\Page;

use BEAR\Resource\ResourceObject;
use BEAR\Sunday\Inject\ResourceInject;

class Calc extends ResourceObject
{
    use ResourceInject;

    public function onGet($a, $b)
    {
        $add = $this->resource
            ->get
            ->uri('app://self/add')
            ->withQuery(['a' => $a, 'b' => $b])
            ->request();
        $this['a'] = $a;
        $this['b'] = $b;
        $this['add'] = $add;

        return $this;
    }
}
```

**src/Resource/Page/Calc.twig**
```
<!DOCTYPE html>
<html lang="ja">
<head>
</head>
<body>
<div class="container">
    <h2>{{ a }} + {{ b }} = {{ add.result }}</h2>
</div>
</body>
</html>
```

アクセスしてみましょう。

`http://0.0.0.0:8082/calc?a=1&b=2`

---
二度リクエストすると、以下のエラーが出ます。キャッシュをクリアするとok。

> ErrorException
E_RECOVERABLE_ERROR: Argument 1 passed to BEAR\Package\Dev\Dev::setApp() must be an instance of BEAR\Sunday\Extension\Application\AppInterface, instance of Koriym\Work\Resource\Page\Calc given, called in .../bear-workshop/Koriym.Work/bootstrap/contexts/dev.php on line 48 and defined
in .../bear-workshop/Koriym.Work/vendor/bear/package/src-dev/Dev/Dev.php on line 81

問題 ray/diの依存の問題でした。`composer.json`のrequireに以下を追記し`composer update`すると解決します。
```
"ray/di": "dev-master"
```
---

## DIチャレンジ

この結果をログします。ログにはmonologを使いますが`new`で作成しないでPSR3のログインターフェイスを介してログを受け取ります。

**ヒント1**

ログオブジェクトは以下で取得できます。ロガーインターフェイスは`vendor/psr/log`にあります。

```
$ composer require monolog/monolog "~1.0"
```

**ヒント2**

[Ray.DiのマニュアルのREADME](https://github.com/koriym/Ray.Di)をみて、インターフェイスと実クラスをバインドします。バインドはAppModuleに直接かいてもいいでしょう。バインドにはProviderバインディングを使います。

## AOPチャレンジ

指定したメソッドの実行時間を計るインターセプターをつくりましょう。実行した結果は最初は画面に出力します。
`startWith`のmatcherを使用してクラスやメソッドを指定し、メソッド内の処理の実行時間を計るインターセプターをバインドします。バインドには`AppModule`で`bindInterceptor`メソッドを使います。

インターセプターはこのようなものになるでしょう。

```php
<?php

namespace Koriym\Work\Interceptor;

use Ray\Aop\MethodInterceptor;
use Ray\Aop\MethodInvocation;

class BenchMarker implements MethodInterceptor
{
    public function invoke(MethodInvocation $invocation)
    {
        $start = microtime(true);
        $result = $invocation->proceed(); // 元のメソッドの実行
        $time = microtime(true) - $start;

        var_dump($time);

        return $result;

    }
}
```

### 応用1
`@Benchmark`とアノテーションをつけたメソッドにインターセプターをバインドするように変更しましょう。

### 応用2
また実行時間は画面に出力するのではなくてインターセプターにインジェクトしたログで行うように変更してみましょう。