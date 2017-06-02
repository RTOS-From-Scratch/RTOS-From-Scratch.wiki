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