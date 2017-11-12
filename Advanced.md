# Javascript Console

## Pay to multiple addresses

```js
p = new Blockchain.Payment(Blockchain.MyWallet.wallet)

p
  .to(['17PyNLdT8rpiaNEBLg4D2FHWPJiUzz3bbZ', '17PyNLdT8rpiaNEBLg4D2FHWPJiUzz3bbZ'])
  .from(0)
  .amount([30000, 30000]) // In Satoshi
  .build()
  .sign()
  .publish()
```