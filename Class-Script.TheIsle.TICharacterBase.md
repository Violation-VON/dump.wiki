Represents a character in the world.

## GetHealth

Current health points.

See `GetMaxHealth()` for max.

## GetMaxHealth

Maximum health points.

## GetVenomStatus

Venom status from Troodon pounces.

## GetHallucinationStatus

Gets the hallucination status from Dilophosaurus bites.

## GetGrowth

Gets the growth of the character.

### Returns

Growth percentage from 0 to 1.

## GetIsAlive

Gets whether the character is alive.

### Returns

`true` if alive, `false` if a corpse.

## GetWeight

Gets the character’s weight.

### Returns

Weight in kg.

## IsFemale

Gets the gender of the character.

### Returns

`true` if female, `false` if male.

## ID

Identifier of the live character.

## GetBacteria

Gets the amount of bacteria caused by Ceratosaurus bites.

## ReplicatedMutationsData

Mutations of this character.

## MutationsRequirementsData

Unlocked secret/hidden mutations.

## VenomStatus

Venom status from Troodon pounces.

## HallucinationStatus

Hallucination status from Dilophosaurus bites.

## ElderReplicationStacks

Number of times the character has entombed.

## ReplicatedNegativeEffects

Active negative effects on this character.

## CustomizerData

Character skin and sex data.

## PlayerController

Player controller of this character.

## GroupId

Identifier of the group to which the character belongs.

All characters have a group, even if they are the only member.

See `Group`.

## IsLifecycleMutationEquipped

Retrieves the effective value of the specified lifecycle mutation.

### Params

- `MutationToCheck` Mutation name.

### Returns

Mutation value, or 0 if the mutation is not equipped.

## GetGroupID

Retrieves the character’s `GroupId`.

## GetCustomizerData

Retrieves the character skin and sex data.

For modifications, use the `CustomizerData` field directly.
