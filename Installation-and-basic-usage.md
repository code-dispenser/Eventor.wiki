<h3>
<img src="https://raw.githubusercontent.com/code-dispenser/Eventor/main/Assets/eventor-icon.png" align="center" height="60px"> Installing the NuGet package.
</h3>

Use either the NuGet package manager GUI or command line and install the appropriate version of the package **'Eventor.Core'** available on 
[nuget.org](https://www.nuget.org/)

### Basic usage

1. Create an event derived from **'EventBase'** for your application.
2. Initialise the **'EventAggregator'** (preferrably as a singleton via your chosen IOC container).
3. Subscribe to the event via the **'EventAggregator'** passing it a local event handler that will receive the event.
4. Create a new instance of your event and publish it through the **'EventAggregor'**. 
5. Additionally, create dynamic event handlers that implement the **'IEventHandler&lt;TEvent&gt;'** and register them with your chosen IOC container to recieve the associated events. 
6. Create your own event publisher (publishing stategy) if required by implementing the **'IEventPublisher'** interface

#### EventBase

The **'EventBase'** abstract class is designed to be the base class for events in your application. It takes a **'senderName'** string parameter in its constructor for the **'SenderName'** property. This base class has one other property which is set internally: **'PublishTimeTicks'**.

This property represents the tick counter value of the underlying timer mechanism on the system ,obtained from the [StopWatch.GetTimeStamp() method](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.stopwatch.gettimestamp?view=net-8.0).  The property is set during publishing, just prior to obtaining and invoking all subscribed and IoC registered handlers. This Int64 value can be later used to assess the duration of operations. 

To create events in your application, you can simply derive classes from the **'EventBase'** abstract class and add the required members, for example:
```
public class OrderProcessedEvent : EventBase
{
    public Guid OrderID { get;}
    public OrderProcessedEvent(string senderName, Guid orderID) : base(senderName) 
    {
        OrderID = orderID;
    }
}
```

#### Initialise the EventAggregator

If you do not need dynamic event handlers then you can just manually initialise the ***'EventAggregator'*** without an IOC container,
```
var eventAggregator = new EventAggregator();
```
It is generally preferable to leverage an IOC container even when dynamic event handlers are not needed. Allowing the IOC container to manage the **'EventAggregator'** as a singleton simplifies resource management. Register the **'EventAggregator'** in your IOC container using your preferred style, whether resolving through the **'IEventAggregator'** interface or the concrete class directly. Below are examples using the Microsoft.Extensions.DependencyInjection and Autofac IOC containers.

Microsoft IOC container:
```
services.AddSingleton<IEventAggregator,EventAggregator>(); // Or just services.AddSingleton<EventAggregator>();
/*
    * The above does not cater for dynamic event handlers, for all features register as (with either the interface or implementation):
*/
service.AddSingleton<IEventAggregator>(provider => new EventAggregator(type => provider.GetRequiredService(type)))
```

For the Autofac IOC container (as shown):
```
builder.RegisterType<EventAggregator>().As<IEventAggregator>().SingleInstance(); // Or jsuet builder.RegisterType<EventAggregator>().AsSelf().SingleInstance();
/*
    * The above does not cater for dynamic event handlers, for all features register as (with either the interface or implementation) shown below:
*/
builder.Register(c =>
{
    var context = c.Resolve<IComponentContext>();
    return new EventAggregator(type => context.Resolve(type));
}).As<IEventAggregator>().SingleInstance();
```
#### Subscribe to an event

When subscribing to an event, you provide the local event handler method that you want to receive the event. Upon subscription, you will receive an **'EventSubscription'** instance. This subscription can be utilised to cease event reception at any time by invoking its **'Dispose'** method. 

**Note:** For Blazor WebAssembly when using 'AddScoped' / 'InstancePerLifetimeScope' or 'AddSingleton' / 'SingleInstance' ensure that you call the 'Dispose' method on any event subscriptions when you are finished with them.
It is recommended to implement the IDisposable or IAsyncDisposable interface and add the calls to any event subscriptions dispose methods there. You can however call the dispose method earlier if required, and calling the dispose method multiple times has no side effects

Local event handlers must satisfy the public delegate:
```public delegate Task TheEventHandler<TEvent>(TEvent theEvent, CancellationToken cancellationToken) where TEvent : EventBase;```
meaning, they must accept the same TEvent type that you are subscribing to, and additionally, a CancellationToken. 

For example, when registering to receive the **'OrderProcessedEvent'** mentioned earlier:
```
public class MyFormComponentOrViewModel : IDisposable
{
    private readonly EventSubscription  _orderEventSubscription;
    
    publc MyFormComponentOrViewModel(IEventAggregator eventAggregator)
        => _orderEventSubscription = eventAggregator.Subscribe<OrderProcessedEvent>();
       
    private async Task OrderProcessEventHandler(OrderProcessedEvent orderEvent, CancellationToken cancellationToken)
    {
        /../
    }

    public void Dispose()
        => _orderEventSubscription?.Dispose();
   
}
```

#### Create and publish the event
To create and publish an event, you can use one of the two built-in publishing strategies, selected via the enum as shown below. Alternatively, you have the flexibility to provide your own publishing strategy by creating a concrete implementation of the **'IEventPublisher'** interface and passing it to the publish method (shown later).

For the built-in publishers, the **'FireAndForget'** strategy lives up to its name and will swallow any unhandled exceptions in any receiving event handlers. On the other hand, the **'WaitForAll'** option awaits a Task.WhenAll and, upon completion, will throw an **'AggregateException'** if one or more unhandled exceptions occurred in any of the receiving handlers.

```
var orderProcessedEvent = new OrderProcessedEvent(senderName: "Order Processor", orderID: orderEntity.OrderID);

await _eventAggregator.Publish(orderProcessedEvent,PublishMethod.FireAndForget,CancellationToken.None);

// or

try
{
    await _eventAggregator.Publish(orderProcessedEvent,PublishMethod.WaitForAll,CancellationToken.None);
}
catch(AggregateException) {/../}

```

#### Creating dynamic event handlers

Creating dynamic event handlers is straightforward; you simply need to implement the **'IEventHandler&lt;TEvent&gt;'** interface, where TEvent is your specific implementation of **'EventBase'**. 
```
public class OrderProcessedEventHandler : IEventHandler<OrderProcessedEvent>
{
    //Add constructor and any injected dependencies

    public async Task Handle(OrderProcessedEvent theEvent, CancellationToken cancellationToken) {\..\}
}
```
Once you've implemented the event handler, register it with your chosen IOC container. For example, using the Microsoft.Extensions.DependencyInjection or Autofac IOC containers:

```
services.AddTransient<IEventHandler<OrderProcessedEvent>, OrderProcessedEventHandler>()
// Or
builder.RegisterType<OrderProcessedEventHandler>().As<IEventHandler<OrderProcessedEvent>>().InstancePerDependency();
```
Once registered any time the associated event is published the **'EventAggregator'** with obtain any registered handlers from the IOC container. The **'EventAggregator'** will then call all subscribed or registered handlers for the event being published.

#### Creating an event publisher

If the built-in publishing stategies **'FireAndForgot'** and **'WaitForAll'** do not meet your requirements you can also create your own event publisher and have the **'EventAggregator'** use that instead.

To create a custom event publisher, implement the **'IEventPublisher'** interface providing the required **'Publish'**. method.
Below is an example taken from the demo project included in the [Eventor Git repository](https://github.com/code-dispenser/Eventor):
```
public class CustomPublishingStategy : IEventPublisher
{
    public async Task Publish<TEvent>(TEvent theEvent, List<TheEventHandler<TEvent>> handlers, CancellationToken cancellationToken = default) where TEvent : EventBase
    {
        List<Exception> exceptions = new();

        foreach (var handler in handlers)
        {
            try
            {
                await Task.Run(() => handler(theEvent, cancellationToken));
            }
            catch (Exception ex) { exceptions.Add(ex); }
        }

        if (exceptions.Any()) throw new AggregateException(exceptions);
    }
}
```
**Note:** The **'List&lt;TheEventHandler&lt;TEvent&gt;&gt;'** that is passed into the method, is a combined list (of the public delegate mentioned earlier) containing both the subscribed handlers and those registered in the IOC container. The **'EventAggregator.Publsh'** method first adds all subscribed handlers to the list, and then any registered handlers.
 
To use your event publisher, use the overleaded **'EventAggregator.Publish'** method that accepts an **'IEventPublisher'**, for example::
```
try
{
    await _eventAggregator.Publish(OrderProcessedEvent,CustomPublishingStategy,CancellationToken.None);
}
catch(AggregateException agEx) {/../}
```