# Introduction

For many purposes multitasking is overly heavyweight in zeptoforth for simple asynchronous execution, as each task needs considerable space for its stacks and dictionary space. Furthermore, switching from one task to another has a non-negligible overhead. As a result an alternative means of executing multiple lightweight asynchronous *actions* within a single task is provided by zeptoforth. Each of these does not have any stacks or dictionary space of its own and are switched between with less overhead than tasks. Each of these actions belongs to a single *action scheduler* which executes on a single task. This is very well-suited for when very many elements of asynchronous execution are needed.

Actions are non-preemptive within a given action schedule, even though the task the action schedule executes on is preemptive. They do not have priorities, unlike tasks, and execute in a purely deterministic, round-robin fashion. They also are inherently single-core; there is no way to run an action schedule across multiple cores, so if multicore operation is needed multiple action schedules are needed (but this brings its own limitations, such as not being able to send messages between actions on different cores).

Actions may be added to or removed from action schedules at any time, with `add-action` and `remove-action` respectively, both when the action schedules are running when they are not running. On the other hand, an action schedule may only be run when it is not already running with `run-schedule`, which runs it on the current task. `run-schedule` will return, stopping execution of the action schedule in a safe fashion, when `stop-schedule` is run against the schedule.

Actions may send and receive messages, both with or without timeouts, and in the case of sending a message they may also catch send failure without timing out. Message-sending by actions is purely synchronous; a sending action blocks until it can successfully send a message or until it times out or sending the message becomes undeliverable, and likewise a receiving action blocks until it can successfully receive a message or until it times out. An action may only send or receive one message at a time. For these reasons, actions do not count as *actors*. Also note that *only* actions can send messages to other actions, and actions can only send messages to other actions within the same action schedule.

Each action must carry out one and only one *action operation* while it has control; if it does not, it will be removed from its action schedule, and if it attempts to do so more than once, `x-operation-set` will be raised. The various action operations that an action can carry out are to *yield* with `yield-action`, to *delay* with `delay-action` or `delay-action-from-time`, to *send* a message with `send-action`, `send-action-fail`, or `send-action-timeout`, or to *receive* a message with *recv-action* or `recv-action-timeout`. Note that these operations are only applied once an action relinquishes control. All action operations assume the current action schedule and the current action, and there is no way to execute them against any other action schedule or action; they also cannot be called outside of an action for this reason.

Each action has an associated cell of data which is set when the action is initialized, which is returned for the current action by `current-data`, and which can be gotten for another action with `action-data@`. This is very useful to associating an action with a structure containing action-local variables, since actions themselves lack dictionaries or stacks to store data in.

# Examples

For a simple example of actions in use, consider the following:

    task import  ok
    action import  ok
    schedule-size buffer: my-schedule  ok
    my-schedule init-schedule  ok
    : delay. current-data . ;  ok
    : do-delay ['] delay. current-data delay-action ;  ok
    action-size buffer: my-action0  ok
    action-size buffer: my-action1  ok
    action-size buffer: my-action2  ok
    action-size buffer: my-action3  ok
    10000 ' do-delay my-action0 init-action  ok
    20000 ' do-delay my-action1 init-action  ok
    40000 ' do-delay my-action2 init-action  ok
    80000 ' do-delay my-action3 init-action  ok
    my-schedule my-action0 add-action  ok
    my-schedule my-action1 add-action  ok
    my-schedule my-action2 add-action  ok
    my-schedule my-action3 add-action  ok
    my-schedule 1 ' run-schedule 256 128 512 spawn run  ok
    10000 20000 40000 80000 

In this example we create four actions that delay for a set amount of time, in ticks (normally 100 microseconds per tick), and then prints out how long it delayed for before exiting. We also create a task to run `run-schedule` is, with our schedule, `my-schedule`. When it was executed it waited one second before printing 10000, two seconds before printing 20000, four seconds before printing 40000, and eight seconds before printing 80000.

For an example of message-passing with actions, take the following:

    task import  ok
    action import  ok
    schedule-size buffer: my-schedule  ok
    action-size buffer: consumer-action  ok
    action-size buffer: producer-action  ok
    cell buffer: consumer-buf  ok
    defer lockup  ok
    :noname ['] lockup yield-action ; ' lockup defer!  ok
    defer consumer  ok
    :noname  ok
      [: 2drop @ dup . 9 < if ['] consumer else ['] lockup then yield-action ;]  ok
      consumer-buf cell recv-action  ok
    ; ' consumer defer!  ok
    cell buffer: producer-buf  ok
    defer producer  ok
    :noname  ok
      [: ." * " 1 producer-buf +! ['] producer 2500 delay-action ;]  ok
      [: ." timed out" ;]  ok
      producer-buf cell consumer-action 10000 send-action-timeout  ok
    ; ' producer defer!  ok
    0 producer-buf !  ok
    my-schedule init-schedule  ok
    0 ' consumer consumer-action init-action  ok
    0 ' producer producer-action init-action  ok
    my-schedule consumer-action add-action  ok
    my-schedule producer-action add-action  ok
    my-schedule 1 ' run-schedule 420 128 512 spawn run  ok
    * 0 1 * 2 * 3 * 4 * 5 * 6 * 7 * 8 * 9 * timed out

In this example we create a consumer action and a producer action, where the producer action sends successive integers starting from zero, with a timeout of one second, and where the consumer action prints the received integers to the console, but locks up after receiving a message with the value of nine. This causes the sending action to time out the next time it attempts to send a message, resulting in it printing `timed out` to the console.