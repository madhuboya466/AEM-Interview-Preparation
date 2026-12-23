# 08 · Java and JVM troubleshooting

**1. Have you analysed heap or thread dumps?**
> I haven't analysed heap or thread dumps in my project, because on AEM as a Cloud Service Adobe collects them. But I understand the process.

## JVM memory and garbage collection

**2. Explain JVM memory.**
> AEM runs on the Java Virtual Machine. Objects are stored in the heap, which is shared by all threads, while each thread has its own stack for method calls. The heap has a young generation for new objects and an old generation for long-lived ones.

**3. What is garbage collection?**
> Garbage collection removes objects that are no longer referenced. It pauses the application for short times, and long or frequent pauses make all requests slow.

**4. What is the difference between a memory leak and high memory usage?**
> If memory after garbage collection keeps rising over time, it's a memory leak. If it's high only under load and then recovers, it's memory pressure.

## OutOfMemoryError and heap dumps

**5. AEM crashed with OutOfMemoryError. What do you do?**
> An OutOfMemoryError means the JVM couldn't get memory, most often because the heap is full. I check the type of error and collect a heap dump, which can be automatic on the error or taken with `jcmd`. I analyse it in Eclipse MAT, find what holds the memory, and map it to the code. After the fix, I watch that memory after garbage collection stays stable.

**6. How do you analyse a heap dump?**
> In Eclipse MAT. The leak suspects report and the dominator tree show which objects hold the most memory, and the path to GC roots shows what keeps them alive.

**7. What are common causes of memory leaks in AEM?**
> Caches without a limit, resource resolvers or sessions that aren't closed, and large query results loaded into memory.

**8. What is retained heap?**
> The memory that would be freed if that object were removed, including everything only it keeps alive.

**9. How does this work in AEM as a Cloud Service?**
> Adobe collects the dumps. As a support engineer, I'd request them internally.

## Thread dumps

**10. What is a thread dump?**
> A thread dump shows what every thread in the JVM is doing at one moment, with its state and stack trace.

**11. How do you use thread dumps to find a slow request?**
> I take several dumps about 5 to 10 seconds apart, with `jcmd <pid> Thread.print` or `jstack`, and see which threads stay on the same line. In AEM, request threads are named with the URL, so I can see which page is slow and which code line it's stuck in.

**12. Explain thread states.**
> RUNNABLE is working, BLOCKED is waiting for a lock, and WAITING and TIMED_WAITING are waiting for another thread or a timeout. Many BLOCKED threads point to lock contention.

**13. What is a deadlock?**
> Two threads each hold a lock the other needs, so both wait forever. The JVM prints deadlocks at the end of a thread dump.

## Slow AEM and high CPU

**14. AEM is slow. How do you investigate?**
> I first check whether it's all pages or only some, and since when. I check the cache, because a low hit rate sends too much traffic to Publish. Then the request log for slow URLs, the error log for slow queries without indexes, and the GC log for long pauses. During the slowness I take thread dumps to see where request threads are waiting.

**15. How do you find the cause of high CPU?**
> I use `top -H` to find the busy thread, convert its ID to hex, and match it in the thread dump.

**16. Tell me about a performance issue you solved.**
> A page with too many containers was too slow to render and gave a 503. I re-authored it with fewer containers, and we gave authors guidance to keep pages light.

## Linux commands

**17. Which Linux commands do you use for AEM?**
> I find the AEM process with `ps -ef | grep java`. For CPU and memory I use `top`, `top -H -p <pid>` for threads, and `free -m`. For disk I use `df -h` and `du -sh`. For logs I use `tail -f` and `grep` on error.log and request.log. For network I use `curl -v`, `nc -zv` and `dig`.

**18. The disk might be full. Which command?**
> `df -h` to see free space, and `du -sh *` to find what's using it. A full disk can stop AEM.

**19. How do you check if a port is reachable?**
> `nc -zv host port`, for example to check if AEM can reach the SMTP server on port 587.

**20. How do you take a thread dump or heap dump?**
> `jcmd <pid> Thread.print` for a thread dump, and `jcmd <pid> GC.heap_dump file.hprof` for a heap dump.
