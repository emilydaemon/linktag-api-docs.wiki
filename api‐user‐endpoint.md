# /api/user

`GET /api/user/$USER_ID`

Example response:
```json
{
  "user": {
    "name": "emilydaemon",
    "id": "1098651906768908292"
  },
  "tag_url": {
    "normal": "https://tag.rc24.xyz/1098651906768908292/tag.png",
    "max": "https://tag.rc24.xyz/1098651906768908292/tag.max.png"
  },
  "game_data": {
    "last_played": {
      "game_id": "RUUE01",
      "console": "wii",
      "region": {},
      "cover_url": "https://tag.rc24.xyz/api/cover/wii/RUUE01",
      "time": 1701510166
    },
    "games": [
      "wii-RUUE01",
      "wii-STEETR",
      "wii-WDME",
      "wii-WABP"
    ]
  }
}
```

On the root level of the JSON response, the following fields are available:

|Field|Description|Type|
|-|-|-|
|user|Information about the user. Contains `name` and `id`, both as strings.|Object|
|tag_url|Tag image URLs. Contains `normal` and `max` strings, which lead to 400x150 and 1200x450 resolution PNG images respectively.|Object|
|game_data|Contains `last_played` object and `games` array.|Object|

## game_data JSON object
### last_played

|Field|Description|Type|
|-|-|-|
|game_id|Game ID. Useful for integration with GameTDB.|String|
|console|The console that the last played game is for.|String|
|region|Unknown.|Object|
|cover_url|/api/cover endpoint URL of the last played game.|String|
|time|Unix timestamp on which the game was last started.|Integer|

### games

JSON array. Entries begin with console name, then a dash (`-`), and then the game ID.

Example of a valid entry in the array: `wii-RUUE01`