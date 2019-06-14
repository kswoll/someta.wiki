This simple example shows how you can add [memoization](https://en.wikipedia.org/wiki/Memoization) to a method or property.  This is similar to `Lazy<T>` but more automatic.  It also demonstrates the concept of adding custom fields to the containing class and property/method interception.  We'll take this step by step and start with properties:

```
[AttributeUsage(AttributeTargets.Property)]
public class MemoizeAttribute : Attribute, IPropertyStateInterceptor, IPropertyGetInterceptor
{
    public InjectedField<object> Field { get; set; }

    public object GetPropertyValue(PropertyInfo propertyInfo, object instance, Func<object> getter)
    {
        var currentValue = Field.GetValue(instance);
        if (currentValue == null)
        {
            currentValue = getter();
            Field.SetValue(instance, currentValue);
        }

        return currentValue;
    }
}
```

#### Usage:

```
[Memoize]
public string ExpensiveGetter
{
    get
    {
        // Only gets called once
        // do expensive work
        return computedValue;
    }
}
```