Welcome to the Clash Of Clans wiki!

# Contribution Instructions
* General [instructions](https://github.com/dotnet/runtime/blob/master/CONTRIBUTING.md) for contributions to follow.
* Follow [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) for software development.

# C# Coding Style
* DO follow [C# coding style](https://github.com/dotnet/runtime/blob/master/docs/coding-guidelines/coding-style.md)

# Test Naming Conventions
* Aim for test names that describe behavior not implementation.
* When a test fails, without reading a test code, one should understand what he/she broke.
  * `This test tests [that|to] ...`

# List of null properties
Next is a list of model properties that might contains null values when received from Supercell API. Because of that the properties are defined nullable in the specific model. The content of the `CheckedNullableTypes.txt` file:
```
Clan:ChatLanguage, 18.4.2021, total 73
Clan:Description, 9.10.2020, total 24
Clan:Location, 9.10.2020, total 1, #JVVQ80JU=Not set
Clan:MemberList, 9.10.2020, total 24
Clan:WarLosses, 9.10.2020, total 45
Clan:WarTies, 9.10.2020, total 45
ClanVersusRanking:ClanPoints, 10.10.2020, total 1, is not in the response!
ClanWar:AttacksPerMember, 29.9.2021, total 4
ClanWarLogEntry:AttacksPerMember, 29.9.2021, total 15
ClanWarLogEntry:Result, 9.10.2020, total 25
ClanWarMember:Attacks, 9.10.2020, total 552
ClanWarMember:BestOpponentAttack, 9.10.2020, total 568
Cursors:After, 9.10.2020, total 57
Cursors:Before, 9.10.2020, total 68
LegendLeagueTournamentSeasonResult:Id, 9.10.2020, total 281
LegendLeagueTournamentSeasonResult:Rank, 9.10.2020, total 248
Location:CountryCode, 9.10.2020, total 11
Player:BuilderHallLevel, 10.10.2020, total 11
Player:Clan, 10.10.2020, total 3
Player:League, 10.10.2020, total 281
Player:LegendStatistics, 10.10.2020, total 525
Player:Role, 10.10.2020, total 3
Player:TownHallWeaponLevel, 10.10.2020, total 415
Player:WarPreference, 29.9.2021, total 16
PlayerAchievementProgress:CompletionInfo, 10.10.2020, total 800
PlayerItemLevel:SuperTroopIsActive, 18.4.2021, total 833
PlayerLegendStatistics:BestSeason, 10.10.2020, total 3, only bestVersusSeason data available (i.e. no legend achievements for main village)
PlayerLegendStatistics:BestVersusSeason, 10.10.2020, total 245
PlayerLegendStatistics:PreviousSeason, 10.10.2020, total 241
PlayerLegendStatistics:PreviousVersusSeason, 10.10.2020, total 279
PlayerRanking:Clan, 10.10.2020, total 1
PlayerRanking:League, 10.10.2020, total 2, /leagues/29000022/seasons/2020-07?limit=5 - request contains league info thus empty in reply
PlayerRanking:PreviousRank, 10.10.2020, total 2
PlayerVersusRanking:Clan, 10.10.2020, total 1, player is clanless
UrlContainer:Large, 9.10.2020, total 701
UrlContainer:Medium, 9.10.2020, total 68
UrlContainer:Tiny, 9.10.2020, total 1556
WarClan:Attacks, 10.10.2020, total 20
WarClan:ExpEarned, 10.10.2020, total 42
WarClan:Members, 10.10.2020, total 38
WarClan:Name, 10.10.2020, total 38
WarClan:Tag, 10.10.2020, total 38
```
