浜松Rails3道場とは、習うより慣れろ方式で、Rails3のツボを浜松のRubyist達へ伝える試みである。

## Routing編

### 参考

* [[Ruby on Rails Guides: Rails Routing from the Outside In|http://guides.rubyonrails.org/routing.html]]
* [[RailsCasts - #203 Routing in Rails 3|http://railscasts.com/episodes/203-routing-in-rails-3]]
* [[Ruby on Rails Documentation|http://api.rubyonrails.org/]]
  * [[ActionDispatch::Routing|http://api.rubyonrails.org/classes/ActionDispatch/Routing.html]]

### 前準備

練習用のRailsプロジェクトを作る。参考環境: Ruby 1.9.2, Rails 3.0.7

```sh
% rails new routing-dojo
% bundle install
```

## Routingとは

HTTPリクエスト(URL、メソッド)を受け取って、コントローラーのアクションを呼び出す仕組み。また、パスやURLを生成し文字列によるこれらのハードコードを回避することができる。

The Rails router recognizes URLs and dispatches them to a controller’s action. It can also generate paths and URLs, avoiding the need to hardcode strings in your views.(Ruby on Rails Guides)

### Routingを使う

確認用のコントローラーを生成
```sh
rails g controller catalog view
```

設定ファイルにrouteを追加する。
```ruby
# config/routes.rb
match 'products/:id' => 'catalog#view'
```

Viewで使う
```erb
<% # app/views/catalog/view.html.erb %>
<%= link_to 'Product: 2', :controller => 'catalog', :action => 'view', :id => 2 %>
```

Controllerで使う
```ruby
# app/controllers/catalog_controller.rb
redirect_to :controller => 'catalog', :action => 'view', :id => 3
```

### Routingを確認する

* サーバーを起動しブラウザで確認
* rake routes タスクで確認
* rails console コマンドで確認
* テストを書いて確認

### コンソールで確認

```sh
% rake routes
...
/products/:id(.:format)          {:controller=>"catalog", :action=>"view"}
...
% rails console
Loading development environment (Rails 3.0.7)
> r = ActionController::Routing::Routes
> r.recognize_path '/products/1'
 => {:controller=>"catalog", :action=>"view", :id=>"1"}
> r.generate :controller => 'catalog', :action => 'view', :id => '2' 
 => "/products/2"
```

### Routingのテスト

Railsのコントローラーのテストでは、Routingをテストするための３種類のビルトインアサーションが用意されている。
```ruby
# test/functional/catalog_controller_test.rb

# assert_generates(expected_path, options, defaults={}, extras = {}, message=nil)
assert_generates "/products/1", :controller => 'catalog', :action => 'view', :id => '1'

# assert_recognizes(expected_options, path, extras={}, message=nil)
assert_recognizes({ :controller => "catalog", :action => "view", :id => "2" }, "/products/2")

# assert_routing(path, options, defaults={}, extras={}, message=nil)
assert_routing "/products/3", { :controller => "catalog", :action => "view", :id => "3" }
```

url_forなどを使いビューのテストでも検証することができる。
```ruby
# test/unit/helpers/catalog_helper_test.rb
assert_equal '/products/1', url_for(:controller => 'catalog', :action => 'view', :id => '1')
```

### 試してみよう！
* 'products/:id' の productsと:id の部分を変更してみよう。
* ビューで :controller や :action などのキーをTypoしてみよう。

### 参考
Test::Unitの代わりにRSpecを使うと専用のRouting specsが生成される。
```ruby
# spec/routing/catalog_routing.spec
describe "routing to catalog" do
  it "routes /products/:id to catalog#show for id" do
    { :get => "/products/1" }.should route_to(
      :controller => "catalog",
      :action => "view",
      :id => "1"
    )
  end
end
```

### Named routes

Routeには名前を付けることができる。

```ruby
# config/routes.rb
match 'products/:id/purchase' => 'catalog#purchase', :as => :purchase

# test/functional/catalog_controller_test.rb
assert_equal "/products/1/purchase", purchase_path(:id => '1')
assert_equal "http://test.host/products/2/purchase", purchase_url(:id => 2)
```

アプリケーションのrootでは専用のショートカットが使える。

```ruby
root :to => "welcome#index" # root_path => '/'
```

### 試してみよう！

* 'catalog#view' へのRoutingにも名前を付けてみよう。
* ビューでxxx_path, xxx_url をTypoしてみよう。

### 教訓その1

_名前なきRoute使うべからず！_ 名前付きの方がトラブルが少なく、テストもしやすい。

## Resource Routing: the Rails標準

Resource Routingを使うことによって、レストフルなURLを通じてリソースフルなコントローラーにアクセスするためのRouteを素早く宣言できる。index, show, new, edit, create, update, deleteといったリソースを操作するためのお決まりのRouteを幾つも書かなくても、たった1行で済ませることができる。

### Resource Routingの規約

RailsではResource Routingの規約に基づいて、HTTPメソッドとURLをコントローラーのアクションにマッピングする。

まず、設定ファイルに以下のようなRouteを追加する。
```ruby
# config/route.rb
resources :products
```

これにより、PruductsControllerの7つのアクションとHTTPリクエストをマッピングする以下のようなRouteが追加される。

| **HTTPメソッド** | **リクエストPath** | **アクション** | **一般的な動作** |
|:-----------|------------:|:------------:|:------------:|
| GET |	/products	| index | Productのリストを表示する |
| GET |	/products/new	| new |	新しいProductを追加するためのフォームを表示する |
|POST |	/products	| create | 新しいProductを作成する |
|GET |	/products/:id |	show |	指定されたProductを表示する |
|GET |	/products/:id/edit |	edit |	指定されたProductを編集するためのフォームを表示する |
|PUT |	/products/:id |	update | 指定されたProductを更新する |
|DELETE | /products/:id | destroy | 指定されたProductを削除する |

### Resource RoutingのPathとURL

Resource Routingで追加されたRouteは以下のような名前で呼び出すことができる。

```ruby
products_path  # => /products
new_product_path # => /products/new
edit_product_path(id) # => /products/:id/edit (例: edit_product_path(10) => /products/10/edit)
product_path(id) # => /products/:id (例: product_path(10) => /products/10)
```

### 試してみよう!

* Resource Routing によって呼び出される7つのアクションを持つProductsControllerを追加して動作確認やテストをしてみよう。
* 同じリクエストPathを持ち、HTTPメソッドが違うRouteへのリンクをビューに追加してみよう。

### 教訓その2

_可能なかぎりResource Routingを使うべし！_ 名前付けで悩まなくてすむ。規約により共通の理解が得やすい。Scaffoldがそのまま使える。

### ネームスペース付きのResource Routing

複数のコントローラーを単一のネームスペースに配置したい場合がある。例えば、管理者用に幾つかのリソースフルなコントローラーを Admin::ネームスペースに配置したいとする。つまり、 app/controllers/admin ディレクトリの中にコントローラーを作成した場合は以下のように記述すれば良い。

```ruby
namespace :admin do
  resources :products
end
```

これにより、以下のようなRouteが追加される。

| **HTTPメソッド** | **リクエストPath** | **アクション** | **ヘルパー** |
|:-----------|------------:|:------------:|:------------:|
|GET	|/admin/products	|index	 |admin_products_path|
|GET	|/admin/products/new	|new	 |new_admin_product_path|
|POST	|/admin/products	|create	 |admin_products_path|
|GET	|/admin/products/1	|show	 |admin_product_path(id)|
|GET	|/admin/products/1/edit	|edit	 |edit_admin_product_path(id)|
|PUT	|/admin/products/1	|update	 |admin_product_path(id)|
|DELETE	|/admin/products/1	|destroy	| admin_product_path(id) |

### 試してみよう!

* Admin::ProductsControllerを追加して動作確認やテストをしてみよう。

### ネストしたリソース

アプリケーション内に親子関係を持つ以下のようなモデルがあるとする。

class Products < ActiveRecord::Base
  has_many :comments
end
 
class Comment < ActiveRecord::Base
  belongs_to :product
end

Routeをネストするによってこのような関連を設定できる。この場合、以下のようなRoutingを宣言する。

```ruby
resources :products do
  resources :comments
end
```

これにより、CommentsControllerとHTTPリクエストをマッピングする以下のようなRouteが追加される。

| **HTTPメソッド** | **リクエストPath** | **アクション** | **ヘルパー** |
|:-----------|------------:|:------------:|:------------:|
|GET	|/products/1/comments	|index	 |product_comments_path|
|GET	|/products/1/comments/new	|new	 |new_product_comment_path|
|POST	|/products/1/comments	|create	 |product_comments_path|
|GET	|/products/1/comments/1	|show	 |product_comment_path(id)|
|GET	|/products/1/comments/1/edit	|edit	 |product_comment_path(id)|
|PUT	|/products/1/comments/1	|update	 |product_comment_path(id)|
|DELETE	|//products/1/comments/1	|destroy	| product_comment_path(id) |

### 試してみよう!

* CommentsControllerを追加して動作確認やテストをしてみよう。

### Creating Paths and URLs From Objects

In addition to using the routing helpers, Rails can also create paths and URLs from an array of parameters. For example, suppose you have this set of routes:

 resources :magazines do
  resources :ads
end
When using magazine_ad_path, you can pass in instances of Magazine and Ad instead of the numeric IDs.

 <%= link_to "Ad details", magazine_ad_path(@magazine, @ad) %>
You can also use url_for with a set of objects, and Rails will automatically determine which route you want:

 <%= link_to "Ad details", url_for(@magazine, @ad) %>
In this case, Rails will see that @magazine is a Magazine and @ad is an Ad and will therefore use the magazine_ad_path helper. In helpers like link_to, you can specify just the object in place of the full url_for call:

 <%= link_to "Ad details", [@magazine, @ad] %>
If you wanted to link to just a magazine, you could leave out the Array:

 <%= link_to "Magazine details", @magazine %>
This allows you to treat instances of your models as URLs, and is a key advantage to using the resourceful style.

### Adding More RESTful Actions

You are not limited to the seven routes that RESTful routing creates by default. If you like, you may add additional routes that apply to the collection or individual members of the collection.

2.9.1 Adding Member Routes

To add a member route, just add a member block into the resource block:

 resources :photos do
  member do
    get 'preview'
  end
end
This will recognize /photos/1/preview with GET, and route to the preview action of PhotosController. It will also create the preview_photo_url and preview_photo_path helpers.

Within the block of member routes, each route name specifies the HTTP verb that it will recognize. You can use get, put, post, or delete here. If you don’t have multiple member routes, you can also pass :on to a route, eliminating the block:

 resources :photos do
  get 'preview', :on => :member
end
2.9.2 Adding Collection Routes

To add a route to the collection:

 resources :photos do
  collection do
    get 'search'
  end
end
This will enable Rails to recognize paths such as /photos/search with GET, and route to the search action of PhotosController. It will also create the search_photos_url and search_photos_path route helpers.

Just as with member routes, you can pass :on to a route:

 resources :photos do
  get 'search', :on => :collection
end
2.9.3 A Note of Caution

If you find yourself adding many extra actions to a resourceful route, it’s time to stop and ask yourself whether you’re disguising the presence of another resource.

## Customizing Resourceful Routes
### Specifying a Controller to Use
### Specifying Constraints
### Overriding the Named Helpers
### Overriding the new and edit Segments
### Prefixing the Named Route Helpers
### Restricting the Routes Created
### Translated Paths
### Overriding the Singular Form
### Using :as in Nested Resources
