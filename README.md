### Hey, I'm Milyka 👋

I'm a backend & systems developer working mostly with **C# 13** and **.NET 10**.  
I enjoy building high-concurrency Discord bots, multiplayer game state machines, fast relational data layers (`SQLite` + `Dapper` / `EF Core`), and custom 2D server-side rendering pipelines with `SkiaSharp`.

---

### Pinned Projects

* **[KRLZ-Discord-Ecosystem](https://github.com/Milyka/KRLZ-Discord-Ecosystem)** — My main multi-project solution (`Bot.Core`, `Bot`, `Bot.Web` — ~34.8k LOC). Includes a `.NET 10` worker service, an `ASP.NET Core` web admin panel (OAuth2 + 30 REST endpoints), 63 `SQLite` tables across 5 embedded SQL migrations, 19 async `Dapper` repositories, hot backups via `VACUUM INTO`, `SkiaSharp` profile/leaderboard rendering, and a stateful multiplayer engine for 7 party games (*Mafia, Bunker, Spyfall, Codenames, Liar's Bar, Quiz, Raid Boss*).
* **[DiscordPosterBot](https://github.com/Milyka/DiscordPosterBot)** — Event announcement ("Afisha") & poll scheduling bot (~13k LOC). Uses a custom `SkiaSharp` compositor (`PosterRenderer`) to render `1280×720` posters on the fly with `NotoSans` typography, backed by a zero-ORM async `SQLite` store (`SqliteStore`) and background schedulers.
* **[DiscordEventBot](https://github.com/Milyka/DiscordEventBot)** — Event workspace orchestrator and staff-hierarchy moderation bot (~9.2k LOC) built on `.NET 10` and `Entity Framework Core`. Uses an async coalescing embed update queue (`EmbedUpdateQueueService`) to prevent Discord 429 rate limits during mass event sign-ups, provisions 4-channel event workspaces, and runs background cleanup workers.

---

### Stack & Tools I Use

`C# 13` · `.NET 10` · `ASP.NET Core` · `Entity Framework Core` · `Dapper` · `SQLite (WAL)` · `SkiaSharp` · `Discord.Net` · `Serilog` · `Linux / Bash`
