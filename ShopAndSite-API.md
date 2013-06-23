GMO Gemでは、API呼び出しにGMOから与えられたショップID、ショップパス、サイトID、サイトパスが必要になるAPIをShopAndSite APIと定義しています。

ShopAndSite APIは、GMO::Payment::ShopAndSiteAPIクラスで扱うことができます。
初期化の際には、GMOから指定されたショップID、ショップパス、サイトID、サイトパス、APIのホスト名を引数で渡す必要があります。

```ruby
gmo = GMO::Payment::ShopAndSiteAPI.new \
  :shop_id => "foo",
  :shop_pass => "bar",
  :site_id => "foo",
  :site_pass => "bar",
  :host => "mul-pay.com"
```


## 2.17.2.1. 決済後カード登録(TradedCard)
指定されたオーダーID の取引に使用したカードを登録します。

```ruby
result = gmo.trade_card \
  :order_id => "order_id",
  :member_id => "member_id"
```