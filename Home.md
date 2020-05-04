Welcome to the netty-websocket-proxy wiki!


### Configuration file explanation

  **config-example-server.json**

`{

  "server": "0.0.0.0",//Refers to the server itself

  "port_password": {

    "80": "889900"   //server port and password

  }

}`

  **config-example-client.json**
`{

  "server": "127.0.0.1",//server address

  "port_password": {

    "80": "889900"     //same as server port and password

  },

  "local_address": "0.0.0.0",//Refers to the client itself

  "local_port": 18080        //client socks5 server port

}`
### Data flow
![](https://img-blog.csdnimg.cn/20200504230005525.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzMyNDQ1MDE1,size_16,color_FFFFFF,t_70)
[https://img-blog.csdnimg.cn/20200504230005525.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzMyNDQ1MDE1,size_16,color_FFFFFF,t_70](https://img-blog.csdnimg.cn/20200504230005525.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzMyNDQ1MDE1,size_16,color_FFFFFF,t_70)







