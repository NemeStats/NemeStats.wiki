### `POST /api/v1/GamingGroups/{id}/PlayedGames`
**Description**: Records a Played Game for a given Gaming Group.

**Supported Versions**: This service is consistent through all version of the API.

**Headers**
| Header | Description |
|---------|----------|
| **X-Auth-Token** | The authentication token for the User making the request.|


**Parameters**

| Parameter | Description |
|---------|----------|
| **gameDefinitionId** | NemeStats unique identifier for the Game Definition of the Played Game being recorded. |
| datePlayed | The date the game was played in YYYY-MM-DD format (e.g. 2015-04-29). |
| notes | Any notes or comments that the User wants to record about the game for future reference. |
| **playerGameResults** | A list of Player Game Result specifying which the game rank for each Player. See below table for details. |

playerGameResult nested object definition
| Parameter | Description |
|---------|----------|
| **playerId** | NemeStats unique identifier for the Player. |
| **gameRank** | The corresponding rank of the Player in this Played Game. A rank of 1 means the Player got first place, 2 means second place, and so on. |
| pointsScored| The number of points the Player scored in the Played Game. |



**Example Request**

    {
      "gameDefinitionId" : "1234",
      "datePlayed" : "2015-04-05",
      "notes" : "Erica destroyed us with her harpy shoes of the bear-goddess",
      "playerGameResults" : [ 
          { "playerId" : "456", "gameRank" : "1", "pointsScored" : "15" }, 
          { "playerId" : "678", "gameRank" : "2", "pointsScored" : "13" }, 
          { "playerId" : "356", "gameRank" : "3", "pointsScored" : "9" }, 
    }

**Response**

| Parameter | Description |
|---------|----------|
| authenticationToken|Authentication token that should be sent on subsequent requests to API calls that require authorization.|


**Example Response**

    {
      "authenticationToken" : "42A5DFB0-0FD6-4C6F-9C12-0B5F3F14473B"
    }

**Possible Errors**
Returns an HTTP 401 status code with a descriptive message if the userName/password combination was not valid.