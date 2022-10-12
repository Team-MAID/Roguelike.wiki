The goal of this page is to describe the coding conventions we will use throughout the project.

## Variable Naming

> Private variable must start with a _ (underscore)

`private float _maxSpeed;`

> Variable that needs to be accessible from the UI of Unity in the Game Object properties **must** marked _private_ and **must** use the _[SerializeField]_ attribute. A _[SerializeField]_ **must** not start with a _ (underscore).
They can be marked as _public_ only if it makes sense in the class hierarchy (eg: a variable that needs to be _public_ to be accessed from another C# script).

`[SerializeField] private float maxSpeed;`

> To access a property/variable from another C# script, you **should** create a getter and/or a setter (according to the needs). If possible, no simple property _should_ be accessed directly.

```csharp
private float _maxSpeed;
private float MaxSpeed { get; }
```