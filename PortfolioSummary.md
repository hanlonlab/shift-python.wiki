### Constructors:
  * [PortfolioSummary(total_bp, total_shares, total_realized_pl)](#portfoliosummary)

### Member Functions:
  * [get_total_bp()](#get_total_bp)
  * [get_total_shares()](#get_total_shares)
  * [get_total_realized_pl()](#get_total_realized_pl)
  * [get_timestamp()](#get_timestamp)

---

## <a id="portfoliosummary"></a> [PortfolioSummary(total_bp, total_shares, total_realized_pl)](#constructors)

### Parameters

* `total_bp : float`

    Total buying power available in the account.

* `total_shares : int`

    Total amount of (long and short) shares traded so far by the account.

* `total_realized_pl : float `

    Total realized P&L of the account.

### Return Value

`None`

---

## <a id="get_total_bp"></a> [get_total_bp()](#member-functions)

This method returns the total buying power available in the account.

### Parameters

NA

### Return Value

`float` : Total buying power available in the account.

---

## <a id="get_total_shares"></a> [get_total_shares()](#member-functions)

This method returns the total amount of (long and short) shares traded so far by the account.

### Parameters

NA

### Return Value

`int` : Total amount of (long and short) shares traded so far by the account.

---

## <a id="get_total_realized_pl"></a> [get_total_realized_pl()](#member-functions)

This method returns the total realized P&L of the account.

### Parameters

NA

### Return Value

`float` : Total realized P&L of the account.

---

## <a id="get_timestamp"></a> [get_timestamp()](#member-functions)

This method returns the timestamp of when the portfolio summary was last updated.

### Parameters

NA

### Return Value

`datetime.datetime` : Timestamp of when the portfolio summary was last updated.