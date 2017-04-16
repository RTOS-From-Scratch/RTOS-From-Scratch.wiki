```C
void UART_init( Driver* driver, UART_BAUDRATE_t baudRate, UART_MODE_t mode )
```

> * <u>**Description:**</u>
>     * init a `UART` driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver needed to be initiated.
>     * `UART_BAUDRATE_t baudRate`: this is an `enum` that holds `UART` baud rates like:
>         * `BR_9600`
>         * `BR_115200`
>         * etc ...
>     * UART_MODE_t mode: this is an `enum` that holds `UART` modes like:
>         * `UART_MODE_Tx`.
>         * `UART_MODE_Rx`.
>         * `UART_MODE_TxRx`.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_deinit( Driver* driver )
```

> * <u>**Description:**</u>
>     * de-initiate a `UART` driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver needed to be de-initiated.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_write( Driver* driver, byte data )
```

> * <u>**Description:**</u>
>     * write a byte to `UART` driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver needed to write into.
>     * `byte data`: data to be written.
> * <u>**Return:**</u>
>     * No return.

```C
void UART_writeLine( Driver* driver, byte* data )
```

> * <u>**Description:**</u>
>     * write array of bytes to `UART` driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver needed to write into.
>     * `byte* data`: data to be written.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
byte UART_read( Driver* driver )
```

> * <u>**Description:**</u>
>     * read a byte from a `UART` driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver needed to read from.
> * <u>**Return:**</u>
>     * `byte`: the read byte.

```C
byte* UART_readLine( Driver* driver, byte* buffer, size_t len )
```

> * <u>**Description:**</u>
>     * read an array of bytes from a `UART` driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver needed to read from.
> * <u>**Return:**</u>
>     * `byte`: the read byte.