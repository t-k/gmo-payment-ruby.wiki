# エラーハンドリング

GMO API結果のエラーは、以下の例のようにGMO::Payment::APIErrorにて捕捉します。

```ruby
begin
  site_api = GMO::Payment::SiteAPI.new \
    site_id:   "site_id",
    site_pass: "site_pass",
    host:      "site_host"
  result = site_api.save_member(member_id: "member_id")
rescue GMO::Payment::APIError => e
   puts e.response_body
   # => ErrCode=hoge&ErrInfo=hoge
   puts e.error_info
   # {"ErrCode"=>"hoge", "ErrInfo"=>"hoge"}
rescue
end
```