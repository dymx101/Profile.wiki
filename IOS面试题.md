###一个objc对象的isa的指针指向什么？有什么作用？        
**参考答案**：指向他的类对象,从而可以找到对象上的方法    

###runtime如何实现weak变量的自动置nil？    
**参考答案**：runtime 对注册的类， 会进行布局，对于 weak 对象会放入一个 hash 表中。 用 weak 指向的对象内存地址作为 key，当此对象的引用计数为0的时候会 dealloc，假如 weak 指向的对象内存地址是a，那么就会以a为键， 在这个 weak 表中搜索，找到所有以a为键的 weak 对象，从而设置为 nil。    

###OC中为什么把方法调用称为"发消息"？    
参考答案：OC中，message与方法是在Runtime绑定的，编译器将方法调用转换为objc_msgSend    

objc_msgSend(reciever, selector, arg1, arg2,...);    

objc_msgSend根据对象的isa指针，找到对应的类，在该类的调度表中查找selector; 如果找不到，则依次查找父类的调度表，直到NSObject. 一旦找到，就根据调度表中所对应的内存地址，调用IMP。（系统会将全部selector和使用过的方法地址缓存起来，每个类有独立缓存，查表前会先查缓存。）    

###runloop和线程有什么关系？    
**参考答案**：总的说来，Run loop，正如其名，loop表示某种循环，和run放在一起就表示一直在运行着的循环。实际上，run loop和线程是紧密相连的，可以这样说run loop是为了线程而生，没有线程，它就没有存在的必要。Run loops是线程的基础架构部分， Cocoa 和 CoreFundation 都提供了 run loop 对象方便配置和管理线程的 run loop （以下都以 Cocoa 为例）。每个线程，包括程序的主线程（ main thread ）都有与之相应的 run loop 对象。    

###BAD_ACCESS在什么情况下出现？    
**参考答案**：    
1. 访问了野指针，比如对一个已经释放的对象执行了release、访问已经释放对象的成员变量或者发消息。     
2. 死循环    

###使用block时什么情况会发生引用循环，如何解决？
**参考答案**：一个对象中强引用了block，在block中又使用了该对象，就会发射循环引用。 解决方法是将该对象使用__weak或者__block修饰符修饰之后再在block中使用。
	1	id weak weakSelf = self; 或者 weak __typeof(&*self)weakSelf = self该方法可以设置宏
	2	id __block weakSelf = self;


###以下代码运行结果如何？
`    - (void)viewDidLoad`    
`    {`    
`        [super viewDidLoad];`    
`        NSLog(@"1");`    
`        dispatch_sync(dispatch_get_main_queue(), ^{`    
`            NSLog(@"2");`     
`        });`    
`        NSLog(@"3");`    
`    }`    

**参考答案**： 只输出：1 。发生主线程锁死。    