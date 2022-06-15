# Key Part of Operating System

## Race Condition

A race condition is a situation that may occur inside a critical section. This happens when the result of multiple thread execution in critical section differs according to the order in which the threads execute.

> How do you prevent race conditions?

Two ways programmers can prevent race conditions in operating systems and other software include:
- Avoid shared states. 
This means reviewing code to ensure when shared resources are part of a system or process, atomic operations are in place that run independently of other processes and locking is used to enforce the atomic operation of critical sections of code. Immutable objects can also be used that cannot be altered once created.
- Use thread synchronization. Here, a given part of the program can only execute one thread at a time.

## Critical Section

The critical section in a code segment where the shared variables can be accessed. Atomic action is required in a critical section i.e. only one process can execute in its critical section at a time.

![](https://github.com/Selesfia/sp110b/blob/master/19.png)

```
do{
   Entry Section
   Critical Section
   Exit Section
   Remainder Section
} while (TRUE);
```
In the above diagram, the entry sections handles the entry into the critical section. It acquires the resources needed for execution by the process. The exit section handles the exit from the critical section. It releases the resources and also informs the other processes that critical section is free.

## Semaphore

A semaphore is a signalling mechanism and a thread that is waiting on a semaphore can be signalled by another thread. A semaphore uses two atomic operations, wait and signal for process synchronization. 

The wait operation decrements the value of its argument S, if it is positive. If S is negative or zero, then no operation is performed.
```
wait(S){
   while (S<=0);
   S--;
}
```

The signal operation increments the value of its argument S.
```
signal(S){
   S++;
}
```

Reference :
> https://www.tutorialspoint.com/race-condition-critical-section-and-semaphore