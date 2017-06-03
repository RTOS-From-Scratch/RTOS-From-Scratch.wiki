```C
void UART_init( UART_Driver* uart, UART_BAUDRATE_t baudRate, bool autoEnable )
```

> * <u>**Description:**</u>
>     * init a `UART` uart.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart needed to be initiated.
>     * `UART_BAUDRATE_t baudRate`: this is an `enum` that holds `UART` baud rates like:
>         * `BR_9600`
>         * `BR_115200`
>         * etc ...
>     * `bool autoEnable`: if you want to enable the driver immediately after initiation.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_enable( UART_Driver* uart )
```

> * <u>**Description:**</u>
>     * enable the driver.
> * <u>**Notes:**</u>
>     * `gpio` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart driver needed to be enabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_disable( UART_Driver* uart )
```

> * <u>**Description:**</u>
>     * disable the driver.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart driver needed to be disabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void GPIO_ISR_init( UART_Driver* uart,
                    UART_BAUDRATE baudRate,
                    GPIO_ISR_MODE ISR_mode,
                    ISR_PRIORITY priority,
                    void(*ISR_handler)(),
                    bool autoEnable )
```

> * <u>**Description:**</u>
>     * initiate the driver for Interrupt Service Routine.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* gpio`: the uart driver needed to be initiated.
>     * `UART_BAUDRATE_t baudRate`: this is an `enum` that holds `UART` baud rates like:
>         * `BR_9600`
>         * `BR_115200`
>         * etc ...
>     * `UART_ISR_MODE ISR_mode`: this is an enum that hold ISR modes like:
>          * `UART_ISR_MODE_Tx`.
>          * `UART_ISR_MODE_Rx`.
>     * `void(*ISR_handler)()`: this is the function (handler) that will be triggered when ISR is invoked.
>     * `ISR_PRIORITY priority`: this enum holds the available priorities from `Priority_0` to `Priority_7`.
>     * `bool autoEnable`: if you want to enable the driver immediately after initiation. 
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_ISR_enable( UART_Driver* uart )
```

> * <u>**Description:**</u>
>     * enable the ISR of uart driver.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart driver ISR needed to be enabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void GPIO_ISR_disable( GPIO_Driver* gpio )
```

> * <u>**Description:**</u>
>     * disable the ISR of gpio driver.
> * <u>**Notes:**</u>
>     * `gpio` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `GPIO_Driver* gpio`: the gpio driver ISR needed to be disabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_ISR_changePriroity( UART_Driver *uart, ISR_PRIORITY newPriority )
```

> * <u>**Description:**</u>
>     * change the priority of ISR of a uart driver.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart driver ISR needed to be disabled.
>     * `ISR_PRIORITY newPriority`: the new priority.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_deinit( UART_Driver* uart )
```

> * <u>**Description:**</u>
>     * de-initiate a `UART` uart.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart needed to be de-initiated.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_write( UART_Driver* uart, byte* data, size_t data_len )
```

> * <u>**Description:**</u>
>     * write a byte to `UART` uart.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart needed to write into.
>     * `byte* data`: array of data to be written.
>     * `size_t data_len`: length of the data.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_writeInt( UART_Driver* uart, int data )
```

> * <u>**Description:**</u>
>     * write an integer to `UART` uart.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart needed to write into.
>     * `int data`: an integer to be written.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_print( UART_Driver* uart, char* data )
```

> * <u>**Description:**</u>
>     * write string (array of characters) to `UART` uart.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart needed to write into.
>     * `char* data`: array of char to be sent.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void UART_println( UART_Driver* uart, char* data )
```

> * <u>**Description:**</u>
>     * write string (array of characters) to `UART` uart with endline at the send of the stream.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart needed to write into.
>     * `char* data`: array of char to be sent.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
byte UART_read( UART_Driver* uart )
```

> * <u>**Description:**</u>
>     * read a byte from a `UART` uart.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart needed to read from.
> * <u>**Return:**</u>
>     * `byte`: the read byte.

<br />

```C
int UART_readInt( UART_Driver* uart )
```

> * <u>**Description:**</u>
>     * read an integer from `UART` uart.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart needed to read from.

> * <u>**Return:**</u>
>     * `int`: an integer to be read.

<br />

```C
byte* UART_readAll( UART_Driver* uart, byte* buffer, size_t len )
```

> * <u>**Description:**</u>
>     * read an array of bytes from a `UART` uart.
> * <u>**Notes:**</u>
>     * `uart` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`
> * <u>**Parameters:**</u>
>     * `UART_Driver* uart`: the uart needed to read from.
> * <u>**Return:**</u>
>     * `byte`: the read byte.