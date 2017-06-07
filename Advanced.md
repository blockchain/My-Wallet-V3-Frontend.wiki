# Javascript Console

## Pay to multiple addresses

```js
p = new Blockchain.Payment(Blockchain.MyWallet.wallet)

p
  .to(['1Fhy1dVmLqVEPz6nbosBtoHV8qB6yvRmWw', '1MQa8fdy9EH8Vd954uhzKeXa2BLWiFSmuR'])
  .from(0)
  .amount([30000, 30000]) // In Satoshi
  .build()
  .sign()
  .publish()
```