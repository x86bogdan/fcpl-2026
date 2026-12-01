# Lab 10 — A web API

**Today:** the same model, the same store, and a third front end — the first one that answers somebody who isn't you.

**Required feature (matrix row 10):** four endpoints + dependency injection + no secrets in source

> **In your project:** open your theme's spec ([the 21 themes](https://github.com/x86bogdan/fcpl-2026/blob/main/themes/README.md)) → *What each session adds* → row **10** (your own idea: the required feature above, said for your app). Before you write code, put three lines in your README: which of your classes change today, what they do in your app, and where you'll see it working.

---

## What you build today

**First the project (§1), then the wiring: it is today's to-do list.** This lab's wiring lives in the API project, not in `Capstone.Core`. In `src/Capstone.Api/Wiring/`, create `public sealed class Lab10Wiring : ILab10Wiring { }`, then let the IDE write the members for you (Rider: **Alt+Enter → Implement missing members**; Visual Studio and VS Code: **Ctrl+. → Implement interface**). Every member starts as `throw new NotImplementedException()`: Lab 10 turns from *not started* to red, and each one you fill in turns its checks green. Work down the table.

| You write | Where | What it is | Brief | Checks |
|---|---|---|---|---|
| the `Capstone.Api` project | `src/Capstone.Api/` | `dotnet new web`, added to the solution, referencing `Capstone.Core` | §1 | everything: it must compile |
| `Lab10Wiring`: `CreateStore`, `CreateSample`, `CreateMapper` | `Capstone.Api/Wiring/` | one line each, the same as your Lab 02 wiring | §1 | — |
| `Lab10Wiring`: `KindTypes`, `CreateOfKind` | `Capstone.Api/Wiring/` | one line each, the same as your Lab 04 wiring | §1 | — |
| `Lab10Wiring`: `AddServices`, `MapEndpoints` | `Capstone.Api/Wiring/` | one line each, calling the two methods below | §1 | — |
| `AddCatalogue(this IServiceCollection)` | a static class in `Capstone.Api` (the reference calls it `CatalogueApi`) | registers your store as `IItemStore`, a singleton, and the enum converter | §2, §3 | Dependency injection (6) |
| `MapCatalogue(this IEndpointRouteBuilder)` and its four handlers | the same class | `GET /items`, `GET /items/{id}`, `POST /items`, `DELETE /items/{id}` | §2 | Reading (8), Changing (15) |
| the key filter | a class of its own (the reference: `ApiKey`) | guards POST and DELETE; the key comes from configuration only | §4 | The key (9) |
| `Program.cs` | `Capstone.Api` | five lines that call `AddCatalogue` and `MapCatalogue` | §1 | — |
| a `.http` file | `Capstone.Api` | your client for the two endpoints a browser can't send | §5 | **none**: you show it to me |

**The tests call the four endpoints. Your theme decides what travels over them**: your items, in your mapper's JSON. That's your three README lines, and your `.http` file is what you show me.

## 0. Start (5 min)

**On a lab PC (browser only, no git):** your repository on GitHub → **Code → Download ZIP** → extract it → open the folder in Rider. Then, in **Rider's terminal** (**Alt+F12**):

```
sh sq.sh update
sh sq.sh test
```

**On your laptop, with git:** in your repository folder,

```
git pull
sq update          (Linux/macOS: sh sq.sh update)
sq test
```

Lab 10 shows as *not started*; Labs 02–09 should still be green.

**Looking for the syntax?** The [C# phrasebook](https://x86bogdan.github.io/fcpl-2026/cheatsheet/#lab10) has today's C# next to Java and C++, with the errors you're likely to meet.

## 1. A third front end (10 min)

You have a console app that prints your store and a window that shows it. Today the store answers questions over HTTP. Nothing in `Capstone.Core` changes: an API is one more way of looking at the same model.

```
dotnet new web -o src/Capstone.Api -f net9.0
dotnet sln SharpQuest.slnx add src/Capstone.Api
dotnet add src/Capstone.Api reference src/Capstone.Core
dotnet run --project src/Capstone.Api --launch-profile http
```

Open the address it prints. "Hello World!" is an HTTP response to a GET request. Everything else today builds on that one line in `Program.cs`.

> **`-f net9.0`, on every machine.** The lab PCs have .NET 9 and the whole repository builds for it. Without `-f`, a laptop with the .NET 10 SDK writes `net10.0` into the new project file, and then the lab PCs and the GitHub check can't build it. If that already happened, open `src/Capstone.Api/Capstone.Api.csproj` and change `net10.0` to `net9.0` (or delete the `<TargetFramework>` line: `Directory.Build.props` sets it for every project).

> **`--launch-profile http`, not https.** The https profile needs a trusted development certificate, and on Linux that takes a lot more than one command. Plain http on your own machine is fine for today. In `Properties/launchSettings.json` you can delete the `https` profile.

**The project must be called `Capstone.Api` and live in `src/Capstone.Api/`.** From the moment it exists, the tests build it, **so it's part of the graded build, like `Capstone.Core`**. If it doesn't compile, every lab goes red, not just this one. Keep it compiling. *(The window from Lab 09 is different: nothing grades it, so it can't break anything.)*

### How this lab is graded

The tests don't read your endpoints. They **call** them. Each check starts a real web server around your code on a free port, sends real HTTP requests, and reads the status codes, headers and JSON that come back, which is all any client of your API will ever see.

To let them do that, put your setup in two methods that `Program.cs` calls, and point your wiring at the same two:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddCatalogue();      // what the endpoints need
var app = builder.Build();
app.MapCatalogue();                   // the endpoints
app.Run();
```

```csharp
// src/Capstone.Api/Wiring/Lab10Wiring.cs
public void AddServices(IServiceCollection services) => services.AddCatalogue();
public void MapEndpoints(IEndpointRouteBuilder endpoints) => endpoints.MapCatalogue();
```

So the tests start the same app you run. This lab's wiring lives in **`Capstone.Api`**, not in `Capstone.Core`, which is a first: your domain library shouldn't know HTTP exists, and one check makes sure it doesn't.

**The JSON on the wire is your mapper's JSON.** The tests POST exactly what your Lab 02 mapper writes, and read every answer back with it. So the DTO you fixed in Lab 08, the one that carries every field of every kind, is the DTO your endpoints return. Lab 08's bug was handing the domain object straight to the serializer, which writes only what `IItem` declares. On the wire that bug comes back as a JSON object with an id, a name and nothing else.

## 2. Four endpoints (25 min)

| Request | Answer when it works | Answer when it doesn't |
|---|---|---|
| `GET /items` | **200** and a JSON array, in store order | — (an empty store is `200 []`) |
| `GET /items/{id}` | **200** and the item | **404**: no such Id |
| `POST /items` | **201**, a `Location: /items/{id}` header, and the item | **400** not a valid item · **409** Id taken · **401** no key |
| `DELETE /items/{id}` | **204** | **404** nothing to delete · **401** no key |

```csharp
public static IEndpointRouteBuilder MapCatalogue(this IEndpointRouteBuilder app)
{
    var items = app.MapGroup("/items");
    items.MapGet("", List);
    items.MapGet("/{id}", GetOne);
    // POST and DELETE come in step 4, behind the key
    return app;
}

static Results<Ok<PokemonDto>, NotFound> GetOne(string id, IItemStore store) =>
    store.FindById(id) is Pokemon p
        ? TypedResults.Ok(PokemonMapper.ToDto(p))
        : TypedResults.NotFound();
```

Three rules, each checked:

1. **The status code is the answer.** The body is only the detail. `Results.Ok(store.FindById(id))` answers **200 with `null`** for an Id that doesn't exist, so every client has to open the body to find out nothing was found. That's a 404.
2. **Never answer a 500 for the client's mistake.** 5xx means "the server broke". Text that isn't JSON, `{}`, and a duplicate Id are all the client asking badly, so they get a 4xx. Your store *throws* on a duplicate, and an exception that escapes the endpoint becomes a 500. Check first and answer **409**.
3. **Your enums need a converter.** Your mapper writes `"Fire"`; ASP.NET expects `3` unless you tell it otherwise:

```csharp
services.ConfigureHttpJsonOptions(o => o.SerializerOptions.Converters.Add(new JsonStringEnumConverter()));
```

Try `GET /items` in the browser. That's a real client.

## 3. Dependency injection (15 min)

Look at `GetOne` again. It never says `new Pokedex()`. It says *I need an `IItemStore`*, and ASP.NET hands it one. The handler's parameters come from three places: the route (`id`), the body (the DTO) and the **container** (the store). That last one is dependency injection, and you register what goes in it:

```csharp
public static IServiceCollection AddCatalogue(this IServiceCollection services)
{
    services.AddSingleton<IItemStore, Pokedex>();
    services.ConfigureHttpJsonOptions(/* … */);
    return services;
}
```

| Registration | How many | What that does to an in-memory store |
|---|---|---|
| `AddSingleton` | one, for the life of the app | ✔ what you want |
| `AddScoped` | one per request | every request starts empty |
| `AddTransient` | one per *ask* | every request starts empty, and so does every handler in it |

**How the tests know you used it:** they register a store of their own *after* yours, then list the items. If your endpoints asked the container, they get the test's store and list the test's items. If they made their own, they don't. You didn't have to plan for that. Swapping the store without touching the code that uses it is the whole point of DI.

Two more checks here: the store is registered **as `IItemStore`** (the interface, so it can be swapped), and there is no `static` store behind it, since two copies of your app must share nothing.

## 4. The key (15 min)

Reading is public. Changing needs a key, sent in the `X-Api-Key` header.

**The key is never in your code.** Not in a `.cs` file, and not in `appsettings.json` either: that file is committed, so it counts as source. `WebApplication.CreateBuilder` reads configuration in layers, each overriding the one before:

```
appsettings.json → appsettings.Development.json → user secrets → environment variables → command line
└──────── committed ─────────┘                    └──────────── not committed ────────────┘
```

On your machine:

```
cd src/Capstone.Api
dotnet user-secrets init
dotnet user-secrets set "Capstone:ApiKey" "any-long-random-string-you-like"
```

That lives in your user profile, outside the repository. On a server it would be an environment variable called `Capstone__ApiKey` (two underscores stand for the colon).

One filter, on a group, guards both endpoints that change things:

```csharp
var changes = items.MapGroup("").AddEndpointFilter(ApiKey.Require);
changes.MapPost("", Add);
changes.MapDelete("/{id}", Remove);
```

**No configured key means no.** The one-liner `presented == configured` is `true` when both are missing, so a server that has *lost* its key lets everyone in. It's checked, along with an empty key.

**Two more checks read your code.** Every string literal in `Capstone.Api` is tried as a key against a server with none configured, which catches `config["…"] ?? "dev-key"`. And every `appsettings*.json` is searched for `Capstone:ApiKey`.

## 5. A client (10 min)

A browser can only send GETs. For the rest, create a `.http` file: a text file of requests that Visual Studio, Rider and VS Code (with the *REST Client* extension) can send with one click. The reference has one to copy, `Capstone.Api.http`: every endpoint, with the answer to expect.

The `.http` file is committed, so **the key isn't in it either**. It reads the key from a `.env` file next to it (`CAPSTONE_KEY=…`), and `.env` is in `.gitignore`. Rider users: `http-client.private.env.json`, also ignored.

> **Optional: Swagger UI**, a page that turns your API into forms. It needs two packages, so put them in your `Directory.Packages.local.props`: `Microsoft.AspNetCore.OpenApi` 9.0.20 (the .NET 9 version: 10.x needs .NET 10, which the lab PCs don't have) and `Swashbuckle.AspNetCore.SwaggerUI` 10.2.3. Then `builder.Services.AddOpenApi();` and, inside `if (app.Environment.IsDevelopment())`, `app.MapOpenApi(); app.UseSwaggerUI(o => o.SwaggerEndpoint("/openapi/v1.json", "v1"));`. Open `/swagger`. *Development only*, because a map of your API is also a map for anyone attacking it.

## 6. Push (5 min)

```
sq test
git add . && git commit -m "Lab 10: a web API" && git push
```

**No git (lab PC)?** `sh sq.sh test`, then `sh sq.sh upload`, then **Add file → Upload files** on your repository's page: drag in what it gathered, **Commit changes**. Step by step: [working on a lab PC](https://github.com/x86bogdan/fcpl-2026/blob/main/LAB-PC.md).

**On time** means green in your repository's **Actions** tab by **Friday 23:59** this week, whichever group you're in. After that it's late work, worth up to 8.

Check `git status` before you commit. There should be no `.env` in the list.

## Done means

See `ACCEPTANCE.md`. In short: Lab 10 at full marks, Labs 02–09 still green, CI green, and your API running on your machine, answering your `.http` file.

## Stretch

**Send it a hundred requests at once.** Write a small console program, or a test, that POSTs 100 different items in parallel with `Task.WhenAll`. Then count. Your store is a singleton, which means one object shared by every request, **at the same time**. Find out what `List<T>` and `Dictionary<K,V>` do when two threads add at once, and decide what to do about it.

---

**Next session, S11:** a database. The same store, backed by SQLite instead of memory, and your API won't notice, which is exactly what `IItemStore` in the container was for.
