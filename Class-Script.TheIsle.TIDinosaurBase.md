Represents a dinosaur character.

## ServerSetPrimeEligible

Sets prime elder eligibility without modifying the associated condition flags.

The supplied value may be overwritten upon eligibility recalculation. To grant persistent eligibility, satisfy the required conditions using `SetEligiblePrimeElderData()`.

## NutrientsStruct

Nutrient values of the dinosaur.

## AncestorIds

`TICharacterBase.ID`s of this dinosaur’s ancestors.

## FatherId

`TICharacterBase.ID` of this dinosaur’s father.

See `AncestorIds`.

## MotherId

`TICharacterBase.ID` of this dinosaur’s mother.

See `AncestorIds`.

## SetEligiblePrimeElderData (0.22.164)

Sets the completed prime elder tasks and controls prime eligibility.

### Params

- `NewData` Prime tasks completion data.

## EligiblePrimeElderData

Prime eligibility tasks of the dinosaur.

See `GetEligiblePrimeElderData()` and `SetEligiblePrimeElderData()`.

## Eggs

Gestated eggs of this dinosaur.

## SetGrowth

Sets the dinosaur’s growth.

### Params

- `NewGrowth` Growth percentage from 0 to 1.
