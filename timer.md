```C
 void Timer_init( Timer_Driver* timer, TIMER_MODE mode,
                   TIMER_DIR dir, uint32_t value )
```
> * <u>**Description:**</u>
>     * this function is used to set timer configuration.
> * <u>**Notes:**</u>
>     * the value is in the unit of ticks not seconds.
>     * the max value it can hold in hex is 0xFFFFFFFF.
>     * should call Driver_construct first or nanokernel_Task_requestDriver to get the timer module.
>     * Timer_Driver is a struct that holds information about timer and it's returned from Driver_construct in Drivers.
> * <u>**Parameters:**</u>
>     * `Timer_Driver* timer`: a pointer to the struct of timer constructed before.
>     * `TIMER_MODE mode`: an enum type to determine the operator mode of the timer. it should be like : TIMER_MODE_ONE_SHOT, TIMER_MODE_PERIODIC.
>     * `TIMER_DIR dir` : an enum type to determine the direction of counting of the timer.it should be like : TIMER_DIR_COUNT_DOWN, TIMER_DIR_COUNT_UP
>     * `uint32_t value` : the value that the timer should take to reach its timeout.
> * <u>**Return:**</u>
>     * no return.

<br />

```C
 void Timer_ISR_init( Timer_Driver* timer, TIMER_MODE mode,
                         TIMER_DIR dir, uint32_t value,
                        void(*timer_handler)() );
```
> * <u>**Description:**</u>
>     * this function to configure the timer to use interrupts.
> * <u>**Notes:**</u>
>     * the value is in the unit of ticks not seconds.
>     * the max value it can hold in hex is 0xFFFFFFFF.
>     * should call Driver_construct first or nanokernel_Task_requestDriver to get the timer module.
>     * Timer_Driver is a struct that holds information about timer and it's returned from Driver_construct in Drivers.
> * <u>**Parameters:**</u>
>     * `Timer_Driver* timer`: a pointer to the struct of timer constructed before.
>     * `TIMER_MODE mode`: an enum type to determine the operator mode of the timer. it should be like : TIMER_MODE_ONE_SHOT, TIMER_MODE_PERIODIC.
>     * `TIMER_DIR dir` : an enum type to determine the direction of counting of the timer.it should be like : TIMER_DIR_COUNT_DOWN, TIMER_DIR_COUNT_UP
>     * `uint32_t value` : the value that the timer should take to reach its timeout.
>     * `void(*timer_handler)()` : this is a pointer to the function that should be run when the interrupt happens.
> * <u>**Return:**</u>
>     * no return.

<br />

```C
void Timer_start( Timer_Driver* timer )
```
> * <u>**Description:**</u>
>     * this function enables the initiated timer to start.
> * <u>**Notes:**</u>
>     * this function shouldn't be called without calling `Timer_init` function before it.
> * <u>**Parameters:**</u>
>     * `Timer_Driver* timer`: a pointer to the struct of timer constructed before.
> * <u>**Return:**</u>
>     * no return.

<br />

```C
bool Timer_isDone( Timer_Driver* timer )
```
> * <u>**Description:**</u>
>     * this function determine the timeout of the timer.
> * <u>**Notes:**</u>
>     * this function shouldn't be called without calling `Timer_init` and `Timer_start` function before it.
> * <u>**Parameters:**</u>
>     * `Timer_Driver* timer`: a pointer to the struct of timer constructed before.
> * <u>**Return:**</u>
>     * true : when the timer reaches the timeout.

<br />

```C
void Timer_reset( Timer_Driver *timer, int newDelay )
```
> * <u>**Description:**</u>
>     * this function is to reset the value that the timer should reach.
> * <u>**Notes:**</u>
>     * this function shouldn't be called without calling `Timer_init` and `Timer_start` function before it.
>     * the value is in the unit of ticks not seconds.
>     * the max value it can hold in hex is 0xFFFFFFFF.
> * <u>**Parameters:**</u>
>     * `Timer_Driver* timer`: a pointer to the struct of timer constructed before.
>     * `int newDelay` : the new value of the timer timeout.
> * <u>**Return:**</u>
>     * no return.

<br />

```C
void Timer_stop( Timer_Driver* timer )
```
> * <u>**Description:**</u>
>     * this function is to pause the timer.
> * <u>**Notes:**</u>
>     * this function shouldn't be called without calling `Timer_init` and `Timer_start` function before it.
> * <u>**Parameters:**</u>
>     * `Timer_Driver* timer`: a pointer to the struct of timer constructed before.
> * <u>**Return:**</u>
>     * no return.

<br />