```C
 Driver* Driver_construct( DriverName driverName, Module module )
```

> * <u>**Description:**</u>
>     * request a driver for usage.
> * <u>**Notes:**</u>
>     * use this function only if you are using `Drivers` without `Kernel`.
>     * This function has the same result as `nanokernel_Task_requestDriver` in `Kernel`.
>     * Available modules will be found in the each driver header file.
> * <u>**Parameters:**</u>
>     * `DriverName driverName`: This is the name of Driver like `GPIO`, `UART`, `SPI`, ...
>     * `Module module`: This is a module within the Driver. Each Driver has some modules like `UART` has `U1`, `U2`, ...
> * <u>**Return:**</u>
>     * return a pointer to the requested Driver.

<br />

```C
void Driver_deinit( DriverName driverName, Driver* driver )
```

> * <u>**Description:**</u>
>     * release the used driver.
> * <u>**Notes:**</u>
>     * This function has the same result as `nanokernel_Task_releaseDriver` in `Kernel`.
> * <u>**Parameters:**</u>
> *   * `DriverName driverName`: This is the name of Driver like `GPIO`, `UART`, `SPI`, ...
>     * `Driver* driver`: the driver that need to be released.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
bool Driver_isAvailable( DriverName driverName, Module module )
```

> * <u>**Description:**</u>
>     * check if this driver is available.
> * <u>**Notes:**</u>
>     * This function has the same result as `nanokernel_Task_releaseDriver` in `Kernel`.
>     * Available modules will be found in the each driver header file.
> * <u>**Parameters:**</u>
>     * `DriverName driverName`: This is the name of Driver like `GPIO`, `UART`, `SPI`, ...
>     * `Module module`: This is a module within the Driver. Each Driver has some modules like `UART` has `U1`, `U2`, ...
> * <u>**Return:**</u>
>     * `true` if available, `false` if not.
