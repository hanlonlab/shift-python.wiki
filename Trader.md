### Constructors:
  * [Trader(username)](#trader)

### Member Functions:
  * [connect(cfgFile, password)](#connect)
  * [disconnect()](#disconnect)
  * [isConnected()](#isconnected)
  * [submitOrder(order)](#submitorder)
  * [getPortfolioSummary()](#getportfoliosummary)
  * [getPortfolioItems()](#getportfolioitems)
  * [getPortfolioItem(symbol)](#getportfolioitem)
  * [getSubmittedOrdersSize()](#getsubmittedorderssize)
  * [getSubmittedOrders()](#getsubmittedorders)
  * [getWaitingListSize()](#getwaitinglistsize)
  * [getWaitingList()](#getwaitinglist)
  * [cancelAllPendingOrders()](#cancelallpendingorders)
  * [getLastPrice(symbol)](#getlastprice)
  * [getClosePrice(symbol, buy, size)](#getcloseprice)
  * [getBestPrice(symbol)](#getbestprice)
  * [getOrderBook(symbol, type)](#getorderbook)
  * [getOrderBookWithDestination(symbol, type)](#getorderbookwithdestination)
  * [getStockList()](#getstocklist)
  * [requestCompanyNames()](#requestcompanynames)
  * [getCompanyNames()](#getcompanynames)
  * [getCompanyName(symbol)](#getcompanyname)
  * [requestSamplePrices(symbols, samplingFrequency=1, samplingWindow=31)](#requestsampleprices)
  * [cancelSamplePricesRequest(symbols)](#cancelsamplepricesrequest)
  * [cancelAllSamplePricesRequests()](#cancelallsamplepricesrequests)
  * [getSamplePricesSize(symbol)](#getsamplepricessize)
  * [getSamplePrices(symbol, midprices=False)](#getsampleprices)
  * [getLogReturnsSize(symbol)](#getlogreturnssize)
  * [getLogReturns(symbol, midprices=False)](#getlogreturns)
  * [subOrderBook(symbol)](#suborderbook)
  * [unsubOrderBook(symbol)](#unsuborderbook)
  * [subAllOrderBook()](#suballorderbook)
  * [unsubAllOrderBook()](#unsuballorderbook)
  * [getSubscribedOrderBookList()](#getsubscribedorderbooklist)

---

## <a id="trader"></a> Trader(userName)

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

## <a id="connect"></a> connect(cfgFile, password)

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

## <a id="disconnect"></a> disconnect()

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

## <a id="isconnected"></a> isConnected()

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

## <a id="submitorder"></a> submitOrder(order)

This method submits an order to the server.

### Parameters

`shift.Order`: [shift.Order](https://github.com/hanlonlab/shift-python/wiki/shift.Order)

### Return Value

NA

### Example

> The following example shows the usage of the submitOrder(order) method:
> ```python
> limitBuy = shift.Order(shift.Order.LIMIT_BUY, "AAPL", 1, 10.00)
> trader.submitOrder(limitBuy)
> ```

---

## <a id="getportfoliosummary"></a> getPortfolioSummary()

This method returns the current summary of the portfolio, which consists of the total buying power, total amount of traded shares, and total realized P&L.

### Parameters

NA

### Return Value

`shift.PortfolioSummary` : The current portfolio summary, see also [shift.PortfolioSummary](https://github.com/hanlonlab/shift-python/wiki/shift.PortfolioSummary).

### Example

> The following example shows the usage of the getPortfolioSummary() method:
> ```python
> print("Buying Power\tTotal Shares\tTotal P&L\tTimestamp")
> print("%12.2f\t%12d\t%9.2f\t%s" % (trader.getPortfolioSummary().totalBP,
>                                    trader.getPortfolioSummary().totalShares,
>                                    trader.getPortfolioSummary().totalRealizedPL,
>                                    trader.getPortfolioSummary().timestamp))
> Buying Power  Total Shares    Total P&L   Timestamp
>     72769.00           600        -4.00   2018-12-10 18:04:20.395905
> ```
---

## <a id="getportfolioitems"></a> getPortfolioItems()

This method returns the items in the portfolio, the items are in the form of a dictionary with keys as symbol and corresponding traded price, amount of traded shares, and realized P&L.

### Parameters

NA

### Return Value

`Dict[str, shift.PortfolioItem]` : The current porfolio items, with tickers as keys to the dictionary, see also [shift.PortfolioItem](https://github.com/hanlonlab/shift-python/wiki/shift.PortfolioItem).

### Example

> The following example shows the usage of the getPortfolioItems() method:
>```python
> print("Symbol\t\tShares\t\tPrice\t\tP&L\t\tTimestamp")
> for item in trader.getPortfolioItems().values():
>     print("%s\t\t%6d\t%9.2f\t%7.2f\t\t%s" %
>           (item.getSymbol(), item.getShares(), item.getPrice(), item.getRealizedPL(), item.getTimestamp()))
> Symbol        Shares      Price       P&L     Timestamp
> AAPL             100     178.83     -3.00     2018-12-10 18:04:20.393751
> MSFT             100      93.44     -1.00     2018-12-10 18:04:20.395630
>
>```
---

## <a id="getportfolioitem"></a> getPortfolioItem(symbol)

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
> print("Symbol\t\tShares\t\tPrice\t\tP&L\t\tTimestamp")
> print("%s\t\t%6d\t%9.2f\t%7.2f\t\t%s" %
        (item.getSymbol(), item.getShares(), item.getPrice(), item.getRealizedPL(), item.getTimestamp()))
> Symbol        Shares      Price       P&L     Timestamp
> AAPL             100     178.83     -3.00     2018-12-10 18:04:20.393751
>```

---

## <a id="getsubmittedorderssize"></a> getSubmittedOrdersSize()

This method returns the number of orders in the submitted orders list.

### Parameters

NA

### Return Value

`int` : Number of orders in the submitted orders list.

### Example

> The following example shows the usage of the getSubmittedOrdersSize() method:
>```python
> print("Submitted orders size: %d" % trader.getSubmittedOrdersSize())
> Submitted orders size: 6
>```

---

## <a id="getsubmittedorders"></a> getSubmittedOrders()

This method returns the submitted orders and their information such as symbol, price, size, type, and id. This list contains all previous submitted orders, both executed or not, but does not include cancellation requests.

### Parameters

NA

### Return Value

`List[shift.Order]` : List of submitted orders, see also [shift.Order](https://github.com/hanlonlab/shift-python/wiki/shift.Order).

### Example

> The following example shows the usage of the getSubmittedOrders() method:
>```py
> print("Symbol\tType\t\t\t\t\t\tPrice\tSize\tID\t\t\t\t\t\t\t\t\t\tTimestamp")
> for order in trader.getSubmittedOrders():
>     print("%s\t%s\t\t%5.2f\t%4d\t%s\t%s" %
>           (order.symbol, order.type, order.price, order.size, order.id, order.timestamp))
> Symbol    Type                        Price   Size    ID                                      Timestamp
> AAPL      OrderType.MARKET_BUY         0.00      1    306bf636-96bb-4a70-bea3-0a294b8f8bd8    2018-12-10 18:04:13.206968
> MSFT      OrderType.MARKET_BUY         0.00      1    22f6881c-df69-4832-9876-530675bf9041    2018-12-10 18:04:13.212949
> AAPL      OrderType.MARKET_SELL        0.00      1    a85cbcbd-79ad-4cc9-aa85-5235fd0f8f44    2018-12-10 18:04:16.388690
> MSFT      OrderType.MARKET_SELL        0.00      1    9d6bea14-b044-494d-af51-2e426f5674c5    2018-12-10 18:04:16.388982
> AAPL      OrderType.MARKET_BUY         0.00      1    7dd0556f-1eeb-406b-8051-b8c836f713f9    2018-12-10 18:04:20.283382
> MSFT      OrderType.MARKET_BUY         0.00      1    ade35816-4e6f-44e9-8adb-01a42a4f0e08    2018-12-10 18:04:20.283664
>```

---

## <a id="getwaitinglistsize"></a> getWaitingListSize()

This method returns the number of orders in the waiting list, in other words the orders which are not being executed yet.

### Parameters

NA

### Return Value

`int` : Number of orders in the waiting list.

### Example

> The following example shows the usage of the getWaitingListSize() method:
>```py
> print("Waiting list size: %d" % trader.getWaitingListSize())
> Waiting list size: 2
>```

---

## <a id="getwaitinglist"></a> getWaitingList()

This method returns orders in the waiting list and their information such as symbol, price, size, type, and id. The list contains all previous submitted orders that are yet to be executed.

### Parameters

NA

### Return Value

`List[shift.Order]` : List of orders in the waiting list, see also [shift.Order](https://github.com/hanlonlab/shift-python/wiki/shift.Order).

### Example

> The following example shows the usage of the getWaitingList() method:
>```python
> print("Symbol\tType\t\t\t\t\tPrice\tSize\tID\t\t\t\t\t\t\t\t\t\tTimestamp")
> for order in trader.getWaitingList():
>     print("%s\t%s\t\t%5.2f\t%4d\t%s\t%s" %
>           (order.symbol, order.type, order.price, order.size, order.id, order.timestamp))
> Symbol    Type                    Price   Size    ID                                      Timestamp
> MSFT      OrderType.LIMIT_BUY     10.00     10    1852d7ac-c088-4ffa-b805-2bf0c8166fc4    2018-12-10 18:11:25.165196
> AAPL      OrderType.LIMIT_BUY     10.00     10    f9b8e05e-2b54-43e5-addd-c3917d824e24    2018-12-10 18:11:25.165198
>```

---

## <a id="cancelallpendingorders"></a> cancelAllPendingOrders()

This method cancels all pending orders (i.e. the current orders in the waiting list).

### Parameters

NA

### Return Value

NA

### Example

> The following example shows the usage of the cancelAllPendingOrders() method:
>```py
> trader.cancelAllPendingOrders()
>```

---

## <a id="getlastprice"></a> getLastPrice(symbol)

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

## <a id="getcloseprice"></a> getClosePrice(symbol, buy, size)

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

## <a id="getbestprice"></a> getBestPrice(symbol)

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

## <a id="getorderbook"></a> getOrderBook(symbol, type, no_of_entries)

This method is used to get the order book for a corresponding symbol and type.

### Parameters

* `symbol: str`

    The symbol of the requested order book.

* `type: shift::OrderBook::Type`

    The type of the requested order book: GLOBAL_ASK; GLOBAL_BID; LOCAL_ASK;LOCAL_BID.

* `no_of_entries: int`

    Display only n(no_of_entries) entries. 

### Return Value

`List[shift.OrderBookEntry]` : List of order book entries, see also [shift.OrderBookEntry](https://github.com/hanlonlab/shift-python/wiki/shift.OrderBookEntry).

### Example

> The following example shows the usage of the getOrderBook(symbol, type) method:
>```py
> print("Price\tSize\tDest\tTime")
> for order in trader.getOrderBook("AAPL", shift.OrderBookType.GLOBAL_BID, 5):
>     print("%5.2f\t%4d\t%s\t%4d" %
>           (order.price, order.size, order.destination, order.time))
> Price     Size    Dest    Time
> 178.67      41    Market  895197
> 178.66      17    Market  895181
> 178.65      18    Market  894804
> 178.64       8    Market  883155
> 178.63       9    Market  882932
>```

---

## <a id="getorderbookwithdestination"></a> getOrderBookWithDestination(symbol, type)

This method is used to get the order book for a corresponding symbol and type, with routing (destination) information.
 
### Parameters

* `symbol: str`

    The symbol of the requested order book.

* `type: shift::OrderBook::Type`

    The type of the requested order book: GLOBAL_ASK; GLOBAL_BID; LOCAL_ASK; LOCAL_BID.

### Return Value

`List[shift.OrderBookEntry]` : List of order book entries, see also [shift.OrderBookEntry](https://github.com/hanlonlab/shift-python/wiki/shift.OrderBookEntry).

### Example

> The following example shows the usage of the getOrderBookWithDestination(symbol, type) method:
>```py
> print("Price\tSize\tDest\tTime")
> for order in trader.getOrderBookWithDestination("AAPL", shift.OrderBookType.GLOBAL_BID):
>     print("%5.2f\t%4d\t%s\t\t%4d" %
>           (order.price, order.size, order.destination, order.time))
> Price     Size    Dest    Time
> 178.66       6    BAT     899455
> 178.66       7    DEX     898231
> 178.66       9    NAS     895181
> 178.66       5    PSE     895176
> 178.65       5    BAT     894804
> 178.65       6    DEX     894435
> 178.65       2    NAS     894648
> 178.65       4    PSE     894752
> 178.64       2    BAT     883155
> 178.64       2    DEX     882936
> ...
>```

---

## <a id="getstocklist"></a> getStockList()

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

## <a id="requestcompanynames"></a> requestCompanyNames()

This method requests the download of company names for the current tradable symbols.

### Parameters

NA

### Return Value

NA

### Example

> The following example shows the usage of the getCompanyName(symbol) method
>```py
> trader.requestCompanyNames()   
>```

---

## <a id="getcompanynames"></a> getCompanyNames()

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

## <a id="getcompanyname"></a> getCompanyName(symbol)

This method returns the company name for the requested symbol. A call to [requestCompanyNames()](#requestCompanyNames) is required before using this function.

### Parameters

* `symbol: str`

    The symbol of the requested company name.

### Return Value

`str: ` The company name of the requested symbol.

### Example

> The following example shows the usage of the getCompanyName(symbol) method
>```py
> trader.getCompanyName("AAPL")   
> 'Apple Inc.'  
>```

---

## <a id="requestsampleprices"></a> requestSamplePrices(symbols, samplingFrequency=1, samplingWindow=31)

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

## <a id="cancelsamplepricesrequest"></a> cancelSamplePricesRequest(symbols)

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

## <a id="cancelallsamplepricesrequests"></a> cancelAllSamplePricesRequests()

This method cancels all current price sampling processes.

### Parameters

NA

### Return Value

`bool` :  `True` if successfully cancelled, `False` otherwise (e.g. there were no processes to cancel).

### Example

> The following example shows the usage of the getSamplePricesSize(symbol) method:
>```python
> trader.cancelAllSamplePricesRequests()  
>```

---

## <a id="getsamplepricessize"></a> getSamplePricesSize(symbol)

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

## <a id="getsampleprices"></a> getSamplePrices(symbol, midprices=False)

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

## <a id="getlogreturnssize"></a> getLogReturnsSize(symbol)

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

## <a id="getlogreturns"></a> getLogReturns(symbol, midPrices=False)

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

## <a id="suborderbook"></a> subOrderBook(symbol)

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

## <a id="unsuborderbook"></a> unsubOrderBook(symbol)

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

## <a id="suballorderbook"></a> subAllOrderBook()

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

## <a id="unsuballorderbook"></a> unsubAllOrderBook()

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

## <a id="getsubscribedorderbooklist"></a> getSubscribedOrderBookList()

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