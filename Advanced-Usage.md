# Advanced Usage

`MarcusMedina.Units.Speed` is intentionally small — a `Speed` struct plus a set of extension methods. Most of what there is to know lives on the [API Reference](API-Reference) page. This page covers the parts that go beyond simple creation and conversion.

## Mixing unit families freely

Because every unit ultimately creates a `Speed` backed by metres per second, values from different namespaces can be combined directly:

```csharp
using MarcusMedina.Units.Speed.Metric;
using MarcusMedina.Units.Speed.Nautical;
using MarcusMedina.Units.Speed.US;

Speed total = 100.KilometersPerHour() + 10.Knots() + 5.MilesPerHour();
```

No conversion step is needed before adding — the struct itself is the common representation.

## Arithmetic and ratios

`Speed` supports `+`, `-`, and scaling by a plain `double` via `*` / `/`:

```csharp
Speed doubled = 50.KilometersPerHour() * 2;
Speed half    = 50.KilometersPerHour() / 2;
```

Dividing two `Speed` values (rather than a `Speed` by a `double`) returns a plain `double` ratio instead of another `Speed`:

```csharp
double ratio = 100.KilometersPerHour() / 50.KilometersPerHour(); // 2.0
```

## Comparisons and sorting

`Speed` implements `IComparable<Speed>` and `IEquatable<Speed>`, plus all six comparison operators (`<`, `>`, `<=`, `>=`, `==`, `!=`). This means a plain `List<Speed>` sorts correctly with `.Sort()` or LINQ's `.OrderBy(s => s)` — no custom comparer needed:

```csharp
var speeds = new List<Speed> { 30.KilometersPerHour(), 15.Knots(), 1.Mach() };
speeds.Sort();
```

## ToString formatting

`Speed.ToString()` renders the underlying metres-per-second value using invariant culture, e.g. `"27.78 m/s"`. It always reports in the base unit regardless of which unit the value was created from — convert explicitly first if you need a different unit in output.

## Keeping it honest

There's no implicit or explicit conversion operator between `Speed` and `double` — you always go through a named creation or conversion method (`120.KilometersPerHour()`, `speed.ToMilesPerHour()`). That's deliberate: it's the same discipline that keeps a truck from accidentally hitting five times the speed of light.
