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
>     * `PIN_MODES mode`: this is `enum` that holds `GPIO` modes like:
>          * `INPUT`
>          * `OUTPUT`
>          * `INPUT_PULLUP`
>          * `INPUT_PULLDOWN`
> * <u>**Return:**</u>
>     * No return.