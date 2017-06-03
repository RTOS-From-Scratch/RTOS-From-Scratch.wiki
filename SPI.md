```C
void SPI_initAsMaster( SPI_Driver* spi, SPI_SPEED speed, bool autoEnable )
```

> * <u>**Description:**</u>
>     * init a `SPI` spi.
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi needed to be initiated.
>     * `SPI_SPEED speed`: this is an `enum` that holds `SPI` speed like:
>         * `SPI_SPEED_NOCONFIG`
>         * `SPI_SPEED_FULL`
>         * `SPI_SPEED_HALF`
>         * etc ...
>     * `bool autoEnable`: if you want to enable the driver immediately after initiation.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void SPI_enable( SPI_Driver* spi )
```

> * <u>**Description:**</u>
>     * enable the driver.
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi driver needed to be enabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void SPI_disable( SPI_Driver* spi )
```

> * <u>**Description:**</u>
>     * disable the driver.
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi driver needed to be disabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void SPI_ISR_init( SPI_Driver* spi,
                    SPI_SPEED speed,
                    SPI_ISR_MODE ISR_mode,
                    ISR_PRIORITY priority,
                    void(*ISR_handler)(),
                    bool autoEnable )
```

> * <u>**Description:**</u>
>     * initiate the driver for Interrupt Service Routine.
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi driver needed to be initiated.
>     * `SPI_SPEED speed`: this is an `enum` that holds `SPI` speed like:
>         * `SPI_SPEED_NOCONFIG`
>         * `SPI_SPEED_FULL`
>         * `SPI_SPEED_HALF`
>         * etc ...
>     * `SPI_ISR_MODE ISR_mode`: this is an enum that hold ISR modes like:
>          * `SPI_ISR_MODE_Tx`.
>          * `SPI_ISR_MODE_Rx`.
>     * `void(*ISR_handler)()`: this is the function (handler) that will be triggered when ISR is invoked.
>     * `ISR_PRIORITY priority`: this enum holds the available priorities from `Priority_0` to `Priority_7`.
>     * `bool autoEnable`: if you want to enable the driver immediately after initiation. 
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void SPI_ISR_enable( SPI_Driver* spi )
```

> * <u>**Description:**</u>
>     * enable the ISR of spi driver.
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi driver ISR needed to be enabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void SPI_ISR_disable( SPI_Driver* spi )
```

> * <u>**Description:**</u>
>     * disable the ISR of spi driver.
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi driver ISR needed to be disabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void SPI_ISR_changePriroity( SPI_Driver *spi, ISR_PRIORITY newPriority )
```

> * <u>**Description:**</u>
>     * change the priority of ISR of a spi driver.
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi driver ISR needed to be disabled.
>     * `ISR_PRIORITY newPriority`: the new priority.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void SPI_deinit( SPI_Driver* spi )
```

> * <u>**Description:**</u>
>     * de-initiate a `SPI` spi.
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi needed to be de-initiated.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
byte SPI_transfer( SPI_Driver* spi, byte data )
```

> * <u>**Description:**</u>
>     * write and read a byte from/to `SPI` spi.
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi needed to write/read into/from.
>     * `byte data`: data to be written/read.
> * <u>**Return:**</u>
>     * `byte`: the read byte.

<br />

```C
void SPI_setClkSpeed( SPI_Driver *spi, SPI_SPEED speed )
```

> * <u>**Description:**</u>
>     * set the speed of the `SPI` spi clock
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`.
>     * The maximum clock speed for `SPI` is always half the System clock speed.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi needed to write/read into/from.
>     * `SPI_SPEED speed`: this is an `enum` that holds `SPI` speed like:
>         * `SPI_SPEED_NOCONFIG`
>         * `SPI_SPEED_FULL`
>         * `SPI_SPEED_HALF`
>         * etc ...
> * <u>**Return:**</u>
>     * `byte`: the read byte.

<br />

```C
bool SPI_setClkSpeedManually( SPI_Driver *spi, uint32_t speed )
```

> * <u>**Description:**</u>
>     * set the speed of the `SPI` spi clock
> * <u>**Notes:**</u>
>     * `spi` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
>     * `byte` is an alias to `unsigned char`.
>     * The maximum clock speed for `SPI` is always half the System clock speed.
> * <u>**Parameters:**</u>
>     * `SPI_Driver* spi`: the spi needed to write/read into/from.
>     * `uint32_t speed`: the spi clock speed
> * <u>**Return:**</u>
>     * `bool`: it will return false if `speed` value is higher that the half the speed of the system clock.

<br />
