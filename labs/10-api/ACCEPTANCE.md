# Lab 10 — Done means

## Automatic (Contract, 40%)

`sq test` shows:

```
 OK   Lab 02       36/36    contract ≈ 4.0 / 4
 …
 OK   Lab 09       43/43    contract ≈ 4.0 / 4
 OK   Lab 10       40/40    contract ≈ 4.0 / 4
```

…and the latest run in your repository's **Actions** tab is green. Only the CI run counts.

Each of the 40 checks starts your API on a free port and talks to it over HTTP. That's the same thing any client sees, and nothing else:

| Group | Checks |
|---|---|
| Reading (8) | every item listed, **in store order** · an empty store is `200 []` · the answer says it's JSON · **every field survives the list** · one item by Id · every field survives one item · **an unknown Id is 404, not 200 with null** · every kind survives the wire |
| Changing (15) | POST adds to the store · **201 with a Location** · the Location leads to the item · the answer is the item · every kind can be posted and read back · a posted item shows up last · **a taken Id is 409, not 500** · text that isn't JSON is 400 · `{}` is 400 · an empty body is 400 · **nothing a client sends is ever a 500** · DELETE is 204 and removes it · then it's 404 · deleting what isn't there is 404 · deleting twice is 404 the second time |
| Dependency injection (6) | the store is registered **as `IItemStore`** · **as a singleton** · **your endpoints use the store they are given** · what one request adds the next one sees · two apps share nothing · the store comes from `Capstone.Core` |
| The key (9) | reading needs no key · adding without a key is 401 · with the wrong key is 401 · **the key comes from configuration** · deleting without a key is 401 · **with no key configured, nothing can be changed** · an empty key is refused · **no string in your code works as a key** · no key in any `appsettings` file |
| The split (2) | `Capstone.Core` has never heard of HTTP · the API never blocks on a task |

## By hand

- [ ] **The API runs on your machine**, started with `dotnet run --launch-profile http`. This is required feature row 10
- [ ] `GET /items` in the browser shows your items
- [ ] Your `.http` file: a POST **without** the key answers 401, and **with** it, 201
- [ ] `git log -p` has never contained the key, and there's no `.env` in `git status`
- [ ] *(stretch)* a hundred POSTs at once, and what you found

## Example (Pokédex reference)

`dotnet run --launch-profile http`, and `GET /items` shows the four Pokémon from `data/seed.json` read by the Lab 08 loader. The `.http` file adds an Eevee (201, `Location: /items/pkmn-133`), adds it again (409), tries Mewtwo with no key (401) and deletes the Eevee (204). With no key configured, the console says so at startup and every change answers 401.

`CatalogueApi.cs` is about eighty lines, most of them comments. The key check is `ApiKey.cs`: a pure function with three unit tests of its own, and a ten-line filter.
