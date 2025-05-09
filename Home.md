This document provides an overview of the data files produced and maintained by the Steam Badges DB system. These files contain information about Steam applications with trading cards, including the application ID, name, and badge size (number of cards in the set). The files are automatically updated hourly to ensure they contain up-to-date information.

## File Overview
Steam Badges DB maintains three different JSON file formats to accommodate different use cases:
| File  | Description | Structure | Relative Size |
| ------------- | ------------- | ------------- | -------------|
| badges.slim.json  | Lightweight version  | `{ appid: size }` | ~30-40% of badges.json  |
| badges.min.json  | Complete data, but minified |   `{appid:{name,size}}` | ~70-80% of badges.json  |
| badges.json  | Complete, human-readable data  | `{ appid: { name, size } }` | 100% (Base size)  |


All three files are updated simultaneously during the hourly refresh cycle and are publicly accessible through GitHub's raw file URLs below:
- **badges.slim.json** ( https://github.com/nolddor/steam-badges-db/raw/main/data/badges.slim.json )
- **badges.min.json** ( https://github.com/nolddor/steam-badges-db/raw/main/data/badges.min.json )
- **badges.json** ( https://github.com/nolddor/steam-badges-db/raw/main/data/badges.json )

## Which File Should I Use?

- Use `badges.slim.json` when you only need to know the badge sizes and want to minimize data transfer, ideal for high-performance applications.
- Use `badges.min.json` in production environments when you need the full data including application names.
- Use `badges.json` during development or when readability is important. The formatted structure makes it easier to read and debug.

```mermaid
flowchart TD
    A[File Selection] --> B{Need app names?}
    B -- No --> C[badges.slim.json]
    B -- Yes --> D{Performance critical?}
    D -- No --> F[badges.json]
    D -- Yes --> E[badges.min.json]
```

## File Contents
### badges.slim.json
This is a simplified version that only contains the application IDs and their corresponding badge sizes, without the application names. The structure maps Steam application IDs directly to badge sizes.

Example snippet:
```
{"220":8,"300":6,"440":9}
```
The `badges.slim.json` file is significantly smaller than the other formats, making it ideal for applications that only need to know the number of cards in each set but don't need the application names.

### badges.min.json
This is a minified version of `badges.json` with the same data structure but with all unnecessary whitespace removed. The content is identical to `badges.json`, but the file size is smaller, making it more efficient for production use.

Example snippet:
```
{"220":{"name":"Half-Life 2","size":8},"300":{"name":"Day of Defeat: Source","size":6},"440":{"name":"Team Fortress 2","size":9}}
```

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

## Update Process
The data files are automatically updated hourly. This ensures the files always contain up-to-date information about Steam trading card badges.

Data Update Flow Diagram:
```mermaid
sequenceDiagram
    participant CICD as "CI/CD"
    participant IndexJS as "index.js"
    participant Scrapper as "Scrapper.js"
    participant JSONStorage as "JSONStorage.js"
    participant DataFiles as "Data Folder"

    CICD ->> IndexJS: "Trigger hourly update"
    IndexJS ->> Scrapper: "getBadges()"
    Scrapper -->> IndexJS: "Return badge data"
    IndexJS -->> IndexJS: "Process data"
    
    IndexJS ->> JSONStorage: "Process json data"
    JSONStorage ->> DataFiles: "Create/Update badges.json file"
    
    IndexJS ->> JSONStorage: "Process json data"
    JSONStorage ->> DataFiles: "Create/Update badges.min.json"
    
    IndexJS ->> JSONStorage: "Process json data"
    JSONStorage ->> DataFiles: "Create/Update badges.slim.json"
    
    CICD ->> CICD: "Commit changes"
```    

## Accesing the Data

_Steam Badges DB_ data is widely available and can be retrieved on a great variety of ways, from your terminal to your custom crafted scripts. See examples about most common use cases below:

#### CLI
```
curl -L https://github.com/nolddor/steam-badges-db/raw/main/data/badges.min.json
```

### Node.js
```
const axios = require('axios');

axios.get('https://github.com/nolddor/steam-badges-db/raw/main/data/badges.min.json')
    .then(function (response) {
        const badgesdb = response.data;
        // Your code goes here
    });
```

### Java
```
import kong.unirest.*;

public class Main {
    public static void main(String[] args) {
        String url = "https://github.com/nolddor/steam-badges-db/raw/main/data/badges.min.json";
	HttpResponse<JsonNode> response = Unirest.get(url).asJson();
	JsonNode badgesdb = response.getBody();
	// Your code goes here
    }
}
```

### C#
```
using System;
using System.Net.Http;
using System.Threading.Tasks;
using System.Text.Json;
using System.Collections.Generic;
					
public class Program
{
	public class SteamBadge
	{
	        public int size { get; set; }
		public string name { get; set; }
	}
	
	public static async Task Main()
	{
		Uri endpoint = new Uri("https://github.com/nolddor/steam-badges-db/raw/main/data/badges.min.json");
		HttpClient client = new();		
		string jsonAsString = await client.GetStringAsync(endpoint);
		Dictionary<string, SteamBadge> badgesdb = JsonSerializer.Deserialize<Dictionary<string, SteamBadge>>(jsonAsString);
		// Your code goes here
	}
}
```

### Python
```
import requests

response = requests.get("https://github.com/nolddor/steam-badges-db/raw/main/data/badges.min.json")
badgesdb = response.json()
// Your code goes here
```

### Ruby
```
require 'httparty'

url = 'https://github.com/nolddor/steam-badges-db/raw/main/data/badges.min.json'
response = HTTParty.get(url, format: :json)
badgesdb = response.parsed_response
// Your code goes here
```