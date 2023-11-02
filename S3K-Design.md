# Overview 
S3K has a static amount of mono-threaded processes with associated with
a table of capabilities. The capabilities includes access to memory, IPC,
process monitoring, and finally, time slices.

# Capabilities
## What is a Capability

## Synchronization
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

## Slice Capabilities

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

# Memory Management and Protection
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

# Time Management

# Inter-Process Communication
The kernel has a static number of IPC channels managed using the \emph{channel
slice capability}. From the channel slice capabilities, we can derive and
revoke channel slices and \emph{socket capabilities}. A socket capability
represents an endpoint of an IPC channel, and we distinguish between two types
of socket capabilities: the \emph{server socket}, used by the receiver or
server of an IPC channel, and the \emph{client socket}, used by the senders or
clients of an IPC channel. From a channel slice we can derive the server
socket\footnote{Server sockets are included in the allocated segment of a
channel slice as they manage client sockets. Thus only one server socket can be
create per IPC channel.}, and a server socket we can derive (and revoke) client
sockets. Note that for each channel, we have at most one server socket, but can
have multiple client sockets.

When deriving a server socket, the channel is associated with a mode related to
the yield policy of the channel (see \S\ref{sec:design:time}), and
permissions are assigned that dictate what the server and clients can transmit
through the channel, for example capabilities or data.

There are three system calls associated with the socket capabilities:
\texttt{send}, \texttt{receive}, and \texttt{sendReceive}. Clients can only use
the \texttt{send} and \texttt{sendReceive} system calls. The \texttt{send}
system call is employed for the straightforward task of sending a capability
along with data. On the other hand, \texttt{sendReceive} combines sending a
message with atomically waiting for a reply.

Servers utilize the \texttt{receive} to wait for incoming client messages, and
use the \texttt{send} to reply to the \emph{latest client}\footnote{Though
multiple clients may wait on a channel, only the latest client can receive a
reply.} from which it received a message. In cases where servers need to send
replies and then wait for messages atomically, they employ the
\texttt{sendReceive} system call.

# Process Monitoring
For system setup and management, S3K provides the _monitor slice_
capability. This capability grants a process the right execute various critical
functions, including suspending/resuming another process, granting and taking
capabilities, donating execution time, and setting the registers of another
process.

Additionally, from a monitor slice, we can derive new monitor slices. This
allows us to delegate process monitoring rights to other processes. This
capability can be leveraged to facilitate the creation of one process monitor
for per subsystems or establish a hierarchy of process monitors.
