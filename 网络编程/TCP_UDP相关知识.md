# TCP连接关闭以及半关闭

一条TCP的连接是双向的：
```
客户端——————发送数据——————>服务器
客户端<——————发送数据——————服务器
```
两边可以同时发送和接收，这叫全双工通信

1. close()
 `close()`的作用是：
```cpp
close(client_fd);
```
表示当前程序不再使用这个文件描述符。可以理解为关闭这条tcp连接的读写使用权，并且释放这个描述符。

假如服务器close之后，客户端继续读取的话，通常会发现服务器已经关闭连接。

客户端执行close:
```cpp
close(client_fd);
```
服务器的recv()之后通常会返回0。因为recv返回0表示对方已经关闭了发送方向，不会再发送新的数据。


2. shutdown() 
`shutdown()`和`close()`不同：
`shuntdown(fd,SHUT_WR)`表示：我不再发送新数据，但仍然可以接收对方的数据。这就是：半关闭。

假如服务器想要：已经发送完所有内容，之后不再发送，但是还想继续接收客户端数据。这时就可以用`shutdown(client_fd,SHUT_WR)`。

此时，服务器仍然可以recv()，但不能再正常发送数据。

`shutdown()`几个选项：
- `SHUT_RD`:关闭接收方向，recv也会返回0
- `SHUT_WR`:关闭发送方向，send可能会直接导致程序退出，因为会`errno == EPIPE`
- `SHUT_RDWR`:同时关闭接收和发送方向。

shutdown()同时关闭接收和发送方向，和close()的区别在于，shutdown()不会释放文件描述符，也就是还可以继续accept别的客户端。所以最后一般仍然要close(client_fd)



# TCP三次握手（建立连接）

TCP三次握手发生在客户端的`connect()`和服务端的`accept()`背后，由Linux内核自动完成，不需要手动发送syn、ack。

可以把他理解成打电话前的确认：
```
客户端：你能听到我么
服务端：能听到，你能听到我么
客户端：能听到
```
对应的TCP过程：
```
客户端 ——> 服务器：SYN
客户端 <—— 服务器:SYN+ACK
客户端 ——> 服务器:ACK
```


更具体的过程：

1. 第一步：客户端发送SYN。
   客户端调用:
   ```cpp
   connect()
   ```
   内核发送连接请求，服务器收到后知道：客户端可以向我发送信息。

2. 第二步：服务端发送SYN+ACK。
   服务器内核回复：我收到了你的请求，并且我也准备好了。你能收到我的回复么？

3. 第三步：客户端发送ACK。
   客户端回复：我收到了你的请求。

这时双方都确认了：客户端可以发送和接收，服务端可以发送和接收。连接建立完成。


- 为什么要有三次？
  因为假如只有两次的话，客户端并不能确认服务器的回复能否真正到达自己。ACK让服务器知道：客户端收到了我的回复，连接可以使用。


对应代码：
服务端
```
socket() ——> bind() ——> listen()——>等待客户端connect()——>内核自动完成三次握手——>accept()返回client_fd
```
listen的作用是让服务器做好准备接受连接。

accept不是亲自执行三次握手，而是从内核已经完成握手的连接队列中取出一条连接。accept只负责取出已经建立好的连接。

所以程序停在accept时，客户端执行nc -v，内核完成握手，accept才会返回新的client_fd。


# TCP四次挥手（关闭连接）
是指双方通过交换控制报文，正常结束一条TCP连接的过程。

和三次握手一样，这些报文由双方操作系统自动处理，不需要自己编写发送FIN、ACK的代码。



为什么关闭连接也需要分步骤？

因为一条TCP连接可以双向传输。客户端发完了，不代表服务器也发送完了。例如服务器请求完问题，服务器可能还在计算，准备返回答案。因此，两个发送方向可以分别结束。

1. 假设客户端先结束发送，服务器也可以先发起关闭。

- 客户端发送FIN:表示客户端以后不再发送数据了。
  
  客户端程序调用`shutdown(client_fd,SHUT_WR)`，这句话告诉操作系统：我已经发送完了，请关闭我的发送方向，但保留接收方向。

  ————>

  客户端操作系统会安排在之前排队的数据之后发送FIN，表示TCP中“我这一方发送结束”的标志。


  ————>

- 服务器回复ACK:我知道你发送完了
  
  服务器操作系统收到FIN后，自动回复确认ACK，ACK表示确认收到。

  ————>

  服务器程序读取完之前已经到达的数据后，再调用`recv(client_fd,buffer,sizeof(buffer),0)`，就会返回0（因为客户端发送了FIN，recv就不阻塞了），告诉服务器程序：客户端不会发送来新的数据了。

  ————>

  这时服务器仍然可以给客户端发送回复，客户端也可以接收。此时就是半关闭状态。

- 服务器发送FIN：我也发送完了。
  
  服务器把答案发送完，也可以调用`shutdown(client_fd,SHUT_WR)`，随后发送自己的FIN，意思是自己也不再发送数据了。客户端recv返回0。

  ————>

- 客户端回复ACK:知道了，你也发送完了

  双方都结束了发送。主动关闭的一方通常还会保留一段时间的连接，之后完成清理。




# connect()
用于让我自己写的客户端连接服务器，替代之前的nc。

之前的连接操作：
```
自己写的服务器程序<————>nc 
```

connect用于：
```
自己写的服务器程序<————>自己写的客户端程序
```
两个程序可以在同一个Ubuntu环境的两个终端里运行，不需要两台电脑。


客户端怎么发起连接？

1. 客户端同样先创建自己的socket:
```CPP
int fd = socket(AF_INET,SOCK_STREAM,0);
``` 

2. 然后准备要连接的服务器地址
```cpp
sockaddr_in server_addr{};

server_addr.sin_family = AF_INET;
server_addr.sin_port = htons(8080);
server_addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);
```
这些和前面服务器的地址一样，表示：我要连接本机127.0.0.1上的TCP8080端口。

虽然服务器和客户端都能创建一个叫server_addr的变量，但他们位于两个独立的程序中，各自保存自己的数据。

3. 接着调用connect
```cpp
   int result = connect(
    fd,
    reinterpret_cast<const sockaddr*>(&server_addr);
    sizeof(server_addr);
   );
```

参数：
- fd：客户端自己创建的socket描述符
- 地址指针：告诉系统要连接的服务器IP和端口
- sizeof(server_addr):告诉存储系统地址结构有多少字节。

客户端通常不用手动bind()，系统会自动选择客户端自己的本机地址和临时端口。

connect返回：
- 0：连接成功
- -1：连接失败，perror查看原因。

注意：客户端不会像服务端的accept那样返回新的描述符，成功后，继续使用客户端原来的fd收发数据。例如：
```cpp
send(fd...);
recv(fd...);
```
默认阻塞模式下，connect()通常会等待连接成功或着失败，在返回。握手由操作系统处理。








# TCP字节流
他解释为什么接收数据通常需要循环

假如客户端想发送两条消息：
```cpp
send(fd,"hello",5,0);
send(fd,"world",5,0);
```
即使这两次都完整发送成功，服务器也不一定刚好分两次收到。

服务器可能这样收到：
```
第一次recv：hello
第二次recv：world
```
也可能一次收到：
```
helloworld
```
或者分成：
```
第一次recv：hel
第二次recv：loworld
```
这些都是正常的。

原因是：TCP把这些内容看成连续排列的字节。他不会替我记录hello是第一条消息，world是第二条消息。

所以说，一次send不一定对应一次recv。收到数据的先后顺序仍然是helloworld，只是每次取出的长度可能不同。

重点是：TCP保留字节的先后顺序，但不保留每次send()的边界。

服务器收到helloworld时，单靠TCP不知道他原来是两条消息。“字节流”的意思就是：TCP 传递的是一串有顺序的字节，而不是一条条带分界的消息。所以说，我们一般recv()时需要循环，为了避免“一次只读到部分数据，程序就不再接收”。循环进行不断地接收，才能保证都接收到。


# 判断一条消息已经接收完整

之前的使用`shutdown(SHUT_WR)`告诉服务器：“全部发送完”。服务器一接收，recv返回0，并且发送回复。

但是如果客户端想在同一条连接里面反复发送消息，接收回复，就需要一种规则，区分每条消息在哪里结束。






# UDP
udp也使用socket，但是不是连续字节流，而是一份一份的数据报:
```
客户端sendto("hello")
服务器recvfrom()
得到一份完整的数据报"hello"
```

udp不需要tcp的连接过程：
```
upd服务器：socket————>bind————>recvfrom
udp客户端：
socket————>sendto
```
通常不需要listen、accept。

原因是udp没有tcp那种先建立连接，再通信的过程。客户端可以直接把一份数据报发送到服务器的ip和端口。

创建udp的socket时，不是`SOCK_STREAM`,而是`SOCK_DGRAM`。

1. recvfrom()
   UDP服务器的流程：
   ```
   socket()————>bind()————>recvfrom()————>sendto()
   ```

   recvfrom的作用是：接收一个UDP数据报，并告诉你这个数据来自哪个ip和端口。

   函数形式：
   ```cpp
   ssize_t recvfrom(
      int sockfd,
      void* buffer,
      size_t length,
      int flags
      sockaddr* source_addr,
      socklen_t* addrlen
   );
   ```
   参数解释：
   - sockfd：udp服务器自己的socket描述符。
   - buffer：接收数据的内存地址。
   - length：最多接受多少字节，sizeof()
   - flags：普通情况写0
   - source_addr:保存发送者地址的结构。sockaddr_in client_addr{}用来接收。
   - socklen_t* addrlen:地质结构大小，调用前先创建一个对象，用来接收大小。

  最后两个变量之所以要指针，因为系统要把信息写回我的变量

   如果返回 >0 收到一个数据报，-1接受失败。

   UDP一个重要特点是：一次sendto发送一个数据报，一次recvfrom接收一个数据报。不像tcp那样把多次发送当作一条连续字节流。



2. sendto()
   向指定的ip和端口发送一个udp数据报。
   函数形式：
   ```cpp
   ssize_t sendto(
      int sockfd,
      const void* buffer,
      size_t length,
      int flags,
      const sockaddr* dest_addr,
      socklen_t addrlen
   );
   ```

   参数含义：
   - sockfd：发送方自己的UDP socket
   - buffer：要发送的数据地址
   - length：要发送的字节数
   - flags：默认情况写0
   - dest_addr:目标端口和ip
   - addrlen:目标地址结构大小

客户端发送服务器：

```cpp
std::string message = "hello";

ssize_t n = sendto(
    client_fd,
    message.data(),
    message.size(),
    0,
    reinterpret_cast<const sockaddr*>(&server_addr),
    sizeof(server_addr)
);
```
客户端不需要connect，因为每次sendto都明确了目标地址。

udp服务器逻辑：
```
服务器收到 hello
        ↓
服务器知道发送者的 IP 和端口
        ↓
服务器把 hello 发回这个发送者
```



# TCP与UDP对比梳理：

1. 传输方式
   
   - TCP是基于字节流的连接和传输，传过来的是字节流，可能会有粘包现象出现，需要我们手动用find()、append()将数据分开，成为我们想要的数据。。

   - UDP是基于数据报的连接和传输，每次传输会传输数据报而不是字节流，以数据报为单位交给函数。他不保证数据一定到达，不保证按顺序到达，也不保证重复和丢失。需要我们手动检测和自己增加超时和重传的操作。


2. 传输流程和地址绑定
   
- tcp需要先建立连接，再传输数据。服务端先bind绑定自己的地址，listen、accept。客户端需要connect，传入服务端的地址才能进行连接。而客户端一般不需要bind自己的地址，只需要connect传入服务端的地址。二者建立了连接，就可以发送消息。
- udp不需要先建立连接，可以直接传输数据。服务端要bind自己的地址，不需要accept、listen等操作来连接。客户端也不需要bind，但是需要知道服务端的地址，就是在接收客户端发送消息的函数recvfrom()中，用一个地址结构体来接收。客户端先向服务端发送消息后，服务端为了方便后续回复，也需要客户端的地址。客户端的地址就会跟随着服务端前面接收到的信息，被装到一个服务端事先创建好的地址结构中去。然后服务端就可以根据这个地址来向客户端sendto，函数里面包含地址，就可以找到客户端。




1. 可靠性
   
  |项目|TCP|UDP|
  |:---|:---|:---|
  |数据是否保证尽量到达|是|否|
  |保证顺序|是|否|
  |是否自动重传|是|否|
  |检查数据损坏|有校验|基本校验但不负责重传|

  UDP的sendto()成功一般只是表示：
  - 本机接收了这次发送请求，但他不表示对方已经收到。
  - 如果udp也需要可靠性，就必须在程序中自己添加序列号、ack确认、超时检测、重传、排序等等。但这样实际上是在应用层重新实现一部分TCP的功能。


4. socket对比：
   - tcp服务端只用创建一个监听socket，用于bind和listen。有客户端连接的时候，accept返回的全新的通信socket文件描述符来实现不同的通信。
   - udp也是只创建一个socket，来和不同客户端通信。因为他是无连接的，只需要不同的地址结构体来接收不同客户端的地址。用同一个socket通过sendto回复不同的客户端。


因此UDP一般负责实时游戏、语音、直播等

TCP一般负责网页、登录、数据库通信等
