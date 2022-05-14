# Introduction

zeptoforth is a priority-scheduled preemptive multitasking Forth, and on the RP2040 also a symmetric multiprocessing Forth, which is able to make full use of both processor cores on the RP2040. It provides a range of intertask synchronization/communication constructs, including locks, semaphores, queue channels, rendezvous channels, bidirectional channels (like rendezvous channels, but also with a built-in synchronous reply), byte streams (like queue channels, but specialized for the efficient transfer of sequences of bytes), "simple" channels (simplified channels designed for use with interrupt service routines), and "simple" locks (simplified locks designed for use with very short lock acquisitions where latency is more important than ensuring order). It also has an "action" scheduler, which provides lightweight asynchronous execution with message-passing within a single task.

Being priority-scheduled, each task has a priority. Priorities may be from -32768 to 32767, with lower values indicating lower priorities and higher values indicating higher priorities. At all times, except during an interrupt service routine or a critical section, the tasks with the highest priority that are ready to execute will execute.

Within that set of tasks multitasking is *not* round robin, but rather the highest priority task closest to the head of a given processor core's task schedule priority queue will execute until it either executes `pause` or it exhausts its time slice, where then it is placed at the rear of the tasks of the same priority in said priority queue. Tasks that are blocked do not give up their place in the task priority queue, so tasks that are blocked and then become unblocked are favored over other tasks of the same priority to execute. Note that tasks which do not have anything to do at a given point in time should execute `pause` so as to relinquish their place in the task schedule to another task rather than taking up processor time until it finally exhausts its time slice.

# Spawning and Running Tasks

Tasks are created on the current task's core with `spawn` ( xn ... x0 argument-count xt dictionary-size stack-size return-stack-size -- task ). On the RP2040 task are created on an arbitrary core with `spawn-on-core` ( xn ... x0 argument-count xt dictionary-size stack-size return-stack-size core -- task ). The task is initialized to execute *xt* and *argument-count* arguments *x0* through *xn* are placed on its stack such that *x0* is on the top of its stack. *core* is simply the core index of the core the task is to execute on, which on the RP2040 may be 0 or 1. Note that tasks are *not* executing when they are initially created. On the RP2040 the main task, the task created on bootup, runs on core 0. No special actions are needed to boot core 1 on the RP2040; all that is needed is to spawn a task on it with `spawn-on-core`.

When using `spawn` or `spawn-on-core` it is a good idea to set *return-stack-size* to 512 in order to give the zeptoforth kernel, the multitasker, and all other interrupt handlers enough space to use, because each task must share its return stack with those. A good value for *dictionary-size* is 128; I have had no issue with this size. For tasks that are not using `pad` (e.g. words that do not use pictured numeric output) along with other words that make significant use of the dictionary, 256 appears to be sufficient. However, I have found there to be cases where greater values were needed when combining words that make use of the dictionary space (e.g. words using rendezvous channels) combined with pictured numeric output.

Tasks are started and resumed with `run` ( task -- ), suspended with `stop` ( task -- ), and killed with `kill` ( task -- ). Tasks may be started/resumed and suspended any number of times, and resuming a task *n* number of times will require suspending a task *n* number of times to suspend it, and the opposite is of true of suspending a task *m* number of times and resuming the task *m* number of times. Killing a task will kill it immediately, and must be done with care, because it may cause undefined results when a task is concurrently making use of task communication/synchronization constructs. In general, it is only truly safe to kill the current task, and then only in a case where the current task is not holding any locks, is not in a critical section, or otherwise has any task waiting on it. (The current task will be killed if an uncaught exception is raised within it, where then the relevant message is displayed on the console first, or if the execution token passed for it to `spawn` or `spawn-on-core` returns.)

Tasks, including their data and return stacks and dictionary spaces, are alloted from the top of the main task (the task created on bootup)'s dictionary space. Each task has user variables, which are task-local variables, which are alloted from the bottom of its dictionary space.

For a basic example of multitasking under zeptoforth, consider the following:

    task import  ok
    : do-task 25 0 ?do i . 1000 ms loop ;  ok
    : test  ok
      0 ['] do-task 256 128 512 spawn run  ok
      4000 ms  ok
      0 ['] do-task 256 128 512 spawn run  ok
      4000 ms  ok
      0 ['] do-task 256 128 512 spawn run  ok
    ;  ok
    test 0 1 2 3 4 0 5 1 6 2 7 3  ok
    4 8 0 5 9 1 6 10 2 7 11 3 8 12 4 9 13 5 10 14 6 11 15 7 16 12 8 13 17 9 14 18 10 15 19 11 16 20 12 17 21 13 18 22 14 19 23 15 20 24 16 21 17 22 18 23 19 24 20 21 22 23 24

Here we initialize and then start three tasks at four second intervals, each of which prints numbers 0 through 24 at one second intervals. The tasks then terminate once they print out 24.

# Multiprocessing

For a basic example of multiprocessing on the RP2040, take the following:

    task import  ok                      
    : stars 25 0 ?do ." *" 1000 ms loop ;  ok
    : dots 100 0 ?do ." ." 250 ms loop ;  ok
    : test  ok                           
      0 ['] stars 256 128 512 0 spawn-on-core run  ok
      0 ['] dots 256 128 512 1 spawn-on-core run  ok
    ;  ok
    test  ok
    .*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*....*...

Here we initialize and then start two tasks, one on core 0 which prints a star every second 25 times, and one on core 1 that prints a dot every quarter second 100 times.

# Locks

For a basic example of the use of locks, take the following:

    task import  ok
    lock import  ok
    variable foo-task  ok
    variable bar-task  ok
    lock-size buffer: my-lock  ok
    : foo ( -- ) begin [: ." foo" ;] my-lock with-lock 1000 ms again ;  ok
    : bar ( -- ) begin [: ." bar" ;] my-lock with-lock 1000 ms again ;  ok
    my-lock init-lock  ok
    0 ' foo 256 128 512 spawn foo-task !  ok
    0 ' bar 256 128 512 spawn bar-task !  ok
    foo-task @ run bar-task @ run foo ok
    barfoobarfoobarfoobarfoobarfoobarfoobarfoobarfoobarfoobarfoobarfoobar

Here `with-lock` takes an execution token to execute with the lock it is passed being locked, and afterwards releases the lock, even if an exception is raised by the execution token, which is caught and then re-raised. The lock ensures that both tasks do not attempt to write to the console simultaneous, which has the potential to cause garbled output. The same can be achieved with the use of `claim-lock` and `release-lock`, but one has to be careful to catch any raised exceptions, release the lock, and then re-raise the exception in question.

# Semaphores

Semaphores in zeptoforth are typical semaphores, and may be unlimited or have a limit on how high a value they may have (a semaphore with a limit of one is a *binary semaphore*). They can also be initialized with a starting value. Any number of tasks may wait on a semaphore, and these tasks form a priority queue sorted first by priority, with higher priorities being closer to the head of the priority queue, and then by order of *taking* the semaphore, with tasks that took the semaphore earlier being closer to the head of the priority queue. *Giving* a semaphore increments the value of the semaphore up to the limit of the semaphore, if a limit is set, and if the value of the semaphore is less than zero wakes up the task at the head of the priority queue and removes the task from it. *Taking* a semaphore decrements the value of the semaphore, and if the value of the semaphore is then less than zero, the task doing the taking is blocked until a task readies it through a matching *give*.

For an example of semaphores in action, take the following example:

    task import  ok
    sema import  ok
    sema-size buffer: my-sema  ok
    no-sema-limit 0 my-sema init-sema  ok
    0 :noname begin my-sema take ." *** " again ; 256 128 512 spawn run  ok
    my-sema give  ok
    *** my-sema give  ok
    *** my-sema give  ok
    *** my-sema broadcast  ok
    *** 

Here we allot a semaphore and initialize it with no limit and an initial value of zero. Then we create a task which repeatedly *takes* the semaphore, and after being unblocked prints out `*** ` to the console. Then we *give* the semaphore three times, after which `*** ` is printed each time. Finally, we *broadcast* on the semaphore, which unblocks all tasks waiting on the semaphore and sets the value of the semaphore to zero if it had been less than that; after this `*** ` is printed again.
# Queue Channels

For a basic example of message-passing using queue channels, take the following:

    chan import  ok
    task import  ok
    cell constant element-size  ok
    4 constant element-count  ok
    element-size element-count chan-size buffer: my-chan  ok
    element-size element-count my-chan init-chan  ok
    variable value  ok
    0 value !  ok
    : put value @ [: my-chan send-chan ;] provide-allot-cell 1 value +! ;  ok
    : get [: my-chan recv-chan ;] extract-allot-cell . ;  ok
    : producer 256 0 ?do put loop ;  ok
    : consumer begin get again ;  ok
    0 ' producer 256 128 512 spawn run  ok
    0 ' consumer 256 128 512 spawn run  ok
    0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145 146 147 148 149 150 151 152 153 154 155 156 157 158 159 160 161 162 163 164 165 166 167 168 169 170 171 172 173 174 175 176 177 178 179 180 181 182 183 184 185 186 187 188 189 190 191 192 193 194 195 196 197 198 199 200 201 202 203 204 205 206 207 208 209 210 211 212 213 214 215 216 217 218 219 220 221 222 223 224 225 226 227 228 229 230 231 232 233 234 235 236 237 238 239 240 241 242 243 244 245 246 247 248 249 250 251 252 253 254 255

This example prints successive integers one second at a time by generating the integers in a producer task, and then using a queue channel to send the integer to a consumer task which prints it. `send-chan` and `recv-chan` are self-explanatory; they send data in a buffer to a queue channel and receives data from a queuue channel and places it in a buffer, returning the length of the message received or the size of the receive buffer, whichever is smaller.

`provide-allot-cell` and `extract-allot-cell` are slightly less self-explanatory. `provide-allot-cell` allots an aligned cell of space on the current task's dictionary, takes a value from the stack and writes it into that buffer, and calls an execution token, passing the address the space and its size (one cell) to the called execution token, and after the execution token returns or an exception is raised it frees the alloted space, re-raising any exception afterwards. `extract-allot-cell` is similar, except instead of taking a value off the stack and placing it in the buffer, after the execution token returns it takes the length returned by the execution token and checks if it is one cell, where then it reads the cell in the buffer and places it on the stack, otherwise it raises an exception.

# Rendezvous Channels

For a basic example of message-passing using rendezvous channels (aka "fchannels"), take the following:

    task import  ok                                                               
    fchan import  ok                                                              
    variable producer-task  ok                                                    
    variable consumer-task  ok                                                    
    fchan-size buffer: my-fchan  ok                                               
    : producer ( -- )  ok                                                         
      0 begin dup [: my-fchan send-fchan ;] provide-allot-cell 1+ 1000 ms again ;  ok
    : consumer ( -- ) begin [: my-fchan recv-fchan ;] extract-allot-cell . again ;  ok
    my-fchan init-fchan  ok                                                       
    0 ' producer 256 128 512 spawn producer-task !  ok                            
    0 ' consumer 256 128 512 spawn consumer-task !  ok                            
    producer-task @ run  ok                                                       
    consumer-task @ run  ok                                                       
    0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 consumer-task @ stop  ok

This example prints successive integers one second at a time by generating the integers in a producer task, and then using a rendezvous channel to send the integer to a consumer task which prints it. `send-fchan` and `recv-fchan` are similar to `send-chan` and `recv-chan`; they send data in a buffer to a rendezvous channel and receives data from a rendezvous channel and places it in a buffer, returning the length of the message received or the size of the receive buffer, whichever is smaller.

The main difference between `send-fchan` and `recv-fchan` on one hand and `send-chan` and `recv-chan` on the other hand is that `send-fchan` and `recv-fchan` are synchronous and involve a handshake between the sending and receiving tasks, whereas `send-chan` blocks until there is room in the queue channel and the places the message at the end of the queue channel and `recv-chan` blocks until there is a message in the queue channel and then takes the message off the head of the queue channel.