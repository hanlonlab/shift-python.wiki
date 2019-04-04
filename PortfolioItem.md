### Constructors:
  * [PortfolioItem(symbol, long_shares, short_shares, long_price, short_price, realized_pl)](#portfolioitem)

### Member Functions:
  * [getSymbol()](#getsymbol)
  * [getShares()](#getshares)
  * [getLongShares()](#getlongshares)
  * [getShortShares()](#getshortshares)
  * [getPrice()](#getprice)
  * [getLongPrice()](#getlongprice)
  * [getShortPrice()](#getshortprice)
  * [getRealizedPL()](#getrealizedpl)
  * [getTimestamp()](#gettimestamp)

---

## <a id="portfolioitem"></a> [PortfolioItem(symbol, long_shares, short_shares, long_price, short_price, realized_pl)](#constructors)

### Parameters

* `symbol : str`

    Symbol of the portfolio item.

* `long_shares : int`

    Amount of long shares in the portfolio item.

* `short_shares : int `

    Amount of short shares in the portfolio item.

* `long_price : float`

    Average price of the long shares of the portfolio item.

* `short_price : float`

    Average price of the short shares of the portfolio item.

* `realized_pl : float`

    Realized P&L of the portfolio item.

### Return Value

`None`

---

## <a id="getsymbol"></a> [getSymbol()](#member-functions)

This method returns the symbol of the portfolio item.

### Parameters

NA

### Return Value

`str` : Symbol of the portfolio item.

---

## <a id="getshares"></a> [getShares()](#member-functions)

This method returns the amount of shares one has in the portfolio item.

### Parameters

NA

### Return Value

`int` : Amount of shares in the portfolio item, summarized from both long and short shares.

---

## <a id="getlongshares"></a> [getLongShares()](#member-functions)

This method returns the amount of long shares one has in the portfolio item.

### Parameters

NA

### Return Value

`int` : Amount of long shares in the portfolio item.

---

## <a id="getshortshares"></a> [getShortShares()](#member-functions)

This method returns the amount of short shares one has in the portfolio item.

### Parameters

NA

### Return Value

`int` : Amount of short shares in the portfolio item.

---

## <a id="getprice"></a> [getPrice()](#member-functions)

This method returns the average price of the shares of the portfolio item.

### Parameters

NA

### Return Value

`float` : Average price of the shares of the portfolio item, summarized from both long and short shares.

---

## <a id="getlongprice"></a> [getLongPrice()](#member-functions)

This method returns the average price of the long shares of the portfolio item.

### Parameters

NA

### Return Value

`float` : Average price of the long shares of the portfolio item.

---

## <a id="getshortprice"></a> [getShortPrice()](#member-functions)

This method returns the average price of the short shares of the portfolio item.

### Parameters

NA

### Return Value

`float` : Average price of the short shares of the portfolio item.

---

## <a id="getrealizedpl"></a> [getRealizedPL()](#member-functions)

This method returns the realized P&L of the portfolio item.

### Parameters

NA

### Return Value

`float` : Realized P&L of the portfolio item.

---

## <a id="gettimestamp"></a> [getTimestamp()](#member-functions)

This method returns the timestamp of when the portfolio item was last updated.

### Parameters

NA

### Return Value

`datetime.datetime` : Timestamp of when the portfolio item was last updated.