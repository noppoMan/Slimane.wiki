```swift
import WS
import Slimane

let app = Slimane()

let wsServer = WebSocketServer { socket, request in
    socket.onText { text in
        socket.send("PONG")
    }
}

app.use(wsServer)

try! app.listen()