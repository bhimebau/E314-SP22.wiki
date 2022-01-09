# Lab3: Interrupts and Command Line Terminal

In this lab, you will be moving from a polled UART interface to an
interrupt driven and buffered interface. You will use this buffered
interface to generalize the commands that you created in Lab2.

## 1.0) Resources

* [Master STM32](https://leanpub.com/mastering-stm32): You should read
  chapter 7 (interrupts) and chapter 8 (USART). You were assigned
  chapter 8 in the previous lab but it might be helpful to re-read the
  interrupt related portion (section 8.4) of this chapter.
* [Example Code Repository for Mastering
  STM32](https://github.com/cnoviello/mastering-stm32): You should
  clone this repository into your nobackup space. While there is not a
  specific L432 example, there are pieces of code that will be helpful
  to this assignment. One such piece is the [circular
  buffer](https://github.com/cnoviello/mastering-stm32/tree/master/nucleo-l476RG/Middlewares/RingBuffer)
  discussed in section 8.4.

## 2.0) Interrupt Driven Receiver

Follow the guide in Chapter 8 to create a buffered interrupt driven
receiver interface. For our project, it will not be important to have
an interrupt driven transmitter so you do not need to enable this
functionality. Here are some hints to completing this assignment. 

* Use the "Pinout & Configuration" tab in CubeMX to locate the
  settings for USART2. In the "Configuration" for USART2, go to the
  "NVIC Settings". In this tab, you will be able to enable the "USART2
  global interrupt. This will create a handler in the stm32l4xx_it.c
  file named USART2_IRQHandler. It will also setup the NVIC properly
  in the stm32l4xx_hal_msp.c file (HAL_UART_MspInit function).
* You will need to explicitly enable the receive interrupt after the
  initialization of USART2 in MX_USART2_UART_Init() found in
  main.c. You can enable the interrupt with a low level call such as:
  
  ```c
    LL_USART_EnableIT_RXNE(USART2);    // Turn on the usart2 interrupt 
  ```
* Your solution should get one character at a time and insert it into
  a buffer like the circular buffer described in 8.4. In the interrupt
  hander, you can use a standard library call to get the
  character. This call will not block given that you have entered the
  handler because a character is in the handler.

  ```c
  void USART2_IRQHandler(void) {
      uint8_t ch;
      ch = getchar();
      ....
  ```
* Once you have the receiver working, you should test it by polling your queue from main. When a character arrives, print it using something like (or similar): 

```c 
printf("%c",ch);
```

## 3.0) Create a Command Line Interface 
Create an interface that will allow your system to take commands with comma delimited arguments. You will use your interrupt driven USART2 interface to run a specific function based on a typed command. The interface should look like the following from screen:

```bash
System Up and Running
> help
Available Commands:
help
lof
lon
test
OK 
> 
```

Notice that the ">" is the command prompt. We will make this more
elaborate later (or you can make yours more elaborate now:). This
system has 4 commands. "help" is shown above listing out all of the
possible commands. Additionally, lon and lof are shown. You will turn
on/off the led based on these commands. Finally, test will print all
of it's arguments.

You should create a list of command associations that look like the following: 

```c
typedef struct command {
  char * cmd_string;
  void (*cmd_function)(char * arg);
} command_t;

command_t commands[] = {
  {"help",help_command},
  {"lof",lof_command},
  {"lon",lon_command},
  {"test",test_command},
  {0,0}
};
```

Note that each "command" has a string and a pointer to a function. We
will use the former to choose the proper function and the later to
actually execute it. 

A function such as **help** will have the following format: 

```c
void help_command(char *arguments) {
    ...
    ...
}
```

Notice how the format of this function matches the format of the
function pointer from the command_t structure.

Some of the functions that you implement will have arguments. The arguments will look like the following: 


```bash
> test,arg1,arg2,arg3,arg4
```

When you receive this string, your code should separate the first item
in the comma delimited list as the command. the remainder should be
passed into the called function by reference as a single string. For
example:

* Command: test
* Argument: arg1,arg2,arg3,arg4 

It will be left to the called function to deal with separating the argument string that is passed in as arguments in the template call:

```c
void help_command(char *arguments);
```

The following is an example function that demonstrates the calling of a pointer to a function: 

```c
int execute_command(uint8_t * line) {
  uint8_t *cmd;
  uint8_t *arg;
  command_t *p = commands;
  int success = 0;

  if (!line) {
    return (-1); // Passed a bad pointer 
  }
  if (parse_command(line,&cmd,&arg) == -1) {
    printf("Error with parse command\n\r");
    return (-1);
  }
  while (p->cmd_string) {
    if (!strcmp(p->cmd_string,(char *) cmd)) {
      if (!p->cmd_function) {
        return (-1);
      }
      (*p->cmd_function)((char *)arg);            // Run the command with the passed arguments
      success = 1;
      break;
    }
    p++;
  }
  if (success) {
    return (0);
  }
  else {
    return (-1);
  }
}
```

This function takes the full line collected from the command line. The
line is split into two strings, command and arguments by
parse_command(). The prototype for this function is as follows and is
left to you to write.

```c
int parse_command (uint8_t *line, uint8_t **command, uint8_t **args);
```

Once the line is split into the associated parts, code searches through the commands array (pointed to by command_t *p). If it finds a matching function, it executes it by calling: 

```c
(*p->cmd_function)((char *)arg); 
```

Aren't pointers magical and fun? What could possibly go wrong casting
an arbitrary location in memory as a function and trying to execute
it:) If/when this goes wrong in the development of your solution, you
should expect to end up in the HardFault_Handler located in
stm32l4xx_it.c.

Your solution should implement the commands listed below. If a command
is executed successfully, the command should print "OK" after it's
output. If there is not a command match, your system should print
"NOK" to indicate that a bad command has been input.

* help: print out all of the commands
* lon: turn on the led
* lof: turn off the led
* test: take an arbitrary list of arguments and print them. For example

```bash
> test,a,b,c,d
a
b
c
d
OK
>
```

### 4.0) What to turn in

You should commit your code to your repository and submit the link to
the repository commit. You should be prepared to demonstrate your
system's functionality in class.  This assignment is worth 100 points.





 
