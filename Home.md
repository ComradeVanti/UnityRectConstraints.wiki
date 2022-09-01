Welcome to the UnityRectConstraints wiki!

Below you find examples of how to work with the package. This guide assumes you know [Androids Constraint Layout](https://developer.android.com/develop/ui/views/layout/constraint-layout) but whill hopefully also make sense intuitively.

First: the API. Everything you will be interacting with, is located on the `Constrain` class, which is found in the `Dev.ComradeVanti.RectConstraints` namespace. To create a constrained rectangle, use the `Rectangle` method, like this:

```csharp
private void OnGUI()
{
  var rect = Constrain.Rectangle();
  EditorGUI.DrawRect(rect, Color.green);
}
```

The above call will create a `Rect` at (0, 0) with size (0, 0). In order to create usefull `Rect` objects, we will create constraints and pass them to the `Rectangle` method. All constraints are optional and can be mixed and matched as necessary. The different results will be described below.

Let's first create a rect that fills the whole window.

```csharp
var rect = Constrain.Rectangle(
  top: Constrain.toTop.OfWindow,
  right: Constrain.toRight.OfWindow,
  bottom: Constrain.toBottom.OfWindow,
  left: Constrain.toLeft.OfWindow);
```

Notice the usage of [named arguments](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/named-and-optional-arguments)
to indicate which constraints should be set at which side.

This results in the created rectangle filling the entire window, in this case, the game-view:
![image](https://user-images.githubusercontent.com/31240807/187894504-25590ad4-3341-4d16-92cc-5795f9cf6ae5.png)

Next I will add some padding, like this:

```csharp
var rect = Constrain.Rectangle(
  top: Constrain.toTop.OfWindow.WithOffset(50),
  right: Constrain.toRight.OfWindow.WithOffset(100),
  bottom: Constrain.toBottom.OfWindow.WithOffset(50),
  left: Constrain.toLeft.OfWindow.WithOffset(100));
```

![image](https://user-images.githubusercontent.com/31240807/187894863-7a7d48cf-2d32-41bc-bbdf-07916ab06fd4.png)

As a next step I want to add a little "button" that floats next to the right edge of the large rectangle. I can do that like this:

```csharp
var button = Constrain.Rectangle(
  top: Constrain.toTop.Of(rect),
  left: Constrain.toRight.Of(rect).WithOffset(10),
  width: Constrain.ToSize(20),
  height: Constrain.ToSize(20));
EditorGUI.DrawRect(button, Color.red);
```

![image](https://user-images.githubusercontent.com/31240807/187895556-c937d3ca-707a-460e-a277-5e3e36b15f0d.png)

Here I used `left: Constrain.toRight.Of(rect)` to stick the button to the outside of the left edge of the large rectangle. I also used `Constrain.ToSize` to specify explicit sizes.

I hope you get the idea from this. In general you can say, that there are two axies; horizontal and vertical. Each axis, has 3 values you can choose to set; it's start, end and size. For horizontal these are `left`, `right` and `width` and for vertical `top`, `bottom` and `height`. You can set all, none or any of these constraints. The results for a particular axis are listed below.

- Start and size -> Puts the axis at the specified position with the specified size. Offsets are applied to the right/down
- Start and end -> Spans the axis between the two positions
- Size and end -> Puts the axis at the specified position with the specified size. Offsets are applied to the left/up
- Start, size and end -> Centers the axis between the two positions with the specified size

There are also some combinations that aren't really useful.

- No constraints -> Puts the axis at position 0 with 0 size
- Only start -> Puts the axis at the specified position with 0 size. Offsets are applied to the right/down
- Only size -> Puts the axis at position 0 with the specified size
- Only End -> Puts the axis at the specified position with 0 size. Offsets are applied to the left/up

