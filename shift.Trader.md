# Constructors:
  * [Trader(userName)](#traderusername)
# Functions:
  * [connect(cfgFile, password)](#connectcfgfile-password)
  * [getPortfolioSummary()](#getportfoliosummary)

# Documentations:
## Trader(userName)
#### Parameters:
* `userName : str`

    The user name used to log in to SHIFT.

#### Return Value:
`None` 

#### Example:
> Usage of the constructor [Trader(userName)](#traderusername) with user name `"FooBar"`:
>
> ```python
> import shift
> trader = shift.Trader("FooBar")
> ```

## connect(cfgFile, password)
#### Parameters:
* `cfgFile : str`

    The path to the configuration file, usually named `initiator.cfg`.

* `password : str`

     The password required for login.

#### Return Value: 
`bool` : Connected

#### Example:
> Usage of [connect(cfgFile, password)](#connect(cfgFile, password)) method with the configuration file path `"~/initiator.cfg"` and the password `"password"`:
>
> ```python
> import shift
> trader = shift.Trader("userName")
> trader.connect("~/initiator.cfg", "password")
> ```

## getPortfolioSummary()

#### Parameters:

`None`

#### Return Value: 

`shift.PortfolioSummary` : The current portfolio summary, see also [shift.PortfolioSummary](#).