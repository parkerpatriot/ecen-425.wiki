# Lab 4a: Implementation of Kernel Essentials

---
## Lab Webpage

[[Lab 4A Description | http://ece425web.groups.et.byu.net/stable/labs/lab4/lab4a.html]]

## Kernel Essentials

This lab helps outline some of the basic kernel functions and rough description of their implementation (at this point only in pseudo code). Below are some questions which help to flush out the fundamentals behind the kernel functions.

### A Thought Experiment

#### Saving Context:

1. Where in memory will contexts be saved (i.e., on stack, in TCBs, other data structures)? Consider carefully where different parts of the context should be saved. For example, you may want to save context on the stack but some things should still go in the TCB. To make sure your answer is complete, be sure to consider the following cases:
    1. Saving context at the beginning of ISRs
     * Push all registers on the stack, save stack pointer in the TCB
    2. Saving context in blocking functions (e.g., YKDelayTask or YKNewTask). Keep in mind that some functions may or may not block when called, and therefore may or may not need to save context.

     * We wait until the dispatcher indicates it will move to a different task before saving context in this case. 
     * We will use the dispatcher to save context and will subsequently return to the dispatcher code when we return to the blocked task. Upon returning we will use the return values of the functions pushed to get back to our original task code.

2. How will the context be saved at the beginning of an ISR? (i.e., what instructions will be used to save register contents, how will information necessary for restoring the context be stored in the TCB.)
We will use the standard ‘push’ instruction to save the registers on the stack.
We can use the ‘mov’ instruction to store the SP into the TCB memory location after all general register have been pushed onto the stack.

3. How will the context be saved when a kernel function, such as YKDelayTask or YKNewTask, causes the current task to block? (i.e., what instructions will be used to save register contents, how will information necessary for restoring the context be stored in the TCB.) Where will this code reside? (i.e., will it be duplicated in every function that needs to save context, will it be in a function, or will it be somewhere better? Consider this carefully since it can greatly simplify your design.) (See related question 7)
Context saving will not be done in YKDelayTask or YKNew task. Instead it will be performed in YKDispatcher since we only care about saving context when we are switching tasks. This code will reside solely in the dispatcher (any other context save will be performed in an ISR and will differ slightly).

4. If your dispatcher will be designed to save context, how will it know whether or not it needs to save context and how will it know which TCB to use? Keep in mind that when YKDispatcher is called from an ISR (via YKExitISR and YKScheduler) the context should have already been saved somewhere by the ISR. (See question 13)
We can pass a parameter to the dispatcher indicating whether it needs to save context or not. This way if an ISR calls the dispatcher it will set a flag informing the dispatcher that context has already been saved. The dispatcher will use the 'running_task' global pointer to determine which TCB in which to save context.

#### Restoring Context (Dispatching):

5. How will a task's context be restored by the dispatcher on a context switch? Specifically, consider how the dispatcher will restore the stack pointer (SS and SP), the general registers, and finally CS, IP, and the flags. Remember that the iret instruction should always be used in the final step. This is trickier than it sounds because you may be inclined to use the very registers you are trying to restore in order to restore the registers.
First, the SS and SP will be restored from the TCB
Second, with the SP correctly placed, the general registers can be popped off.
Finally, iret can be used to restore the IP and the ISR flags, assuming we saved the stack in the correct order.

6. When an interrupt occurs, the ISR must save context. How will this context be restored when the ISR later calls the scheduler (via YKExitISR) but no task switch needs to take place? Keep in mind that nested ISRs will not call the scheduler at all.
The ISR handler will restore the stack in the normal way (as in lab 3). The scheduler will therefore not call the dispatcher.

7. When a function, such as YKDelayTask or YKNewTask, is called and causes a task to block, how will you ensure that execution correctly returns to the task code that called the function when the context is eventually restored? In other words, how do you save and restore context for a blocking function is such a way that it won't restore to a point that will cause the blocking function, the scheduler, and/or the dispatcher to run all over again? (See related question 3)
We must make sure to push CS and flags onto the stack (right above the return address) and then push BP. This way when we restore context and finally call iret, our code will begin execution right were we left off. It then will return from the dispatcher, then the scheduler, and back to task code (in that order).

8. Once the scheduler determines which task should run, what information will the dispatcher need so that it can dispatch the task and perform whatever else it needs to do in your design? How will it get this information? (See question 13)
The scheduler will run the first task on the ready list (using a global pointer). The dispatcher needs the SP and register values. In our implementation the dispatcher will get SP from the TCB and will restore context from the stack. Part of restoring context involves calling iret which will then move IP to the appropriate task code.

9. Should the dispatcher be called directly from any code other than the scheduler?
No. Only the scheduler know the highest priority task and therefore all requests to run tasks must first be passed through the scheduler.

10. How will a task be dispatched for the very first time? In your design, will it be any different than for a task that has already run? What special handling in YKNewTask, YKScheduler, and YKDispatcher will you need perform in your design (if any)?
Because YKNewTask requires a stack pointer and an IP, we will first push IP, CS, and the ISR flags to our stack. We will then increment our stack pointer by the size of a regular context save. We will then save this value of the stack pointer into the corresponding TCB.

#### Scheduling:

11. How will the scheduler know which tasks are ready to run? Keep in mind that in the final kernel, tasks can be blocked on a semaphore, a message queue, or because they have been delayed, but they can only be blocked on one thing at a time.
The scheduler will compare the 'running_task' pointer with the 'ready_task' pointer to see if there is a higher priority task. Any function that causes a task to block must change the status in the TCB and remove it from the ready list (update pointer) and then make a call to the scheduler.

12. How will the scheduler determine which task is the highest priority ready task? How will it know when to run the idle task? (Hint: deciding to run the idle task does not need to require any special handling.)
Scheduling will be accomplished in the manner described above. The ready list will be sorted according to the highest priority task, thus it will simply run the task at the head of the list. The idle task will run when it is the only thing left on the ready list.

13. What information will the scheduler pass to the dispatcher and how will it pass that information (e.g., global variables or parameter passing)? Consider this in conjunction with questions 4 and 8.
The scheduler will pass a parameter into the dispatcher to indicate if context needs to be saved or not. A global variable that points to the head of the ready list will be used by the dispatcher to know what TCB task to restore.

#### Interrupts:

14. What special action will YKExitISR take if the ISR call depth is zero? What do you have to do in YKEnterISR and YKExitISR to ensure that the ISR call depth is accurate?
The ISR will make a call to the scheduler in this case to ensure that there are no higher priority tasks waiting to execute. Turn off interrupts when calling YKEnterISR and YKExitISR to insure accuracy.

15. If a nested interrupt occurs, how will your code know to restore the context of the lower priority interrupt and not call the scheduler?
It will check the ISR depth counter. If it's not zero it will not make a call to the scheduler.

16. If a nested interrupt occurs, how will you prevent information in the TCB from being overwritten when the context is saved in the ISR?
Check the ISR depth counter. If it is not zero do not update the TCB.

#### General:

17. Give the C language declaration for your TCB struct. Consider carefully what really needs to be in the TCB before deciding on what the TCB will include.
Two TCB pointers (for organizing in the ready/blocked lists), a stack pointer, and task delay counter, and a priority. Because we do not allow tasks with equal priorities, we will use the priority as the ID.

18. Describe the data structures that will be used to manage the TCBs (e.g., linked lists, arrays, queues, etc.)
We will have a doubly linked list. We will use the prev and next pointers for determining which list the task is a member of (i.e. ready vs. blocked).

19. What should happen if YKNewTask is called before YKRun has been called? Should it call the scheduler? How about after YKRun is called?
No. We use a global flag to determine if YKRun has been called. If it has not the scheduler should not be called. Otherwise we will make a call to the scheduler.

20. Exactly what initialization will YKNewTask perform?
It will initialize the TCB with a stack pointer, priority, places it appropriately in the list, and sets up the stack according to our standard. Sets the task delay to zero and then calls the scheduler if YKRun has been called. 

21. To what values should the registers be initialized when a task runs the first time? Where is this initialization performed? Consider specifically the segment registers and the flags register, which must have the interrupt flag enabled when a task runs for the first time.
The initialization happens in YKNewTask where it sets up the stack including placing CS, IP, and the ISR flags on the stack, pushing any general register initialization values on top. The YKNewTask utilizes assembly functions to set up the stack.