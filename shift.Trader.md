# shift.Trader
* Constructors:
  * [Trader(userName)](#Trader(userName))
* Functions:
  * [connect(cfgFile, password)](#connect-cfgfile-password)

## Trader(userName)
#### Parameters:
* `userName : str`

    The user name used to log in to SHIFT.

#### Return Value:
`None` 

#### Example:
> Usage of the constructor [Trader(userName)](#Trader(userName)) with user name `"FooBar"`:
>
> ```python
> import shift
> trader = shift.Trader("FooBar")
> ```

## connect(cfgFile, password) <a name="connect-cfgfile-password"></a>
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
