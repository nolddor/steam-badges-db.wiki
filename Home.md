This document provides an overview of the data files produced and maintained by the Steam Badges DB system. These files contain information about Steam applications with trading cards, including the application ID, name, and badge size (number of cards in the set). The files are automatically updated hourly to ensure they contain up-to-date information.

## File Overview
Steam Badges DB maintains three different JSON file formats to accommodate different use cases:
| File  | Description | Content | Structure | Relative Size |
| ------------- | ------------- | ------------- | -------------| ------------- |
| badges.json  | Complete, human-readable data  | Full JSON with formatting  | `{ appid: { name, size } }` | 100% (Base size)  |
| badges.min.json  | Complete data, but minified  | Full JSON  without whitespaces  | `{appid:{name,size}}` | ~70-80% of badges.json  |
| badges.slim.json  | Lightweight version  | Only appid and size values  | `{ appid: size }` | ~30-40% of badges.json  |

All three files are updated simultaneously during the hourly refresh cycle and are publicly accessible through GitHub's raw file URLs below:
- badges.json ( https://github.com/nolddor/steam-badges-db/raw/main/data/badges.json )
- badges.min.json ( https://github.com/nolddor/steam-badges-db/raw/main/data/badges.min.json )
- badges.slim.json ( https://github.com/nolddor/steam-badges-db/raw/main/data/badges.slim.json )

## Which File Should I Use?

- Use `badges.json` during development or when readability is important. The formatted structure makes it easier to read and debug.
- Use `badges.min.json` in production environments when you need the full data including application names.
- Use `badges.slim.json` when you only need to know the badge sizes and want to minimize data transfer, ideal for high-performance applications.

```mermaid
flowchart TD
    A[File Selection] --> B{Need app names?}
    B -- No --> C[badges.slim.json]
    B -- Yes --> D{Performance critical?}
    D -- No --> F[badges.json]
    D -- Yes --> E[badges.min.json]
```

## File Contents
### badges.json
This is the complete, human-readable JSON file containing all badge information. Each entry consists of a Steam application ID (appid) mapped to an object containing the application name and badge size.

Example snippet:
```
{
    "220": {
        "name": "Half-Life 2",
        "size": 8
    },
    "300": {
        "name": "Day of Defeat: Source",
        "size": 6
    },
    "440": {
        "name": "Team Fortress 2",
        "size": 9
    }
}
```

### badges.min.json
This is a minified version of `badges.json` with the same data structure but with all unnecessary whitespace removed. The content is identical to `badges.json`, but the file size is smaller, making it more efficient for production use.

Example snippet:
```
{"220":{"name":"Half-Life 2","size":8},"300":{"name":"Day of Defeat: Source","size":6},"440":{"name":"Team Fortress 2","size":9}}
```

### badges.slim.json
This is a simplified version that only contains the application IDs and their corresponding badge sizes, without the application names. The structure maps Steam application IDs directly to badge sizes.

Example snippet:
```
{"220":8,"300":6,"440":9}
```
The `badges.slim.json` file is significantly smaller than the other formats, making it ideal for applications that only need to know the number of cards in each set but don't need the application names.