# Tutorial

Rybu programs have two parts: state machines called __servers__, and
sequential __processes__ acting on them. Use servers to model things such as
buffers or semaphores.

A server consists of __state variables__ and __actions__. Actions are messages
sent by the processes. When such a message arrives, a server changes its
state variables and generates a reply.

A good example of server is a binary semaphore:

    server semaphore {
      var state : {up, down};

The variable `state` can hold one of two values: `:up` or `:down`.

The first operation we want to do is `v`. It raises the semaphore
unconditionally:

      { v } -> { state = :up }

Every action must generate a reply to return control to the calling process.
When not specified, the default reply is `ok`. So the above statement is
equivalent to:

      { v } -> { ok; state = :up }

Note: don't get used to the reply syntax, as it's likely to be changed.

The operation `p` behaves differently: it must lower the semaphore only if it's
raised, and wait otherwise:

      { p | state = :up } -> { state = :down }

The part after `|` is the **condition** of the action. When a message comes and
the server's state doesn't match any of the conditions, the calling process just
blocks.

    }

That's all we need for modelling a binary semaphore.


Note that we have in fact defined a server __type__. To actually use our
semaphore, we need to declare an __instance__ at global scope:

    var sem = semaphore() { state = :up };

The motivation is not to repeat yourself when you have more than one semaphore
in your program (very likely!).

Now we're ready to do the second part of the program - processes.

    process ping() {
      loop { sem.p(); }
    }

    process pong() {
      loop { sem.v(); }
    }

The `loop` statement is like a `while(1)` in C: it executes its body forever.
The `ping` process sends a message `p` to semaphore `sem`. As seen from the
definition of `p`, it can only succeeed when the state is `:up`, so in some
cases it ends up waiting for `pong` to do a `v` operation.

Try removing the `pong` process to see a deadlock.
