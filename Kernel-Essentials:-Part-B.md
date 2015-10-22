# Lab 4b: Design and Implementation of Kernel Essentials
***
## Lab Webpage

[[Lab 4B Description | http://ece425web.groups.et.byu.net/stable/labs/lab4/lab4b.html]]

## Lab Summary

Group: Rick Lyon & James Parker

### Time Estimate

This lab took each of us approximately 4-5 hours of development, creating the C functions and assembly routines. Afterwords, we spent about 2 hours combined tracking down bugs which didn't immediately make themselves manifest in the lab application code.

### Bugs

In order to make debugging more effective we designed a couple of print routines that printed out both the ready lists and the blocked list, along with each task's TCB content. This was very helpful in monitoring the memory and checking for faulty memory values in the TCB. The other print routine allowed us to print the stack of a given task. This was helpful in making sure that the stack was initialized correctly and checking to see if the dispatcher was restoring context correctly.

#### Faulty save of stack pointer
We discovered this bug when running the Lab 4c application code. We realized that we were not restoring context as we would expect. This resulted in several `ILLEGAL OP-CODE` errors. We began by printing out the memory in the TCB and running the code near the point of failure. By carefully stepping through the program and printing out the TCB memory we discovered that we were saving the address of the address of the global stack pointer into the global stack pointer memory rather than it's actual values. We had failed to take into account the double pointer implications and made the fix by assigning the address into a register and then using the register value to change the actual memory in the TCB.

#### Idle task delay count decrements
We noticed when we printed the task list that the delay count of the idle task was `0xFFFF` -- a clear sign that its value was being decremented from zero and rolling over. This bug was caused by a faulty for loop in the `tickHandler` which did not take into account that the `next` pointer of a task moved from the blocked list to the ready list within the same for loop now pointed to a ready task, rather than a blocked task. This constituted bug was a fairly easy fix, involving using a separate `item_next` pointer and doing some more conditioning.

### Other

In retrospect it would have been advantageous for us to code this lab directly after completing Lab 4a, while the implementation details were fresh in our minds. Having to review it later, however, was a good opportunity to learn the material a second time and hopefully gain a better understanding of the kernel functionality.