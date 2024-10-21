# S3K Inter-Process Communication

| Num | syscall | server? | yield? | Alias |
| --- | --- | --- | --- | --- |
| 1 | send | Y | Y | [Reply (Yield)](#reply-yield) |
| 2 | send | Y | N | [Reply](#reply) |
| 3 | send | N | Y | [Send (Yield)](#send-yield) |
| 4 | send | N | N | [Send](#send) |
| 5 | recv | Y | Y | [Recv (Yield)](#recv-yield) |
| 6 | recv | Y | N | [Recv](#recv) |
| 7 | recv | N | Y | N/A |
| 8 | recv | N | N | N/A |
| 9 | sendrecv | Y | Y | [ReplyRecv (Yield)](#replyrecv-yield) |
| 10 | sendrecv | Y | N | [ReplyRecv](#replyrecv) |
| 11 | sendrecv | N | Y | [Call (Yield)](#call-yield) |
| 12 | sendrecv | N | N | [Call](#call) |

## Reply (Yield)

## Reply

## Send (Yield)

## Send

## Recv (Yield)

## Recv

## ReplyRecv (Yield)

## ReplyRecv

## Call (Yield)

## Call
