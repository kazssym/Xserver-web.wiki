# How it would work

Because a web browser cannot create a server socket, an agent process on the web server would be used to listen for client connections.
The client connections would then be multiplexed on a WebSocket connection to communicate with the web browser.
