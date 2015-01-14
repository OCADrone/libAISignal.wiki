Welcome to the libAISignal wiki!

## What is libAISignal ?
The `libAISignal` is a C++ 11 library designed to share *signals* across process, locally or over the network.
Signal sharing means that a **sending** process can notify **listening** process something.

## D-Bus
`libAISignal` **is not** desgined to be a replacement for D-Bus. This AISignal is currently developed to be a lightweight IPC system for [OCADrone](ocadrone.com). Used with the [`libAIRegistry`](https://github.com/OCADrone/libAIRegistry/wiki), it can also be used to call methods and store result, in a similar way than D-Bus. But this ins't its primary goal.
 
### Signal
A signal is composed by a data (currently stored as `std::string`), a channel (see bellow) and optionally an emitter name.
*Tip: to store other fundamental types than string in a signal, cast types using std casts or by using `KUtils` from [libKNM-based](http://github.com/jpclipffel/libKNM) cast methods.*

### Channels
Signals are send on channels. Like other [libKNM-based](http://github.com/jpclipffel/libKNM) tools, channels are stored in a tree structure:
* `.` is channels root node
* `.test` is a channel named `test` available at root node (`.`)
* `.system.user.auth` is a channel named `auth` available at path `.system.user.auth`
* `.test` and `.test.other` are two valid channels ( [KTree](https://github.com/jpclipffel/libKNM/wiki/KTree) /  [KNode](https://github.com/jpclipffel/libKNM/wiki/KNode) differentiate objets using their types)

## Process
The library provide objects to handle a `server`, which is a class interacting a a **single** client. You can either start server objects (since they inherit from [KThread](https://github.com/jpclipffel/libKNM/wiki/KThread)) or by using you own system (like `select`, take a look at `KSocket::pool` class from libKNM).
Client-side object is named `client` an can send and receive signals. Receiving signals is done in a separate thread. You can adjust client signals stack size, access signals in FIFO or LIFO, and subscribe to channels to receive signals. See page client's page to learn how to use this class.