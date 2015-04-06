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

    {
      "gameDefinitionId" : "1234",
      "datePlayed" : "2015-04-05",
      "notes" : "Erica destroyed us with her harpy shoes of the bear-goddess",
      "playerGameResults" : [ 
          { 
            "playerId" : "456", 
            "gameRank" : "1", 
            "pointsScored" : "15" 
          }, 
          { 
            "playerId" : "678", 
            "gameRank" : "2", 
            "pointsScored" : "13" 
          }, 
          { 
            "playerId" : "356", 
            "gameRank" : "3", 
            "pointsScored" : "9" 
          },
          { 
            "playerId" : "9175", 
            "gameRank" : "3", 
            "pointsScored" : "9" 
          }
    }

#### Response

| Parameter | Description |
|---------|----------|
| playedGameId | Nemestats unique identifier for the Played Game. |


**Example Response**

    {
      "playedGameId" : "31995"
    }

**Possible Errors**

Returns an HTTP 401 status code if:
-the authentication token is not valid (or is no longer valid).
-the authentication token does not grant access to the specified Gaming Group.


### `GET /api/v1/GamingGroups/{id}/PlayedGames`
**Description**: Retrieves all of the Played Games for the given Gaming Group. This information is public and does not require an authentication token.

**Supported Versions**: This service is consistent through all version of the API.

#### Request

**Example Request**

In the below example, there were four players with a 1st place, 2nd place, and two 3rd place ranks.

/api/v1/GamingGroups/1/PlayedGames


#### Response

**Parameters**

| Parameter | Description |
|---------|----------|
| id | NemeStats unique identifier for the Played Game. |
| gamingGroupId | NemeStats unique identifier for the Gaming Group that played the game. |
| gameDefinitionId| NemeStats unique identifier for the Game Definition. |
| boardGameGeekObjectId | (Optional) BoardGameGeek unique identifier for the game. |
| gameDefinitionName | Name for the game (as it was entered in NemeStats). This may or may not match the corresponding BoardGameGeek name (if one exists). |
| datePlayed | The date the Played Game was played in yyyy-MM-dd format (e.g. 2015-04-29) |
| dateRecorded | The date the Played Game was recorded in yyyy-MM-dd format (e.g. 2015-04-29). |
| notes | (Optional) notes that were recorded related to the Played Game. |
| playerGameResults| A collection of playerGameResult objects with information regarding the rank and points scored for each player. See details below. |

**Definition of playerGameResult nested object:**

| Nested Field | Description |
|---------|----------|
| playerId | NemeStats unique identifier for the Player. |
| playerName | Name of the Player. |
| gameRank | The corresponding rank of the Player in this Played Game. A rank of 1 means the Player got first place, 2 means second place, and so on. |
| pointsScored| (Optional) Integer number of points the Player scored in the Played Game. |
| nemeStatsPointsAwarded | Integer representing the number of NemeStats points the player was awarded for their rank in the Played Game.|

**Example Response**
    {
      "id" : "1234",
      "gamingGroupId" : "21",
      "gameDefinitionId" : "11514",
      "gameName" : "Small World (2009)"
      "boardGameGeekObjectId" : "40692",
      "datePlayed" : "2015-04-05",
      "dateRecorded" : "2015-04-07",
      "notes" : "Erica destroyed us with her harpy shoes of the bear-goddess",
      "playerGameResults" : [ 
          { 
            "playerId" : "456", 
            "playerName" : "Erica", 
            "gameRank" : "1", 
            "pointsScored" : "25",
            "nemeStatsPointsAwarded" : "19"
          }, 
          { 
            "playerId" : "6278", 
            "playerName" : "Jim", 
            "gameRank" : "2", 
            "pointsScored" : "18",
            "nemeStatsPointsAwarded" : "11"
          }, 
          { 
            "playerId" : "456", 
            "playerName" : "Steve", 
            "gameRank" : "3", 
            "pointsScored" : "14",
            "nemeStatsPointsAwarded" : "6"
          },
          { 
            "playerId" : "456", 
            "playerName" : "Eater of Galaxies", 
            "gameRank" : "3", 
            "pointsScored" : "14",
            "nemeStatsPointsAwarded" : "6"
          }
    }