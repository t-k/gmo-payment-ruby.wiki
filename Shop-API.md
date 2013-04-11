# Shop API
GMO Gemでは、API呼び出しにGMOから与えられたショップID、ショップパスが必要になるAPIをShop APIと定義しています。
取引登録、決済ステータス変更等、決済に関するAPIが主です。

Shop APIは、GMO::Payment::ShopAPIクラスで扱うことができます。
初期化の際には、GMOから指定されたショップID、ショップパス、APIのホスト名を引数で渡す必要があります。

```ruby
gmo = GMO::Payment::ShopAPI.new \
  :shop_id => "foo",
  :shop_pass => "bar",
  :host => "mul-pay.com"
```


## 2.1.2.1.取引登録(EntryTran)
以降の決済取引で必要となる取引 ID と取引パスワードの発行を行い、取引を開始します。

```ruby
result = gmo.entry_tran \
  :order_id => 100,
  :job_cd => "AUTH",
  :amount => 100
```

## 2.2.2.2.決済実行(ExecTran)
カード番号と有効期限の情報を使用して、カード会社と通信を行い決済を実施し、結果を返します。

```ruby
result = gmo.exec_tran \
  :order_id => 100,
  :access_id => "access_id",
  :access_pass => "access_pass",
  :method => 1,
  :pay_times => 1,
  :card_no => "4111111111111111",
  :expire => "1405", #format must be YYMM
  :client_field_1 => "client_field1"
```


## 2.14.2.1.決済変更(AlterTran)
仮売上の決済に対して実売上を行います。尚、実行時に仮売上時との金額チェックを行います。

```ruby
result = gmo.alter_tran \
  :access_id => "access_id",
  :access_pass => "access_pass",
  :job_cd => "SALES",
  :amount => 100
```


## 2.15.2.1.金額変更(ChangeTran)
決済が完了した取引に対して金額の変更を行います。

```ruby
result = gmo.change_tran \
  :access_id => "access_id",
  :access_pass => "access_pass",
  :JobCd => 100,
  :Amount => 100`
```

## 2.16.2.1.取引状態参照(SearchTrade)
指定したオーダーID の取引情報を取得します。

```ruby
result = gmo.search_trade \
  :order_id => "order_id"
```


## 13.1.2.1.取引状態参照(SearchTradeMulti)

指定したオーダーIDの取引情報を取得します。
```ruby
result = gmo.search_trade_multi \
  :order_id => "order_id",
  :pay_type => "0"
```