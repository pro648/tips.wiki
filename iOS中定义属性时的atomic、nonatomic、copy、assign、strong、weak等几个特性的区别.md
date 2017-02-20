iOS编程中，定义属性中的特性有atomic、nonatomic、copy、assign、strong、weak等，一般格式如下：

````
@property (nonatomic, strong) NSString *name; 
````
下面详细解释一下他们的不同。
#### atomic
- 默认属性。
- 当前进程进行到一半，其他线程来访问当前线程，可以保证先执行完毕当前线程。
- 只是保证setter/getter 完整，不是线程安全。

> 
例如：对于atomic的对象，线程A调用getter，同时线程B、线程C都调用setter并设不同的值，最后线程A可能得到原来的值、也可能得到线程B、线程C设的值，没有办法确定最终得到的值。如果线程D调用release，程序会crash。所以atomic只是read/write安全，不是thread安全。
> 

#### nonatomic 
- 非默认属性。
- 两个线程同时访问同一个属性将会导致无法预计的结果。
- 优点是程序运行速度快。

#### copy 
- 是owner，不是reference（引用）。当对象可变时，可设置为copy，用于获取此时的值。会分配新的存储空间，此后对象值被其他owner改变时，copy到的值不会改变。
-  结束时需要释放。

#### assign
- 与copy相反，只是reference，不是owner。只返回指针。
- 用于float、int、BOOL等类型。
- 释放后再发送消息会crash。

#### strong
- 默认属性
- strong = retain iOS引入ARC后，用strong替代了retain。
- 是owner。
- 所有实例变量、局部变量默认都是strong。
- UIViewController常用strong。

#### weak
- 只是reference，不是owner。即引用计数不会加1。
- 可将weak对象设为nil，向nil发送消息，什么都不会执行，程序也不会crash。
- 代理使用weak。delegate几乎一直own代理对象，所以代理对象应该对代理使用weak，否则会形成循环引用（retain cycle）。但也有例外，如果代理对象的生命周期比代理短，代理对象也可以使用strong。
- IBOutlet常用weak。

关于strong和weak对比的一个形象[例子](http://stackoverflow.com/questions/9262535/explanation-of-strong-and-weak-storage-in-ios5/9262768#9262768)：
> 
假设对象是一条小狗，小狗想跑走（be deallocated)。
>
strong类型就像是拴狗的绳子，只要有一条绳子栓住狗，它就不能跑走，如果有五条绳子拴着同一条狗（五个strong类型指向同一个对象），只有当五条绳子都释放狗才可以跑走。
>
weak类型就像是小孩子看着小狗说：看这里有小狗。只要还有绳子拴着小狗，小孩子们就可以继续指着小狗说：看这里有小狗。当绳子释放了的时候，不管有多少小孩子依旧在指着小狗说：看这里的小狗。小狗都会跑掉。
> 
当最后一个strong指针不再指向这个对象，这个对象就会被释放，所有指向这个对象的weak指针都将被清空。

#### readonly
- 非默认属性
- 只有可读方法，也就是只有getter方法。

---
欢迎更多指正：<https://github.com/pro648/tips/wiki>