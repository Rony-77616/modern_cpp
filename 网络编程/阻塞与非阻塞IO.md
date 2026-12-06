# 什么是阻塞与非阻塞IO
我们前面学习的tcp、udp是阻塞模式。如果客户端暂时没有发送数据，程序会在recvfrom或者recv停留等待。当收到了数据之后，才继续。

这适合只有一个socket的简单程序，但如果一个线程要同时管理很多socket，就不方便，因为他可能一直卡在某一个socket上面。

而非阻塞的行为模式是：
```
recvfrom ————>没有数据 ————>立即返回-1————>继续执行其他代码
```

Linux中通常用`fcntl()`设置。头文件`#include<fcntl>`，先读取原来的状态：
```cpp
int flags = fcntl(fd,F_GETFL,0);
```
他是一个根据命令操作文件描述符的函数。

在设置socket非阻塞时，要调用两次。这一次是在读取当前的标志。

参数：
- fd：要修改的文件描述符
- F_GETFL:读取当前文件状态
- 0：这个命令不需要额外参数，使用F_GETFL命令时没有实际作用，也可以直接省略不写。
- 返回值flags：成功返回当前标志的整数值，失败返回-1。他在内部实际上是用int的二进制位来记录这个socket的状态标志，显化成为了一个int

若读取失败：
```cpp
if(flags == -1){
    perror("fcntl F_GETFL");
}
```
意思是如果第一次调用fcntl读取状态失败，就输出原因。

第二次调用：把新的标志写回去

加上非阻塞标志：
```cpp
if(fcntl(fd,F_SETFL,flags | O_NONBLOCK) == -1){
    perror("fcntl F_SETFL")
}
```
参数：
- fd：要修改的socket文件描述符。
- F_SETFL:一个命令，意思是把新的状态标志写入文件描述符。
- flags | O_ONONBLOCK:是要写入的新标志。
    其中flags是原本读取出来的原有标志，O_NONBLOCK是表示非阻塞的标志，中间|是按位或操作。作用是保留原来的标志，额外打开O_NONBLOCK这一项。
- 返回值：0设置成功，-1设置失败。

这里不能直接写
```cpp
fcntl(fd,F_SETFL,O_NONBLOCK);
```
因为这样可能把原来已经有的其他标志覆盖掉。

`flags | O_NONBLOCK`表示保留原来的设置，再增加非阻塞设置。


非阻塞模式下，不能让循环while(1),因为没有数据的时候，他会不断返回-1，程序会一直占用cpu，这叫忙等。可以设置一个定时装置，或者用其他的epoll不会一直忙等。

总的设置流程
```cpp
int flags = fcntl(fd,F_GETFL,0);

if(flags == -1){
    std::perror("fcntl F_GETFL");
    close(fd);
    return 1;
}

if(fcntl(fd,F_SETFL , flags | O_NONBLOCK) == -1){
    perror("fcntl F_SETFL");
    close(fd);
    return 1;
}
```

设置完了之后，若此时没有消息发送，recvfrom和recv都会返回-1，返回了-1之后还要继续检查。如果errno是EAGAIN，表示现在暂时不能完成。EWOULDBLOCK,表示如果阻塞模式，原本会等待，现在设置成了非阻塞，所以直接返回。因此在n == -1的情况下，还要判断：
```cpp
if(n == -1){
    if(errno ==EAGAIN || errno == EWOULDBLOCK){
        ......
    }
}
```

意思是，如果失败原因是当前没有数据，不要把他当作严重错误，稍后再试。


所以整个关系是：fcntl读取原本标志，再在原本标志上增加非阻塞标志，写回socket。之后如果recv没有数据，立即返回-1，errno是EAHGAIN||EWOULDBLOCK就稍后再试。


标题的I/O含义：

I/O本意是输入输出，在网络编程中，I/O就是程序和socket之间读写数据，例如recv，recvfrom，send，sendto，accept。

所以阻塞与非阻塞I/O的含义：一次IO操作暂时不能完成时，程序是等待，还是立即返回。