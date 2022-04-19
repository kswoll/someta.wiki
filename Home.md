# Introduction

What is this library? It aims to be a swiss-army knife toolkit for easy meta programming in C# built on the back of the [Fody](https://github.com/Fody/Fody) engine.  It provides a number of extension points for you to customize your compiled code.  The current set of available extension points are:

* [Property interceptors](Property-Interceptors)
  * `get` in the form of `IPropertyGetInterceptor`
  * `set` in the form of `IPropertySetInterceptor`
* Event interceptors
  * `add` in the form of `IEventAddInterceptor`
  * `remove` in the form of `IEventRemoveInterceptor`
* Method interceptors
  * `IMethodInterceptor` will intercept all methods unless the extension also implements `IAsyncMethodInterceptor`, in which case async methods (defined as returning an instance of `Task` or `Task<T>`) are ignored and handled by the following extension point.
  * `IAsyncMethodInterceptor` will intercept only methods that return `Task` or `Task<T>` and allows the interceptor to use async semantics (i.e. `await`) when intercepting.
* State
  * `IStateExtensionPoint` allows you to inject fields into the host so your extension can track state against your types and instances directly.
* Non public access
  * `INonPublicAccess` allows you to inject access to non-public members of the annotated class.  Used with `InjectAccessAttribute`
`InjectTargetAttribute`.
* Instance initialization
  * `IInstanceInitializer` gives you a place to add behavior to the end of the constructor of the annotated class.  Useful for instantiating fields when using the state extension point.
* Instance preinitialization
  * `IInstancePreinitializer` gives you a place to add behavior to the start of the constructor of the annotated class.  Useful for instantiating fields when using the state extension point, and you want them initialized before the actual constructor runs.  Note that preinitialization begins after calling the base class constructor.

## Extensions

To use these extension points, you simply subclass `Attribute`, implement one or more of the above interfaces, and decorate your type or members depending on your scenario.  See our various [samples](https://github.com/kswoll/someta/wiki/Samples) if you want to learn by example.

### Chaining
Particularly with the interceptor form of extension points, it should be noted that it's perfectly acceptable to chain multiple extensions on a single member. For example, with an `IPropertyGetInterceptor`, you can declare multiple extensions (i.e. `[ExtensionA, ExtensionB]`) and both will be applied to the property -- in that order.  You can see a demonstration of this in our [unit tests](https://github.com/kswoll/someta/blob/master/Someta.Fody.Tests/ChainingTests.cs).