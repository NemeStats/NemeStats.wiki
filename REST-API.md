## Purpose
As NemeStats is completely open source and free, we we've made the API completely accessible so you can push data in and pull data out. This could be useful for building your own mobile app, pulling out data for analysis, etc.

## General Conventions
* Currently all services return data in the JSON format only
* The API is versioned in the URL and will update whenever there are breaking changes to the API. That is, if a single service has a breaking change then all of the services will still continue to function on the old version, but the updated services would run through the new version. Here is an example of a versioned endpoint: /api/v1/GamingGroup/1234
* The general format for a URI is: /api/v<API version number>/<resource name>/<optional resource id>/<optional nested resource>/<optional nested resource id>  The simplest example would be GET /api/v1/GamingGroups (returns all Gaming Groups) and a more complex example might be /api/v1/GamingGroups/1531/PlayedGames/5168839 (returns Played Game 5168839 under Gaming Group 1531).
