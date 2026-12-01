# Lab 12 — Reflection

**Today:** code that reads code while it runs. First a feature driven by an attribute you wrote. Then the thing that has graded you since week 3: a test runner. This time it's yours.

**Required feature (matrix row 12):** an attribute-driven feature, and your own miniature test runner

> **In your project:** open your theme's spec ([the 21 themes](https://github.com/x86bogdan/fcpl-2026/blob/main/themes/README.md)) → *What each session adds* → row **12** (your own idea: the required feature above, said for your app). Before you write code, put three lines in your README: which of your classes change today, what they do in your app, and where you'll see it working.

> **Minimum path: the four steps that earn the contract, in order.**
> 1. `[Show("…")]`: an attribute of your own, on at least two properties of every kind (§1)
> 2. `Describe`: one row per labelled property, found by reflection (§2)
> 3. `Run`: find the marked methods, a new instance each, `Invoke`, catch, unwrap, await (§3)
> 4. `RunAll` + three `[Check]`s of your own, then push (§4, §6)
>
> Everything else (the console commands in §5, the stretch) is *if there is time*.

---

## What you build today

**Start with the wiring: it is today's to-do list.** In `src/Capstone.Core/Wiring/`, create `public sealed class Lab12Wiring : ILab12Wiring { }`, then let the IDE write the members for you (Rider: **Alt+Enter → Implement missing members**; Visual Studio and VS Code: **Ctrl+. → Implement interface**). Every member starts as `throw new NotImplementedException()`: Lab 12 turns from *not started* to red, and each one you fill in turns its checks green. Every wiring member is one line. The work is in the classes it points at.

| You write | Where | Wiring member that points at it | Brief | Checks |
|---|---|---|---|---|
| nothing new | | `KindTypes`, `CreateOfKind`: the same as your Lab 04 wiring | — | — |
| your label attribute (the reference: `ShowAttribute`), on two or more properties of every kind | `Capstone.Core` | `LabelAttribute => typeof(ShowAttribute)` | §1 | Your label attribute (5) |
| `Describe(object item)`, a static method in a class of your own | `Capstone.Core` | `Describe(item)` calls it | §2 | `Describe` (7) |
| `Run(fixture, marker)`, in a class of your own (the reference: `CheckRunner`) | `Capstone.Core` | `Run(…)` calls it | §3 | Your runner (14) |
| `RunAll(assembly, marker)`, in the same class | `Capstone.Core` | `RunAll(…)` calls it | §4 | `RunAll` (2) |
| your check attribute (the reference: `CheckAttribute`) | `Capstone.Core` | `CheckAttribute => typeof(CheckAttribute)` | §4 | Your own checks (4) |
| three or more `[Check]` methods about your model, in a class of their own | `Capstone.Core` | — (the tests find them with your attribute) | §4 | Your own checks (4) |
| `--check` and `--show` in the console app | `Capstone.App` | — | §5 | **none**: optional, you can show it to me |

**The tests hand your runner classes it has never seen. Your theme decides which properties a person should see and what your three checks prove about your model.** That's your three README lines, and your runner running your checks is what you show me.

## 0. Start (5 min)

**On a lab PC (browser only, no git):** your repository on GitHub → **Code → Download ZIP** → extract it → open the folder in Rider. Then, in **Rider's terminal** (**Alt+F12**):

```
sh sq.sh update
dotnet tool restore
sh sq.sh test
```

**On your laptop, with git:** in your repository folder,

```
git pull
sq update          (Linux/macOS: sh sq.sh update)
dotnet tool restore
sq test
```

Lab 12 shows as *not started*; Labs 02–11 should still be green.

`dotnet tool restore` now also installs **`ilspycmd`**, a decompiler. Try it on your own code before anything else:

```
dotnet build src/Capstone.Core
dotnet ilspycmd src/Capstone.Core/bin/Debug/net9.0/Capstone.Core.dll -t Capstone.Core.Model.Pokemon
```

(Use one of *your* types.) That's your C#, rebuilt from the compiled file. Look for what you didn't write: the hidden backing field behind every `{ get; init; }`, the class your `yield return` turned into. Those are what the tests have been looking at all semester.

**Looking for the syntax?** The [C# phrasebook](https://x86bogdan.github.io/fcpl-2026/cheatsheet/#lab12) has today's C# next to Java and C++, with the errors you're likely to meet.

## 1. An attribute of your own (10 min)

An attribute is a class. Putting one on something stores a note in the compiled assembly. **It does nothing by itself.** It only matters because some code goes looking for it. `[JsonPropertyName]` works because `System.Text.Json` reads it. `[Fact]` works because xUnit reads it. Today you write both halves.

```csharp
[AttributeUsage(AttributeTargets.Property)]            // where it may go: the compiler enforces it
public sealed class ShowAttribute(string label) : Attribute
{
    public string Label { get; } = label;              // required, so it's in the constructor
}
```

Put it on the properties of your model that a person should see: **at least two on every kind**. One on the base class counts for all of them.

```csharp
[Show("Species")] public required string Species { get; init; }
[Show("Trainer")] public required Trainer Keeper { get; init; }
```

Name yours whatever fits (`[Column]`, `[Label]`, `[Display]`), but **write it yourself** in `Capstone.Core`. `System.ComponentModel`'s attributes don't count. The only rule the tests hold you to: **the label is the constructor's first argument, and it's a string.**

## 2. `Describe`: the feature it drives (15 min)

```csharp
public static IReadOnlyList<DetailRow> Describe(object item)
{
    ArgumentNullException.ThrowIfNull(item);
    var rows = new List<DetailRow>();
    foreach (var property in item.GetType().GetProperties())       // public, instance, inherited too
    {
        var show = property.GetCustomAttribute<ShowAttribute>();
        if (show is null) continue;
        rows.Add(new DetailRow(show.Label, property.GetValue(item)?.ToString() ?? ""));
    }
    return rows;
}
```

It never names one of your types. **It works on any object**, and the tests check exactly that: they build a class *while the tests run* (it didn't exist when your code was compiled), put your attribute on two of its three properties, and ask `Describe` about it. A `switch` over your own types can't answer. Only reflection can.

**The value is `ToString()`.** A property whose type has no `ToString()` of its own shows as its type's name (`Capstone.Core.Model.Trainer`). Give that type a `ToString()`.

## 3. The runner (25 min)

Open `contracts/SharpQuest.Contracts.Tests/Support/StudentCode.cs` first. `GetTypes()`, `IsAssignableFrom`, `Activator.CreateInstance`: that's how every test since week 2 found your code. A runner is the same thing, pointed at methods.

`Run(Type fixture, Type marker)` runs every **public** method of `fixture` that carries `marker`. It works for *any* marker, because the tests hand you attributes of their own. The loop:

```csharp
foreach (var method in fixture.GetMethods())                       // public; instance, static, inherited
{
    if (!method.IsDefined(marker)) continue;
    // skipped? can't be run? then: a fresh instance, Invoke, and look at what happened
}
```

Each rule below is a check. Each one is something xUnit does, and something that's easy to get wrong:

| Rule | How |
|---|---|
| **A fresh instance for every check** | `Activator.CreateInstance(fixture)` *inside* the loop. That's why an xUnit test class's constructor runs before every test |
| **A throw is a failure, and it doesn't stop the run** | `try`/`catch` around *each* check, not around the loop |
| **Report the check's own exception** | `Invoke` wraps it in a `TargetInvocationException`. The real one is `.InnerException`. `Activator.CreateInstance` wraps too |
| **Await a returned `Task`** | An `async` method doesn't throw when you call it. It returns a `Task` that fails later. `if (returned is Task t) t.GetAwaiter().GetResult();` |
| **A check with parameters can't run** | `method.GetParameters().Length > 0` → `Failed`, with a message saying why |
| **Skip** | If the marker has a `string Skip` property and it's set, the check is `Skipped` and never runs. You don't know the marker's type when you compile, so ask for the property by name: `marker.GetProperty("Skip")?.GetValue(attribute)` |
| **Static checks run; private ones don't** | `Invoke(null, null)` for a static method. `GetMethods()` without `NonPublic` already skips private ones |
| **Bad arguments** | null → `ArgumentNullException`; a marker that isn't an attribute → `ArgumentException` |

> **About that `await` rule.** This course's own offline test harness didn't have it for seven labs. Every failing `async` test reported as a pass, and nobody noticed, because until Lab 08 there were no async tests. One missing line.
>
> **And about blocking.** In Lab 09 a check refused `.Result` in a view model, because it freezes the window. A console runner has no window and nothing else to do while it waits, so here, blocking is right. `GetAwaiter().GetResult()` rather than `.Wait()`: it rethrows the check's own exception, not an `AggregateException` around it.

## 4. `RunAll`, and checks of your own (10 min)

`RunAll(Assembly, Type marker)`: every class in the assembly that has at least one marked method, run with `Run`. **Skip abstract classes** (you can't create them); a class that derives from one runs the checks it inherits.

Then write your own `[Check]` attribute (`[AttributeUsage(AttributeTargets.Method)]`) and **at least three checks about your model**, in a class of their own in `Capstone.Core`:

```csharp
public sealed class PokedexChecks
{
    private readonly Pokedex _pokedex = new();       // fresh per check: your runner makes a new PokedexChecks each time

    [Check]
    public void A_taken_id_is_refused()
    {
        _pokedex.Add(Wild("pkmn-054"));
        try { _pokedex.Add(Wild("pkmn-054")); } catch (ArgumentException) { return; }
        throw new InvalidOperationException("the same Id was added twice");
    }
}
```

A check fails by throwing. That's all `Assert.Equal` has ever done. **They have to call your own code** (the tests read the compiled checks to make sure), and they have to pass.

## 5. Use them (5 min, optional)

In `Capstone.App`, two commands:

```
dotnet run --project src/Capstone.App -- --check            # your runner, your checks: PASS in green, FAIL in red
dotnet run --project src/Capstone.App -- --show pkmn-025    # one item's details, from its labels
```

Then add `[Show]` to one more property and run `--show` again. **The screen changed, and you didn't touch the screen.** That's what "attribute-driven" means. If you have Lab 09's window, a details panel bound to `Describe(selected)` gets the same for free.

## 6. Push (5 min)

```
sq test
git add . && git commit -m "Lab 12: reflection" && git push
```

**No git (lab PC)?** `sh sq.sh test`, then `sh sq.sh upload`, then **Add file → Upload files** on your repository's page: drag in what it gathered, **Commit changes**. Step by step: [working on a lab PC](https://github.com/x86bogdan/fcpl-2026/blob/main/LAB-PC.md).

**On time** means green in your repository's **Actions** tab by **Friday 23:59** this week, whichever group you're in. After that it's late work, worth up to 8.

## Done means

See `ACCEPTANCE.md`. In short: Lab 12 at full marks, Labs 02–11 still green, CI green, and your runner running your checks in front of me.

## Stretch

**Run your xUnit tests with your runner.** In `tests/Capstone.Tests`, which does know xUnit: `CheckRunner.Run(typeof(PokemonTests), typeof(FactAttribute))`. Compare it with `dotnet test`. Which tests does your runner get wrong, and why? (Hint: `[Theory]` is a `[Fact]` with arguments.)

Or: **order.** `[Show("Level", Order = 3)]`: an optional named property, and `Describe` sorts by it. Or **time each check** with a `Stopwatch` and print the slowest.

---

**Next: S13 and S14.** No new lab. Recovery for missed labs, and the enrichment talks you vote for today.
