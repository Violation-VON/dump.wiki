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