In the programmable clock module, "_timer_" (or "_alarm_") is the logical component with preconfigured start and end times. The timer configuration consists of one or many timer components. Every timer in the timer configuration got activate or deactivate base on the date and time of the RTC. 

From the _Timer Programmer_, the user can add, modify or delete timers. To add a new timer, press the [_Add new timer_](Timer-Programmer-toolbar) button in the [toolbar](Timer-Programmer-toolbar). The maximum timer count depends on the attached clock module. Generally, all clock modules can support more than 25 timers within a single configuration profile. 

![Timer configuration](images/timer-mode-single.jpg)

The timer consists of 3 main components as _Start Date / Time_, _End Date / Time_, and _Channel_. 

Both _Start Date / Time_ and _End Date / Time_ designate the date and time to activate and deactivate the timer. 

The _Channel_ is the port ID which controls by the timer. If the RTC date/time matches with the _Start Date / Time_ of the timer, it activates the specified port ID. Likewise, if RTC reaches to _End Date / Time_ of the timer,  it deactivates the specified port ID. The number of Port IDs is dependent on the hardware capability of the attached clock module.