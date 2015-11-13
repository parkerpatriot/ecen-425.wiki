# Lab 6: Message Queues

***

### Overview

In this lab we added functions that create, pend on, and post to message queues.

The following functions were added to the kernel:

`YKQCreate` - Create and initialize a message queue
`YKQPend` - Obtain the oldest message from a queue
`YKQPost` - Append a message to a queue

### Summary

Partnership: Rick Lyon & James Parker

Rick and James developed most of this code independently of each other for the individual experience of  working through the problem. Both got it working and ultimately used Rick's code to complete lab pass-off. James took about 4 hours to complete the lab. Debugging was the most time consuming.

### Bugs

1. `Illegal storage class error` was the cause of a lot of wasted time. This of course, is due to declaring a variable anywhere other than the top of a method declaration.

2. Queue management: errors were experienced when pointer to the head and tail of the queue were not managed correctly. This was identified by printing out the elements in the queue and observing that it was filling incorrectly. The error was due to a pointer being decremented rather than incremented as the queue filled.
