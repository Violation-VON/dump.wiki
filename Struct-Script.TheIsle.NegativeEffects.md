Stores character negative effects.

## bFluidDeficient

Whether the character is fluid-deficient (from drinking saltwater).  Makes `TICharacterBase.GetThirst()` deplete faster. The effect is removed after continuing to drink a certain amount of saltwater, and the “Reniculate Kidneys” mutation unlocks.

## bGlassBones

Whether the character has glass bones (from sustaining multiple fractures previously). Makes bones brittle and easier to fracture. The effect is for life (entombing does not carry it over).

## bIsSickState

Whether the character has vomiting sickness (e.g. from overeating, eating rotten food, or drinking saltwater). Lowers stomach capacity, thirst, and stamina limits. While sick, eating diet food does not provide nutrients. Diminishes and eventually resolves over time. Can be cured by licking a salt rock.

## bIsHeadFractured

Whether the character’s head is currently fractured.

## bIsBodyFractured

Whether the character’s body is currently fractured.

## bIsLegsFractured

Whether the character’s legs are currently fractured.
