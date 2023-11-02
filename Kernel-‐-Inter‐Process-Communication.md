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
