### Constructors:
  * [Trader(username)](#Traderusername)
### Member Functions
  * [connect(cfgFile, password)](#connectcfgFile-password)
  * [disconnect()](#disconnect)
  * [isConnected()](#isConnected)
  * [submitOrder(order)](#submitOrderorder)
  * [getPortfolioSummary()](#getPortfolioSummary)
  * [getPortfolioItems()](#getPortfolioItems)
  * [getPortfolioItem(symbol)](#getPortfolioItemsymbol)
  * [getSubmittedOrdersSize()](#getSubmittedOrdersSize)
  * [getSubmittedOrders()](#getSubmittedOrders)
  * [getWaitingListSize()](#getWaitingListSize)
  * [getWaitingList()](#getWaitingList)
  * [cancelAllPendingOrders()](#cancelAllPendingOrders)
  * [getLastPrice(symbol)](#getLastPricesymbol)
  * [getClosePrice(symbol, buy, size)](#getClosePricesymbol-buy-size)
  * [getBestPrice(symbol)](#getBestPricesymbol)
  * [getOrderBook(symbol, type)](#getOrderBooksymbol-type)
  * [getOrderBookWithDestination(symbol, type)](#getOrderBookWithDestinationsymbol-type)
  * [getStockList()](#getStockList)
  * [requestCompanyNames()](#requestCompanyNames)
  * [getCompanyNames()](#getCompanyNames)
  * [getCompanyName(symbol)](#getCompanyNamesymbol)
  * [requestSamplePrices(symbols, samplingFrequency, samplingWindow)](#requestSamplePricessymbols-samplingFrequency-samplingWindow)
  * [cancelSamplePricesRequest(symbols)](#cancelSamplePricesRequestsymbols)
  * [cancelAllSamplePricesRequests()](#cancelAllSamplePricesRequests)
  * [getSamplePricesSize(symbol)](#getSamplePricesSizesymbol)
  * [getSamplePrices(symbol, midprices)](#getSamplePricessymbol-midprices)
  * [getLogReturnsSize(symbol)](#getLogReturnsSizesymbol)
  * [getLogReturns(symbol, midprices)](#getLogReturnssymbol-midprices)
  * [subOrderBook(symbol)](#subOrderBooksymbol)
  * [unsubOrderBook(symbol)](#unsubOrderBooksymbol)
  * [subAllOrderBook()](#subAllOrderBook)
  * [unsubAllOrderBook()](#unsubAllOrderBook)
  * [getSubscribedOrderBookList()](#getSubscribedOrderBookList)

---

## Trader(userName)

### Parameters

* `username : str`

    The username used to log in to the server.

### Return Value

`None`

### Example

> Usage of the constructor Trader(userName) with username `"FooBar"`:
>
> ```python
> import shift
> trader = shift.Trader("FooBar")
> ```

---

## connect(cfgFile, password)

This method connects to the server.

### Parameters

* `cfgFile : str`

    The path to the configuration file, usually named `initiator.cfg`.

* `password : str`

     The password required for login.

### Return Value

`bool` : `True` if successfully connected, `False` otherwise.

### Example

> The following example shows the usage of the connect(cfgFile, password) method:
> ```python
> trader.connect("initiator.cfg", "password")
> ```

---

## disconnect()

This method disconnects from the server.

### Parameters

NA

### Return Value

`bool` : `True` if successfully disconnected, `False` otherwise.

---

## isConnected()

This method returns the status of the connection to the server.

### Parameters

NA

### Return Value

`bool` : `True` if there is a stablished connection with the server, `False` otherwise.

---

## submitOrder(order)

This method submits an order to the server.

### Parameters

`shift.Order`: [shift.Order](https://github.com/hanlonlab/shift-python/wiki/shift.Order)

### Return Value

NA

### Example

> The following example shows the usage of the submitOrder(order) method:
> ```python
> limitBuy = shift.Order("AAPL", 100.00, 1, shift.Order.LIMIT_BUY)
> trader.submitOrder(limitBuy)
> ```

---

## getPortfolioSummary()

### Parameters

NA

### Return Value

`shift.PortfolioSummary` : The current portfolio summary, see also [shift.PortfolioSummary](https://github.com/hanlonlab/shift-python/wiki/shift.PortfolioSummary).

### Example

> The following example shows the usage of the getPortfolioSummary() method:
> ```python
> print("%12.2f\t%12d\t%9.2f" % (trader.getPortfolioSummary().totalBP,
>                                trader.getPortfolioSummary().totalShares,
>                                trader.getPortfolioSummary().totalPL))
> ```

---

## getPortfolioItems()

### Parameters

NA

### Return Value

`Dict[str, shift.PortfolioItem]` : The current porfolio items, with tickers as keys to the dictionary, see also [shift.PortfolioItem](https://github.com/hanlonlab/shift-python/wiki/shift.PortfolioItem).

### Example

> The following example shows the usage of the getPortfolioItems() method:
>```python
> for item in trader.getPortfolioItems().values():
>     print("%s\t%6d\t%9.2f\t%7.2f" % (item.getSymbol(), item.getShares(),
>                                      item.getPrice(), item.getPL()))
>```

---

## getPortfolioItem(symbol)

### Parameters

* `symbol: str`

    The symbol of the requested portfolio item.

### Return Value

`shift.PortfolioItem` : The portfolio item for the requested symbol, see also [shift.PortfolioItem](https://github.com/hanlonlab/shift-python/wiki/shift.PortfolioItem).

### Example

> The following example shows the usage of the getPortfolioItem(symbol) method:
>```python
> item = trader.getPortfolioItem("AAPL")
> print("%s\t%6d\t%9.2f\t%7.2f" % (item.getSymbol(), item.getShares(),
>                                  item.getPrice(), item.getPL()))
>```

---

## getSubmittedOrdersSize()

### Parameters

NA

### Return Value

`int` : Number of orders in the submitted orders list.

---

## getSubmittedOrders()

### Parameters

NA

### Return Value

`List[shift.Order]` : List of submitted orders, see also [shift.Order](https://github.com/hanlonlab/shift-python/wiki/shift.Order).

### Example

> The following example shows the usage of the getSubmittedOrders() method:
>```py
> for order in trader.getSubmittedOrders():
>     print("%s\t%5.2f\t%4d\t%s\t%s" % (order.symbol, order.price,
>                                       order.size, order.type,
>                                       order.id))
>```

---

## getWaitingListSize()

### Parameters

NA

### Return Value

`int` : Number of orders in the waiting list.

---

## getWaitingList()

### Parameters

NA

### Return Value

`List[shift.Order]` : List of orders in the waiting list, see also [shift.Order](https://github.com/hanlonlab/shift-python/wiki/shift.Order).

### Example

> The following example shows the usage of the getWaitingList() method:
>```python
> for order in trader.getWaitingList():
>     print("%s\t%5.2f\t%4d\t%s\t%s" % (order.symbol, order.price,
>                                       order.size, order.type,
>                                       order.id))
>```

---

## cancelAllPendingOrders()

This method cancels all pending orders (i.e. the current orders in the waiting list).

### Parameters

NA

### Return Value

NA

### Example

> The following example shows the usage of the cancelAllPendingOrders() method:
>```py
> trader.cancelAllPendingOrders()
> sleep(1)
> if trader.getWaitingListSize() == 0:
>     print("no pending orders")
>```

---

## getLastPrice(symbol)

This method returns the last traded price for a given symbol.

### Parameters

* `symbol: str`

    The symbol of the requested last price.

### Return Value

`float` : The last price for the requested symbol.

### Example

> The following example shows the usage of the getLastPrice(symbol) method:
>```py
> trader.getLastPrice("AAPL")
>```

---

## getClosePrice(symbol, buy, size)

This method returns what would be the closing price of a position if you were to buy/sell (a boolean parameter) a given amount of stocks (size) at the moment of the function call for a given symbol.

### Parameters

* `symbol: str`

    The symbol of the requested close price.

* `buy: bool`

    `True` if user wants to buy, `False` if user wants to sell.

* `size: int`

    The size of the position to close.

### Return Value

`float:` The close price for the requested symbol, position side, and size.

### Example

> The following example shows the usage of the getClosePrice(symbol, buy, size) method:
>```py
> trader.getClosePrice("AAPL", True, 5)
>```

---

## getBestPrice(symbol)

This method returns a [shift.BestPrice](https://github.com/hanlonlab/shift-python/wiki/shift.BestPrice) object for a given symbol.

### Parameters

* `symbol: str`

    The symbol of the requested best price object. 

### Return Value

`shift.BestPrice` : The best price object for the requested symbol, see also [shift.BestPrice](https://github.com/hanlonlab/shift-python/wiki/shift.BestPrice).

### Example

> The following example shows the usage of the getBestPrice(symbol) method:
>```py
> bp = trader.getBestPrice("AAPL")
> bp.getAskPrice()
> bp.getAskSize()
> bp.getBidPrice()
> bp.getBidSize()
>```

---

## getOrderBook(symbol, type)

This method is used to get the order book for a corresponding symbol and type.

### Parameters

* `symbol: str`

    The symbol of the requested order book.

* `type: shift::OrderBook::Type`

    The type of the requested order book: "A" for Global Ask; "B" for Global Bid; "a" for Local Ask; and "b" for Local Bid.

### Return Value

`List[shift.OrderBookEntry]` : List of order book entries, see also [shift.OrderBookEntry](https://github.com/hanlonlab/shift-python/wiki/shift.OrderBookEntry).

E.g.

|  Price | Destination | Type | Size | Symbol |
| ------ | ----------- | ---- | ---- | ------ |
| 178.66 |      Market |    B |	  18 |   AAPL |
| 178.65 |      Market |    B |	  49 |   AAPL |
| 178.64 |      Market |    B |	  16 |   AAPL |
| 178.63 |      Market |    B |	   1 |   AAPL |
| 178.61 |      Market |    B |	   6 |   AAPL |


### Example

> The following example shows the usage of the getOrderBook(symbol, type) method:
>```py
> for order in trader.getOrderBook("AAPL", "B"):
>     print("%f\t%s\t%s\t%4d\t%s" % (order.price, order.destination,
>                                    order.type, order.size,
>                                    order.symbol))
>```

---

## getOrderBookWithDestination(symbol, type)

This method is used to get the order book for a corresponding symbol and type, with routing (destination) information.
 
### Parameters

* `symbol: str`

    The symbol of the requested order book.

* `type: shift::OrderBook::Type`

    The type of the requested order book: "A" for Global Ask; "B" for Global Bid; "a" for Local Ask; and "b" for Local Bid.

### Return Value

`List[shift.OrderBookEntry]` : List of order book entries, see also [shift.OrderBookEntry](https://github.com/hanlonlab/shift-python/wiki/shift.OrderBookEntry).

E.g.

|  Price | Destination | Type | Size | Symbol |     Time |
| ------ | ----------- | ---- | ---- | ------ | -------- |
| 178.68 |         NAS |    B |    1 |	 AAPL |	63264.00 |
| 178.67 |         NAS |    B |    2 |	 AAPL |	63262.00 |
| 178.67 |         PSE |    B |    2 |	 AAPL |	63155.00 |
| 178.66 |         BAT |    B |    5 |	 AAPL |	57191.00 |
| 178.66 |         BOS |    B |    1 |	 AAPL |	62675.00 |
| 178.66 |         BTY |    B |    1 |	 AAPL |	62668.00 |
| 178.66 |         DEX |    B |    9 |	 AAPL |	62675.00 |
| 178.66 |         NAS |    B |    1 |	 AAPL |	62676.00 |
| 178.66 |         PSE |    B |   12 |	 AAPL |	57191.00 |
| 178.65 |         DEX |    B |   49 |	 AAPL |	57190.00 |
| 178.64 |         DEX |    B |    9 |	 AAPL |	43061.00 |
| 178.64 |         NAS |    B |    2 |	 AAPL |	43063.00 |
| 178.64 |         PSE |    B |    5 |	 AAPL |	43062.00 |

### Example

> The following example shows the usage of the getOrderBookWithDestination(symbol, type) method:
>```py
> for order in trader.getOrderBookWithDestination("AAPL", "B"):
>     print("%f\t%s\t%s\t%4d\t%s\t%f" % (order.price, order.destination,
>                                        order.type, order.size,
>                                        order.symbol, order.time))
>```

---

## getStockList()

This method returns a list of all current tradable symbols.

### Parameters

NA

### Return Value

`List[str]`: List of symbols.

### Example

> The following example shows the usage of the getStockList() method:
>```py
> trader.getStockList()
>```

---

## requestCompanyNames()

This method requests the download of company names for the current tradable symbols.

### Parameters

NA

### Return Value

NA

---

## getCompanyNames()

This method returns the company names for all the current tradable symbols. A call to [requestCompanyNames()](#requestCompanyNames) is required before using this function.

### Parameters

NA

### Return Value

`Dict[str, str]` : Dictionary of symbols as keys and company names as values.

### Example

> The following example shows the usage of getCompanyNames() method:
>```python
> trader.getCompanyNames()
>```

---

## getCompanyName(symbol)

This method return the company name for the requested symbol. A call to [requestCompanyNames()](#requestCompanyNames) is required before using this function.

### Parameters

* `symbol: str`

    The symbol of the requested company name.

### Return Value

`str: ` The company name of the requested symbol.

### Example

> The following example shows the usage of the getCompanyName(symbol) method
>```py
> trader.getCompanyName("AAPL")
>```

---

## requestSamplePrices(symbols, samplingFrequency, samplingWindow)

This method creates a separate thread that sample prices for a given list of symbols. These sample prices can then be used to compute statistics.

### Parameters

* `symbols: List[str]`

    List of requested symbols.

* `samplingFrequency: float`

    The sampling frequency (default = 1).

* `samplingWindow: int`

    The sampling window size, i.e. the number of sample prices that will be kept in memory (default = 31).

### Return Value

`bool` : `True` if request was accepted, `False` otherwise (it will be refused if all the requested symbols are already being processed by another thread).

### Example

> The following example shows the usage of the requestSamplePrices() method
>```py
> trader.requestSamplePrices(["AAPL", "CSCO", "INTC", "MSFT"])
>```

---

## cancelSamplePricesRequest(symbols)

This method cancels all current price sampling processes for the specified symbols.

### Parameters

* `symbols: List[str]`

    List of symbols for which the user wishes to cancel their price sampling processes.

### Return Value

`bool` :  `True` if successfully cancelled, `False` otherwise (e.g. there were no processes to cancel).

### Example

> The following example shows the usage of the cancelSamplePricesRequest(symbols) method:
>```python
> trader.cancelSamplePricesRequest(["AAPL", "CSCO", "INTC", "MSFT"])
>```

---

## cancelAllSamplePricesRequests()

This method cancels all current price sampling processes.

### Parameters

NA

### Return Value

`bool` :  `True` if successfully cancelled, `False` otherwise (e.g. there were no processes to cancel).

---

## getSamplePricesSize(symbol)

This method returns the number of prices currently sampled for the requested symbol.  A call to [requestSamplePrices(symbols, samplingFrequency, samplingWindow)](#requestSamplePricessymbols-samplingFrequency-samplingWindow) is required before using this function. The result will not exceed the `samplingWindow` size of the sample prices request.

### Parameters

* `symbol: str`

    The symbol of the requested sample prices size.

### Return Value

`int` : Number of prices currently sampled for the requested symbol. It will not exceed the `samplingWindow` size of the sample prices request.

### Example

> The following example shows the usage of the getSamplePricesSize(symbol) method:
>```python
> trader.getSamplePricesSize("AAPL")
>```

---

## getSamplePrices(symbol, midprices)

This method returns all current sampled prices for the requested symbol. A call to [requestSamplePrices(symbols, samplingFrequency, samplingWindow)](#requestSamplePricessymbols-samplingFrequency-samplingWindow) is required before using this function.

### Parameters

* `symbol: str`

    The symbol of the requested sample prices.

* `midPrices: bool`

    `True` for mid prices, `False` for last prices (default = `False`).

### Return Value

`List[float]` : List of sample prices.

### Example

> The following example shows the usage of the getSamplePrices(symbol) method:
>```python
> trader.getSamplePrices("AAPL")
> [179.39, 179.38, 179.38, 179.38, 179.38, 179.38, 179.38, 179.39, 179.39, 179.39, 179.40, 179.40, 179.40, 179.39..
>```

---

## getLogReturnsSize(symbol)

This method returns the number of log returns currently sampled for the requested symbol.  A call to [requestSamplePrices(symbols, samplingFrequency, samplingWindow)](#requestSamplePricessymbols-samplingFrequency-samplingWindow) is required before using this function. The result will not exceed the `samplingWindow` size of the sample prices request, minus 1.

### Parameters

* `symbol: str`

    The symbol of the requested sample log returns size.

### Return Value

`int` : Number of log returns currently sampled for the requested symbol. It will not exceed the `samplingWindow` size of the sample prices request, minus 1.

### Example

> The following example shows the usage of the getLogReturnsSize(symbol) method
>```python
> trader.getLogReturnsSize("AAPL")
>```

---

## getLogReturns(symbol, midPrices)

This method returns all current sampled log returns for the requested symbol. A call to [requestSamplePrices(symbols, samplingFrequency, samplingWindow)](#requestSamplePricessymbols-samplingFrequency-samplingWindow) is required before using this function.

### Parameters

* `symbol: str`

    The symbol of the requested sample log returns.

* `midPrices: bool`

    `True` for using mid prices to compute log returns, `False` for using last prices (default = `False`).

### Return Value

`List[float]` : List of sample log returns.

### Example

> The following example shows the usage of the getLogReturns(symbol) method:
>```py
> trader.getLogReturns("AAPL")
> [0.00011203854137598057, -5.6017701608901405e-05, 0.00011203226540956734, 0.000112019715587941, 0.0, 0.0, 0.0, 0.00016800604861266777, 0.0, 0.0, 0.0, 0.0, 0.0, 5.599574433823307e-05..
>```

---

## subOrderBook(symbol)

This method subscribes to the order book data stream of the requested symbol.

### Parameters

* `symbol: str`

    The symbol of the order book subscribe request.

### Return Value

`bool` : `True` if subscription request was accepted, `False` otherwise (it will be refused if the symbol is already subscribed).

### Example

> The following example shows the usage of the subOrderBook(symbol) method:
>```py
> trader.subOrderBook("AAPL")
>```

---

## unsubOrderBook(symbol)

This method unsubscribes to the order book data stream of the requested symbol.

### Parameters

* `symbol: str`

    The symbol of the order book unsubscribe request.

### Return Value

`bool` : `True` if unsubscription request was accepted, `False` otherwise (it will be refused if the symbol is already unsubscribed).

### Example

> The following example shows the usage of the unsubOrderBook(symbol) method:
>```python
> trader.unsubOrderBook("AAPL")
>```

---

## subAllOrderBook()

This method subscribes to all order book data streams.

### Parameters

NA

### Return Value

`bool` : `True` if subscription request was accepted, `False` otherwise (it will be refused if tall requested symbols are already subscribed).

---

## unsubAllOrderBook()

This method unsubscribes from all order book data streams.

### Parameters

NA

### Return Value

`bool` : `True` if unsubscription request was accepted, `False` otherwise (it will be refused if all requested symbols are already unsubscribed).

---

## getSubscribedOrderBookList()

This method returns the list of all symbols for which an order book data stream subscription is active.

### Parameters

NA

### Return Value

`List[str]` : List of all symbols for which an order book data stream subscription is active.

### Example

> The following example shows the usage of the getSubscribedOrderBookList() method:
>```python
> trader.getSubscribedOrderBookList()
>```