# Awaitable
イベントと時間を待機することが可能です。

## Listen
イベントを待機するにはlistenを使用します。
```php
$event = yield \Flowy\listen({ ~~~ }Event::class);
```
例えばPlayerJoinEventを待機するには以下のようになります。
```php
$event = yield \Flowy\listen(PlayerChatEvent::class);
```
また、listenの引数は可変長なので以下のように記述することで複数のイベントを同時に待機することも可能です。
```php
$event = yield \Flowy\listen(PlayerJoinEvent::class, PlayerQuitEvent::class);
```
$eventには指定したイベントのいずれかが代入され処理が続行します。  
上の例ではPlayerJoinEventまたはPlayerQuitEventのインスタンスが入ります。
***
指定した条件をクリアするまでイベントを待機したい場合はfilterを使いましょう。
filterには引数を1つ持ちbool型を返すクロージャを指定します。
```php
$event = yield \Flowy\listen(PlayerChatEvent::class)
    ->filter(function($ev){ return $ev->getMessage() === 'heysiri'; });
```
上の例は下のコードとほぼ等価です。
```php
do{
    $event = yield \Flowy\listen(PlayerChatEvent::class);
while($event->getMessage() === 'heysiri');
```
また、メソッドチェーンにより何度もfilterを呼ぶことで複数の条件を指定することが可能です。  
複数指定した場合、全ての条件をクリアすることで処理が継続されます。

## Delay
一定時間待機する場合はdelayを使用します。
```php
yield \Flowy\delay({tick count});
```
yield delayは何も値を返しません。