# Deposit API

This feature is available on a [PR](https://github.com/t-k/gmo-payment-ruby/pull/20).

GMO gem can be used to setup payment accounts and registering deposits for those accounts.

```ruby
gmo = GMO::Payment::DepositAPI.new \
  shop_id: 'foo',
  shop_pass: 'bar',
  host: 'test-remittance.gmopg.jp'
```

## AccountRegistration

```ruby
result = gmo.register_account \
  method: 1,
  bank_id: 'bank12345',
  bank_code: '0001',
  branch_code: '813',
  account_type: 1,
  account_name: 'An Yutzy',
  account_number: '0012345'
```

Set `method` to 2 for updating the account and 3 for deleting the account.

`account_type` accepts values 1 (normal), 2 (current) and 3 (savings).

Other options that can be passed to `register_account` are:
- `free` A field for storing any metadata with the account
- `branch_code_jp` Branch code in Japanese
- `account_number_jp` Account number in Japanese

## AccountSearch

```ruby
result = gmo.search_account(bank_id: 'bank12345')
```

## DepositRegistration

```ruby
result = gmo.register_deposit \
  method: 1,
  bank_id: 'bank12345',
  deposit_id: 'dep00001',
  amount: '1000'
```

Set `method` to 2 for cancelling the deposit.

## DepositSearch

```ruby
result = gmo.search_deposit(deposit_id: 'dep00001')
```

## BalanceSearch

```ruby
result = gmo.search_balance
```