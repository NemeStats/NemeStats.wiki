### `POST /api/v1/GamingGroups/{id}/PlayedGames`
**Description**: Records a Played Game for a given Gaming Group.

**Supported Versions**: This service is consistent through all version of the API.

#### Request


**Headers**

| Header | Description |
|---------|----------|
| **X-Auth-Token** | The authentication token for the User making the request.|


**Parameters**

| Parameter | Description |
|---------|----------|
| **gameDefinitionId** | NemeStats unique identifier for the Game Definition of the Played Game being recorded. |
| datePlayed | The date the game was played in yyyy-MM-dd format (e.g. 2015-04-29). |
| notes | Any notes or comments that the User wants to record about the game for future reference. |
| **playerRanks** | A collection of PlayerRank objects specifying the game rank and points scored for each Player. See below table for details. |

**Definition of playerRanks nested object:**


| Nested Field | Description |
|---------|----------|
| **playerId** | NemeStats unique identifier for the Player. |
| **gameRank** | The corresponding rank of the Player in this Played Game. A rank of 1 means the Player got first place, 2 means second place, and so on. |
| pointsScored| Integer number of points the Player scored in the Played Game. |



**Example Request**

In the below example, there were four players with a 1st place, 2nd place, and two 3rd place ranks.

```json
    {
      "gameDefinitionId" : 1234,
      "datePlayed" : "2015-04-05",
      "notes" : "Erica destroyed us with her harpy shoes of the bear-goddess",
      "playerGameResults" : [ 
          { 
            "playerId" : 456, 
            "gameRank" : 1, 
            "pointsScored" : 15 
          }, 
          { 
            "playerId" : 678, 
            "gameRank" : 2, 
            "pointsScored" : 13 
          }, 
          { 
            "playerId" : 356, 
            "gameRank" : 3, 
            "pointsScored" : 9 
          },
          { 
            "playerId" : 9175, 
            "gameRank" : 3, 
            "pointsScored" : 9 
          }
      ]
    }
```

#### Response

| Parameter | Description |
|---------|----------|
| playedGameId | Nemestats unique identifier for the Played Game. |


**Example Response**

```json
    {
      "playedGameId" : 31995
    }
```

**Possible Errors**

Returns an HTTP 401 status code if:
-the authentication token is not valid (or is no longer valid).
-the authentication token does not grant access to the specified Gaming Group.


### `GET /api/v1/GamingGroups/{id}/PlayedGames`
**Description**: Retrieves all of the Played Games for the given Gaming Group. This information is public and does not require an authentication token.

**Supported Versions**: This service is consistent through all version of the API.

#### Request

**Example Request**

/api/v1/GamingGroups/1/PlayedGames?startDateGameLastUpdated=2015-04-13&maximumNumberOfResults=1000

| Parameter | Description |
|---------|----------|
| startDateGameLastUpdated | If set, all Played Games returned will be greater than or equal to this date. Dates must be in yyyy-MM-dd format. |
| maximumNumberOfResults | The maximum number of results to be returned. The default is no limit. |


#### Response

**Query String Parameters**



**Example Response**
```json
[
    {
        "playerGameResults":[
            {
                "playerId":11,
                "playerName":"Charles Cai",
                "gameRank":2,
                "pointsScored":null,
                "nemeStatsPointsAwarded":2
            },
            {
                "playerId":1018,
                "playerName":"Marcus",
                "gameRank":2,
                "pointsScored":null,
                "nemeStatsPointsAwarded":2
            },
            {
                "playerId":9,
                "playerName":"Tosho",
                "gameRank":2,
                "pointsScored":null,
                "nemeStatsPointsAwarded":2
            }
        ],
        "playedGameId":16098,
        "gameDefinitionId":7720,
        "gameDefinitionName":"Dead of Winter: A Crossroads Game (2014)",
        "gamingGroupId":1,
        "gamingGroupName":"RIDGID Board Gamers",
        "boardGameGeekObjectId":150376,
        "datePlayed":"2015-03-06T00:00:00",
        "dateLastUpdated":"2015-03-06T18:11:17.33"
    },
    {
        "playerGameResults":[
            {
                "playerId":9,
                "playerName":"Tosho",
                "gameRank":2,
                "pointsScored":null,
                "nemeStatsPointsAwarded":4
            },
            {
                "playerId":11,
                "playerName":"Charles Cai",
                "gameRank":2,
                "pointsScored":null,
                "nemeStatsPointsAwarded":4
            },
            {
                "playerId":12,
                "playerName":"jakejgordon",
                "gameRank":2,
                "pointsScored":null,
                "nemeStatsPointsAwarded":4
            },
            {
                "playerId":1018,
                "playerName":"Marcus",
                "gameRank":2,
                "pointsScored":null,
                "nemeStatsPointsAwarded":4
            },
            {
                "playerId":10,
                "playerName":"Tina",
                "gameRank":2,
                "pointsScored":null,
                "nemeStatsPointsAwarded":4
            }
        ],
        "playedGameId":16097,
        "gameDefinitionId":7720,
        "gameDefinitionName":"Dead of Winter: A Crossroads Game (2014)",
        "gamingGroupId":1,
        "gamingGroupName":"RIDGID Board Gamers",
        "boardGameGeekObjectId":150376,
        "datePlayed":"2015-03-06T00:00:00",
        "dateLastUpdated":"2015-03-06T17:34:02.473"
    }
]
```