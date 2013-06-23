# エラーハンドリング

GMO API結果のエラーは、以下の例のようにGMO::Payment::APIErrorにて捕捉します。

```ruby
begin
  result = shop_api.save_member(member_id: uid)
rescue GMO::Payment::APIError => e
   puts e.response_body
   # => ErrCode=hoge&ErrInfo=hoge
   puts e.error_info
   # {"ErrCode"=>"hoge", "ErrInfo"=>"hoge"}
rescue
end
```