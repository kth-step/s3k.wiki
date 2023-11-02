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

# Slice Capabilities

To facilitate resource management, we introduce _slice capabilities._ A
slice capability grants control over a continuous span of a certain resources
such as memory (memory slice), IPC channels (channel slice), processes (monitor
slice), and time (time slice). A slice is partitioned into two continous
segments: allocated, consisting of resources management rights allocated to
child capabilities; and the free segment, unallocated resources for which we
can utilize directly accessing resources or for deriving new capabilities.

[Insert Image]

Our rules for deriving and revoking slice capabilities maintain these key
invariants: child slices are disjoint, children are contained within the
parent's allocated segment, and free segments of all slices do not overlap.
This ensures that each slice capability provides exclusive access to resources
within its free segment, respecting parent slices, and allows the parent to
reclaim delegated resources.
