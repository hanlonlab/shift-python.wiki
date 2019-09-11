### Constructors:
  * [PortfolioItem(symbol, long_shares, short_shares, long_price, short_price, realized_pl)](#portfolioitem)

### Member Functions:
  * [get_symbol()](#get_symbol)
  * [get_shares()](#get_shares)
  * [get_long_shares()](#get_long_shares)
  * [get_short_shares()](#get_short_shares)
  * [get_price()](#get_price)
  * [get_long_price()](#get_long_price)
  * [get_short_price()](#get_short_price)
  * [get_realized_pl()](#get_realized_pl)
  * [get_timestamp()](#get_timestamp)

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

## <a id="get_symbol"></a> [get_symbol()](#member-functions)

This method returns the symbol of the portfolio item.

### Parameters

NA

### Return Value

`str` : Symbol of the portfolio item.

---

## <a id="get_shares"></a> [get_shares()](#member-functions)

This method returns the amount of shares one has in the portfolio item.

### Parameters

NA

### Return Value

`int` : Amount of shares in the portfolio item, summarized from both long and short shares.

---

## <a id="get_long_shares"></a> [get_long_shares()](#member-functions)

This method returns the amount of long shares one has in the portfolio item.

### Parameters

NA

### Return Value

`int` : Amount of long shares in the portfolio item.

---

## <a id="get_short_shares"></a> [get_short_shares()](#member-functions)

This method returns the amount of short shares one has in the portfolio item.

### Parameters

NA

### Return Value

`int` : Amount of short shares in the portfolio item.

---

## <a id="get_price"></a> [get_price()](#member-functions)

This method returns the average price of the shares of the portfolio item.

### Parameters

NA

### Return Value

`float` : Average price of the shares of the portfolio item, summarized from both long and short shares.

---

## <a id="get_long_price"></a> [get_long_price()](#member-functions)

This method returns the average price of the long shares of the portfolio item.

### Parameters

NA

### Return Value

`float` : Average price of the long shares of the portfolio item.

---

## <a id="get_short_price"></a> [get_short_price()](#member-functions)

This method returns the average price of the short shares of the portfolio item.

### Parameters

NA

### Return Value

`float` : Average price of the short shares of the portfolio item.

---

## <a id="get_realized_pl"></a> [get_realized_pl()](#member-functions)

This method returns the realized P&L of the portfolio item.

### Parameters

NA

### Return Value

`float` : Realized P&L of the portfolio item.

---

## <a id="get_timestamp"></a> [get_timestamp()](#member-functions)

This method returns the timestamp of when the portfolio item was last updated.

### Parameters

NA

### Return Value

`datetime.datetime` : Timestamp of when the portfolio item was last updated.