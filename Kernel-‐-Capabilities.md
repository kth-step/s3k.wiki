# What is a Capability

# Synchronization
To enhance determinism and simplify kernel design, we introduce asynchrony
between a process's resource access and capability grants. Consider a scenario
where process A is initially granted access to memory region M when
scheduled. However, during its execution, parallel process B revokes A's
access to M. To prevent A from accessing M post-revocation, we'd need to
interrupt A via hardware to clear its permissions to M. This is a complex
task to implement, which has high-overhead, and introduces non-deterministic
behavior in process A. To avoid these problems, we establish explicit
_synchronization points_.

Synchronization points are defined moments during the execution of a running
process when its allocated memory and execution time resources are synchronized
with the capability system. In S3K, synchronization points occur when a
process enters a running state, explicitly calls `sync` or
`sync_mem`, or performs in IPC or process monitoring calls. The
`sync` and `sync_mem` are system calls designed specifically for
process synchronization. The former synchronizes both execution time and memory
rights, while the latter focuses solely on memory rights.

It is important to note that a process always synchronizes at the end of its
allocated time slice, with no postponement possible. This ensures that, in the
example mentioned earlier, process $B$ can rely on the fact that process A
will synchronize after a predetermined amount of time and thus lose access to
memory region M.
