Contribute documentation to the Evrima Object Reference by describing packages, classes, structs, enums, and their members.

## Page titles

Create one page per package, class, struct, or enum. Replace `/` with `.` and omit the leading slash.

| Object path | Page title |
|---|---|
| `/Script/TheIsle` | `Package Script.TheIsle` |
| `/Script/TheIsle.TICharacterBase` | `Class Script.TheIsle.TICharacterBase` |
| `/Script/CoreUObject.Vector` | `Struct Script.CoreUObject.Vector` |
| `/Script/Engine.ECollisionChannel` | `Enum Script.Engine.ECollisionChannel` |

## Page content

Package pages contain only the package description.

Class, struct, and enum pages begin with an optional description, followed by member documentation under H2 headings. Methods may additionally have `Params` and `Returns` sections.

```md
Declaration description.

## SomeField

Field description.

## SomeMethod

Method description.

### Params

- `Location` Parameter description.
- `bSweep` Parameter description.

### Returns

Return value description.
```

- All descriptions and sections are optional.
- Use exact, case-sensitive member and parameter names.
- The first paragraph of a member description serves as its summary.
- Links must use absolute HTTP(S) URLs.

## Symbol links

Enclose symbol names in backticks to automatically link to their reference pages.

For example, when documenting `TICharacterBase`:

- `GetHealth()` links to a method of the current declaration.
- `CustomizerDataBase` links to a struct in the same package.
- `TIDinosaurBase.GetGrowth()` links to a method of another class in the same package.
- `/Script/Engine.Actor` links to a class in another package.

Parentheses are optional when referencing methods. Symbols that cannot be uniquely resolved remain inline code.