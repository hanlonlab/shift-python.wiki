### Constructors:
  * [PortfolioSummary(total_bp, total_shares, total_realized_pl)](#portfoliosummary)

### Member Functions:
  * [getTotalBP()](#gettotalbp)
  * [getTotalShares()](#gettotalshares)
  * [getTotalRealizedPL()](#gettotalrealizedpl)
  * [getTimestamp()](#gettimestamp)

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

## <a id="gettotalbp"></a> [getTotalBP()](#member-functions)

This method returns the total buying power available in the account.

### Parameters

NA

### Return Value

`float` : Total buying power available in the account.

---

## <a id="gettotalshares"></a> [gettotalshares()](#member-functions)

This method returns the total amount of (long and short) shares traded so far by the account.

### Parameters

NA

### Return Value

`int` : Total amount of (long and short) shares traded so far by the account.

---

## <a id="gettotalrealizedpl"></a> [getTotalRealizedPL()](#member-functions)

This method returns the total realized P&L of the account.

### Parameters

NA

### Return Value

`float` : Total realized P&L of the account.

---

## <a id="gettimestamp"></a> [getTimestamp()](#member-functions)

This method returns the timestamp of when the portfolio summary was last updated.

### Parameters

NA

### Return Value

`datetime.datetime` : Timestamp of when the portfolio summary was last updated.