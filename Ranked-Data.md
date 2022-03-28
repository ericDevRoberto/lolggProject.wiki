## Ranked Data
### Route: https://br1.api.riotgames.com/lol/league/v4/entries/by-summoner/{ID}?api_key={API_KEY}
`ID` -> get in body of [Summoner Search](https://github.com/ericDevRoberto/lolggProject/wiki/Search-Summoner) endpoint.

**OBS: If summoner doesn't play ranked games the response will come empty `[]`.**

response:
```
[
    {
        "leagueId": "a8ef38cd-2115-3617-a57c-29eddba0712f",
        "queueType": "RANKED_SOLO_5x5",
        "tier": "CHALLENGER",
        "rank": "I",
        "summonerId": "6NA3OYSs7fOx3l3CGVCqCi7UD1JP95LEqFj5BuYcYxJa",
        "summonerName": "Kami",
        "leaguePoints": 959,
        "wins": 134,
        "losses": 110,
        "veteran": false,
        "inactive": false,
        "freshBlood": false,
        "hotStreak": false
    }
]
```