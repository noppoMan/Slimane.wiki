We have [Thrush](https://github.com/noppoMan/Thrush) to use Promise apis in the app to make beautiful asynchronous flow.
Thrush has similar apis to the [ES promise](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise).
For more detail, visit https://github.com/noppoMan/Thrush

Here is a replacement codes of the [Working with blocking functions](#working-with-blocking-functions) section with `Promise`

```swift
import Thrush

extension DB {
    func execute(sql: String) -> Promise<FooResult> {
        return Promise<FooResult> { resolve, reject in
            let onThread = { ctx in
                do
                    ctx.storage["result"] = try blockingSqlQuery(sql)
                } catch {
                    ctx.storage["error"] = error
                }
            }

            let onFinish = { ctx in
                if let error = ctx.storage["error"] as? Error {
                    reject(error)
                    return
                }

                resolve(ctx.storage["result"] as! FooResult)
            }

            Process.qwork(onThread: onThread, onFinish: onFinish)
        }
    }
}

let db = DB(host: "localhost")

db.execute("insert into users (id, name) values (1, 'jack')").then {
    print($0)
}
.`catch` {
    print($0)
}
.finally {
    print("Done")
}
```