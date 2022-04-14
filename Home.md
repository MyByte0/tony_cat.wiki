# **系统**
 
linux 惊群效应

accept

epoll\_wait

pthread\_cond\_wait

nginx通过跨进程锁，同时只有一个进行epoll\_wait

一个线程listen，多个worker线程。新连接进来时，listen的线程唤醒 worker，worker被唤醒尝试获取ngx\_use\_accept\_mutex，拿到锁则去accept fd。 
  
linux通信 
socket  

共享内存  

管道  

信号量  

unix域  

netlink   
  

linux内核概述

system\_call 0x80 :call sys\_call\_table %eax 调用号

linux0.1 初版实现了 系统调用，移植gcc，编译可执行程序

问题查找 dmesg 系统日志，官方bugzilla bug

内核模块进程管理 task\_struct

文件管理

内存管理

设备驱动

网络 tcp.c, tcp\_input.c, tcp\_output.c

字符设备，块设备

Linux一切皆为文件 struct file\_operations

printk函数，输出到dmsg里

inmod rmmod 命令

kmalloc 分配内存物理地址连续，一般用于分配相对小块的内存

vmalloc 虚拟地址连续，但物理地址不一定连续，一般会在物理地址高端位内存

copy\_to\_user/copy\_from\_user 用户空间和内核空间之间的拷贝，带安全性检查

共享内存

1.mmap MAP\_ANON

2.shm

相关C++的GC内存管理库：BoehmGC

用户态文件系统

linux fuse，使用libfuse开发工具 /dev/fuse

可以作filter

struct fuseoperations 操作

struct stat文件属性

分布式文件系统 gfs/hdfs/tfs/fastdfs

操作系统 vfs

存储 ext3/ext4/fat32/ntfs  


Linux常见命令

上传下载 scp src desc

字符查找 grep -c显示行数 -i忽略大小写 -n显示行数

-v反向选择 -r递归 -Cn显示匹配的前后n行

文件显示 ls -t最近时间 -l显示详细条目 -h可读性显示MB,GB

-n带id和gid

统计内容 wc -l行数 -c byte数 -w字数

负载统计 uptime 显示 时间，系统运行时间，用户数，近1，5，15分钟负载

负载值是表示平均运行队列均值

win/unix换行符转换 dos2unix/unix2dos

字符替换 sed sed &#39;s/原字符串/新字符串/g&#39; g表示全局替换

定时任务 crontab

进程资源 pidstat RES是实际使用的内存，VIRT虚拟内存申请大小，SHR共享内存

内存状况 free buff/cache生产者消费者中的缓冲区，IO/memory写/读缓冲

文件占用 lsof -i:port端口占用 -p pid进程打开的文件 filename 打开文件的进程

处理器情况 vmstat,mpstat

磁盘状况 iostat df -h

目录大小 du

交换区情况 swapon

网卡控制 ifconfig up/down/ip

联通性测试 ping,telnet,mtr

网络工具 nc netcat工具，作TCP/UDP传输。-l port 开启TCP端口 -u UDP

nc -l 9999 \&gt; /dev/null nc 192.168.1.1 9999 \&lt; /dev/zero

tcpdump -D网卡设备 -i eth0抓取eth0报文

src,dst ip,tcp,udp port, portrange, -x

查看端口开放 nmap

查看网卡配置 ethtool

进程调用栈 pstack

系统调用 strace

性能监控 nmon

其他监控pmap 进程内存 glances

git rebase -i 对commit但未push进行整理  
  

# **网络**  
  
事项  
  
SIGBUS 可能发生在 "int32_t num = static_cast<int32_t*>(data)", 可用memcpy替代
可通过拿到数据指针并拷贝原有数据并修改，然后替换原有指针，来减少多线程下的竞态空间大小
多线程下使用linux下的thread_local基本没有额外性能开销
如果文件描述符达到限制，在accept时造成cpu负载100%在level_trigger
writev()/readv() 可以使用多个不连续的内存块应用缓存数据,有效减少系统调用
TCP可能产生本地ip地址和端口与目的相同，造成自连接现象
关于多网络连接调优,linux-kernel-tuning-for-c500k
注意/proc/sys/vm/zone_reclaim_mode为1时,会发生numa node在内存充足时从磁盘swap
用fork，要处理sigchld，防止僵死进程。在信号处理中while(waitpid)，信号处理函数执行过程出现新的信号不会排队。
系统调用返回eintr，是由于在系统调用时出现信号中断
fork后，不用的文件描述符记得close掉，避免资源泄露
accept前连接终止，继续accept下个连接即可
close引用技术减一，减到零触发FIN。shutdown直接触发FIN，SHUT_RD应用层会丢弃剩余读缓冲区数据，SHUT_WR当前写缓冲区会发送完,并发送FIN
SO_LINGER开启，close会丢弃发送缓冲区数据。会避免TIME_WAIT，但在2MSL内同一对端地址连接问题
linger close调用会等待fin被对方返回确认后，函数返回
套接字缓冲区大小设置限制tcp窗口大小。必须要在建立连接前设置值生效，在connect和listen前设置
udp没有发送缓冲低水位概念
tcp一对一，udp可以做到一对多，UDP调用connect可以关联地址和端口，SCTP也可以一对多关联
epoll kqueue,相对于 poll select,将描述符集合状态维护放放到了接口里面
可以通过unix域跨进程传递描述符
超级守护进程inetd，配置后作为端口监听，并通过重定向输入输出描述符，fork启动处理程序去执行
syslog，unix自己的日志服务
recvmsg/sendmsg 可以通过msghdr，更多选项配置处理
UDP和原始IP支持多播
udp可使用广播，不允许分片。广播会使子网所有主机处理数据包，即使不参与广播应用
udp没有建立和断开连接，，两个分组就能解决一对请求应答，tcp需要约20个。udp最小事务处理时间比tcp少一个RTT，有广播和多播功能。tcp有正面确认，丢失重传，窗口流量控制，慢启动和拥塞控制。
sctp在消息包过大时会收到不完整的报文
sctp相比tcp，支持多宿；并行传输多个数据元素，消除头端阻塞；基于消息发送，保持应用层消息边界；提供无序消息服务；没有紧急数据和半关闭状态；通过应用层修改传输配置参数；基于流通信的程序应用tcp.
紧急数据到达会产生SIGURG信号，数据放入单字节带外缓冲区，此缓冲区旧数据会被丢弃。若开启SO_OOBINLINE，数据留在套接字缓冲区内，SO_OOBINLINE需要在监听套接字上设置而不是accept后，因为可能在accept之前收到紧急数据
带外标记发送会忽略掉窗口限流发送到接收方，但是前面有未接收数据，接收带外标记数据返回EAGAIN/EWOULD_BLOCK。
带外标记用途如rlogin，使用紧急数据指针来丢弃未处理排队数据
fd产生的信号处理需要事先通过fcntl函数F_SETOWN参数设置属主。
线程私有数据由线程信息上的pkey数组维护，在pthread_create_key时分配一个index
raw_socket可由应用去构造基于ip层上的数据包
fork后对同一listenfd监听，产生惊群，唤醒所有listen进程，由先执行的进程成功accept
BPF(BSD) SOCKET_PACKET(linux) 作为分组过滤器，典型应用tcpdump。libcap提供跨平台接口
IP_HDRINCL选项用来自己组ip包头


  用户态协议栈

普通流程： 1.从网卡copy到内核协议栈

2.从内核协议栈copy到应用程序

绕过内核拷贝： 用户态协议栈

netmap 通过mmap实现，其他pf ring,libcap, raw socket

linux最开始有 select/poll。

为了解决C10K引入了epoll，对io数量和拷贝进行优化。

应对场景io集合数量多，但是只有少量io就绪。

--\&gt;选用数据结构

hash: 空间扩展不方便

btree:节点块存储，树的深度小，空间利用率差，访问存储次数少

rbtree:增删改速度快

rbtree+list epoll选用的数据类型，可达到百万io

C10M：

内存：单个连接8K --\&gt; 10M 个连接，80G内存

CPU：单核处理50K IOPS --\&gt; 10M IOPS，200核

网卡

操作系统：用户态协议栈，绕过内核

应用程序

TCP/IP

连接：

![](RackMultipart20220414-4-e42s7n_html_d6eb8576fefd05f5.png)

往返时间延时rtt: rtt = 0.9\*old\_rtt+0.1\*cur\_rtt

net.core.netdev\_max\_backlog 网卡到内核的队列长度

net.ipv4.tcp\_max\_backlog 半连接队列长度

net.ipv4.tcp\_syn\_retries SYN重试次数

net.ipv4.tcp\_synack\_retries 服务器返回SYN+ACK重试次数

Net.ipv4.tcp\_abort\_on\_overflow 全连接队列满后，决定响应方式

用netstat -s |grep LISTEN查看是否满

/proc/sys/net/net/net/core/somaxconn 修改 send-Q队列大小，在LISTEN里是连接队列

拥塞窗口cwnd: 超时时缩小窗口大小

断开：

![](RackMultipart20220414-4-e42s7n_html_2f3ec3be524fd570.png)

处于FIN\_WAIT2，长时间未收到fin，不会中止。

出现CLOSE\_WAIT，是因为自己没有调用close。

当fin和ack合包，变成三次挥手。

当在FIN\_WAIT1时先收到了fin，状态变为 CLOSING

TIME\_WAIT状态是为了我防止最后一次ACK的丢失，B未收到重发fin，此时A将没有接收方。可通过REUSEPORT设置时间。

![](RackMultipart20220414-4-e42s7n_html_d8e21c956e8876d5.png)

epoll

![](RackMultipart20220414-4-e42s7n_html_c279cb6968b8f7bb.png)

epoll\_create:

1. 分配一个eventpoll
2. init红黑树

epoll\_wait:

把就绪队列的数据copy出来

在数据块比buffsize大时，一般用LT，小时用ET。

listenfd用LT。

socket\_buffer 协议栈

sk\_buffer 网卡

![](RackMultipart20220414-4-e42s7n_html_69a683ebb703f18e.png)

rx\_buf tx\_buf

struct net\_device 网络设备信息

UDP和KCP

可靠传输设计： ACK，重传，窗口，序号，重排

udp：无连接不可靠一对一，一对多，多对一，多对多

面向报文首部开销8字节实时应用

tcp：面向连接可靠(流量和拥塞控制) 一对一通信

面向字节流首部20-80字节可靠传输应用

KCP：

TCP超时重传RTO是2倍。KCP的RTO是1.5倍

TCP从丢的包开始全部重传。KCP重传真正丢的包

KCP快速重传，不用等待超时

TCP为充分利用带宽，延时ACK发送，RTT较大。KCP可配

ARQ自动重传，TCP用UNA(此编号前所有包已收到)，导致全部重传，ACK丢失成本较高。KCP可用ACK (该编号已收到)

非退让流控，KCP正常模式同TCP一样用公平退让法则。发送窗口由发送缓存大小，接收缓存大小，丢包退让和慢启动。发送及时性高的小数据时可配置跳过后两步，仅用前两项控制发送频率

Dpdk环境

把CPU --(中断)-- 队列 -- 网卡 对应。网卡并行处理数据。

![](RackMultipart20220414-4-e42s7n_html_9c2e15ceb2921904.png)

多队列网卡配置： /etc/\*.vmx 由e1000修改为vmxnet3

系统启动参数：

/etc/network/interfaces

/etc/default/grub

物理机default\_hugepages=1G hugepagesz=1G hugepages=20 isolcpus=0-7

虚拟机default\_hugepages=1G hugepagesz=2M hugepages=1024 isolcpus=0-2

huge page配置： /etc/sysctl.conf

查看系统是否多队列网卡: cat /proc/interrupts

isofcpus

编译DPDK

设置 DPDK 的环境变量:

# export RTE\_SDK=/home/dpdk

# export RTE\_TARGET=x86\_64-native-linux-gcc

执行 /usertools/dpdk-setup.sh

show port info 0

编译 make

Kni 运行： ./build/kni -l 4-7 -n 4 -- -P -p 0x3 -m --config=&quot;(0, 4, 6),(1, 5, 7)&quot;

nginx config: affinity worker\_cpu\_affinity 000007

kin\_alloc 生成虚拟网卡 veth0

kni：内核网卡接口

相比mmap，mmap依旧借助内核调度  
  
  网络环境

/proc /sys /net

ulimit

net\_ipv4.ip\_local\_port\_range 2000 65000

server主动断开，不断地timewait，这些都会被conntrack跟踪记录，nf\_conntrack\_max默认65536，可配置大小。  

  
# **设计**
  
  限流

1. 计数器

++counter \&lt; N ，有固定窗口计数器，1秒内超过N会拒绝掉。

1. 滑动窗口计数器

计数分段，按段的和限流。更加平滑，消除毛刺。

1. 漏斗

把计数超过N的放到桶中缓冲，如果客户端可以接受3秒，可设置大小3N。

1. 令牌桶

要拿到令牌才会服务。相比漏斗，可以控制令牌生产速率，动态缓冲大小。

ID生成

雪花算法生成id速率有限

UUID 有重复可能

负载均衡

基于应用层 ngnix

传输层 haproxy

网络层 lvs

数据链路层 F5  
  
连接池的设计

重连

连接次数统计

峰值连接数量

超时，阻塞，非阻塞

druid poll

线程对应连接

1. 线程 --\&gt; 任务 --\&gt; 获取连接，处理任务，归还连接
2. 线程 --\&gt; 任务 --\&gt; 获取连接，处理一半，等下次执行

新任务 --\&gt; 获取连接

动态回收连接:定时/触发，循环检测连接归还。

临界区时间短使用spinlock，导致线程阻塞切换

临界区时间长使用mutex，减少线程切换耗时

简单的数值加减使用atomic，适用于简单操作，性能好  


异步设计流程：  

1. 初始化上下文环境 init\_context

pthread\_create epoll\_create

2. 释放 uinit\_context

pthread\_cancel close

3. 提交 commit

socket connect protocol send epoll\_ctl

4.回调 callback

epoll\_wait recv  
  
  nginx

http --\&gt; nginx: fastcgi,tomcat --\&gt; spawn-fsgi,tomcat处理逻辑

upsteam 网络数据接收，转发，负载均衡

handler 请求处理

filter 返回过滤

http request--\&gt;nginx.ngx\_http\_fastcgi\_module--\&gt;spawn-fcgi:调用fastcgi逻辑程序

fastcgi:不会每个请求创建一个进程

spawn-fcgi:进程管理，代理fastcgi。spawn-fcgi需要另外启动。

nginx打包成cgi.record与fastcgi交互。

fastcgi重定向stdin，stdout作为请求的输入和反回。

正向代理：对客户端负责，代理客户端

反向代理：对代理的服务器负责，代理服务器

agent在代理对象的内部，proxy与被代理对象相对独立

slab: 在nginx中多进程共享内存的组织方式，

使用链表，slab(linux)。  
  
  web服务器设计

fastcgi

client --\&gt; nginx --\&gt; cgi process --\&gt; mysql

处理操作系统相关环境业务

Openresty + lua

client --\&gt; nginx openresty --\&gt; mysql

内部量小的业务，性能要求不高

java/python/golang 处理复杂业务

client --\&gt; nginx --\&gt; web servers --\&gt; mysql

1.项目需求理解

2.产品 --\&gt; 可用的技术方案。mysql表如何建。 tomcat,nginx,redis,memcache的选择。业务逻辑部分，确定主要接口。

3.性能测试找出瓶颈

4.上线部署 Docker，服务可用，对客户端的影响。

mysql，redis服务。监控服务zabbix，open\_falcon。

开发过程：简单可用，逐步优化。

模块衔接，简单实用，降低上手成本。

多核开发

一．多进程隔离性好，统一(数据同步)性差。

通信方式：socket，共享内存，管道，信号量，unix域

解决方式：

1.消息队列强调通知，最终一致性

ZeroMQ 推拉，请求回应，监听发布。

解决协议问题，断线重连，进程启动顺序，负载均衡，数据同步问题

2.rpc 强一致，强调处理结果

3.zookeeper 服务协调

解决配置项管理，集群管理，统一命名，状态同步，分布式锁

二．多线程隔离性差，统一性强

消息队列，pipe，锁

三．协程

并发模型

actor erlang语言，skynet框架

csp golang语言

actor 注重处理单元，发送时知道对方是谁。

erlang语言层面抽象出进程概念

1. 用于并行计算
2. actor是最基本的计算单元
3. 基于消息计算
4. actor相互隔离，通过消息进行沟通

![](RackMultipart20220414-4-e42s7n_html_694274b45f403aec.png)

csp 注重消息传送方式，不关心谁发送的，谁接受的

go语言代表的goroutine

1. 使用channel进行收发消息

![](RackMultipart20220414-4-e42s7n_html_22cd7e2d5708421.png)

线程池+队列简单的负载均衡

actor 功能+热点 划分  
  

# **编程**  
  程序分析工具

valgrind memcheck

gperftools

gdb

attach, detach, quit

core\_dump路径： /etc/sysctl.conf kernel.core\_pattern=...

gdb until n 执行到第n行

watch address 地址内存值修改时停下

display 单步时显示最新值

打印长度修改为不限制 set print elements 0

锁定当前线程 set scheduler\_locking on

多进程fork时跟踪子进程 attach/set follow\_fork child  
  
  
  模板参数如果是按值传递的，那么相应的模板类型会 decay

推断指引（Deduction Guides）
修正已有的模板参数推断规则。
Stack( char const*) -> Stack<std::string>;		// since C++17


非类型模板参数是有限制的。通常它们只能是整形常量（包含枚举），指向
objects/functions/members 的指针，objects 或者 functions 的左值引用，或者是 std::nullptr_t
（类型是 nullptr）。
浮点型数值或者 class 类型的对象都不能作为非类型模板参数使用

template<auto Val, typename T = decltype(Val)>
T foo();					// since C++17

折叠表达式

// define class that combines operator() for variadic base classes:
template<typename… Bases>
struct Overloader : Bases…
{
using Bases::operator()…; // OK since C++17, use base class function define
};


零初始化，可对内置类型初始化
template<typename T>
void foo()
{
T x{}; // x is zero (or false) if T is a built-in type
}

模板类内定义模板成员
template<typename T>
template<typename T2>
…

某些情况下， 在调用成员模板的时候需要显式地指定其模板参数的类型。
std::cout << bs.template to_string<char, std::char_traits<char>, std::allocator<char>>();
// use .template call member template function

 C++14 中引入的泛型 lambdas
[] (auto x, auto y) {
return x + y;
}

C++14 变量模板
template<typename T>
constexpr T pi{3.1415926535897932385};
std::cout << pi<double> << ’\n’;
std::cout << pi<float> << ’\n’;

模板参数模板
template<typename T, template<typename Elem> class Cont>
class Stack {
Cont<T> elems; // elements
};
Stack<int, std::vector> vStack;

template<typename T>
std::enable_if_t<(sizeof(T) > 4), T>
foo() {
return T();
}

 std::is_convertiable<FROM, TO>

std::is_constructible<>

class C
{
public:
…
// user-define the predefined copy constructor as deleted
// (with conversion to volatile to enable better matches)
C(C const volatile&) = delete;
// implement copy constructor template with better match:
template<typename T>
C (T const&) {
std::cout << "tmpl copy constructor\n";
}
…
};
std::enable_if_t<!std::is_integral<T>::value>

用concept对模板参数作限制，代替std::enable_if_t
SFINAE substitution failure is not an error

if constexpr true  // since C++17

继承自std::true_type/std::false_type，达成tag distributing实现控制

std::invoke处理所有functional
使用 decltype(auto)来完美转发返回值
std::addressof返回对象地址（&可能符号重载）
使用模板创造静态多态

std::decay<T> 不需知道构造参数

tuple 异质容器
EBCO 空基类优化空间占用

类型擦除 Type Erasure

CRTP
通过 基类虚函数+子类参数实例化其虚函数，使用时利用基类虚+创建模版实例化子类，实现调用。
参考std::any,std::shared_ptr,std::function的实现

Mixins
template<typename... Mixins>
class D : public Mixins...
{};

表达式模板

元编程解决方案应该在如下 3 个维度中间做选择
计算维度（Compution）
反射维度（Reflection）
生成维度（Generation）  
  
Golang

ORM object relation map，管理内存结构和数据库结构映射和维护

JWT json web token

GIN go web开发module

go orm 大量使用反射

swagger 接口定义

casbin 访问控制库
  
# **其他** 

字符和编码

mysql UTF8只支持3字节，UTF8-bm4支持4字节字符。

编码

UTF8：变长1-6字符

UTF32：固定4字节长度

UTF16： 2或4字节

字符集unicode可使用上述三种编码。 iconv -f 命令转换编码。

压缩

gzip:先使用L77,再用哈夫曼二次编码。

协议安全：

XXTEA 对称加密

AES 对称加密

openssl RSA 非对称加密

signal protocol 协议。Diffie–Hellman key exchange， DH协议，无需预先沟通，确定一个协商密钥，用在后续的对称密钥来加密。--\&gt; X3DH

压缩： deflate gzip lzw


B/B+树

多叉树与B树的差别： B树所有的叶子节点都在统一的高度上

M阶B树：

每个节点至多拥有M颗子树

根节点至少拥有两颗子树

除了根节点，其余每个分支至少拥有M/2颗子树

所有业节点在同一层

有K颗子树的分支节点存在K-1个关键字，关键有序排序

关键字数量满足ceil(M/2)-1 \&lt;= n \&lt; =M-1

添加分裂，删除合并

![](RackMultipart20220414-4-e42s7n_html_ce7f3f967877a49c.png)

主要排序：

稳定排序：冒泡排序、插入排序、归并排序

不稳定排序：选择排序、希尔排序、快速排序、堆排序

树的多线程：

1. 对整个树加锁
2. 节点上有mutex，对子树加锁
3. 节点上用原子变量代替锁，CAS操作

跳表

大概率O(log n)

理想结构 O(log n) 二分查找

![](RackMultipart20220414-4-e42s7n_html_78bf3c86cf32dce0.png)

0层包含所有数据，1层包含0层一半的数据，2层包含一层一半的数据。

增加： 从一个节点出发，1/2 随机不会到下一层，层数有上限，redis 最大32层。

跳表不适合少量数据存放。

redis zset用的概率是 1/4 。

redis 中zset小于 zset\_max\_ziplist\_entries(默认128)且key长度小于zset\_max\_value(默认64)时，会采用压缩列表，否则用跳表。

定时器

红黑树

最小堆

时间轮删除不方便

跳表

asio 二叉树 golang 四叉树

log4plus

异步线程，一个用来format，一个写磁盘

Message--\&gt;Category(日志接口)--priority filter--\&gt;Appender1--layout--\&gt;Output

--priority filter--\&gt;Appender2--layout--\&gt;Output

addditirity设置category是否继承父category

可以输出到 终端，本地文件，远程服务器，一个appender一个输出格式

OpenSSL

1.哈希 10亿数据下判断是否存在，bitmap

2.BIO 抽象IO 类似linux中的VFS文件描述符。

BIO\_new,BIO\_read,BIO\_write

OpenSSL\_malloc,OpenSSL\_free

3.BASE64 3字节二进制 --\&gt; 4字节asic ii 字符

4.非对称加密：公钥加密，私钥解密。 RSA，ECC。

对称加密：DES，AES。

web安全

输出值转义不全：

XSS跨站脚本攻击 在输入文本处填\&lt;script\&gt; ... \&lt;/script\&gt;

SQL注入，OS cmd注入，HTTP head注入

设置上的缺陷：

不正确的错误处理 返回服务器内部错误状态

开放重定向 url重定向到其他站点

会话管理引发：

会话劫持 获得了用户会话sid

会话固定攻击 将用户sid设置为自己的sid，再登录认证

点击劫持

密码破解

协程

![](RackMultipart20220414-4-e42s7n_html_24757d364676d43d.png)

epoll + 线程池性能略高

协程编程简单

协程

cpu\_ctx

status(ready,running,wait)

func,arg

stack,stack\_size

调度器

cur\_ctx

集合ready， 集合wait

epoll\_fd

![](RackMultipart20220414-4-e42s7n_html_bb2ecce1f42a047a.png)

分布式锁

方案 redis,redlock(用redis),mysql,zookeeper

公平锁：按去获取的顺序执行

非公平锁：随机选取一个执行

redis

加锁 setnx key value ex timesecond

value使用ip:port:pid:start\_time

续期

释放释放锁时要验证value值，不能误解锁

lua事务： if(get(key)==self) delete(key);

redlock

分布式，多数节点成功才算有效，否则全做解锁。

zookeeper

协调管理作用统一命名，集群，配置中心，分布式锁

create : 永久节点

create -s: 顺序从0开始递增子节点

create -e: 会话临时节点

addWatch

获取锁：创建同名临时节点

释放锁：删除节点，断开连接自动删除，锁超时

大量进程watch，产生惊群

公平锁方案： create -es，创建临时顺序节点，若序号为0则获取锁，否则监听比自己创建小一号的节点

RPC

client:服务发现。

负载均衡，容错，透明

序列化，协议编码，网络传输

server:服务暴露。

处理程序

反序列化，协议解码，网络传输

线程池

brpc

RESTful 大多对外提供公共服务，RPC用于内部服务器之间。

REST

HTTP: post get put delete

CURD: update,delete read update,create delete


ZeroMQ

消息队列：

可靠性 ACK确认，连续消息队列，备份，持久化。

吞吐量

解耦，削峰

发布-订阅

生产者-消费者

producer --(生产)--\&gt; broker \&lt;--(消费)-- consumer

点对点模型：生产者向队列发送，消费者从队列接收。两者可不同时处于运行状态。成功处理的消息由消费者ACK确认。（rabbitMQ基于点对点）

发布订阅模型：向特定主题topic发布消息，订阅者从这个主题接收。两者不知道对方。

![](RackMultipart20220414-4-e42s7n_html_96a4a9d8be1ba907.png)

disruptor

CAS:

\_\_sync\_bool\_compare\_and\_swap(type\* ptr, type except\_val, type new\_val)

atomically{

if(\*ptr == except\_val){

\*ptr = new\_val;

return true;

} else{

return false;

}

}

zmq\_connect, zmq\_send 非阻塞

![](RackMultipart20220414-4-e42s7n_html_9006b0b7df8a6d98.png)

zmq\_connect 连接。异步实现，正真的连接在其他线程。

socket\_base\_t 虚拟socket，没有正真调用send，recv，bind。调用在主线程。

pipe\_t 队列

command\_t mailbox发送命令到io\_thread

engine 正真收发数据

stream\_engine::out\_event io线程发送数据

stream\_engine::in\_event io线程接收数据

短消息在栈上分配，长消息在堆上分配。

客户端每个连接connect成功时创建一个engine

服务器每个连接accept成功创建一个engine

高水位标记 high water mark。可设置HWM值。

传出 PUB和ROUTER类型套接字上，管道到达SNDHWM会丢弃消息。DEALER和PUSH会阻塞

传入到达RCVHWM时，SUB会丢弃，PULL和DEALER会拒绝新消息并在上游等待。

zmq\_send --\&gt; xsend --\&gt; pipe --\&gt; ::send

zmq\_recv \&lt;-- xrecv \&lt;-- engine \&lt;-- ::recv

Redis

object encoding key

ziplist skiplist

redis很多结构跟数据使用量不同使用不同的数据结构。

hyperloglog做基数统计统计。

高可用：哨兵模式

master/slave -- master\_replid

slave可设置持久化。

一致性不高，可以使用读写分离。

Slave从主同步过来RDB全量数据。

RDB会在fork进程中执行。

偏移量psync，master同步缓冲区找到offset，同步给slave。

从节点重启后，RDB保存master\_replid和offset。

切换master，记录之前的id和offset。

redis异步队列：rpush+lpop，生产消息可能丢失

redis pub/sub 消息订阅，出现断开连接，消息丢失

redis5.0 stream 提供持久化，主备，记录消息位置，保证消息到达

redis事务保证不被其他客户端穿插执行，不保证原子性。

缓存穿透查询缓存和数据库都没有的数据

缓存击穿查询缓存中没有的数据，高并发读数据库

缓存雪崩同一时间段内大批缓存数据过期

nosql在关系型数据库的架构和数据结构上做减法，扩展和并发做加法。

hash redis使用siphash实现，强随机性。

数组+链表，初始4。

冲突解决

1.数组+链表 2.再hash 3.两个数组

扩容：翻倍缩容：变为原来的10%。

渐进式rehash 在增删改查，定时任务时，部分rehash。在bgsave持久化时可不进行rehash。

遍历scan,hscan

index游标 0 2 1 3

2位 00 10 01 11

高位+1，进位到低位。确保在扩容时的正确性，不会重复遍历到同一个元素，且遍历到所有桶。如遍历值，在rehash时低位不变，高位变，游标也从高位进位到低位。

当遍历途中经过两次rehash，会产生不良影响。

mysql

utf8 无法保存mojo表情，因为占用4字节，应使用utf8-bm4。

数据库三范式：

1. 要求表的每一列是不可分割的原子数据项
2. 在一的基础上，非主列完全依赖于主列项
3. 在二的基础上，非主列不传递依赖于主列

表结构设计：

不冗余，关系会多，会有很多联表查询，造成数据库性能下降

冗余不常变的量，占用小的值，减少多表查询量

优化

1.SQL语句(全表扫描，慢查询)

2.数据库设计(垂直分表，水平分表，分库)

3.硬件磁盘

4.系统参数，数据库参数

ACID 原子性(atomicity)，一致性(consistency)，隔离性(isolation)，持久性(durability)

MyIsam 可以将索引全加载到内存，单挑数据查找快。

InnoDB 加载部分索引，使用聚合索引，具有空间亲和性，方便查找相邻数据。

事务

begin; ---- a = old\_value --\&gt; undo log (MVCC)

update a=3; ---- a = 3

update b=4; ---- a = 3 --\&gt; redo log

end; ---- redo log 写入磁盘

bin log 用作commit

relay log slave server从主bin log获取(binlog,推同步)时生成

事务回滚使用undolog

mysql主从同步主 binlog --\&gt; 从relay log

mysql ,redis同步：

查询 redis null --\&gt; 数据库 --\&gt; update redis

ABA问题 1.fun(){write\_mysql();write\_redis();}

2.mysql udf 用户定义函数，触发写入redis

3.通过bin log，写入redis(canal采用的方案)

4.双删，redis.delete();mysql.update();sleep();redis.delete();

同步复制从复制完成后提交

半同步复制一个从复制完成后提交

异步复制不等待从复制完成

集群方案：

Mysql Replication 双机，可读写分离

Mysql Fabirc Oracle推出，在Replication基础上增加故障检测和转移，自动数据分片。主从库要求延时低，一主多从。自增长键不能做分片键，不支持跨分片查询和事务。

Mysql Cluster 自动数据分片，跨节点冗余数据，分布在多个Data Node中。负载均衡，多主节点。使用NDB引擎(事务只支持Read Committed已提交读)，外键性能差。

其他 MMM双主多从，MHA多主多从，Galera Cluster多主。

MongoDB

特点文档存储，插入频繁，归档存储，schema动态扩展

适合归档存储，时间近的在高速存储，时间久远的在低速存储中

存储引擎

MMAPV1 单文档原子性。多核利用率差,善于处理就地更新

WiredTiger mongo3.2+默认使用。 4.0+支持多文档事务。多核性能利用好，更新会重写文档，支持压缩模式。

WiredTiger b+树存索引。默认60s/2GB 持久化策略，数据丢失风险在0.1s上下。

集群模式

1. master slave 读写分离，故障难处理
2. replic set 高可用
3. sharding 在数据量大时水平扩展

布隆过滤器

允许误差,占用内存小，不能删除。

bit数组不存储key值，数组越大冲突概率越小。检测为0被检元素一定不存在，是1被检元素很可能存在。

m:数组bitchangdu

n:元素个数

错误率 （1-1/2)^k --\&gt; 2^(-ln2 \* m/n) --\&gt; 0.6185^(m/n)

双重散列哈希

zookeeper

CAP C一致性 A可用性 P分区容错性

一致：强一致，最终一致

可用：合理的时间得到合理的结果

分区：每个区域能对外提供可用及一致性服务

BASE 分布式系统用适当的方式达到最终一致性

基本可用：响应时间和功能弱状态：允许同步延时最终一致性

redis:AP zookeeper:CP mysql:2PC

ZAG 节点发起事务请求，非leader转给leader，leader生成zxid。

leader fifo缓存队列 --\&gt; follower

同步：

差异化同步

回滚再差异化同步

回滚同步

全量同步

写事务日志，ack，commit写内存

1. leader生成zxid, leader --(proposal)--\&gt; follower
2. follower写本地事务日志, follower --(ack)--\&gt; leader
3. 过半ack后, leader --(commit)--\&gt; follower
4. leader, follower 执行事务

更新同步时，zookeeper不对外提供服务

投票选举leader，\&lt;zxid, sid\&gt;

leader提交的proposal被过半节点接收，leader发出第一个commit给follower(此节点要能与多数节点网络连通)后视作zk提交。若此时leader没有commit就挂了，新leader判断自身未commit消息大多数节点不存在则会进行commit。

数据同步： 1.leader提交事务，过半follower响应，在commit发出前挂掉

2.leader生成zxid后就挂掉

保证：新选举出的leader不能包含未提交的提案

新选举leader含最大zxid

zookeeper带持久化，每个节点都是全量数据，不适用于存海量数据。

设计模式

观察者模式推模型，拉模型。

责任链模式观察者角色多样。通知级别，观察者级别。

抽象工厂创建不同类型的工厂

单例懒汉模式：第一次调用初始化。饥汉模式：程序开始时初始化。

std::atomic\_thread\_fence -- memory\_order\_acquire/memory\_order\_relaxed

包闭原则：用添加代码而不是改动代码做维护。

功能设计： 1.实现需求分析

2.定义数据结构

3.定义函数API

4.测试函数

内存池

频繁的malloc/free

小块内存 \&lt; 4K

大块内存 \&gt;= 4K

posix\_memalign MP\_ALIGNMENT,大内存分配

linux 分配内存

brk: 将数据段(.data)地址指针(\_edata)往高地址推动。

mmap: 在进程虚拟地址空间堆和栈中间找一块空闲的虚拟内存。

分配的是虚拟内存，在第一次访问时发生缺页，操作系统分配物理内存。

malloc时，大于M\_MMAP\_THRESHOLD(默认128K)用mmap，小于时用brk

slab 对小内存分配时，大小相近的分配对象放在一个链表里管理。避免碎片化。

大内存分配使用伙伴算法，2^order页框。

peer to peer

p2p,去中心化，网络穿透

网关 NAT表

![](RackMultipart20220414-4-e42s7n_html_eda43d1b88d7444b.png)

启用服务器：帮助找到对方的网关的IP和端口

使用UDP：TCP有状态，UDP容易实现

网络穿透与NAT类型有关

NAT：网关公网ip::port与私网ip:port对应，存储内网对发送数据的目标地址的记录(私网ip端口映射公网ip端口信息，对外发送的ip端口)。

![](RackMultipart20220414-4-e42s7n_html_10253053742346a3.png)

检测NAT类型处理

1. 一端为完全锥形NAT
2. 两端为限制锥形NAT
3. 对称NAT+对称NAT 或 对称NAT+限制锥形

网络穿透工具 STUN

docker

使用了linux namespaces,chroot,cgroup

docker\_compose部署

docker lab, image, container

Kubernetes(k8s)

作用：管理容器，智能化编排，自动化调度容器。

结构：master\_node+node\_pool

![](RackMultipart20220414-4-e42s7n_html_321d3fdb552d33f8.png)

master: api\_server,etcd,controller\_manager,scheduler。

node: kubelet,kube-proxy,pod。

pod: 管理最小资源，包括多个container

kubelet:管理pod，与master协作



Skynet

使用actor模型，actor -- lua虚拟机

actor 通过消息进行沟通，核心是消息调度，从而实现对actor调度。

消息队列取消息使用自旋锁，减少线程切换。消息空时，条件变量。

全局消息队列每个元素包含一个非空actor消息队列

worker线程从消息队列中取消息并消费，根据权重决定取消息的个数。之后若actor消息队列还有消息，则将actor消息队列放在全局消息队列队尾。

![](RackMultipart20220414-4-e42s7n_html_f83e156f999cdcfd.png)

与底层沟通用C。计算密集型用C。C与lua相互调用。

socket线程进行读和写。

worker线程发送时，try\_spinlock拿到锁会在worker线程中发送，否则通过管道给socket线程。

完全用户数据由lua创建，lua gc管理。

轻量用户数据由C/C++创建，C/C++释放。

lua luajit

hashmap - ipair array - pair

array下标从1开始

setmetatable() {...}

闭包 lua所有代码块都是匿名函数

注册表预定义的表，保存C中向保存的lua值

虚拟栈

![](RackMultipart20220414-4-e42s7n_html_305cdbd5972f745e.png)

栈都是lua类型的值

lua调用C函数会得到一个新的栈

C调lua，在协程栈上

C创建虚拟机时，伴随创建一个主协程


