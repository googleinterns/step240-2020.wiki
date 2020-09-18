__Purpose:__ This component fetches BuildBot data (information about a build performed by the BuildBot).

__Behaviour:__ The ```run``` function starts fetching information of the BuildBot with the given name (```buildBot``` argument of the ```run``` function), starting from the ```initialBuildId``` build id and incrementing it after every successful fetch. The request is made every ```delay``` seconds.

