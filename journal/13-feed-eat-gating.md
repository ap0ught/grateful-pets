# 13 — Feed gating on actual consumption

## Change

`Feed()` (non-corpse path) now makes the pet **actually eat** the food via the
game's own `InventoryActionEvent "Eat"` (for pets with a `Stomach`), or consumes
it directly for stomach-less (robotic) pets. The mod's reward routines (taste
log, treasure, robot cell bonus, pellets, energy cost) run **only if that
consumption succeeds**. If the pet refuses (e.g. not hungry enough for gross
food, `BeforeConsume` cancelled), no rewards are given and the food is not
consumed.

Corpses continue to go through `FeedCorpse()`, which bypasses this new eat
gating entirely (it is a separate function).

## Why

Previously `FoodItem.Destroy()` was called unconditionally and rewards followed
regardless of whether the pet could actually consume the item. Gating on the
real eat result keeps food's own effects (healing, thirst, satiation) honest
and prevents rewarding on a refused meal.

## Evidence

- `decomp/XRL.World.Parts/Food.cs` `HandleEvent(InventoryActionEvent)` "Eat":
  requires `Stomach`, `CanMoveExtremities`, gross-hunger check, `BeforeConsumeEvent`,
  then heals/adds water/satiation and `Destroy()`s the food on success.
- `decomp/XRL.World.Parts/Stomach.cs`: robots remove the `Stomach` part
  (`Creatures.xml`: `Robot` inherits `Creature` but `<removepart Name="Stomach" />`),
  hence the direct-consume fallback for stomach-less pets.

## Notes

- Robotic pets have no `Stomach`, so they take the direct-consume branch and
  always succeed (preserving existing robot feeding behaviour).
- `Food.Eat` calls `E.Actor.UseEnergy(1000)` on the pet on success; acceptable.
- Flavour/exclamation messages are printed before the eat attempt (messaging
  drops messages for invalidated objects), so a refused meal still shows flavour
  plus a "won't eat" message.

## Corpse butchering

Feeding a corpse now counts toward the butcher's milestone: `FeedCorpse()` calls
`GratefulPetsDigestion.OnCorpseButchered()`, which increments `CorpseCount` and
every 5 corpses awards 2 full-tier treasures + 5 pellets. Previously this counter
only incremented via the legacy `ObjectExtracted/Butcher` event (which never
fires from the feeding path), so the bonus was unreachable by feeding. The organic
feed message is now "butcher" instead of "tear into". `TryMunchies` (stored
corpse consumption) also counts toward the milestone.