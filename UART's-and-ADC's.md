# UART's

`full` and `full_swdcom` builds of zeptoforth come with built-in support for the UART's on each of the supported platforms with the sole exception of LPUART1 on the STM32L476, which is not currently supported. This support allows reading and writing of bytes from said UART's along with checking whether bytes are ready to read or whether buffer space is available to write bytes. It also allows changing the baud rate of all the supported UART's from the default of 115200 baud.

Note that the UART's on a given platform need not be numbered in any particular fashion. For instance, on the RP2040 the UART's are numbered 0 (the console) and 1, whereas on the STM32F411 the UART's are numbered 1, 2 (the console), and 6. On the STM32L476 the UART's (ignoring LPUART1) are numbered 1 through 5, with 2 being the console. On the STM32F407 the UART's are numbered 1 through 6, with 2 being the console. On the STM32F746 the UART's are numbered 1 through 8, with 1 being the console.

For an example of using a UART on the Raspberry Pi Pico, consider the following. Here two terminal emulators set to 115200 baud are connected to two different USB-serial dongles, one of which is connected to pins GPIO0 (UART0 TX) and GPIO1 (UART0 RX), and one of which is connected to GPIO4 (UART1 TX) and GPIO5 (UART1 RX):

    Welcome to zeptoforth
    Built for rp2040, version 0.42.1, on Sun Jun 19 02:02:44 PM CDT 2022
    zeptoforth comes with ABSOLUTELY NO WARRANTY: for details type `license'
     ok
    uart import  ok
    pin import  ok
    1 4 uart-pin  ok
    1 5 uart-pin  ok
    : test-type ( c-addr u -- ) swap tuck + swap ?do i c@ 1 emit-uart loop ;  ok
    s" FOOBAR" test-type  ok

Here we configure GPIO4 and GPIO5 to be pins for UART1 with `1 4 uart-pin` and `1 5 uart-pin` respectively. Then we write six bytes `FOOBAR`, to UART1, which then appear on the terminal emulator.

For a similar example, but involving changing the baud, use the same setup, except with the terminal emulator set to 9600 baud.

    Welcome to zeptoforth
    Built for rp2040, version 0.42.1, on Sun Jun 19 02:02:44 PM CDT 2022
    zeptoforth comes with ABSOLUTELY NO WARRANTY: for details type `license'
     ok
    uart import  ok                                                         
    pin import  ok                                                          
    9600 1 uart-baud!  ok
    1 4 uart-pin  ok                                                        
    1 5 uart-pin  ok                                                        
    : test-type ( c-addr u -- ) swap tuck + swap ?do i c@ 1 emit-uart loop ;  ok
    s" QUUX" test-type  ok

First we set UART1 to 9600 baud with `9600 1 uart-baud!`. Then we configure GPIO4 and GPIO5 to be pins for UART1. Then then write four bytes, `QUUX`, to USART1, which then appear on the terminal emulator.

For an example of reading successive characters off a serial connection, consider the following:

    Welcome to zeptoforth
    Built for rp2040, version 0.42.1, on Sun Jun 19 02:02:44 PM CDT 2022
    zeptoforth comes with ABSOLUTELY NO WARRANTY: for details type `license'
     ok
    uart import  ok
    pin import  ok
    1 4 uart-pin  ok
    1 5 uart-pin  ok
    : test-read ( -- ) begin 1 key-uart? if 1 key-uart emit then key? until key drop ;  ok
    test-read FOOBAR ok

After configuring GPIO4 and GPIO5 we in a loop check whether bytes are available to be read on UART1; when they are, we read them and emit them to the console (swdcom in this case). Once a key is pressed on the console, we exit out of the loop and then dispose of the key that was read off the console. In this case we entered `FOOBAR` at the terminal emulator (note this will not echo anything on the terminal emulator) and this was printed on the console.

For an example of using a UART on an STM32 platform, take the following example on the STM32F411. Here a terminal emulator set to 115200 baud is connected to a USB-serial dongle which in turn is connected to pins PB6 (TX1) and PB7 (RX1) on an STM32F411 "Black Pill" board, and ST-Link is attached to the SWD pins of the board to enable the use of swdcom:

    Welcome to zeptoforth
    Built for stm32f411, version 0.42.1, on Sun Jun 19 02:02:43 PM CDT 2022
    zeptoforth comes with ABSOLUTELY NO WARRANTY: for details type `license'
     ok
    uart import  ok
    pin import  ok
    1 6 xb uart-pin  ok
    1 7 xb uart-pin  ok
    : test-type ( c-addr u -- ) swap tuck + swap ?do i c@ 1 emit-uart loop ;  ok
    s" FOOBAR" test-type  ok

Here we configure PB6 and PB7 to be pins for USART1, using STM terminology, with `1 6 xb uart-pin` and `1 7 xb uart-pin` respectively. Then then write six bytes, `FOOBAR`, to USART1, which then appear on the terminal emulator.

For a similar example, but involving changing the baud, use the same setup, except with the terminal emulator set to 9600 baud.

    Welcome to zeptoforth
    Built for stm32f411, version 0.42.1, on Sun Jun 19 02:02:43 PM CDT 2022
    zeptoforth comes with ABSOLUTELY NO WARRANTY: for details type `license'
     ok
    uart import  ok
    pin import  ok
    9600 1 uart-baud!  ok
    1 6 xb uart-pin  ok
    1 7 xb uart-pin  ok
    : test-type ( c-addr u -- ) swap tuck + swap ?do i c@ 1 emit-uart loop ;  ok
    s" QUUX" test-type  ok

First we set USART1 to 9600 baud with `9600 1 uart-baud!`. Then we configure PB6 and PB7 to be pins for USART1. Then then write four bytes, `QUUX`, to USART1, which then appear on the terminal emulator.

For an example of reading successive characters off a serial connection, consider the following:

    Welcome to zeptoforth
    Built for stm32f411, version 0.42.1, on Sun Jun 19 02:02:43 PM CDT 2022
    zeptoforth comes with ABSOLUTELY NO WARRANTY: for details type `license'
     ok
    uart import  ok
    pin import  ok
    1 6 xb uart-pin  ok
    1 7 xb uart-pin  ok
    : test-read ( -- ) begin 1 key-uart? if 1 key-uart emit then key? until key drop ;  ok
    test-read FOOBAR ok

After configuring PB6 and PB7 we in a loop check whether bytes are available to be read on USART1; when they are, we read them and emit them to the console (swdcom in this case). Once a key is pressed on the console, we exit out of the loop and then dispose of the key that was read off the console. In this case we entered `FOOBAR` at the terminal emulator (note this will not echo anything on the terminal emulator) and this was printed on the console.