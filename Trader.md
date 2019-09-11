### Constructors:
  * [Trader(username)](#trader)

### Member Functions:
  * [connect(cfg_file, password)](#connect)
  * [disconnect()](#disconnect)
  * [isConnected()](#isconnected)
  * [submitOrder(order)](#submitorder)
  * [submitCancellation(order)](#submitcancellation)
  * [getPortfolioSummary()](#getportfoliosummary)
  * [getPortfolioItems()](#getportfolioitems)
  * [getPortfolioItem(symbol)](#getportfolioitem)
  * [getSubmittedOrdersSize()](#getsubmittedorderssize)
  * [getSubmittedOrders()](#getsubmittedorders)
  * [getOrder(order_id)](#getorder)
  * [getExecutedOrders(order_id)](#getexecutedorders)
  * [getWaitingListSize()](#getwaitinglistsize)
  * [getWaitingList()](#getwaitinglist)
  * [cancelAllPendingOrders()](#cancelallpendingorders)
  * [getClosePrice(symbol, buy, size)](#getcloseprice)
  * [getLastPrice(symbol)](#getlastprice)
  * [getLastSize(symbol)](#getlastsize)
  * [getLastTradeTime()](#getlasttradetime)
  * [getBestPrice(symbol)](#getbestprice)
  * [getOrderBook(symbol, type, max_level=99)](#getorderbook)
  * [getOrderBookWithDestination(symbol, type)](#getorderbookwithdestination)
  * [getStockList()](#getstocklist)
  * [requestCompanyNames()](#requestcompanynames)
  * [getCompanyNames()](#getcompanynames)
  * [getCompanyName(symbol)](#getcompanyname)
  * [requestSamplePrices(symbols, sampling_frequency=1, sampling_window=31)](#requestsampleprices)
  * [cancelSamplePricesRequest(symbols)](#cancelsamplepricesrequest)
  * [cancelAllSamplePricesRequests()](#cancelallsamplepricesrequests)
  * [getSamplePricesSize(symbol)](#getsamplepricessize)
  * [getSamplePrices(symbol, mid_prices=False)](#getsampleprices)
  * [getLogReturnsSize(symbol)](#getlogreturnssize)
  * [getLogReturns(symbol, mid_prices=False)](#getlogreturns)
  * [subOrderBook(symbol)](#suborderbook)
  * [unsubOrderBook(symbol)](#unsuborderbook)
  * [subAllOrderBook()](#suballorderbook)
  * [unsubAllOrderBook()](#unsuballorderbook)
  * [getSubscribedOrderBookList()](#getsubscribedorderbooklist)

---

## <a id="trader"></a> [Trader(userName)](#constructors)

### Parameters

* `username : str`

    The username used to log in to the server.

### Return Value

`None`

### Example

> Usage of the constructor Trader(username) with username `"foo_bar"`:
>
> ```python
> import shift
> trader = shift.Trader("foo_bar")
> ```

---

## <a id="connect"></a> [connect(cfg_file, password)](#member-functions)

This method connects to the server.

### Parameters

* `cfg_file : str`

    The path to the configuration file, usually named `initiator.cfg`.

* `password : str`

     The password required for login.

### Return Value

`bool` : `True` if successfully connected, `False` otherwise.

### Example

> The following example shows the usage of the connect(cfg_file, password) method:
> ```python
> trader.connect("initiator.cfg", "password")
> ```

---

## <a id="disconnect"></a> [disconnect()](#member-functions)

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

## <a id="isconnected"></a> [isConnected()](#member-functions)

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

## <a id="submitorder"></a> [submitOrder(order)](#member-functions)

This method submits an order to the server.

### Parameters

`shift.Order`: [[shift.Order|Order]]

### Return Value

NA

### Example

> The following example shows the usage of the submitOrder(order) method:
> ```python
> limit_buy = shift.Order(shift.Order.Type.LIMIT_BUY, "AAPL", 1, 10.00)
> trader.submitOrder(limit_buy)
> ```

---

## <a id="submitcancellation"></a> [submitCancellation(order)](#member-functions)

This method converts a limit order into a cancel order, and submits it to the server. Order ID and price are kept the same, and the size of the order is subtracted by its executed size.

### Parameters

`shift.Order`: [[shift.Order|Order]]

### Return Value

NA

### Example

> The following example shows the usage of the submitCancellation(order) method:
> ```python
> for order in trader.getWaitingList():
>     trader.submitCancellation(order)
> ```

---

## <a id="getportfoliosummary"></a> [getPortfolioSummary()](#member-functions)

This method returns the current summary of the portfolio, which consists of the total buying power, total amount of traded shares, and total realized P&L.

### Parameters

NA

### Return Value

`shift.PortfolioSummary` : The current portfolio summary, see also [[shift.PortfolioSummary|PortfolioSummary]].

### Example

> The following example shows the usage of the getPortfolioSummary() method:
> ```python
> print("Buying Power\tTotal Shares\tTotal P&L\tTimestamp")
> print("%12.2f\t%12d\t%9.2f\t%26s" % (trader.getPortfolioSummary().getTotalBP(),
>                                      trader.getPortfolioSummary().getTotalShares(),
>                                      trader.getPortfolioSummary().getTotalRealizedPL(),
>                                      trader.getPortfolioSummary().getTimestamp()))
> Buying Power	Total Shares	Total P&L	Timestamp
>     975703.00	         600	    -3.00	2019-04-18 20:59:59.837795
> ```

---

## <a id="getportfolioitems"></a> [getPortfolioItems()](#member-functions)

This method returns the items in the portfolio, the items are in the form of a dictionary with keys as symbol and corresponding traded price, amount of traded shares, and realized P&L.

### Parameters

NA

### Return Value

`Dict[str, shift.PortfolioItem]` : The current portfolio items, with tickers as keys to the dictionary, see also [[shift.PortfolioItem|PortfolioItem]].

### Example

> The following example shows the usage of the getPortfolioItems() method:
>```python
> print("Symbol\t\tShares\t\tPrice\t\tP&L\t\tTimestamp")
> for item in trader.getPortfolioItems().values():
>     print("%6s\t\t%6d\t%9.2f\t%7.2f\t\t%26s" %
>           (item.getSymbol(), item.getShares(), item.getPrice(), item.getRealizedPL(), item.getTimestamp()))
> Symbol		Shares	    Price	      P&L	Timestamp
>   AAPL		  -100	   167.69	    -2.00	2019-04-18 20:59:59.760297
>    XOM		  -100	    75.25	    -1.00	2019-04-18 20:59:59.837834
>
>```

---

## <a id="getportfolioitem"></a> [getPortfolioItem(symbol)](#member-functions)

This method returns an item in the portfolio, given a user provided symbol. The item contains information such as traded price, amount of traded shares, and realized P&L.

### Parameters

* `symbol: str`

    The symbol of the requested portfolio item.

### Return Value

`shift.PortfolioItem` : The portfolio item for the requested symbol, see also [[shift.PortfolioItem|PortfolioItem]].

### Example

> The following example shows the usage of the getPortfolioItem(symbol) method:
>```python
> item = trader.getPortfolioItem("AAPL")
> print("Symbol\t\tShares\t\tPrice\t\tP&L\t\tTimestamp")
> print("%6s\t\t%6d\t%9.2f\t%7.2f\t\t%26s" %
>       (item.getSymbol(), item.getShares(), item.getPrice(), item.getRealizedPL(), item.getTimestamp()))
> Symbol		Shares	    Price	      P&L	Timestamp
>   AAPL		  -100	   167.69	    -2.00	2019-04-18 20:59:59.760297
>```

---

## <a id="getsubmittedorderssize"></a> [getSubmittedOrdersSize()](#member-functions)

This method returns the number of orders in the submitted orders list.

### Parameters

NA

### Return Value

`int` : Number of orders in the submitted orders list.

### Example

> The following example shows the usage of the getSubmittedOrdersSize() method:
>```python
> print("Submitted orders size: %d" % trader.getSubmittedOrdersSize())
> Submitted orders size: 9
>```

---

## <a id="getsubmittedorders"></a> [getSubmittedOrders()](#member-functions)

This method returns the submitted orders and their information such as symbol, price, size, type, and id. This list contains all previous submitted orders, both executed or not, but does not include cancellation requests.

### Parameters

NA

### Return Value

`List[shift.Order]` : List of submitted orders, see also [[shift.Order|Order]].

### Example

> The following example shows the usage of the getSubmittedOrders() method:
>```py
> print("Symbol\t\t\t\tType\t  Price\t\tSize\tExecuted\tID\t\t\t\t\t\t\t\t\t\t\t\t\t\t Status\t\tTimestamp")
> for order in trader.getSubmittedOrders():
>     if order.executed_size == order.size:
>         price = order.executed_price
>     else:
>         price = order.price
>     print("%6s\t%16s\t%7.2f\t\t%4d\t\t%4d\t%36s\t%23s\t\t%26s" %
>           (order.symbol, order.type, order.price, order.size,
>            order.executed_size, order.id, order.status, order.timestamp))
> Symbol		    Type	  Price		Size	    Executed	ID						         Status		Timestamp
>   AAPL	  Type.LIMIT_BUY	  10.00		   1		   1	c544caf9-78d2-4c33-8675-f2d377c96f44	        Status.CANCELED		2019-04-18 20:48:58.768379
>   AAPL	  Type.LIMIT_BUY	  10.00		  10		  10	a0228bef-7905-41a4-a06a-56f028a60a22	        Status.CANCELED		2019-04-18 20:49:00.772277
>    XOM	  Type.LIMIT_BUY	  10.00		  10		  10	3d17ccea-c922-4cac-bde7-b388b91ec681	        Status.CANCELED		2019-04-18 20:49:00.772642
>   AAPL	 Type.MARKET_BUY	 167.71		   1		   1	b3a60493-ad7b-4096-8271-e058fd05be7d	          Status.FILLED		2019-04-18 20:59:55.758615
>    XOM	 Type.MARKET_BUY	  75.26		   1		   1	3ba983f3-e705-4016-b144-76970712aa11	          Status.FILLED		2019-04-18 20:59:55.758906
>   AAPL	Type.MARKET_SELL	 167.69		   1		   1	51192791-26b0-453f-8c0e-0e106aa7b076	          Status.FILLED		2019-04-18 20:59:58.425309
>    XOM	Type.MARKET_SELL	  75.25		   1		   1	e41c61c7-0d2f-4ef6-baa9-95cea3125d11	          Status.FILLED		2019-04-18 20:59:58.425692
>   AAPL	Type.MARKET_SELL	 167.69		   1		   1	1477caf2-7376-4645-93f0-b0978ba71d03	          Status.FILLED		2019-04-18 20:59:59.598876
>    XOM	Type.MARKET_SELL	  75.25		   1		   1	118c1315-fdcd-46b8-9aac-cb7292d12a44	          Status.FILLED		2019-04-18 20:59:59.599157
>```

---

## <a id="getorder"></a> [getOrder(order_id)](#member-functions)

This method returns a previously submitted order, given a user provided order ID.

### Parameters

* `order_id: str`

    The id of a previously submitted order.

### Return Value

`shift.Order` : The order corresponding to the provided order ID, see also [[shift.Order|Order]].

### Example

> The following example shows the usage of the getOrder(order_id) method:
>```python
> order = trader.getOrder("b3a60493-ad7b-4096-8271-e058fd05be7d")
> print("%6s\t%16s\t%7.2f\t\t%4d\t\t%4d\t%36s\t%23s\t\t%26s" %
>       (order.symbol, order.type, order.price, order.size,
>        order.executed_size, order.id, order.status, order.timestamp))
> Symbol		    Type	  Price		Size	    Executed	ID						         Status		Timestamp
>   AAPL	 Type.MARKET_BUY	 167.71		   1		   1	b3a60493-ad7b-4096-8271-e058fd05be7d	          Status.FILLED		2019-04-18 20:59:55.758615
>```

---

## <a id="getexecutedorders"></a> [getExecutedOrders(order_id)](#member-functions)

This method returns a list of executed orders, given a user provided order ID. One order in the submitted orders list may correspond to several executed orders, but all will share the same order ID. Executed price and size information in these orders correspond to their individual executions. Status information corresponds to the status of the order at the moment of the particular execution.

### Parameters

* `order_id: str`

    The id of a previously submitted order.

### Return Value

`List[shift.Order]` : List of executed orders corresponding to the provided order ID, see also [[shift.Order|Order]].

### Example

> The following example shows the usage of the getExecutedOrders(order_id) method:
>```python
> limit_buy = shift.Order(shift.Order.Type.LIMIT_BUY, "AAPL", 10, 168.50)
> print("Symbol\t\t\t\tType\t  Price\t\tSize\tExecuted\tID\t\t\t\t\t\t\t\t\t\t\t\t\t\t Status\t\tTimestamp")
> for order in trader.getExecutedOrders(limit_buy.id):
>     print("%6s\t%16s\t%7.2f\t\t%4d\t\t%4d\t%36s\t%23s\t\t%26s" %
>           (order.symbol, order.type, order.executed_price, order.size,
>            order.executed_size, order.id, order.status, order.timestamp))
> Symbol		    Type	  Price		Size	    Executed	ID						         Status		Timestamp
>   AAPL	 Type.MARKET_BUY	 168.15		  10		   6	d5c5f720-b774-49f8-a0b8-eec699857d69	Status.PARTIALLY_FILLED		2019-07-25 16:54:36.337757
>   AAPL	 Type.MARKET_BUY	 168.15		  10		   4	d5c5f720-b774-49f8-a0b8-eec699857d69	          Status.FILLED		2019-07-25 16:54:36.337757
>```

---

## <a id="getwaitinglistsize"></a> [getWaitingListSize()](#member-functions)

This method returns the number of orders in the waiting list, in other words the orders which are not being executed yet.

### Parameters

NA

### Return Value

`int` : Number of orders in the waiting list.

### Example

> The following example shows the usage of the getWaitingListSize() method:
>```py
> print("Waiting list size: %d" % trader.getWaitingListSize())
> Waiting list size: 3
>```

---

## <a id="getwaitinglist"></a> [getWaitingList()](#member-functions)

This method returns orders in the waiting list and their information such as symbol, price, size, type, and id. The list contains all previous submitted orders that are yet to be executed.

### Parameters

NA

### Return Value

`List[shift.Order]` : List of orders in the waiting list, see also [[shift.Order|Order]].

### Example

> The following example shows the usage of the getWaitingList() method:
>```python
> print("Symbol\t\t\t\tType\t  Price\t\tSize\tExecuted\tID\t\t\t\t\t\t\t\t\t\t\t\t\t\t Status\t\tTimestamp")
> for order in trader.getWaitingList():
>     print("%6s\t%16s\t%7.2f\t\t%4d\t\t%4d\t%36s\t%23s\t\t%26s" %
>           (order.symbol, order.type, order.price, order.size,
>            order.executed_size, order.id, order.status, order.timestamp))
> Symbol		    Type	  Price		Size	    Executed	ID						         Status		Timestamp
>    XOM	  Type.LIMIT_BUY	  10.00		  10		   0	3d17ccea-c922-4cac-bde7-b388b91ec681	             Status.NEW		2019-04-18 20:49:00.790479
>   AAPL	  Type.LIMIT_BUY	  10.00		  10		   0	a0228bef-7905-41a4-a06a-56f028a60a22	             Status.NEW		2019-04-18 20:49:00.790481
>   AAPL	  Type.LIMIT_BUY	  10.00		   1		   0	c544caf9-78d2-4c33-8675-f2d377c96f44	             Status.NEW		2019-04-18 20:49:00.790482
>```

---

## <a id="cancelallpendingorders"></a> [cancelAllPendingOrders()](#member-functions)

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

## <a id="getcloseprice"></a> [getClosePrice(symbol, buy, size)](#member-functions)

This method returns what would be the closing price of a position if you were to buy/sell (a boolean parameter) a given amount of stocks (size) at the moment of the function call for a given symbol.

### Parameters

* `symbol: str`

    The symbol of the requested close price.

* `buy: bool`

    `True` if user wants to buy, `False` if user wants to sell.

* `size: int`

    The size of the position to close (1 size = 100 shares).

### Return Value

`float:` The close price for the requested symbol, position side, and size.

### Example

> The following example shows the usage of the getClosePrice(symbol, buy, size) method:
>```py
> trader.getClosePrice("AAPL", True, 5)
> 166.89
>```

---

## <a id="getlastprice"></a> [getLastPrice(symbol)](#member-functions)

This method returns the last traded price for a given symbol. **Synchronization with [getLastSize(symbol)](#getlastsize) is not guaranteed.**

### Parameters

* `symbol: str`

    The symbol of the requested last price.

### Return Value

`float` : The last traded price for the requested symbol.

### Example

> The following example shows the usage of the getLastPrice(symbol) method:
>```py
> trader.getLastPrice("AAPL")
> 166.75
>```

---

## <a id="getlastsize"></a> [getLastSize(symbol)](#member-functions)

This method returns the last traded size for a given symbol. **Synchronization with [getLastPrice(symbol)](#getlastprice) is not guaranteed.**

### Parameters

* `symbol: str`

    The symbol of the requested last price.

### Return Value

`int` : The last traded size for the requested symbol (1 size = 100 shares).

### Example

> The following example shows the usage of the getLastSize(symbol) method:
>```py
> trader.getLastSize("AAPL")
> 2
>```

---

## <a id="getlasttradetime"></a> [getLastTradeTime()](#member-functions)

This method returns the time of the last trade in the simulation.

### Parameters

NA

### Return Value

`datetime.datetime` : The time of the last trade in the simulation.

### Example

> The following example shows the usage of the getLastTradeTime() method:
>```py
> trader.getLastTradeTime()
> datetime.datetime(2018, 12, 17, 9, 56, 30)
>```

---

## <a id="getbestprice"></a> [getBestPrice(symbol)](#member-functions)

This method returns a [[shift.BestPrice|BestPrice]] object for a given symbol. In other words, it returns the best bid and ask prices and their corresponding volume information.

### Parameters

* `symbol: str`

    The symbol of the requested best price object. 

### Return Value

`shift.BestPrice` : The best price object for the requested symbol, see also [[shift.BestPrice|BestPrice]].

### Example

> The following example shows the usage of the getBestPrice(symbol) method:
>```py
> bp = trader.getBestPrice("AAPL")
> bp.getBidPrice()
> 166.64
> bp.getBidSize()
> 28
> bp.getAskPrice()
> 178.68
> bp.getAskSize()
> 12
>```

---

## <a id="getorderbook"></a> [getOrderBook(symbol, type, max_level=99)](#member-functions)

This method is used to get the order book for a corresponding symbol and type.

### Parameters

* `symbol: str`

    The symbol of the requested order book.

* `type: shift::OrderBook::Type`

    The type of the requested order book. The possible values are:
    * shift.OrderBookType.GLOBAL_BID
    * shift.OrderBookType.GLOBAL_ASK
    * shift.OrderBookType.LOCAL_BID
    * shift.OrderBookType.LOCAL_ASK

* `max_level: int`

    The display length, i.e. the number of top prices that will be returned (default = 99).

### Return Value

`List[shift.OrderBookEntry]` : List of order book entries, see also [[shift.OrderBookEntry|OrderBookEntry]].

### Example

> The following example shows the usage of the getOrderBook(symbol, type, max_level) method:
>```py
> print("  Price\t\tSize\t  Dest\t\tTime")
> for order in trader.getOrderBook("AAPL", shift.OrderBookType.GLOBAL_BID, 5):
>     print("%7.2f\t\t%4d\t%6s\t\t%19s" %
>           (order.price, order.size, order.destination, order.time))
>  Price		Size	  Dest		Time
> 168.06		  22	Market		2018-12-17 11:23:06
> 168.05		  22	Market		2018-12-17 11:21:32
> 168.04		  18	Market		2018-12-17 11:21:31
> 168.03		  23	Market		2018-12-17 11:21:31
> 168.02		  16	Market		2018-12-17 11:21:28
>```

---

## <a id="getorderbookwithdestination"></a> [getOrderBookWithDestination(symbol, type)](#member-functions)

This method is used to get the order book for a corresponding symbol and type, with routing (destination) information.
 
### Parameters

* `symbol: str`

    The symbol of the requested order book.

* `type: shift::OrderBook::Type`

    The type of the requested order book. The possible values are:
    * shift.OrderBookType.GLOBAL_BID
    * shift.OrderBookType.GLOBAL_ASK
    * shift.OrderBookType.LOCAL_BID
    * shift.OrderBookType.LOCAL_ASK

### Return Value

`List[shift.OrderBookEntry]` : List of order book entries, see also [[shift.OrderBookEntry|OrderBookEntry]].

### Example

> The following example shows the usage of the getOrderBookWithDestination(symbol, type) method:
>```py
> print("  Price\t\tSize\t  Dest\t\tTime")
> for order in trader.getOrderBookWithDestination("AAPL", shift.OrderBookType.GLOBAL_BID):
>     print("%7.2f\t\t%4d\t%6s\t\t%19s" %
>           (order.price, order.size, order.destination, order.time))
>   Price		Size	  Dest		Time
>  168.04		   1	   NAS		2018-12-17 11:24:30
>  168.03		   1	   BAT		2018-12-17 11:24:30
>  168.03		   1	   PSE		2018-12-17 11:24:30
>  168.03		   3	   NAS		2018-12-17 11:24:30
>  168.03		   2	   PSE		2018-12-17 11:24:30
>  168.03		   1	   BAT		2018-12-17 11:24:30
>  168.02		   9	   NYS		2018-12-17 11:24:30
>  168.02		   3	   NAS		2018-12-17 11:24:30
>  168.02		   2	   BAT		2018-12-17 11:24:30
>  168.02		   1	   DEA		2018-12-17 11:24:30
> ...
>```

---

## <a id="getstocklist"></a> [getStockList()](#member-functions)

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

## <a id="requestcompanynames"></a> [requestCompanyNames()](#member-functions)

This method requests the download of company names for the current tradable symbols.

### Parameters

NA

### Return Value

NA

### Example

> The following example shows the usage of the requestCompanyNames() method
>```py
> trader.requestCompanyNames()   
>```

---

## <a id="getcompanynames"></a> [getCompanyNames()](#member-functions)

This method returns the company names for all the current tradable symbols. A call to [requestCompanyNames()](#requestcompanynames) is required before using this function.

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

## <a id="getcompanyname"></a> [getCompanyName(symbol)](#member-functions)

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

## <a id="requestsampleprices"></a> [requestSamplePrices(symbols, sampling_frequency=1, sampling_window=31)](#member-functions)

This method creates a separate thread that sample prices for a given list of symbols. These sample prices can then be used to compute statistics.

### Parameters

* `symbols: List[str]`

    List of requested symbols.

* `sampling_frequency: float`

    The sampling frequency, in seconds (default = 1).

* `sampling_window: int`

    The sampling window size, i.e. the number of sample prices that will be kept in memory (default = 31).

### Return Value

`bool` : `True` if request was accepted, `False` otherwise (it will be refused if all the requested symbols are already being processed by another thread).

### Example

> The following example shows the usage of the requestSamplePrices(symbols, sampling_frequency, sampling_window) method
>```py
> trader.requestSamplePrices(["AAPL", "CSCO", "INTC", "MSFT"])
>```

---

## <a id="cancelsamplepricesrequest"></a> [cancelSamplePricesRequest(symbols)](#member-functions)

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

## <a id="cancelallsamplepricesrequests"></a> [cancelAllSamplePricesRequests()](#member-functions)

This method cancels all current price sampling processes.

### Parameters

NA

### Return Value

`bool` :  `True` if successfully cancelled, `False` otherwise (e.g. there were no processes to cancel).

### Example

> The following example shows the usage of the cancelAllSamplePricesRequests() method:
>```python
> trader.cancelAllSamplePricesRequests()  
>```

---

## <a id="getsamplepricessize"></a> [getSamplePricesSize(symbol)](#member-functions)

This method returns the number of prices currently sampled for the requested symbol.  A call to [requestSamplePrices(symbols, samplingFrequency, samplingWindow)](#requestsampleprices) is required before using this function. The result will not exceed the `samplingWindow` size of the sample prices request.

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

## <a id="getsampleprices"></a> [getSamplePrices(symbol, mid_prices=False)](#member-functions)

This method returns all current sampled prices for the requested symbol. A call to [requestSamplePrices(symbols, samplingFrequency, samplingWindow)](#requestsampleprices) is required before using this function.

### Parameters

* `symbol: str`

    The symbol of the requested sample prices.

* `mid_prices: bool`

    `True` for mid prices, `False` for last prices (default = `False`).

### Return Value

`List[float]` : List of sample prices.

### Example

> The following example shows the usage of the getSamplePrices(symbol, mid_prices) method:
>```python
> trader.getSamplePrices("AAPL")
> [166.19, 166.19, 166.19, 166.2, 166.19, 166.18, 166.15, 166.15, 166.12, 166.13, 166.08, 166.08, 166.06, 166.06..
>```

---

## <a id="getlogreturnssize"></a> [getLogReturnsSize(symbol)](#member-functions)

This method returns the number of log returns currently sampled for the requested symbol.  A call to [requestSamplePrices(symbols, samplingFrequency, samplingWindow)](#requestsampleprices) is required before using this function. The result will not exceed the `samplingWindow` size of the sample prices request, minus 1.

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

## <a id="getlogreturns"></a> [getLogReturns(symbol, mid_prices=False)](#member-functions)

This method returns all current sampled log returns for the requested symbol. A call to [requestSamplePrices(symbols, samplingFrequency, samplingWindow)](#requestsampleprices) is required before using this function.

### Parameters

* `symbol: str`

    The symbol of the requested sample log returns.

* `mid_prices: bool`

    `True` for using mid prices to compute log returns, `False` for using last prices (default = `False`).

### Return Value

`List[float]` : List of sample log returns.

### Example

> The following example shows the usage of the getLogReturns(symbol, mid_prices) method:
>```py
> trader.getLogReturns("AAPL")
> [0.0001205182285284323, 0.0, -0.00030132280940353695, 0.00012054001943262449, 0.0, -0.000241094570513134..
>```

---

## <a id="suborderbook"></a> [subOrderBook(symbol)](#member-functions)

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

## <a id="unsuborderbook"></a> [unsubOrderBook(symbol)](#member-functions)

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

## <a id="suballorderbook"></a> [subAllOrderBook()](#member-functions)

This method subscribes to all order book data streams.

### Parameters

NA

### Return Value

`bool` : `True` if subscription request was accepted, `False` otherwise (it will be refused if tall requested symbols are already subscribed).

### Example

> The following example shows the usage of the subAllOrderBook() method:
>```python
> trader.subAllOrderBook()
>```

---

## <a id="unsuballorderbook"></a> [unsubAllOrderBook()](#member-functions)

This method unsubscribes from all order book data streams.

### Parameters

NA

### Return Value

`bool` : `True` if unsubscription request was accepted, `False` otherwise (it will be refused if all requested symbols are already unsubscribed).

### Example

> The following example shows the usage of the unsubAllOrderBook() method:
>```python
> trader.unsubAllOrderBook()
>```

---

## <a id="getsubscribedorderbooklist"></a> [getSubscribedOrderBookList()](#member-functions)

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