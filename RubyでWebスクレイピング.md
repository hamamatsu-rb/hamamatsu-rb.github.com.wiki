## スクレイピング

_ウェブスクレイピング（英: Web scraping）とは、ウェブサイトから情報を抽出するコンピュータソフトウェア技術のこと。ウェブ・クローラー[1]あるいはウェブ・スパイダー[2]とも呼ばれる。 _
(https://ja.wikipedia.org/wiki/ウェブスクレイピング)

## クローリング?スクレイピング?

個人的には以下のように使い分けている. 

### Webクローリング

取得したhtmlからハイパーリンクを抽出し、リンクするページを抽出する.


### Webスクレイピング

取得したhtmlから欲しいデータを抽出する.


## Yahoo!ニュースのトピックから記事の一覧を取得する

元ネタ
http://morizyun.github.io/blog/ruby-nokogiri-scraping-tutorial/


```
ruby -v 
=> ruby 2.4.0dev
gem install nokogiri -v '1.6.8'
```

```ruby
require "nokogiri"
require "open-uri"
require "awesome_print"

url = "http://news.yahoo.co.jp/topics"
html = open(url)
doc = Nokogiri::HTML.parse(html)
ap doc.css(".topicsMod > .list > ul > li > a").map{|r| {href: r["href"], text:r.text} }
```

## Nokogiri がインストールできない場合

[Cloud9](https://c9.io/?redirect=0)


## やってみる

Nokogiriはインストールでハマりかねないので、オンラインIDEのCloud9を使うことにします。
（Rubyスクリプトではなく、Railsアプリとなる）

簡単に試してみたところ、

- Nokogiriのインストールが可能
- bin以下のコマンドがローカル時とかわりなく実行可能である


## コードなど

### プロジェクトの作成

![create_a_new](https://s3-ap-northeast-1.amazonaws.com/jacoyutorius/pictures/hmrb68/Create_a_New_Workspace.png?X-Amz-Date=20160913T163142Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=b323115d3e267bbad077ced00ec033290ebc92bfae4830864657d3ad9070625a&X-Amz-Credential=ASIAJVCKXO2SZWARERQA/20160913/ap-northeast-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEJH//////////wEaDInY6p5SgL6Ay42u%2BCL%2BAQviS8vt520N38I0bxPFtV/ua20/HCijf70L%2B9IBCNjArKU0nGDLC9JsaVaoAns1vA1nLF1T/F8cnNC%2BDfHdruZBfvJj2WZBs3r4fAolsxlD/sT6ANfv05K2f6OzeLufa2bEcA4Tx4WCyHOIMErotZhYS/Q9W6/4rmfImbZBnz2CT5uiFX%2BHVTM6ijOJFdwXAOo6W0exUYWxxwvsZmM0F7eNLowXxj%2B6GvNrxSpyOnGea1%2B2CoiVQmwBbBeKk5tl7dft5tozFlB6JVUaTJ/iCk0%2BTlVoumoH0z%2BuxlqZTK%2Bub7cqdaH0C%2B1bQ4g3leq9ME/Yqffcz0VxQ9MbfXwFKK3M4L4F)

しばし待つ

![cloud9](https://s3-ap-northeast-1.amazonaws.com/jacoyutorius/pictures/hmrb68/hmrb68_-_Cloud9.png?X-Amz-Date=20160913T163354Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=dcedb8ff753493dd311dc8f1b8e2a3be560ddd75d806ca6d443400159e113cb9&X-Amz-Credential=ASIAJVCKXO2SZWARERQA/20160913/ap-northeast-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEJH//////////wEaDInY6p5SgL6Ay42u%2BCL%2BAQviS8vt520N38I0bxPFtV/ua20/HCijf70L%2B9IBCNjArKU0nGDLC9JsaVaoAns1vA1nLF1T/F8cnNC%2BDfHdruZBfvJj2WZBs3r4fAolsxlD/sT6ANfv05K2f6OzeLufa2bEcA4Tx4WCyHOIMErotZhYS/Q9W6/4rmfImbZBnz2CT5uiFX%2BHVTM6ijOJFdwXAOo6W0exUYWxxwvsZmM0F7eNLowXxj%2B6GvNrxSpyOnGea1%2B2CoiVQmwBbBeKk5tl7dft5tozFlB6JVUaTJ/iCk0%2BTlVoumoH0z%2BuxlqZTK%2Bub7cqdaH0C%2B1bQ4g3leq9ME/Yqffcz0VxQ9MbfXwFKK3M4L4F)

IDEが起動する

![cloud9_1](https://s3-ap-northeast-1.amazonaws.com/jacoyutorius/pictures/hmrb68/hmrb68_-_Cloud9_1.png?X-Amz-Date=20160913T163439Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=f0c85c9d1b086afec210f33c96b18fdfbcb1a85edba993c0a05a527bb20b154c&X-Amz-Credential=ASIAJVCKXO2SZWARERQA/20160913/ap-northeast-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEJH//////////wEaDInY6p5SgL6Ay42u%2BCL%2BAQviS8vt520N38I0bxPFtV/ua20/HCijf70L%2B9IBCNjArKU0nGDLC9JsaVaoAns1vA1nLF1T/F8cnNC%2BDfHdruZBfvJj2WZBs3r4fAolsxlD/sT6ANfv05K2f6OzeLufa2bEcA4Tx4WCyHOIMErotZhYS/Q9W6/4rmfImbZBnz2CT5uiFX%2BHVTM6ijOJFdwXAOo6W0exUYWxxwvsZmM0F7eNLowXxj%2B6GvNrxSpyOnGea1%2B2CoiVQmwBbBeKk5tl7dft5tozFlB6JVUaTJ/iCk0%2BTlVoumoH0z%2BuxlqZTK%2Bub7cqdaH0C%2B1bQ4g3leq9ME/Yqffcz0VxQ9MbfXwFKK3M4L4F)



### Gemfileに以下を追記

```ruby
gem "nokogiri"
gem "awesome_print"
gem "hashie"
gem 'pry-byebug'
```

![cloud9_2](https://s3-ap-northeast-1.amazonaws.com/jacoyutorius/pictures/hmrb68/hmrb68_-_Cloud9_2.png?X-Amz-Date=20160913T163434Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=8076b9d6b6e90d54115739336f69b4321ff904db1cf8cc2f2383fcae094f6470&X-Amz-Credential=ASIAJVCKXO2SZWARERQA/20160913/ap-northeast-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEJH//////////wEaDInY6p5SgL6Ay42u%2BCL%2BAQviS8vt520N38I0bxPFtV/ua20/HCijf70L%2B9IBCNjArKU0nGDLC9JsaVaoAns1vA1nLF1T/F8cnNC%2BDfHdruZBfvJj2WZBs3r4fAolsxlD/sT6ANfv05K2f6OzeLufa2bEcA4Tx4WCyHOIMErotZhYS/Q9W6/4rmfImbZBnz2CT5uiFX%2BHVTM6ijOJFdwXAOo6W0exUYWxxwvsZmM0F7eNLowXxj%2B6GvNrxSpyOnGea1%2B2CoiVQmwBbBeKk5tl7dft5tozFlB6JVUaTJ/iCk0%2BTlVoumoH0z%2BuxlqZTK%2Bub7cqdaH0C%2B1bQ4g3leq9ME/Yqffcz0VxQ9MbfXwFKK3M4L4F)


### bin/bundle install する

```shell
bin/bundle install
```

![cloud9_3](https://s3-ap-northeast-1.amazonaws.com/jacoyutorius/pictures/hmrb68/hmrb68_-_Cloud9_3.png?X-Amz-Date=20160913T163518Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=72da2a18fca0a5d12469205d05d4315648f51bbe551ce8e320e2d62ffdaa0289&X-Amz-Credential=ASIAJVCKXO2SZWARERQA/20160913/ap-northeast-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEJH//////////wEaDInY6p5SgL6Ay42u%2BCL%2BAQviS8vt520N38I0bxPFtV/ua20/HCijf70L%2B9IBCNjArKU0nGDLC9JsaVaoAns1vA1nLF1T/F8cnNC%2BDfHdruZBfvJj2WZBs3r4fAolsxlD/sT6ANfv05K2f6OzeLufa2bEcA4Tx4WCyHOIMErotZhYS/Q9W6/4rmfImbZBnz2CT5uiFX%2BHVTM6ijOJFdwXAOo6W0exUYWxxwvsZmM0F7eNLowXxj%2B6GvNrxSpyOnGea1%2B2CoiVQmwBbBeKk5tl7dft5tozFlB6JVUaTJ/iCk0%2BTlVoumoH0z%2BuxlqZTK%2Bub7cqdaH0C%2B1bQ4g3leq9ME/Yqffcz0VxQ9MbfXwFKK3M4L4F)

### controllerを作成

```
bin/rails g controller topics index
```

app/controllers/topics_controller

```ruby
def index
  require 'open-uri'
  url = "http://news.yahoo.co.jp/topics"
  html = open(url)
  doc = Nokogiri::HTML.parse(html)
  @result = doc.css(".topicsMod > .list > ul > li > a").select{|r|r.text != "もっと見る"}.map{|r| Hashie::Mash.new(url: r["href"], text:r.text) }
end
```

![cloud9_4](https://s3-ap-northeast-1.amazonaws.com/jacoyutorius/pictures/hmrb68/hmrb68_-_Cloud9_4.png?X-Amz-Date=20160913T163531Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=00566785ea2e3a85c3d825a00481cbac0381c4dbd1cb88ea2956e002fd1a502f&X-Amz-Credential=ASIAJVCKXO2SZWARERQA/20160913/ap-northeast-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEJH//////////wEaDInY6p5SgL6Ay42u%2BCL%2BAQviS8vt520N38I0bxPFtV/ua20/HCijf70L%2B9IBCNjArKU0nGDLC9JsaVaoAns1vA1nLF1T/F8cnNC%2BDfHdruZBfvJj2WZBs3r4fAolsxlD/sT6ANfv05K2f6OzeLufa2bEcA4Tx4WCyHOIMErotZhYS/Q9W6/4rmfImbZBnz2CT5uiFX%2BHVTM6ijOJFdwXAOo6W0exUYWxxwvsZmM0F7eNLowXxj%2B6GvNrxSpyOnGea1%2B2CoiVQmwBbBeKk5tl7dft5tozFlB6JVUaTJ/iCk0%2BTlVoumoH0z%2BuxlqZTK%2Bub7cqdaH0C%2B1bQ4g3leq9ME/Yqffcz0VxQ9MbfXwFKK3M4L4F)


### View

app/views/topics/index.html.erb

```ruby
<div id="contents">
  <% @result.each do |r| %>
    <li><a href="<%= r.url%>"><%= r.text %></a></li>
  <% end %>
</div>
```

### routingの設定

condig/routes.rb

```ruby
root "topics#index"
```


### 「Run Project」ボタンをクリック後、「Your code is running~」の後のURLをｸﾘｯｸ

![cloud9_3](https://s3-ap-northeast-1.amazonaws.com/jacoyutorius/pictures/hmrb68/hmrb68_-_Cloud9+3.png?X-Amz-Date=20160913T163323Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=12ae1acf02512147157031ce9f312932f788d04f9291ebb3798c2d5f6e51f9f1&X-Amz-Credential=ASIAJVCKXO2SZWARERQA/20160913/ap-northeast-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEJH//////////wEaDInY6p5SgL6Ay42u%2BCL%2BAQviS8vt520N38I0bxPFtV/ua20/HCijf70L%2B9IBCNjArKU0nGDLC9JsaVaoAns1vA1nLF1T/F8cnNC%2BDfHdruZBfvJj2WZBs3r4fAolsxlD/sT6ANfv05K2f6OzeLufa2bEcA4Tx4WCyHOIMErotZhYS/Q9W6/4rmfImbZBnz2CT5uiFX%2BHVTM6ijOJFdwXAOo6W0exUYWxxwvsZmM0F7eNLowXxj%2B6GvNrxSpyOnGea1%2B2CoiVQmwBbBeKk5tl7dft5tozFlB6JVUaTJ/iCk0%2BTlVoumoH0z%2BuxlqZTK%2Bub7cqdaH0C%2B1bQ4g3leq9ME/Yqffcz0VxQ9MbfXwFKK3M4L4F)


### bin/rails consoleも実行可能

個人的には、irbとかpryで↑のdocあたりまで実行しておいて、そこからブラウザのDevelopperConsoleを開いて対象のページのHTMLとにらめっこしながらあーでもないこーでもないとcssパスの指定方法を試行錯誤する感じ。
綺麗に削り落とせたら、selectでフィルタしたりmapで整形したりする。




## 気をつけること

[Webスクレイピングの法律周りの話をしよう！](http://qiita.com/nezuq/items/3cc9772118ad112c18dc)


