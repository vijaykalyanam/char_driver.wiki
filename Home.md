Welcome to the char_driver wiki!
https://linux-kernel-labs.github.io/master/labs/deferred_work.html

1. Can’t access the user address space (even with copy_from_user, copy_to_user) because a kernel thread does not have a user address space.
2. Can’t implement busy wait code that runs for a long time;
   if the kernel is compiled without the preemptive option,
   that code will run without being preempted by other kernel threads or user processes thus hogging the system
   can call blocking operations
3. Can use spinlocks, but if the hold time of the lock is significant, it is recommended to use mutexes

BINARY SEMAPHORE:

Remember that the main difference between semaphore and mutex is signaling and locking.
Semaphore is used for signaling and keep the thread in sleep mode.
Mutex is used for pure locking. thread will keep on waiting for lock.

sema_init(&sema, 1); ----> binary semaphore

down(&sema); ----> thread will sleep here if someone acqed.(It keep on waiting for someone to do up(&sema)--> this call will never fial)
{
process;
}
If semaphore available, thread will sleep, if not, thread will sleep --> binary semaphore.


mutex(&m); 
{
process;
}

If lock available, thread will process.
If lock unavailable, thread will wait to acquire lock.

