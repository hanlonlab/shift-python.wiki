### Constructors:
  * [BestPrice(global_bid_price, global_bid_size, global_ask_price, global_ask_size, local_bid_price, local_bid_size, local_ask_price, local_ask_size)](#bestprice)

### Member Functions:
  * [getBidPrice()](#getbidprice)
  * [getBidSize()](#getbidsize)
  * [getAskPrice()](#getaskprice)
  * [getAskSize()](#getasksize)
  * [getGlobalBidPrice()](#getglobalbidprice)
  * [getGlobalBidSize()](#getglobalbidsize)
  * [getGlobalAskPrice()](#getglobalaskprice)
  * [getGlobalAskSize()](#getglobalasksize)
  * [getLocalBidPrice()](#getlocalbidprice)
  * [getLocalBidSize()](#getlocalbidsize)
  * [getLocalAskPrice()](#getlocalaskprice)
  * [getLocalAskSize()](#getlocalasksize)

---

## <a id="bestprice"></a> BestPrice(global_bid_price, global_bid_size, global_ask_price, global_ask_size, local_bid_price, local_bid_size, local_ask_price, local_ask_size)

### Parameters

* `global_bid_price : float`

    Current best global bid price.

* `global_bid_size : int`

    Current available volume at the best global bid price level (1 size = 100 shares).

* `global_ask_price : float`

    Current best global ask price.

* `global_ask_size : int`

    Current available volume at the best global ask price level (1 size = 100 shares).

* `local_bid_price : float`

    Current best local bid price.

* `local_bid_size : int`

    Current available volume at the best local bid price level (1 size = 100 shares).

* `local_ask_price : float`

    Current best local ask price.

* `local_ask_size : int`

    Current available volume at the best local ask price level (1 size = 100 shares).

### Return Value

`None`

---

## <a id="getbidprice"></a> getBidPrice()

This method returns the best bid price.

### Parameters

NA

### Return Value

`float` : Current best bid price, among both global and local order books.

---

## <a id="getbidsize"></a> getBidSize()

This method returns the available volume at the best bid price level.

### Parameters

NA

### Return Value

`int` : Current available volume at the best bid price level, among both global and local order books (1 size = 100 shares).

---

## <a id="getaskprice"></a> getAskPrice()

This method returns the best ask price.

### Parameters

NA

### Return Value

`float` : Current best ask price, among both global and local order books.

---

## <a id="getasksize"></a> getAskSize()

This method returns the available volume at the best ask price level.

### Parameters

NA

### Return Value

`int` : Current available volume at the best ask price level, among both global and local order books (1 size = 100 shares).

---

## <a id="getglobalbidprice"></a> getGlobalBidPrice()

This method returns the best global bid price.

### Parameters

NA

### Return Value

`float` : Current best global bid price.

---

## <a id="getglobalbidsize"></a> getGlobalBidSize()

This method returns the available volume at the best global bid price level.

### Parameters

NA

### Return Value

`int` : Current available volume at the best global bid price level (1 size = 100 shares).

---

## <a id="getglobalaskprice"></a> getGlobalAskPrice()

This method returns the best global ask price.

### Parameters

NA

### Return Value

`float` : Current best global ask price.

---

## <a id="getglobalasksize"></a> getGlobalAskSize()

This method returns the available volume at the best global ask price level.

### Parameters

NA

### Return Value

`int` : Current available volume at the best global ask price level (1 size = 100 shares).

---

## <a id="getlocalbidprice"></a> getLocalBidPrice()

This method returns the best local bid price.

### Parameters

NA

### Return Value

`float` : Current best local bid price.

---

## <a id="getlocalbidsize"></a> getLocalBidSize()

This method returns the available volume at the best local bid price level.

### Parameters

NA

### Return Value

`int` : Current available volume at the best local bid price level (1 size = 100 shares).

---

## <a id="getlocalaskprice"></a> getLocalAskPrice()

This method returns the best local ask price.

### Parameters

NA

### Return Value

`float` : Current best local ask price.

---

## <a id="getlocalasksize"></a> getLocalAskSize()

This method returns the available volume at the best local ask price level.

### Parameters

NA

### Return Value

`int` : Current available volume at the best local ask price level (1 size = 100 shares).