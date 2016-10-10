We have `Process.qwork` to run blocking functions in a separated thread.

It allows potentially any third-party libraries to be used with the event-loop paradigm.

```swift
let onThread = { ctx in
    do
        ctx.storage["result"] = try blokingOperation()
    } catch {
        ctx.storage["error"] = error
    }
}

let onFinish = { ctx in
    if let error = ctx.storage["error"] as? Error {
        print(error)
        return
    }

    print(ctx.storage["result"])
}

Process.qwork(onThread: onThread, onFinish: onFinish)
```