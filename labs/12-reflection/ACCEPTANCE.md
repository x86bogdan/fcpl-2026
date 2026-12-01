# Lab 12 — Done means

## Automatic (Contract, 40%)

`sq test` shows:

```
 OK   Lab 02       36/36    contract ≈ 4.0 / 4
 …
 OK   Lab 11       32/32    contract ≈ 4.0 / 4
 OK   Lab 12       32/32    contract ≈ 4.0 / 4
```

…and the latest run in your repository's **Actions** tab is green. Only the CI run counts.

Your runner is run on classes the tests wrote, looking for attributes the tests wrote (`[Probe]`, `[Sweep]`). None of them is an xUnit test, so xUnit ignores them and only your runner finds them. `Describe` is asked about a class the tests **build while running**, with your attribute on it.

| Group | Checks |
|---|---|
| Your label attribute (5) | it's an attribute you wrote, in `Capstone.Core` · **`[AttributeUsage]` says properties** · its constructor takes the label · at least two labelled properties on every kind · no blank labels |
| `Describe` (7) | one row per labelled property, inherited ones included · the labels are the attribute's · the values are `ToString()` · nothing labelled → nothing · null is refused · **a class it has never seen: the right labels** · …and the right values |
| Your runner (14) | only marked methods run · a return passes · a throw fails · **the message is the check's own exception, not `TargetInvocationException`** · one failure doesn't stop the rest · **a fresh instance per check** · **an async check that fails after an `await` fails** · an async check counts only once it's finished · **`Skip` is read from the marker and the check never runs** · a check with parameters fails, the rest carry on · a constructor that throws fails its checks · static checks run, private ones don't · results named by class and method · bad arguments are refused |
| `RunAll` (2) | finds every fixture in an assembly and nothing else · skips abstract classes but runs what they pass down |
| Your own checks (4) | a `[Check]` attribute of your own, for methods · at least three checks found · **they all pass** · **they call your model** (read from the compiled code) |

## By hand

- [ ] **Your runner, running your checks, on your screen.** Required feature row 12. `--check`, or however your app starts it
- [ ] **Your attribute doing something visible.** Add a label to one more property, and it appears without touching the code that displays it
- [ ] *(optional)* your own code, decompiled with `dotnet ilspycmd`, and one thing in it you didn't write
- [ ] *(stretch)* your runner run on one of your xUnit test classes, and why it disagrees with `dotnet test`

## Example (Pokédex reference)

`[Show("Species", Order = 1)]` and friends on `Pokemon`; `[Show("Seen in")]` on `WildPokemon.Habitat`; `[Show("Trainer")]` on `CaughtPokemon.Keeper`, which is why `Trainer` now has a `ToString()`. `Details.Describe` is a ten-line LINQ query over `GetProperties()`.

`CheckRunner` is about sixty lines: `RunAll` → `Run` → one `try`/`catch` per check, `GetAwaiter().GetResult()` for a `Task`, and a loop that unwraps `TargetInvocationException`. `PokedexChecks` holds five checks and one skipped with a reason. `dotnet run --project src/Capstone.App -- --check` prints them in colour; `-- --show pkmn-025` prints Pikachu's details from the labels.

The reference's own checks caught one thing the contract can't: without `Trainer.ToString()` the Trainer row reads `Capstone.Core.Model.Trainer`. The contract only asks for `ToString()`, and that *is* `ToString()`. The check `The_details_show_who_caught_it` asks for `Misty`.
