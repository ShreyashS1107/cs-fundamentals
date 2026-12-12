# Operating Systems

An operating system manages hardware resources and provides services and abstractions to programs.

## Processes and threads

- **Definition:** A process is a running program with its own execution context and resources; a thread is an execution path within a process.
- **Simple explanation:** Processes are separate running containers; threads are workers that can share a process's memory and resources.
- **Real-world example:** A web browser may use multiple processes for isolation and multiple threads within a process for concurrent tasks.
- **Important points:** Threads in one process commonly share address space, so synchronization matters. Process and thread implementation details vary by operating system.
- **Common interview questions and answers:**
  - **Q: What is a key difference between a process and a thread?** A: Processes generally have separate address spaces; threads within a process share its address space and resources.
  - **Q: Why use multiple threads?** A: To overlap work or use multiple cores, while accounting for synchronization and scheduling costs.

## CPU scheduling

- **Definition:** CPU scheduling selects which ready task gets processor time.
- **Simple explanation:** When several tasks are ready, the OS decides who runs and for how long.
- **Real-world example:** An interactive system may favor responsiveness, while a batch system may aim for throughput.
- **Important points:** Common goals include responsiveness, throughput, fairness, and low waiting time. Algorithms such as round-robin and priority scheduling make different trade-offs; no policy is best for every workload.
- **Common interview questions and answers:**
  - **Q: What is a context switch?** A: Saving one execution context and restoring another so the processor can run a different task.
  - **Q: What is starvation?** A: A task waits indefinitely or for an unacceptably long time because other tasks continually receive service.

## Deadlocks

- **Definition:** A deadlock is a state where a set of tasks are permanently blocked, each waiting for a resource or event held by another in the set.
- **Simple explanation:** Each participant is waiting for someone else to release something, so none can proceed.
- **Real-world example:** Two tasks each hold one lock and wait for the other task's lock.
- **Important points:** The classic necessary conditions are mutual exclusion, hold-and-wait, no preemption, and circular wait. Prevention, avoidance, detection, and recovery are different strategies.
- **Common interview questions and answers:**
  - **Q: What are the four Coffman conditions?** A: Mutual exclusion, hold-and-wait, no preemption, and circular wait.
  - **Q: How can consistent lock ordering help?** A: It can prevent circular wait when all participants acquire locks in the same global order.

## Virtual memory

- **Definition:** Virtual memory gives processes a virtual address space that the OS and hardware map to physical memory and, when supported, backing storage.
- **Simple explanation:** Programs use virtual addresses; the system translates them to actual memory locations and manages which pages are resident.
- **Real-world example:** A program can use a large address space without requiring all of it to be in physical RAM at once.
- **Important points:** Paging divides memory into fixed-size pages/frames. A page fault means a needed mapping is not currently available as expected and triggers OS handling; it does not always mean an error. Excessive paging can severely hurt performance.
- **Common interview questions and answers:**
  - **Q: What is a page fault?** A: An event raised when an access cannot be completed using the current page-table state, requiring OS handling; the page may be brought into memory or the access may be invalid.
  - **Q: What is a TLB?** A: A cache of recent address translations that can reduce page-table lookup overhead.
