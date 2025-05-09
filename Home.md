await：
await 并不等于多线程，await 是 C# 提供的语法糖，用于等待一个异步任务完成。只有遇到真正的异步方法（如 IO 操作、Task.Delay、HttpClient.GetAsync 等）时，才会释放当前线程，不会阻塞主线程。


异步中的同步机制：
1. 其它同步机制在异步中无法使用，因为await 任务完成后不一定返回调用线程，而lock、ManualResetEvent等同步机制都是基于同一个线程进入、同一个线程释放的。
1. 可以使用ManualResetEventSlim、SemaphoreSlim
1. 尤其是ManualResetEventSlim，Wait方法不会自动set，很适合用来做任务的暂停、恢复，但是需要注意ManualResetEventSlim 在调用 Set() 方法后会唤醒所有正在等待该事件的线程或任务。



异步的取消机制：
1. 在异步方法中传入参数CancellationTokenSource
1. CancellationTokenSource的超时可以在形参中传入，也可以在CancelAfter方法中传入
1. CancellationTokenSource取消任务时会触发自己类型的异常，需要捕捉
1. CancellationTokenSource可以使null或None
1. ThrowIfCancellationRequested方法，如果取消请求已经被触发，该方法会抛出一个 OperationCanceledException 异常。如果没有取消请求，该方法不会做任何操作。
1. Task.Run传入CancellationTokenSource，会先判断一次CancellationTokenSource，后续不会再判断了，如果内部需要用CancellationTokenSource，可以在内部使用Task.Delay，在Task.Delay中传入CancellationTokenSource
1. CancellationTokenSource需要被dispose


同步调用异步机制：
1. Wait方法、获取result
1. 因为同步无法获取异步的task，所以无法获取异步内的报错（异步的信息都在task中），使用GetAwaiter方法可以获取异步中的报错
1. 永远不要在 UI 线程中使用 .Result 或 .Wait() 来等待异步方法的结果，否则很容易造成死锁。因为UI 线程正在等 DoSomethingAsync().Result 返回，而DoSomethingAsync() 中的 await 想要回到 UI 线程继续执行后续代码。但是 UI 线程此时正被 .Result 阻塞，无法处理任何其他工作。就会造成死锁。
_符号是弃源，丢弃返回值，也就无法获取异步内的异常，而且进不去异步内的断点，可以用来做一发即忘


同步上下文：
1. SynchronizationContext是一个抽象类用来控制异步操作完成后，如何调度回原来的线程。
1. 异步的ConfigureAwait 方法用来设置异步完成后是否回到原来的线程上，true 表示会回到原来的线程上， false 会去到其它线程上，默认是true。也就是说使用 await 关键字时，默认情况下会尝试返回到原来的同步上下文中。
##方法
1. Post：以异步方式调度一个委托到同步上下文中执行。
1. Send：以同步方式调度一个委托到同步上下文中执行，并等待其完成。
1. OperationStarted()：通知同步上下文一个新的异步操作已经开始了。
1. OperationCompleted()：通知同步上下文一个异步操作已经完成了。
1. OperationStarted和OperationCompleted通常用于HTTP ，比如前台使用 HTTP 请求时启动了几个异步操作，通过这两个方法可以知道异步任务的状态。
```
private void Button_Click(object sender, EventArgs e)
{
    var uiContext = SynchronizationContext.Current;
    Task.Run(() =>
    {
        // 执行耗时操作...
        uiContext.Post(_ => 
        {
            // 更新UI
            label1.Text = "已完成";
        }, null);
    });
}
public async void StartAsyncOperation()
{
    // 通知系统异步操作开始
    SynchronizationContext.Current.OperationStarted();
    
    try
    {
        await SomeAsyncMethod();
    }
    finally
    {
        // 通知系统异步操作完成
        SynchronizationContext.Current.OperationCompleted();
    }
}
private async void Button_Click(object sender, EventArgs e)
{
    var uiContext = SynchronizationContext.Current;

    // 通知系统异步操作开始
    uiContext.OperationStarted();

    try
    {
        await Task.Run(() =>
        {
            // 执行耗时操作...
	    // 更新UI
        uiContext.Post(_ =>
        {
            label1.Text = "已完成";
        }, null);
        });
    }
    catch (Exception ex)
    {
        // 处理异常
        uiContext.Post(_ =>
        {
            label1.Text = "发生错误: " + ex.Message;
        }, null);
    }
    finally
    {
        // 通知系统异步操作完成
        uiContext.OperationCompleted();
    }
}

```


