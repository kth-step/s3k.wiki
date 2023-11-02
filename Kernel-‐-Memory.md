The kernel, tailored for resource-constrained real-time applications, relies on
RISC-V's PMP for memory protection. It leverages two types of capabilities:
_memory slices_ for managing access to physical memory regions and
_PMP frames_ for interaction with the PMP unit, and accessing memory.
Memory slices can derive and revoke slices or PMP frames. Once a PMP frame has
been derived from a memory slice, the memory slice is _locked_. When the
memory slice is locked, we can not derive new memory slices, but we can derive
PMP frames (PMP frames do not grant resource management rights so they
are not included in the allocated segment of a slice capability). The lock
prevents us from deriving new memory slices overlapping PMP frames while
allowing us to create shared memory via overlapping PMP frames.
