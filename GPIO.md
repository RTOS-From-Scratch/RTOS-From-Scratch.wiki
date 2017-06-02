```C
void GPIO_init( GPIO_Driver* gpio, PIN_MODES mode, bool autoEnable )
```

> * <u>**Description:**</u>
>     * initiate the driver.
> * <u>**Notes:**</u>
>     * `gpio` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `GPIO_Driver* gpio`: the gpio driver need to be initiated.
>     * `PIN_MODES mode`: this is an `enum` that holds `GPIO` modes like:
>          * `INPUT`.
>          * `OUTPUT`.
>          * `INPUT_PULLUP`.
>          * `INPUT_PULLDOWN`.
>     * `bool autoEnable`: if you want to enable the driver immediately after initiation. 
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void GPIO_enable( GPIO_Driver* gpio )
```

> * <u>**Description:**</u>
>     * enable the driver.
> * <u>**Notes:**</u>
>     * `gpio` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `GPIO_Driver* gpio`: the gpio driver need to be enabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void GPIO_disable( GPIO_Driver* gpio )
```

> * <u>**Description:**</u>
>     * disable the driver.
> * <u>**Notes:**</u>
>     * `gpio` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `GPIO_Driver* gpio`: the gpio driver need to be disabled.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void GPIO_deinit( GPIO_Driver* gpio )
```

> * <u>**Description:**</u>
>     * de-initiate the gpio driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `GPIO_Driver* gpio`: the gpio driver need to be de-initiated.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void GPIO_write( GPIO_Driver* gpio, PIN_STATE state )
```

> * <u>**Description:**</u>
>     * write value to a specific `GPIO` driver.
> * <u>**Notes:**</u>
>     * `gpio` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `GPIO_Driver* gpio`: the gpio driver need to write into.
>     * `PIN_STATE state`: this is an `enum` that holds `GPIO` states like:
>          * `LOW`.
>          * `HIGH`.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
PIN_STATE GPIO_read( GPIO_Driver* gpio )
```

> * <u>**Description:**</u>
>     * read value from a specific `GPIO` driver.
> * <u>**Notes:**</u>
>     * `gpio` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Task_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `GPIO_Driver* gpio`: the gpio driver need to read from.
> * <u>**Return:**</u>
>     * `PIN_STATE`: this is an `enum` that holds `GPIO` states like:
>          * `LOW`.
>          * `HIGH`.