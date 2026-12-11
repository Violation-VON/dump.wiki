Stores prime elder eligibility and the completion status of its associated conditions.

Prime eligibility requires at least five of the ten conditions to be satisfied.

To grant prime eligibility, satisfy the required conditions and apply the struct using `TIDinosaurBase.SetEligiblePrimeElderData()`.

## bIsEligiblePrime

Whether prime elder eligibility has been attained.

Automatically recomputed from the condition flags until eligibility is locked in at 75% growth. Setting this field directly or calling `TIDinosaurBase.ServerSetPrimeEligible()` alone does not ensure persistent eligibility.

## bPrimeCondition1

Visit a sanctuary.

## bPrimeCondition2

Hatch from an egg.

## bPrimeCondition3

Achieve a perfect diet.

## bPrimeCondition4

Visit a mass migration zone.

## bPrimeCondition5

Visit two migration zones.

## bPrimeCondition6

Visit four patrol zones.

## bPrimeCondition7

Remain fertile.

## bPrimeCondition8

Never experience muscle spasms.

## bPrimeCondition9

Raise offspring to subadult (50% growth).

## bPrimeCondition10

Be a Hypsilophodon, Troodon, Beipiaosaurus, Dryosaurus, or Deinosuchus.