# PHPDay · Laravel 5.6 路由練習

這份 PHPDay 教學專案在 [routes/web.php](routes/web.php) 為同一個 `GET /` 路徑寫了兩種處理方式，適合比較 Laravel 路由與控制器的分工。

| 寫法 | 閱讀重點 |
| --- | --- |
| 閉包 | 直接呼叫 `view('welcome')`，對應 [Blade 頁面](resources/views/welcome.blade.php) |
| 控制器 | 交給 [HelloController](app/Http/Controllers/HelloController.php) 的 `index()`，回傳 `Hello, PHP Day!` |

兩段程式使用相同的路徑和 HTTP 方法。若想分別觀察結果，可在本機練習副本裡一次保留一種寫法。

[composer.json](composer.json) 指定 Laravel 5.6。這份教材保留當時的框架結構，適合用於閱讀舊專案。

本倉庫是 [zx1986/phpday-laravel](https://github.com/zx1986/phpday-laravel) 的 fork。
