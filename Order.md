### Constructors:
  * [Order(type, symbol, size, price=0.0, id="")](#order)

### Properties:
  * `type : shift::Order::Type`. The possible values are:
      * shift.Order.LIMIT_BUY
      * shift.Order.LIMIT_SELL
      * shift.Order.MARKET_BUY
      * shift.Order.MARKET_SELL
      * shift.Order.CANCEL_BID
      * shift.Order.CANCEL_ASK
  * `symbol : str`
  * `size : int`
  * **[NOT AVAILABLE YET]** `executed_size : int`
  * `price : float`
  * **[NOT AVAILABLE YET]** `executed_price : float`
  * `id : str`
  * **[NOT AVAILABLE YET]** `status : shift::Order::Status`. The possible values are:
    * shift.Order.PENDING_NEW
    * shift.Order.NEW
    * shift.Order.PARTIALLY_FILLED
    * shift.Order.FILLED
    * shift.Order.CANCELED
    * shift.Order.PENDING_CANCEL
    * shift.Order.REJECTED
  * `timestamp : datetime.datetime`

---

## <a id="order"></a> Order(type, symbol, size, price=0.0, id="")

### Parameters

* `type : shift::Order::Type`

    The type of the order.

* `symbol : str`

    The symbol of the order.

* `size : int`

    The size of the order (1 size = 100 shares).

* `price : float`

    The price of the order. It is only required for market orders.

* `id : str`

    The ID of the order. It is only required for the cancellation of orders.

### Return Value

`None`