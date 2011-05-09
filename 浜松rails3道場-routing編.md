浜松Rails3道場とは、浜松のRubyistがRails3を規約中心に習うより慣れろ方式で勉強する試みである。

## Routing編

### 参考

* [[Ruby on Rails Guides: Rails Routing from the Outside In|http://guides.rubyonrails.org/routing.html]]
* [[Ruby on Rails Documentation|http://api.rubyonrails.org/]]
  * [[ActionDispatch::Routing|http://api.rubyonrails.org/classes/ActionDispatch/Routing.html]]

### Routingとは

HTTPリクエスト(URL、メソッド)を基に、コントローラーおよびアクションを呼び出す仕組み。

The routing module provides URL rewriting in native Ruby. It’s a way to redirect incoming requests to controllers and actions. (Ruby on Rails Documentation|ctionDispatch::Routing)

### Routingを使う

* config/routes.rbで設定する
* Controllerで使う
* Viewで使う

### Routingの確認

* アプリケーションを起動しブラウザで確認
* rake routes
* テスト

### Routingのテスト

* assert_routing, assert_recognizes
* Rspec-2 for Rails-3

### Default route

```ruby
match ':controller(/:action(/:id(.:format)))'
```

### Named routes

```ruby
match '/login' => 'accounts#login', :as => 'login'

# Use root as a shorthand to name a route for the root path “/”.
root :to => 'blogs#index'
```

### Pretty URLs

```ruby
match '/articles/:year/:month/:day' => 'articles#find_by_id', :constraints => {
  :year       => /\d{4}/,
  :month      => /\d{1,2}/,
  :day        => /\d{1,2}/
}
```

### Resources

...

### Name Space

...

### Mixed routes

...

