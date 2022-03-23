The voxel engine could be made to run headless on a server. It could pass the raw mesh data through a web socket to any client. 

The engine will have to be re-factored a bit. But all the code in the workers essentially should remain the same except how the communication between each other. Though I am not sure if I should make a whole separate server version. 

- [Understanding Worker Threads in Node.js](https://nodesource.com/blog/worker-threads-nodejs/)
- [Using Shared Array Buffer in Node.js](https://amagiacademy.com/blog/posts/2021-04-10/node-shared-array-buffer)
- [Node.JS Net](https://nodejs.org/api/net.html)
- [Node.js Package WS](https://github.com/websockets/ws)

