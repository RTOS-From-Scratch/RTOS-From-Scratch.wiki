```C
nanokernel_Task_t* nanokernel_Task_create( size_t stack_len,
                                           Priority_t priority,
                                           void (*nanokernel_Task_entry)(),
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
>     * `void (*nanokernel_Task_entry)()`: the task entry (function name).
>     * `uint8_t maxNumberOfDrivers`: the maximum number of Drivers that will be constructed inside this task, This variable help in freeing these drivers after task termination.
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
void nanokernel_Task_block( nanokernel_Task_t* task )
```

> * <u>**Description:**</u>
>     * block a task.
> * <u>**Notes:**</u>
>     * This function (until this point) is not working on a function of equal priority tasks.
> * <u>**Parameters:**</u>
>     * `nanokernel_Task_t* task`: task need to be blocked.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
void nanokernel_Task_unblock( nanokernel_Task_t* task )
```

> * <u>**Description:**</u>
>     * unblock a task.
> * <u>**Notes:**</u>
>     * This function (until this point) is not working on a function of equal priority tasks.
> * <u>**Parameters:**</u>
>     * `nanokernel_Task_t* task`: task need to be unblocked.
> * <u>**Return:**</u>
>     * No return.

<br />

```C
TaskID nanokernel_Task_getCurrentTaskID()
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

<br />

```C
TaskID nanokernel_Task_getID( nanokernel_Task_t* task )
```

> * <u>**Description:**</u>
>     * get the ID of `task`.
> * <u>**Notes:**</u>
>     * TaskID is an alias to `int`.
> * <u>**Parameters:**</u>
>     * `nanokernel_Task_t* task`: that task that we want to get its ID.
> * <u>**Return:**</u>
>     * return the `task` ID.