# Nano Kernel
* [[Nano Kernel configuration|nanokernel/nano-kernel-configuration]]
* [[Tasks|nanokernel/tasks]]

<br>
<br>
<br>

# Nano Kernel configuration

```C
 void nanokernel_init()
```

> * <u>**Description:**</u>
>     * This initiates the `RFS`.
>     * This is like the stage between pressing power button and the booting of the OS in a PC.
> * <u>**Notes:**</u>
>     * This must be called before calling any other kernel functions.
> * <u>**Parameters:**</u>
>     * No parameters.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void nanokernel_bootup()
```

> * <u>**Description:**</u>
>     * boot the `RFS`.
>     * stat running the scheduler.
> * <u>**Notes:**</u>
>     * Must be called at last ( example: before `return 0;` in `main` ).
>     * This function will never return.
> * <u>**Parameters:**</u>
>     * No parameters.
> * <u>**Return:**</u>
>     * No return.

***

# Tasks

```C
nanokernel_Task_t* nanokernel_Task_create( size_t stack_len,
                                           Priority_t priority,
                                           void (*run)(),
                                           uint8_t maxNumberOfDrivers )
```

> * <u>**Description:**</u>
>     * create a task.
> * <u>**Notes:**</u>
>     * This should be called:
    >     * after `nanokernel_init` and before `nanokernel_bootup`.
    >     * within another task.
    *`Priority_t` is of type `int`, the user can pass any `int` number.
> * <u>**Parameters:**</u>
>     * `size_t stack_len`: length of the stack.
>     * `Priority_t priority`: task priority, where `priority` is in a descending order where <u>for example<u/> priority 0 is higher than priority 1.
> * <u>**Return:**</u>
>     * a pointer points to the new task.

<br />

```C
Driver* nanokernel_Task_requestDriver( DriverName driverName, Module module )
```

> * <u>**Description:**</u>
>     * request a driver for usage.
> * <u>**Notes:**</u>
>     * This function has the same result as `Driver_construct` in `Drivers`.
>     * Available modules will be found in the each driver header file.
> * <u>**Parameters:**</u>
>     * `DriverName driverName`: This is the name of Driver like `GPIO`, `UART`, `SPI`, ...
>     * `Module module`: This is a module within the Driver. Each Driver has some modules like `UART` has `U1`, `U2`, ...
> * <u>**Return:**</u>
>     * return a pointer to the requested Driver.

<br />

```C
void nanokernel_Task_releaseDriver( Driver* driver )
```

> * <u>**Description:**</u>
>     * release the used driver.
> * <u>**Notes:**</u>
>     * This function has the same result as `Driver_deinit` in `Drivers`.
> * <u>**Parameters:**</u>
>     * `Driver* driver`: the driver that need to be released.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void nanokernel_Task_terminate( nanokernel_Task_t* task )
```

> * <u>**Description:**</u>
>     * terminate a task.
> * <u>**Notes:**</u>
>     * This function called automatically after the`task` finishes or can be called manually anytime.
> * <u>**Parameters:**</u>
>     * `nanokernel_Task_t* task`: task need to be terminated.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
TaskID nanokernel_Task_getID()
```

> * <u>**Description:**</u>
>     * get the ID of the current task.
> * <u>**Notes:**</u>
>     * TaskID is an alias to `int`.
>     * this function must be called within a task.
> * <u>**Parameters:**</u>
>     * No paramters.
> * <u>**Return:**</u>
>     * return the current task ID.
