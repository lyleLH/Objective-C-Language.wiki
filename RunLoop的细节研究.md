```
/*
    0.事件循环是什么？一个线程一次只能执行一个任务，并在完成后自动结束，**事件循环**能够让线程监听到用户随时的输入并执行对应的任务，并且需要用户自行决定结束线程。（回想在控制台中进行一次输入计算和输出的过程）
    1. OSX/iOS 系统中，提供了两个这样的对象：NSRunLoop 和 CFRunLoopRef。
    2.CFRunLoopRef，属于CoreFoundation的API，底层为C语言实现，下面的源码也是C语言风格的函数调用（拿出耐心来看一看）
    3.NSRunLoop ,属于Foundation的API，是基于 CFRunLoopRef 的封装，提供了面向对象的 API（NSRunLoop继承自NSobject），也就是我们在OC中直接使用的对象。
    4.Apple 不允许直接创建RunLoop，只提供获取RunLoop的函数：CFRunLoopGetMain() 和 CFRunLoopGetCurrent()
    5.CFRunLoopGetMain() 和 CFRunLoopGetCurrent()这两个函数 都直接返回了对 _CFRunLoopGet(pthread_t thread) 的调用，这个函数接收一个参数：某个线程 pthread_t
      线程和 RunLoop 之间是一一对应的，其关系是保存在一个全局的 Dictionary 里。
      线程刚创建时并没有 RunLoop，如果你不主动获取，那它一直都不会有。
      RunLoop 的创建是发生在第一次获取时，RunLoop 的销毁是发生在线程结束时。
      你只能在一个线程的内部获取其 RunLoop（主线程除外）。      
*/


/// 全局的Dictionary，key 是 pthread_t， value 是 CFRunLoopRef
static CFMutableDictionaryRef loopsDic;
/// 访问 loopsDic 时的锁
static CFSpinLock_t loopsLock;
 
/// 获取一个 pthread 对应的 RunLoop。
CFRunLoopRef _CFRunLoopGet(pthread_t thread) {
    OSSpinLockLock(&loopsLock); //线程加锁后，进行一下操作
    if (!loopsDic) {
        // 第一次进入时，初始化全局Dic，并先为主线程创建一个 RunLoop。
        loopsDic = CFDictionaryCreateMutable();
        CFRunLoopRef mainLoop = _CFRunLoopCreate();
        CFDictionarySetValue(loopsDic, pthread_main_thread_np(), mainLoop);  //为主线程创建对应的RunLoop,将mainLoop和主线成的对应关系，设置在loopsDic中
    }
    /// 直接从 Dictionary 里获取。
    CFRunLoopRef loop = CFDictionaryGetValue(loopsDic, thread));
    if (!loop) {
        /// 取不到时，创建一个
        loop = _CFRunLoopCreate();
        CFDictionarySetValue(loopsDic, thread, loop);
        /// 注册一个回调，当线程销毁时，顺便也销毁其对应的 RunLoop。
        _CFSetTSD(..., thread, loop, __CFFinalizeRunLoop);
    }
    OSSpinLockUnLock(&loopsLock);//线程操作结束后，对线程解锁
    return loop;
}
 

//得到主线程的EventLoop对象，即mainLoop对象
CFRunLoopRef CFRunLoopGetMain() {
    return _CFRunLoopGet(pthread_main_thread_np());
}

//得到当前线程（pthread_self()）的EventLoop对象

CFRunLoopRef CFRunLoopGetCurrent() {
    return _CFRunLoopGet(pthread_self());
}



```