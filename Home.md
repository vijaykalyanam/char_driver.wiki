Welcome to the char_driver wiki!
https://linux-kernel-labs.github.io/master/labs/deferred_work.htmlhttps://linux-kernel-labs.github.io/master/labs/deferred_work.html

    can’t access the user address space (even with copy_from_user, copy_to_user) because a thread kernel does not have a user address space
    can’t implement busy wait code that runs for a long time; if the kernel is compiled without the preemptive option, that code will run without being preempted by other kernel threads or user processes thus hogging the system
    can call blocking operations
    can use spinlocks, but if the hold time of the lock is significant, it is recommended to use mutexes

