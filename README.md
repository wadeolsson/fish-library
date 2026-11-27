# fish-library

Shared drop folder for finished fish. Anything in here shows up in the dive
game's menu the next time it scans (the **Rescan library** button, no restart).

One fish is a pair of files that share a base name:

```
skipjack-tuna.glb      the model
skipjack-tuna.json     its stats
```

```json
{
  "species": "Skipjack tuna",
  "length_cm": 80,
  "swim_speed": 1.0,
  "behavior": "schooling"
}
```

`behavior` is one of `schooling`, `solitary`, `bottom`, `skittish`,
`aggressive`. A skittish fish keeps well clear of the diver and bolts when one
swims at it; an aggressive one inverts that and closes in instead.
`length_cm` is the real nose-to-tail length; the game scales the model to it.
There is no upper limit — a whale shark arrives at whale shark size.
There is no upper limit — a whale shark arrives at whale shark size.
`swim_speed` is a multiplier around 1.0.

Model conventions the game relies on:

- **Y up, head pointing +Z**, about **1 unit long** before scaling.
- Body and fin meshes under a single root node. Names do not matter; every mesh
  under the root is used, and the swim animation bends them all together.

Unknown `behavior` values fall back to `solitary` with a warning, so a file
written for a newer game than the one reading it still loads.

A missing, unparseable or half-filled `.json` is not fatal: the game fills in
defaults, lists what it had to assume in the menu, and carries on. A `.glb` it
cannot parse is skipped with a warning rather than taking the game down.

Consumed by: `../DiveGame` (see its README for how to point it elsewhere).
