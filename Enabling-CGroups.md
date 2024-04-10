If there's an issue applying the resource limits when installing the application, there's a good chance that `cgroup` isn't enabled on the system.

>cgroups (abbreviated from control groups) is a [Linux kernel](https://en.wikipedia.org/wiki/Linux_kernel) feature that limits, accounts for, and isolates the [resource usage](https://en.wikipedia.org/wiki/Resource_(computer_science)) (CPU, memory, disk I/O, etc.[[1]](https://en.wikipedia.org/wiki/Cgroups#cite_note-1)) of a collection of [processes](https://en.wikipedia.org/wiki/Process_(computing)).

You would expect to see the following warning when installing the applications.
```
Income Generator Application Manager
----------------------------------------

Installing only applications supporting VPS/Hosting...

[+] Pulling 9/9
 ✔ bitping Pulled                                                                                                                                    1.0s
 ✔ peer2profit Pulled                                                                                                                                0.9s
 ✔ watchtower Pulled                                                                                                                                 1.0s
 ✔ traffmonetizer Pulled                                                                                                                             1.0s
 ✔ spide Pulled                                                                                                                                      1.0s
Total reclaimed space: 0B
[+] Building 0.0s (0/0)
[+] Running 18/18
 ✔ Container bitping                                                                                                              Started           12.5s
 ✔ Container spide                                                                                                                Started           12.0s
 ✔ Container tm                                                                                                                   Started           11.5s
 ✔ Container peer2profit                                                                                                          Started           11.3s
 ✔ Container watchtower                                                                                                           Started           13.2s
 ! traffmonetizer Your kernel does not support swap limit capabilities or the cgroup is not mounted. Memory limited without swap.                    0.0s
 ! peer2profit Your kernel does not support swap limit capabilities or the cgroup is not mounted. Memory limited without swap.                       0.0s
 ! watchtower Your kernel does not support swap limit capabilities or the cgroup is not mounted. Memory limited without swap.                        0.0s
 ! bitping Your kernel does not support swap limit capabilities or the cgroup is not mounted. Memory limited without swap.                           0.0s
 ! spide Your kernel does not support swap limit capabilities or the cgroup is not mounted. Memory limited without swap.                             0.0s
 
Press Enter to continue...
```

