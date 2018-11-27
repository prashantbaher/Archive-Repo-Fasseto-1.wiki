This page gives detail information about the "[Chat Message Title Bar Menu](https://www.youtube.com/watch?v=sSyCrAbe4IU&index=17&t=0s&list=PLrW43fNmjaQVYF4zgsD0oL9Iv6u23PI6M)" tutorial.

# Fixing the focus of cursor while opening of application

Go to `LogInPage.xaml` in `Fasetto.Word` project.

To fix this issue we need to create a `Attached Properties`.

For this create a new `Class.cs` file name `TextAttachedProperties.cs` inside _Attached Properties_ folder.

Changed the namespace in `TextAttachedProperties.cs` from `Fasetto.Word.AttachedProperties` -> `Fasetto.Word`.

Make this `class` a *public* class.

Rename the class name to `IsFocusedProperty`.

```c#
public class IsFocusedProperty
{
}
```
from `TextAttachedProperty`

```c#
public class TextAttachedProperty
{
}
```
Inherit this class from `BaseAttachedProperty<>`

Inside the `<>` pass `IsFocusedProerty` as *Parent* and `bool` as *Property*.

Add following xml comment to the class.

```c#
/// <summary>
/// Focuses (Keyboard focus) this element on load
/// </summary>
```

Now whole class look like

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Fasetto.Word
{
    /// <summary>
    /// Focuses (Keyboard focus) this element on load
    /// </summary>
    public class IsFocusedProperty : BaseAttachedProperty<IsFocusedProperty, bool>
    {

    }
}
```
Add following line inside the class

`override OnValueChanged`

This will override the method

