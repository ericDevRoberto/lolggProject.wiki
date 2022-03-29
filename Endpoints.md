## [Search Summoner](https://github.com/ericDevRoberto/lolggProject/wiki/Search-Summoner)
Get summoner basic informations.

**Route: https://br1.api.riotgames.com/lol/summoner/v4/summoners/by-name/{SUMMONER_NICK}?api_key={API_KEY}**
`SUMMONER_NICK` -> Name used in game

response:
```
{
    "id": "1v6Afj9nq11x2ct_e8WKCVfKVEGufNn_kqEdr1BjhynA",
    "accountId": "rhjU7mURJV11BHC8zUVD1s6GqZBtVPy13pR2lKotnPM",
    "puuid": "QuHqPPXRVBARkuBqRkz-FLEGPSdcCbNtZf2vXCzAkGzrCDmgTik7G4v1kqrehGh4moi6B28rs9Hbzw",
    "name": "Ericzinh0",
    "profileIconId": 546,
    "revisionDate": 1644608836000,
    "summonerLevel": 61
}
```

## [Ranked Data](https://github.com/ericDevRoberto/lolggProject/wiki/Ranked-Data)
Get ranked data of a summoner.

**Route: https://br1.api.riotgames.com/lol/league/v4/entries/by-summoner/{ID}?api_key={API_KEY}**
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

## [Matches Search](https://github.com/ericDevRoberto/lolggProject/wiki/Matches-Search)
Get matches from a summoner

**Route: https://americas.api.riotgames.com/lol/match/v5/matches/by-puuid/{PUUI_ID}/ids?start=0&count={QUANTITY}&api_key={API_KEY}**

`PUUI_ID` -> get in body of Summoner Search endpoint.

`QUANTITY` -> How many matches will get.
 

Response:
```
[
    "BR1_2461745554",
    "BR1_2447648372",
    "BR1_2447665517",
    "BR1_2447643435",
    "BR1_2434753390",
    "BR1_2434687129",
    "BR1_2434694232",
    "BR1_2434710645",
    "BR1_2429611863",
    "BR1_2429175192"
]
```

## [Match Info](https://github.com/ericDevRoberto/lolggProject/wiki/Match-Info)
Get information about a match.

**Route: https://americas.api.riotgames.com/lol/match/v5/matches/{MATCH_ID}?api_key={API_KEY}**

`MATCH_ID`-> get in the body of [Matches Search](https://github.com/ericDevRoberto/lolggProject/wiki/Matches-Search) endpoint.

Response:

```
{
  "metadata": {
    "dataVersion": "2",
    "matchId": "BR1_2461745554"
  },
  "info": {
    "gameCreation": 1644636425000,
    "gameDuration": 1107,
    "gameEndTimestamp": 1644637629071,
    "gameId": 2461745554,
    "gameMode": "CLASSIC",
    "gameName": "teambuilder-match-2461745554",
    "gameStartTimestamp": 1644636521789,
    "gameType": "MATCHED_GAME",
    "gameVersion": "12.3.421.5967",
    "mapId": 11,
    "participants": [
      {
        "assists": 5,
        "baronKills": 0,
        "bountyLevel": 0,
        "challenges": {
          "12AssistStreakCount": 0,
          "abilityUses": 87,
          "acesBefore15Minutes": 1,
          "alliedJungleMonsterKills": 4,
          "baronTakedowns": 0,
          "blastConeOppositeOpponentCount": 0,
          "bountyGold": 0,
          "buffsStolen": 0,
          "controlWardsPlaced": 0,
          "damagePerMinute": 2220.7130392682266,
          "damageTakenOnTeamPercentage": 0.25314482288035967,
          "dancedWithRiftHerald": 5,
          "deathsByEnemyChamps": 5,
          "doubleAces": 0,
          "dragonTakedowns": 1,
          "earliestDragonTakedown": 924.4570027119927,
          "earlyLaningPhaseGoldExpAdvantage": 0,
          "effectiveHealAndShielding": 0,
          "elderDragonKillsWithOpposingSoul": 0,
          "elderDragonMultikills": 0,
          "enemyChampionImmobilizations": 9,
          "enemyJungleMonsterKills": 0,
          "epicMonsterKillsNearEnemyJungler": 0,
          "epicMonsterKillsWithin30SecondsOfSpawn": 0,
          "epicMonsterSteals": 0,
          "firstTurretKilledTime": 568.2064798151557,
          "flawlessAces": 1,
          "fullTeamTakedown": 0,
          "gameLength": 1107.4123646949788,
          "getTakedownsInAllLanesEarlyJungleAsLaner": 0,
          "goldPerMinute": 380.3272873343868,
          "hadAfkTeammate": 0,
          "hadOpenNexus": 0,
          "initialBuffCount": 1,
          "initialCrabCount": 0,
          "jungleCsBefore10Minutes": 0,
          "junglerKillsEarlyJungle": 0,
          "junglerTakedownsNearDamagedEpicMonster": 0,
          "kda": 2,
          "killParticipation": 0.9230769230769231,
          "killsNearEnemyTurret": 4,
          "killsOnLanersEarlyJungleAsJungler": 0,
          "killsOnOtherLanesEarlyJungleAsLaner": 0,
          "killsOnRecentlyHealedByAramPack": 0,
          "killsUnderOwnTurret": 0,
          "killsWithHelpFromEpicMonster": 0,
          "laneMinionsFirst10Minutes": 18,
          "laningPhaseGoldExpAdvantage": 0,
          "legendaryCount": 0,
          "lostAnInhibitor": 0,
          "maxCsAdvantageOnLaneOpponent": 0,
          "maxKillDeficit": 0,
          "maxLevelLeadLaneOpponent": 0,
          "moreEnemyJungleThanOpponent": -22,
          "mostWardsDestroyedOneSweeper": 0,
          "multiKillOneSpell": 0,
          "multikills": 0,
          "multikillsAfterAggressiveFlash": 0,
          "mythicItemUsed": 3078,
          "outerTurretExecutesBefore10Minutes": 1,
          "outnumberedKills": 0,
          "outnumberedNexusKill": 0,
          "perfectDragonSoulsTaken": 0,
          "perfectGame": 0,
          "poroExplosions": 0,
          "riftHeraldTakedowns": 0,
          "scuttleCrabKills": 0,
          "skillshotsDodged": 10,
          "skillshotsHit": 19,
          "snowballsHit": 0,
          "soloBaronKills": 0,
          "soloKills": 2,
          "stealthWardsPlaced": 4,
          "survivedSingleDigitHpCount": 0,
          "takedownOnFirstTurret": 1,
          "takedowns": 12,
          "takedownsAfterGainingLevelAdvantage": 0,
          "takedownsBeforeJungleMinionSpawn": 0,
          "takedownsFirst25Minutes": 12,
          "takedownsInAlcove": 0,
          "takedownsInEnemyFountain": 0,
          "teamBaronKills": 0,
          "teamDamagePercentage": 0.1142428504410966,
          "teamElderDragonKills": 0,
          "teamRiftHeraldKills": 1,
          "turretPlatesTaken": 4,
          "turretTakedowns": 3,
          "turretsTakenWithRiftHerald": 0,
          "twentyMinionsIn3SecondsCount": 0,
          "unseenRecalls": 0,
          "visionScoreAdvantageLaneOpponent": 6.287467956542969,
          "visionScorePerMinute": 0.34065727403764884,
          "wardTakedowns": 0,
          "wardTakedownsBefore20M": 0,
          "wardsGuarded": 0
        },
        "champExperience": 5727,
        "champLevel": 9,
        "championId": 122,
        "championName": "Darius",
        "championTransform": 0,
        "consumablesPurchased": 1,
        "damageDealtToBuildings": 5760,
        "damageDealtToObjectives": 9420,
        "damageDealtToTurrets": 5760,
        "damageSelfMitigated": 8019,
        "deaths": 6,
        "detectorWardsPlaced": 0,
        "doubleKills": 0,
        "dragonKills": 1,
        "firstBloodAssist": false,
        "firstBloodKill": false,
        "firstTowerAssist": false,
        "firstTowerKill": false,
        "gameEndedInEarlySurrender": false,
        "gameEndedInSurrender": false,
        "goldEarned": 7019,
        "goldSpent": 6908,
        "individualPosition": "TOP",
        "inhibitorKills": 1,
        "inhibitorTakedowns": 2,
        "inhibitorsLost": 0,
        "item0": 1055,
        "item1": 3078,
        "item2": 3047,
        "item3": 1037,
        "item4": 3044,
        "item5": 0,
        "item6": 3340,
        "itemsPurchased": 15,
        "killingSprees": 3,
        "kills": 7,
        "lane": "NONE",
        "largestCriticalStrike": 0,
        "largestKillingSpree": 3,
        "largestMultiKill": 1,
        "longestTimeSpentLiving": 249,
        "magicDamageDealt": 0,
        "magicDamageDealtToChampions": 0,
        "magicDamageTaken": 4168,
        "neutralMinionsKilled": 8,
        "nexusKills": 0,
        "nexusLost": 0,
        "nexusTakedowns": 0,
        "objectivesStolen": 0,
        "objectivesStolenAssists": 0,
        "participantId": 1,
        "pentaKills": 0,
        "perks": {
          "statPerks": {
            "defense": 5002,
            "flex": 5008,
            "offense": 5008
          },
          "styles": [
            {
              "description": "primaryStyle",
              "selections": [
                {
                  "perk": 8010,
                  "var1": 54,
                  "var2": 0,
                  "var3": 0
                }
              ],
              "style": 8000
            }
          ]
        },
        "physicalDamageDealt": 40066,
        "physicalDamageDealtToChampions": 8648,
        "physicalDamageTaken": 8475,
        "profileIcon": 5212,
        "puuid": "moWZxTDIPMgv731Q6bE3eEZ5LwyVPhq9fzr52tXTIHrExKC12iuQltod6VTp_rT2A72tCpxXYIevUA",
        "quadraKills": 0,
        "riotIdName": "",
        "riotIdTagline": "",
        "role": "SUPPORT",
        "sightWardsBoughtInGame": 0,
        "spell1Casts": 38,
        "spell2Casts": 34,
        "spell3Casts": 12,
        "spell4Casts": 3,
        "summoner1Casts": 3,
        "summoner1Id": 6,
        "summoner2Casts": 3,
        "summoner2Id": 12,
        "summonerId": "lsu5f6_FK7J6vpwZt4Zets9HVTfpnqyfu_l-oloj4tq959iIQVrhemxdVw",
        "summonerLevel": 184,
        "summonerName": "guilhermehm9",
        "teamEarlySurrendered": false,
        "teamId": 100,
        "teamPosition": "JUNGLE",
        "timeCCingOthers": 13,
        "timePlayed": 1107,
        "totalDamageDealt": 40987,
        "totalDamageDealtToChampions": 9275,
        "totalDamageShieldedOnTeammates": 0,
        "totalDamageTaken": 13809,
        "totalHeal": 1436,
        "totalHealsOnTeammates": 0,
        "totalMinionsKilled": 34,
        "totalTimeCCDealt": 165,
        "totalTimeSpentDead": 97,
        "totalUnitsHealed": 1,
        "tripleKills": 0,
        "trueDamageDealt": 920,
        "trueDamageDealtToChampions": 626,
        "trueDamageTaken": 1166,
        "turretKills": 1,
        "turretTakedowns": 3,
        "turretsLost": 0,
        "unrealKills": 0,
        "visionScore": 6,
        "visionWardsBoughtInGame": 0,
        "wardsKilled": 0,
        "wardsPlaced": 4,
        "win": true
      }
    ],
    "platformId": "BR1",
    "queueId": 850,
    "tournamentCode": ""
  }
}
```
