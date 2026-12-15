# Lessons from real integrations

What we learned putting Ripple into Acid's own games: a football manager sim, a football match game and
a ski racing game. It is for anyone using Ripple in a game or working on Ripple itself. Dates are when the
lesson was learned.

Ripple is the state-sync member of the Harbor family: [Current](https://acidgorgon.github.io/Current/)
(networking), Ripple (state sync), [Anchor](https://acidgorgon.github.io/Anchor/) (saving),
[Tide](https://acidgorgon.github.io/Tide/) (motion) and [Lighthouse](https://acidgorgon.github.io/Lighthouse/)
(profiling).

## 1. Why Ripple exists

The football manager sim had a coin tick: once a second every player's Cash went up. The old data stack
replicated by setting whole top-level keys, and the server rebuilt each player's whole club view (hundreds
of owned cards, about 35 derived fields each, plus a deep diff) just to send the new Cash. At 50 players
that was the biggest server cost, and on the client the same tick rebuilt the whole UI view and fired every
listener (a 39 to 71 ms hitch, traced live). One changed number should cost one small patch. That is
Ripple's whole job (2026-11-16).

## 2. Design rules for the library

- **Very easy to use** (Acid's first ask). Write a schema, run one command, then read and write plain
  fields: `club.Cash += 50`. No actions, reducers or manual "mark dirty" calls.
- **Schema first.** State serializes to buffers from the schema. Per-field dirty bits, one patch per state
  per frame, encoded once and copied to each subscriber; maps send only changed keys.
- **Wrap the table, never replace it.** `Ripple.X.new(player, profile.Data)` keeps `profile.Data` a plain
  table, so ProfileStore or Anchor saves it with no glue. This seam was agreed with Anchor: Anchor never
  replaces `profile.Data`, and Anchor's trade patches write through Ripple states (`opts.Live`) so clients
  see them (2026-11-16). See [Saving](./guide/saving.md).
- **Fields are UI sources.** Acid's client stack is Vide + UI Labs, so every field must work as a Vide
  source (see [Vide](./guide/vide.md)).
- **Rides on Current** when the game uses it (see [Riding on Current](./guide/current.md)).
- **Made with Claude notice.** README and docs home keep the short notice: "**Made with Claude.** Most of
  Ripple was written with [Claude](https://claude.ai), Anthropic's AI, to speed up my own Roblox workflow.
  Issues and pull requests are welcome." README: a `> [!NOTE]` alert after the intro. Docs home: a
  `::: tip Made with Claude` block right after the frontmatter. Every Harbor library and every docs rebuild
  keeps it (Acid 2026-11-16).

## 3. Integration lessons

### Put only what the client reads in the schema

The football manager sim's old stack replicated all ~85 save keys, but the client read about 14. When you
move to Ripple, start from what the client actually reads, not from the save template. Everything else
stays a server-only field or is not in the schema at all. This is where most of the byte saving comes from.

### Move derived fields to the client

Fields that are pure functions of other fields (a card's display stats, a price that depends on Cash)
should be computed on the client from the replicated raw fields. Replicating them means every Cash change
dirties hundreds of derived values.

### Replace the old data facade in steps

The football manager sim kept its old data facade (hundreds of call sites) and made it write through the
Ripple state, behind a switch. The client store was fed from Ripple instead of the old remote. That let
the switch flip back to the old path at any time, and the old library was removed only later. Do not
rewrite every call site in one go.

### Attributes that stay attributes

In the football match game, every mirrored player/bot/server key moved to Ripple only, but a few
per-frame movement values (last dribble time, a "running straight since" stamp) stayed attributes. Values
read by the engine or by per-frame client code on other players' characters can be cheaper and simpler as
attributes. Move state, not every number.

### Regenerate after every Ripple or schema update

The generated modules contain Ripple's runtime. After a Ripple upgrade, regenerate (`ripple game.ripple
--out dir`), or the game keeps the old runtime. Keep the server module away from clients (see
[Getting started](./guide/getting-started.md)).

### Running the CLI without a release asset

If a release has no binary for your platform, or `rokit install` fails (cloud containers often cannot
reach the GitHub API), run it from source: `lune run src/init.luau -- game.ripple --out dir`.

### Turn it on behind a switch

Each Harbor game put Ripple behind a switch (for example `LibsConfig.Ripple`) with a Studio override
attribute. All switches off must equal the live game exactly; test that path too. Migrate in a test place
first.

## 4. Studio gotchas

- `require()` from a Studio command or plugin (for example an `execute_luau` tool) gets a **separate copy**
  of the module: a client store shows its defaults and server reads return nil. Read live state through
  instances, attributes, a debug module or the game's own HUD instead.
- The Rojo panel can say Connected after a Play stop and still not push a disk edit. Check the source in
  Studio after a sync you depend on.

## 5. Benchmarks, honestly

- Counting Roblox's own table serialization matters. In Studio, `FireClient` with a 300-card table cost
  about 0.3 ms; a buffer about 3 us. A mock that hides that cost makes table-based libraries look cheap.
- Where every library sends one remote call per player per second (the Cash tick), all of them roughly tie.
  Ripple wins on churn, joins and shared match state. Say so in comparisons (see [Benchmarks](./benchmarks.md)).
