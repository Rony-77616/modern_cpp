# 什么是网络编程
网络编程就是：让一个程序通过网络，和另一台电脑上的程序交换数据。

比如我用浏览器打开网页：
```
浏览器程序 <—— 网络 ——> 网站服务器程序。
```
浏览器先把请求发给服务器，服务器返回网页内容。这个过程就是网络编程的实际应用

1. 网络是什么？
网络就是让多台设备能够相互传递数据的连接，设备可以是电脑、手机、服务器、路由器等等，数据可以是文字、图片、视频或者程序之间交换的指令。

2. 程序之间怎么找到对方？
需要两个信息，分别是：ip地址和端口号

- ip地址可以理解为电脑的地址，例如：
```
192.168.1.20
```
    他可以回答：数据要送到哪台电脑。

- 端口号可以理解成电脑上的门牌号或者房间号，例如：
```
8080
```
    它可以回答：到达这台电脑后，要交给哪个程序。因为一个电脑可以同时运行很多个程序。


3. 客户端和服务器是什么？

客户端是发起请求的一方。例如：浏览器、手机app、聊天客户端

服务器是等待请求、处理请求的一方。例如：网站服务器、文件服务器、聊天服务器。

典型过程是：服务器处于等待连接状态，客户端发起连接请求，服务器收到请求，处理数据，服务器返回结果，客户端接收到结果

服务器通常需要一直运行，等待客户端连接；客户端一般由用户操作后发起请求。


4. 协议是什么？
协议就是双方提前约定好的通信规则。

例如双方要约定：
- 数据怎么开始
- 数据到哪里结束
- 每个字段代表什么
- 出错时怎么办
- 谁先发送、谁后发送

如果客户端和服务器使用不同规则，即使网络通信连接成功，也无法 正确理解对方的数据。和人说话的语言类似。

5. 数据为什么要分成小块
程序发送的数据可能很大，网络通信通常会把他分成许多小块传输，这些小块可以叫数据包。接收方再把他们处理成需要的内容。

这里就会有两个问题：
- 数据包可能被拆开
- 多条消息可能连在一起

后面会具体学习


6. TCP和UDP是什么？
TCP和UDP都是通信协议，也就是程序之间传输数据时可以采用的不同规则。

TCP可以理解成：
先建立连接，双方确认能够通信，按顺序传输数据。尽量保证数据到达，出错时可以重新传

UDP可以理解成：
不需要先建立连接，直接发送，可能丢失，可能乱序，速度快，额外开销小。

所以二者的区别使得其用途不同 ：
- TCP：可靠、有顺序，适合网页、文件、登录等 。
- UDP: 简单、快速，适合直播、游戏、DNS等。




# socket

1. socket介绍和用法
socket可以理解为：程序和网络之间的一个通信入口。

之前的文件描述符：
```cpp
int fd = open("data.txt");
```
open()返回的一个文件描述符，程序通过他读写文件。

网络中的socket也类似：
```cpp
int fd = socket(...);
```
socket()返回一个文件描述符，程序通过它读写网络数据。

区别是：普通文件描述符连接文件，socket文件描述符连接网络通信端点，而一个网络通信端点由这些信息确定：
- IP地址
- 端口
- 通信协议
  

所以，创建socket的函数形式是：
```cpp
int socket(int domain,int type,int protocol);
```
参数含义：
- domain：地址类型
  - AF_INET：使用IPv4
  - AF_INET6:使用IPv6
- type：通信方式
  - SOCK_STREAM:字节流，通常用于TCP
  - SOCK_DGRAM:数据报，通常用于UDP
- protocol：具体协议，通常写0，让系统根据前面的参数选择默认协议。

例如：
```cpp
int fd = socket(AF_INET,SOCK_STREAM,0);
```
创建一个使用IPv4，采用tcp风格通信的socket。

如果成功，返回一个非负文件描述符；失败返回-1，原因可以通过errno或者perror查看。

2. 服务器基本流程
  
服务器的基本流程：
```
socket()——>bind()——>listen()——>accept()——>send()/recv()
```
他们的作用分别是：
- socket():创建网络通信入口
- bind()：给这个socket绑定本机ip和端口
- listen():让TCP socket进入等待连接状态
- accept()：接收一个客户链接
- send()\recv()：和这个客户交换数据

其中，重点区分listen和accept。
- listen是监听，调用一次listen()，就是把服务端socket设置为监听状态，以后反复调用accept()接收多个客户端。

- accept()是接收客户端，不会返回原来的服务端的fd，而是创建一个新的文件描述符。这个文件描述符是服务端用于和某一个客户端通信的“已连接socket”的文件描述符。指向Linux内核管理的socket资源。假设连接后返回4，原本这个socket的文件描述符也没变化，新返回的是用于：程序把4交给发送、接收函数，系统就知道是在操作与客户端1的连接。accept失败返回-1。


3. 客户端的流程

客户端的基本流程是：
```
创建socket()——>connect()——>send()/recv()
```
作用：
- connect():主动请求连接服务器。 UDP通常没有TCP的listen()和accept()，因为UDP不需要先建立一条TCP连接。

4. close(fd)
  close(fd)做两件事：
  - 关闭当前进程中的这个文件描述符
  - 释放它对应的socke资源。
但要是想控制tcp的半关闭状态，使用shutdown()

# bind
我们已经知道：
```cpp
int fd = socket(AF_INET,SOCK_STREAM,0);
```
创建了一个socket后，我们还没有指定他的：

- 服务器使用哪个本机IP
- 服务器使用哪个端口。

bind()就是把socket和本机地址、端口绑定起来。

bind()函数形式是：
```cpp
int bind(int sockfd,
        const struct sockaddr* addr,
        socklen_t addrlen);
```

这三个参数分别是：
- sockfd：socket()返回的文件描述符
- addr：本机地址和端口，端口用来区分网络连接到同一个计算机上的不同程序
- addrlen：地址结构大小
- 
返回值：
0：成功
-1：失败


我们先看流程
```
socket() ——> 准备sockaddr_in ——> 填写IPv4、端口、本机ip ——> bind() ——> close()
```

绑定代码：
```cpp
int fd = socket(AF_INET,SOCK_STREAM,0);
if(fd == -1){
  perror("socket");
  return 1；
}

sockaddr_in server_addr{};

server_addr.sin_family = AF_INET;
server_Addr.sin_port = htons(8080);
server_Addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);

int result = bind(fd,
                  reinterpret_cast<const sockaddr*>(&server_addr),
                  sizeof(server_addr));

if(result==-1){
  std::perror("bind");
  close(fd);
  return 1;
}

close(fd);  
return 0;
```


这段代码涉及到的陌生类型比较多，我们一句一句看：
- `sockaddr_in server_addr{};`:
  创建一个IPv4地址结构。

  它里面有三个重要字段：
  ```cpp
  server_addr.sin_family
  server_addr.sin_port
  server_addr.sin_addr
  ```

- `server_addr.sin_family = AF_INET;`:
  设置地址类型，AF_INET表示使用IPv4

- `server_addr.sin_port = htons(8080);`:
  设置端口，这里的8080是端口号。
  
  htons()的作用是把普通整数转换成网络规定的字节顺序。网络设备之间必须使用统一的数字排列方式，因此端口号通常要经过htons()。


- `server_addr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);`:
  设置IP。INADDR_LOOPBACK表示本机回环地址，绑定这个地址后，只有当前电脑上的程序可以连接它。

  若是INADDR_ANY，就表示接收发送到本机任意IPv4网卡地址的连接。

- `bind(fd,reniterpret_cast<const sockaddr*>(&server_addr),sizeof(server_addr));`:
  三个参数分别是：fd，表示要绑定的socket文件描述符。
  reinterpret_cast<const sockaddr*>(&server_addr)，
  表示地址结构的地址。bind()使用通用的sockaddr* 类型，而IPv4使用更具体的sockaddr_in*类型，所以这里需要转换指针类型。
  sizeof(server_addr)，告诉系统这个地址的大小。


注意：这里面的新类型：
- sockaddr_in:是专门保存IPv4地址信息的结构体
- sockaddr:是Linux socket API使用的通用地址结构。因为socket不止支持IPv4，还支持IPv6，Unix本地域socket或者其他地址类型。所以bind()不直接规定必须传sockaddr_in*,而是使用通用形式。
- reinterpret_cast<const sockaddr*>(&server_addr):
  把sockaddr_in对象server_addr的地址进行强制类型转换，转换为sockaddr*类型，再传给bind




# listen
listen()在bind()成功之后。

bind()是告诉系统这个系统使用本机的某个IP和端口。

而listen()是告诉系统这个TCP socket现在要作为服务器入口，等待客户端连接。

函数形式：
```cpp
int listen(int sockfd,int backlog);
```
参数解释：
- sockfd：就是之前创建并完成bind的socket的文件描述符。
- backlog：表示已经到达、但还没有被accept()取走的连接，可以在等待队列中排多少个。假如：listen(fd,5):可以理解为，允许最多大约5个连接在等待accept()。注意，他不是服务器最多只能连接5个服务端，而是最多五个等待。因为假如一个连接被accept取走后，就不再占用这个等待队列的位置。
- listen成功返回0，失败返回-1。

listen常见失败原因：
- socket没有事先bind
- socket不是TCP类型
- 文件描述符无效
- 端口或地址设置有问题

注意：
- listen()通常不会等待客户端。他执行成功后就立马返回，相当于打开了socket的开关。会等待客户端连接的是accept，若没有客户端连接，程序通常阻塞在accept()。
- listen只适用于TCP类型的socket()。



# accept
作用是：从监听socket的等待队列中取出一个客户端连接，并返回一个新的连接描述符。

accept的形式是：
```cpp
int accept(
  int sockfd,
  struct sockaddr* addr,
  socklen_t* addrlen
);
```

参数：
- sockfd：传入的监听的socket描述符，也就是调用了listen的那个文件描述符。
- sockaddr* addr:用于接收客户端地址
- socklen_t* addrlen:用于记录地址结构的大小，记录的是客户端的地址结构大小，因为accept不仅要知道地址结构有多大，还有可能修改它。
  
- 返回值：返回非负数，表示成功。返回-1，表示失败。
  
  假如socket的fd为3，accept返回4，就表示：
  - 3：用于监听socket，继续等待其他客户端
  - 4：和当前这个客户端通信
  - 也就是说，accept返回的文件描述符控制的是“监听服务端与某个已连接客户之间的那条连接”这个socket资源。




# recv()
accept()之后会获得int client_fd,用于控制服务器和某一个客户端之间的连接。因此，接收客户端数据时，要使用client_fd。

```cpp
char buffer[1024];
ssize_t n = recv(
  client fd,
  buffer,
  sizeof(buffer),
  0
);
```

参数解释：
- client fd：和客户端连接的描述符
- buffer：用来存放接收数据的内存。
- sizeof(buffer):最多接收多少字节
- 0：暂时使用默认方式
- recv()返回值：大于0，实际接收到的字节数。等于0，客户端正常关闭了连接。-1，接收失败


默认情况下，如果客户端还没有发送数据，recv()会阻塞。存到buffer里面的字符串不会自动加上'\0',所以要输出的话，就要：
```cpp
std::cout.write(buffer,n);
std::cout << std::endl;
```










# send()
他和recv()相反。
recv()从客户端接收数据
send()向客户端发送数据

send()的形式是：
```cpp
sszie_t send(
  int sockfd,
  const void* buffer,
  size_t length,
  int flags
);
```

参数含义:
- sockfd：已连接的客户端描述符，也就是那个accept返回的client_fd
- buffer：要发送的数据
- length：发送多少字节
- flags：暂时写0
- 返回值：正数，实际发送的字节数，-1发送失败




















# recv()和send()参数细节
1. recv():
   - 第一个参数：写连接通道的那个文件描述符`client_fd`,表示我们要从这个通道接收信息。
   - 第二个参数：写我们创建好的、用于接收数据的那段可写入内存的首地址。要注意区分：如果是普通数组作为接收容器的话，首地址就可以写那个容器名称。但是假如是vector类型的话，由于它内部不是单单只用来写入我们接收的数据，还有一些其他的接口，所以我们要写的实际是它内部数据的地址，而不是容器对象本身的地址，因此要用`.data()`。而且，recv()不会自动创建或扩大容器，必须提前创建好空间。也就是普通数组[]和vector都要提前创建好空间。
   - 第三个参数:告诉recv最多可以写入多少字节。而真正写入多少，要看返回值`ssize_t`（真正写入和我们规定最多的写入字节往往不一样，可能实际的很少，而规定的很大，因为发送的很少，或者反之）。这个返回值可以和后面输出收到内容的时候使用。因为我们后面输出要用`cout.write()`,后面第二个参数是写我们要输出多少个字节，就可以用这个返回值，如果直接写数组大小的话，可能会输出很多空内容。




2. send()：
   - 第一个参数：写连接客户端的那个通道的文件描述符，也就是`client_fd`，表示我们要发送的内容是发往客户端。
   - 第二个参数：写我们提前准备的好的要发送信息的容器地址，规则和上面recv()一样。
   - 第三个参数:写我们希望要发送多少字节，可能用sizeof（普通固定数组）或者.size(vector、string)，因为vector的.size表述真正存在的元素数量。假如我们不希望把普通字符串数组结尾的'\0'也发送过去，就sizeof-1，而vector或者string的size不会自动把'\0'算进去（当\0不是char的vector的元素的时候），所以用size的时候就不用-1。或者假如我们要转发recv收到的信息，就用recv返回的n即可。


假如recv用普通数组，就sizeof，用vector，就要提前初始化分配大小`vector<char> v(1024)`,然后.size()。

如果send，用普通数组，就是sizeof-1，vector就是.size()。




   

