```C
void GPIO_init( Driver* driver, PIN_MODES mode )
```

> * <u>**Description:**</u>
>     * initiate the driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Tasl_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver need to be initiated.
>     * `PIN_MODES mode`: this is an `enum` that holds `GPIO` modes like:
>          * `INPUT`.
>          * `OUTPUT`.
>          * `INPUT_PULLUP`.
>          * `INPUT_PULLDOWN`.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void GPIO_deinit( Driver* driver )
```

> * <u>**Description:**</u>
>     * de-initiate the driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Tasl_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver need to be initiated.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void GPIO_write( Driver* driver, PIN_STATE state )
```

> * <u>**Description:**</u>
>     * write value to a specific `GPIO` driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Tasl_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver need to be initiated.
>     * `PIN_STATE state`: this is an `enum` that holds `GPIO` states like:
>          * `LOW`.
>          * `HIGH`.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
PIN_STATE GPIO_read( Driver* driver )
```

> * <u>**Description:**</u>
>     * read value from a specific `GPIO` driver.
> * <u>**Notes:**</u>
>     * `driver` parameter is constructed from one of two function:
>         * `Driver_construct` in `Drivers`.
>         * `nanokernel_Tasl_requestDriver` in `Kernel`.
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver need to be initiated.
> * <u>**Return:**</u>
>     * `PIN_STATE`: this is an `enum` that holds `GPIO` states like:
>          * `LOW`.
>          * `HIGH`.