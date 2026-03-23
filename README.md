# Quantum Vault Deadlock Lab

**Name:** Bun Hunheng  
**Student ID:** g11-bun-hunheng  
**Date:** 2026-03-23  

---

## Observation Checkpoint 1 — Virtual Drives Mounted

![Checkpoint 1a](image1.png)

![Checkpoint 1b](image2.png)

The output shows that both virtual disk images vault_alpha.img and 
vault_beta.img are successfully attached as loopback devices and 
mounted at /media/g11-bun-hunheng/. This proves that Linux is 
treating the .img files as real physical drives.


## Observation Checkpoint 3 — Distributed Deadlock (Multiplayer)

![Checkpoint 3](image4.png)

Both players ran their scripts at the same time and both terminals 
froze completely. This simulates a distributed denial of service 
because two separate user accounts locked each other out, preventing 
either system from continuing.

---

## Observation Checkpoint 4 — Resource Ordering Fix

![Checkpoint 4](image5.png)

By enforcing a global rule that Alpha lock must always be acquired 
before Beta lock, the Circular Wait condition is broken. Player A 
acquires Alpha then Beta and finishes safely, while Player B waits 
in queue and then proceeds automatically without any deadlock.

---

## Observation Checkpoint 5 — Timeout Recovery

![Checkpoint 5](image6.png)

sync_timeout waited 5 seconds for the Alpha lock while sync_up was 
holding it, then aborted cleanly instead of freezing forever. This 
timeout strategy is useful for server health because it prevents 
processes from hanging indefinitely and frees system resources 
automatically.

---

## Observation Checkpoint 6 — Safe Teardown

![Checkpoint 6](image7.png)

The teardown script successfully unmounted both virtual drives and 
detached the loopback devices from the kernel. Proper teardown is 
critical because it prevents file system corruption and frees kernel 
loop devices for other users on the shared server.
