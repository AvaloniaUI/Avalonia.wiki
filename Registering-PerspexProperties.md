# Defining PerspexProperties

## Registering PerspexProperties

You register a `PerspexProperty` by calling `PerspexProperty.Register` and
storing the result in a `static readonly` field. You then create standard C#
properties which get/set the appropriate `PerspexProperty`.

Here's how the `Border` control defines its `Background` property:

```c#
    public static readonly PerspexProperty<Brush> BackgroundProperty =
        PerspexProperty.Register<Border, Brush>(nameof(Background));

    public Brush Background
    {
        get { return GetValue(BackgroundProperty); }
        set { SetValue(BackgroundProperty, value); }
    }
```

The `PerspexProperty.Register` method also accepts a number of other parameters:

- `defaultValue`: This gives the property a default value. Be sure to only pass
value types and immutable types here as passing a reference type will cause the
same object to be used on all instances on which the property is registered.
- `inherits`: Specified that the property's default value should come from
the parent control.
- `defaultBindingMode`: The default binding mode for the property. Can be set to
`OneWay`, `TwoWay`, `OneTime` or `OneWayToSource`.
- `validate`: A validation/coercion function of type
`Func<TOwner, TValue, TValue>`. The function accepts the instance of the class
on which the property is being set and the value and returns the coerced value
or throws an exception for an invalid value.

## Using a PerspexProperty from Another Class

Sometimes the property you want to add to your control already exists on another
control, `Background` being a good example. To register a property defined on
another control, you call `PerspexProperty.AddOwner`:


```c#
    public static readonly PerspexProperty<Brush> BackgroundProperty =
        Border.BackgroundProperty.AddOwner<Panel>();

    public Brush Background
    {
        get { return GetValue(BackgroundProperty); }
        set { SetValue(BackgroundProperty, value); }
    }
```

*Note: Unlike WPF, a property must be registered on a class otherwise it cannot
be set on an object of that class.*

## Readonly PerspexProperties

To create a readonly `PerspexProperty` you use the
`PerspexProperty.RegisterDirect` method. Here is how `Visual` registers the
readonly `Bounds` property:

```c#
    public static readonly PerspexProperty<Rect> BoundsProperty =
        PerspexProperty.RegisterDirect<Visual, Rect>(
            nameof(Bounds),
            o => o.Bounds);

    private Rect _bounds;

    public Rect Bounds
    {
        get { return _bounds; }
        private set { SetAndRaise(BoundsProperty, ref _bounds, value); }
    }
```

As can be seen, readonly properties are stored as a field on the object. When
registering the property, a getter is passed which is used to access the
property value through `GetValue` and then `SetAndRaise` is used to notify
listeners to changes to the property.

## Direct PerspexProperties

As its name suggests, `RegisterDirect` isn't just used for registering readonly
`PerspexProperties`. You can also pass a *setter* to `RegisterDirect` to expose
a standard C# property as a `PerspexProperty`.

A standard `PerspexProperty` which is registered using
`PerspexProperty.Register` maintains a prioritized list of values and bindings
that allow styles to work. However, this is overkill for many properties, such
as `ItemsControl.Items` - this will never be styled and the overhead involved
with standard `PerspexProperties` is unnecessary.

Here is how `ItemsControl.Items` is registered:

```c#
    public static readonly PerspexProperty<IEnumerable> ItemsProperty =
        PerspexProperty.RegisterDirect<ItemsControl, IEnumerable>(
            nameof(Items),
            o => o.Items,
            (o, v) => o.Items = v);

    private IEnumerable _items = new PerspexList<object>();

    public IEnumerable Items
    {
        get { return _items; }
        set { SetAndRaise(ItemsProperty, ref _items, value); }
    }
```


Direct `PerspexProperties` are a lightweight version of standard
`PerspexProperties` that support the following:

- PerspexObject.GetValue
- PerspexObject.SetValue for non-readonly properties
- PropertyChanged
- Binding (only with LocalValue priority)
- GetObservable
- AddOwner
- Metadata

They don't support the following:

- Validation/Coercion (although this could be done in the property setter)
- Overriding default values.
- Inherited values

## When to use a Direct vs a Standard PerspexProperty

Direct `PerspexProperties` have advantages and disadvantages:

Pros:
- No additional object is allocated per-instance for the property
- Property getter is a standard C# property getter
- Property setter is is a standard C# property setter that raises an event.

Cons:
- Cannot inherit value from parent control
- Cannot take advantage of Perspex's styling system
- Property value is a field and as such is allocated whether the property is
set on the object or not

So use direct properties when you have the following requirements:
- Property will not need to be styled
- Property will usually or always have a value
