# PHPDay · Laravel 5.6 路由練習

這份 PHPDay 教學專案在 [routes/web.php](routes/web.php) 為同一個 `GET /` 路徑寫了兩種處理方式，適合比較 Laravel 路由與控制器的分工。

| 寫法 | 閱讀重點 |
| --- | --- |
| 閉包 | 直接呼叫 `view('welcome')`，對應 [Blade 頁面](resources/views/welcome.blade.php) |
| 控制器 | 交給 [HelloController](app/Http/Controllers/HelloController.php) 的 `index()`，回傳 `Hello, PHP Day!` |

兩段程式使用相同的路徑和 HTTP 方法。若想分別觀察結果，可在本機練習副本裡一次保留一種寫法。

## 兩個 GET / 同時保留時，誰會回應？

[鎖定檔](composer.lock)記錄 Laravel 5.6.25。這一版的 [`RouteCollection::addToCollections`](https://github.com/laravel/framework/blob/v5.6.25/src/Illuminate/Routing/RouteCollection.php) 依 HTTP 方法及「網域加 URI」索引路由。這裡兩筆宣告的索引相同，後註冊的 `HelloController@index` 會覆蓋前面的閉包。

[既有功能測試](tests/Feature/ExampleTest.php)只檢查 200，兩種寫法都可能通過。要辨認目前實際選到的處理方式，可在練習副本的 `testBasicTest()` 加上這一行。

```php
$this->assertSame('Hello, PHP Day!', $response->getContent());
```

保留兩個宣告時應符合這段純文字。若只留下閉包，則會得到完整的歡迎頁 HTML，這條斷言就能反映差異。

[composer.json](composer.json) 指定 Laravel 5.6。這份教材保留當時的框架結構，適合用於閱讀舊專案。

本倉庫是 [zx1986/phpday-laravel](https://github.com/zx1986/phpday-laravel) 的 fork。
