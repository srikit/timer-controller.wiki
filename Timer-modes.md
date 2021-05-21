The Timer Programmer software supports two [timer configuration](Timer-configuration) modes. In the first mode, the timer can configure to activate and deactivate on a given date and time. Because of the date and time dependency, this timer mode trigger only once.

![Single Timer Mode](images/timer-mode-single.jpg)

In the second mode, the user can configure the timer to activate and deactivate at a specific time each day. To create this configuration, the start and end dates of the timer must set to `None` as follows.

![Looped Timer Mode](images/timer-mode-loop.jpg)

The clock module is designed to support both these modes in a single [configuration](Timer-configuration). 