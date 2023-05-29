#### new和make的区别
1 make 用来分配及初始化类型为slice，map，chan 的数据
2 new  可以分配任意类型，根据传入的类型申请一块内存，返回指向这块内存的指针
3 make 返回引用

#### 值类型和引用类型
1. 值类型包括：基本的数据类型int,float,bool,stirng,array,struct
2. 引用类型包括： 指针，slice，map，interface，channel

#### 垃圾回收机制

#### GMP模型
##### G（goroutine）  独立的栈空间，共享程序堆空间，调度由用户控制，协程是轻量级的线程
* G(goroutine) Go协程，每个go关键字都会创建一个协程，他存储了goroutine的执行stack信息（运行时的栈信息），goroutine状态以及goroutine的任务函数等
* 在G眼中只有P，P就是运行G的CPU
##### M（machine）
* 工作线程，在go中称为Machine
* M值真正调度系统的执行者，他会优先从关联的P的本地队列中直接获取可运行的G，如果本地队列没有的话，再到调度器只有的全局队列中领取一些任务或是向其他的MP组合取一半可以执行的G来执行，M运行G,G执行之后，M会从P获取下一个G，不断重复下去.

##### P(processor)
* processor 处理器，它包含了运行goroutine的资源
* 它用于处理M个G的关系：如果线程想运行 giroutine ，必须先获取P ，P中还包含了可运行的G队列
* P的个数在程序启动时界定,默认等同于CPU的核数，通过 runtime.GOMAXPROCS()设置P的个数

#### channel的底层数据结构
* 底层是一个环形队列
type hchan struct{
qcount uint //队列中的总元素个数
dataqsiz uint //环形队列的大小,即可存放元素的个数
buf unsafe.Pointer //环形对接指针
elemsize //每个元素的大小
closed uint32 //表示关闭状态
elemtype *_type //元素类型
sendx uint //发送索引,元素写入时存放到队列中的位置
recvx uint //接收索引，元素从队列的该位置读出
recvq waitq //等待读消息的goroutine队列
sendq waitq //等待写消息的goroutine队列
lock mutex //互斥锁,chan 不允许并发读写
}