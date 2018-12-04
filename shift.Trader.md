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

### Example

> The following example shows the usage of the disconnect() method:
> ```python
> trader.disconnect()
> ```

---

## isConnected()

This method returns the status of the connection to the server.

### Parameters

NA

### Return Value

`bool` : `True` if there is a stablished connection with the server, `False` otherwise.

### Example

> The following example shows the usage of the isConnected() method:
> ```python
> trader.isConnected()
> ```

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
> limitBuy = shift.Order(shift.Order.LIMIT_BUY, "AAPL", 1, 100.00)
> trader.submitOrder(limitBuy)
> ```

---

## getPortfolioSummary()

This method returns the current summary of the portfolio, which consists of the total buying power, total amount of traded shares, and total realized P&L.

### Parameters

NA

### Return Value

`shift.PortfolioSummary` : The current portfolio summary, see also [shift.PortfolioSummary](https://github.com/hanlonlab/shift-python/wiki/shift.PortfolioSummary).

### Example

> The following example shows the usage of the getPortfolioSummary() method:
> ```python
> print("%12.2f\t%12d\t%9.2f" % (trader.getPortfolioSummary().totalBP,
>                                trader.getPortfolioSummary().totalShares,
>                                trader.getPortfolioSummary().totalRealizedPL))
> ```
---

## getPortfolioItems()

This method returns the items in the portfolio, the items are in the form of a dictionary with keys as symbol and corresponding traded price, amount of traded shares, and realized P&L.

### Parameters

NA

### Return Value

`Dict[str, shift.PortfolioItem]` : The current porfolio items, with tickers as keys to the dictionary, see also [shift.PortfolioItem](https://github.com/hanlonlab/shift-python/wiki/shift.PortfolioItem).

### Example

> The following example shows the usage of the getPortfolioItems() method:
>```python
> for item in trader.getPortfolioItems().values():
>     print("%s\t%6d\t%9.2f\t%7.2f" % (item.getSymbol(), item.getShares(),
>                                      item.getPrice(), item.getRealizedPL()))
>```
---

## getPortfolioItem(symbol)

This method returns an item in the portfolio, given a user provided symbol. The item contains information such as traded price, amount of traded shares, and realized P&L.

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
>                                  item.getPrice(), item.getRealizedPL()))
>```

---

## getSubmittedOrdersSize()

This method returns the number of orders in the submitted orders list.

### Parameters

NA

### Return Value

`int` : Number of orders in the submitted orders list.

### Example

> The following example shows the usage of the getSubmittedOrdersSize() method:
>```python
> print("Submitted orders size: " + str(trader.getSubmittedOrdersSize()))
> Submitted orders size: 2
>```

---

## getSubmittedOrders()

This method returns the submitted orders and their information such as symbol, price, size, type, and id. This list contains all previous submitted orders, both executed or not, but does not include cancellation requests.

### Parameters

NA

### Return Value

`List[shift.Order]` : List of submitted orders, see also [shift.Order](https://github.com/hanlonlab/shift-python/wiki/shift.Order).

### Example

> The following example shows the usage of the getSubmittedOrders() method:
>```py
> for order in trader.getSubmittedOrders():
>     print("%s\t%s\t\t%5.2f\t%4d\t%s" %
>           (order.symbol, order.type, order.price, order.size, order.id))
>```

---

## getWaitingListSize()

This method returns the number of orders in the waiting list, in other words the orders which are not being executed yet.

### Parameters

NA

### Return Value

`int` : Number of orders in the waiting list.

### Example

> The following example shows the usage of the getWaitingListSize() method:
>```py
> print("Waiting list size: " + str(trader.getWaitingListSize()))
> Waiting list size: 6
>```

---

## getWaitingList()

This method returns orders in the waiting list and their information such as symbol, price, size, type, and id. The list contains all previous submitted orders that are yet to be executed.

### Parameters

NA

### Return Value

`List[shift.Order]` : List of orders in the waiting list, see also [shift.Order](https://github.com/hanlonlab/shift-python/wiki/shift.Order).

### Example

> The following example shows the usage of the getWaitingList() method:
>```python
> for order in trader.getWaitingList():
>     print("%s\t%s\t\t%5.2f\t%4d\t%s\t%s" %
>           (order.symbol, order.type, order.price, order.size, order.id))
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
> 178.74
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
> 178.53
>```

---

## getBestPrice(symbol)

This method returns a [shift.BestPrice](https://github.com/hanlonlab/shift-python/wiki/shift.BestPrice) object for a given symbol. In other words, it returns the best bid and ask prices and their corresponding volume information.

### Parameters

* `symbol: str`

    The symbol of the requested best price object. 

### Return Value

`shift.BestPrice` : The best price object for the requested symbol, see also [shift.BestPrice](https://github.com/hanlonlab/shift-python/wiki/shift.BestPrice).

### Example

> The following example shows the usage of the getBestPrice(symbol) method:
>```py
> bp = trader.getBestPrice("AAPL")
> bp.getBidPrice()
> 178.56
> bp.getBidSize()
> 22
> bp.getAskPrice()
> 178.57
> bp.getAskSize()
> 16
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

### Example

> The following example shows the usage of the getOrderBook(symbol, type) method:
>```py
> for entry in trader.getOrderBook("AAPL", shift.OrderBookType.GLOBAL_BID, 5):
>     print("%5.2f\t%4d\t%4d\t\t%s" % (entry.price, entry.size,
>                                      entry.time, entry.destination))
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


### Example

> The following example shows the usage of the getOrderBookWithDestination(symbol, type) method:
>```py
> for entry in trader.getOrderBookWithDestination("AAPL", shift.OrderBookType.GLOBAL_BID):
>     print("%5.2f\t%4d\t%4d\t\t%s" % (entry.price, entry.size,
>                                      entry.time, entry.destination))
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
> ['AAPL','AXP','BA','CAT','CSCO','CVX','DIS','DWDP','GS','HD','IBM','INTC','JNJ','JPM','KO','MCD',
> 'MMM','MRK','MSFT','NKE','PFE','PG','TRV','UNH','UTX','V','VZ','WBA','WMT','XOM']
>```

---

## requestCompanyNames()

This method requests the download of company names for the current tradable symbols.

### Parameters

NA

### Return Value

NA

### Example

> The following example shows the usage of the getCompanyName(symbol) method
>```py
>trader.requestCompanyNames()   
>```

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
> {'AAPL': 'Apple Inc.',  
> 'AXP': 'American Express Company',  
> 'BA': 'The Boeing Company',  
> 'CAT': 'Caterpillar Inc.',  
> 'CSCO': 'Cisco Systems, Inc.',  
> 'CVX': 'Chevron Corporation',  
> 'DIS': 'The Walt Disney Company',  
> 'DWDP': 'DowDuPont Inc.',  
> 'GS': 'The Goldman Sachs Group, Inc.',  
> 'HD': 'The Home Depot, Inc.',  
> 'IBM': 'International Business Machines Corporation',  
> 'INTC': 'Intel Corporation',  
> 'JNJ': 'Johnson & Johnson',  
> 'JPM': 'JPMorgan Chase & Co.',  
> 'KO': 'The Coca-Cola Company',  
> 'MCD': "McDonald's Corporation",  
> 'MMM': '3M Company',  
> 'MRK': 'Merck & Co., Inc.',  
> 'MSFT': 'Microsoft Corporation',  
> 'NKE': 'NIKE, Inc.',  
> 'PFE': 'Pfizer Inc.',  
> 'PG': 'The Procter & Gamble Company',  
> 'TRV': 'The Travelers Companies, Inc.',  
> 'UNH': 'UnitedHealth Group Incorporated',  
> 'UTX': 'United Technologies Corporation',  
> 'V': 'Visa Inc.',  
> 'VZ': 'Verizon Communications Inc.',  
> 'WBA': 'Walgreens Boots Alliance, Inc.',  
> 'WMT': 'Walmart Inc.',  
> 'XOM': 'Exxon Mobil Corporation'}  
>```

---

## getCompanyName(symbol)

This method returns the company name for the requested symbol. A call to [requestCompanyNames()](#requestCompanyNames) is required before using this function.

### Parameters

* `symbol: str`

    The symbol of the requested company name.

### Return Value

`str: ` The company name of the requested symbol.

### Example

> The following example shows the usage of the getCompanyName(symbol) method
>```py
>trader.getCompanyName("AAPL")   
> 'Apple Inc.'  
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

### Example

> The following example shows the usage of the getSamplePricesSize(symbol) method:
>```python
>trader.cancelAllSamplePricesRequests()  
>```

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
> 31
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
> 30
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
> [0.00011203854137598057, -5.6017701608901405e-05, 0.00011203226540956734, 0.000112019715587941, 0.0, 0.0, 0.0, 0.00016800604861266777..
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

### Example

> The following example shows the usage of the getSubscribedOrderBookList() method:
>```python
> trader.subAllOrderBook()
>```


---

## unsubAllOrderBook()

This method unsubscribes from all order book data streams.

### Parameters

NA

### Return Value

`bool` : `True` if unsubscription request was accepted, `False` otherwise (it will be refused if all requested symbols are already unsubscribed).

### Example

> The following example shows the usage of the getSubscribedOrderBookList() method:
>```python
> trader.unsubAllOrderBook()
>```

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
