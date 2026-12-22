<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Veyra for Windows — By Dev.Goetia">
</p>

<p align="center"><strong>League of Legends companion for Windows</strong><br>Version 0.11.1 · C# · WPF · WebView2</p>

<p align="center"><a href="https://github.com/GoetiaWW/Veyra/releases/download/v0.11.1/Veyra-0.11.1-Setup.msi"><strong>Download for Windows x64</strong></a> · <a href="https://github.com/GoetiaWW/Veyra/releases/tag/v0.11.1">Release notes and checksum</a></p>

> Archived release. The screenshots use refreshed demonstration views. The original Windows installer is unchanged.

Veyra checks GitHub weekly while it’s running and idle. **Update** opens the release page in your browser. Download the MSI and open it to install the new version. You can also choose **Check for updates** from the tray menu.

## In a match

Select **Live** in the champion guide to compare both teams. In draft, lane assignments are estimates based on visible picks. In game, Veyra uses available live stats.

![Live match preview with demo champions](./assets/live.png)

Use **Ctrl+X** in a windowed or borderless match to see both teams, ranks where available, KDA, CS and the selected champion’s items. Drag the header to move the panel. Click outside or press Ctrl+X again to hide it.

![Veyra team overview with demonstration players](./assets/panel.png)

Under **Overlays**, choose a corner and opacity. The optional tracker shows farming pace, estimated inventory value, objective reminders and a recommended skill order. The vision reminder uses time since the last vision score change. Choose up to three augments on the Mayhem page to pin during a game. These tiers measure popularity.

![Overlay controls and preview](./assets/overlays.png)

## Players and news

Select the Veyra logo to find a player on their server, open a champion guide or catch up on League news. Open **Patch notes** to read an article in Veyra.

![Player search, latest news and champions](./assets/start.png)

## Tier list

Choose **Solo/Duo**, **Flex**, **ARAM**, **ARAM Mayhem** or **URF**. Filter ranked results by rank, server and role. Each ranked tier compares champions in the same role and accounts for sample size. Patch changes use the worldwide Emerald+ Solo/Duo sample. URF uses patch 26.04.

![Champion rankings with champion portraits and win rates](./assets/01-Tier-board.png)

Select a champion to compare rune pages, spells, items, matchups and a four-row ability order. Veyra estimates the opposing lane from visible locked picks and historical role frequencies. You can correct it manually. Build suggestions display pick rates and win rates where data is available. Each component has its own sample.

**Save item set** sends the previewed build to **Collection → Items** and checks the result. The guide, overlay and export share the same champion and role data. Item sets use patch 26.24 samples. Fewer than 100 core builds count as a small sample. Builds without reliable item data cannot be saved. Later item groups show options for each slot. Rune pages have their own controls. Every Jungle pair includes Smite. Choose D or F for Smite in Jungle and Flash in other roles. Keep preserves your current key where possible.

![Fizz Jungle guide](./assets/jungle-build.png)

Edit either rune tree and the three stat shards. **Apply runes** checks the active page in League. Automatic rune and summoner spell imports have separate switches. A change made directly in League pauses automatic replacement of that page.

![Rune editor](./assets/rune-editor.png)

Support guides show the World Atlas quest and all five reward options.

![Nautilus Support guide](./assets/support-build.png)

### Champion research

Filter published matches by role or region. Open a match to see both teams, spells, runes and final items. The specialist view shows players and their reported builds when available.

Synergies keeps published duo statistics separate from recorded matches. Abilities includes clips when available.

### Counters

Choose an opponent by name or portrait. The left column shows threats to your champion. The right suggests other picks into your opponent. Each pair has at least 100 recorded games. Opening a different build keeps the opponent selected. Abilities includes the passive, Q/W/E/R descriptions, cooldowns and a level-by-level order where available.

![Sion against Lee Sin with threats and alternative jungle picks](./assets/06-Counters.png)

### Leaderboard

Switch between EUW, EUNE, NA and KR to view the top 20 players, their champions, LP, wins and losses. The leaderboard checks for updates every three minutes while open. The preview uses sample standings.

![Challenger standings with rank colors and region controls](./assets/07-Challenger.png)

Press **F11** to enter or leave full screen. Select Draft to view your queue settings.

![Centered draft preferences](./assets/home.png)

## Draft settings

I wanted to switch from Jungle to Support without having to set up my champions again. Veyra remembers separate choices for each role and account. Use the tabs to edit your settings for Normal Draft, Ranked Solo/Duo and Ranked Flex. When League assigns your role, Veyra loads the saved choices for that role automatically. All five roles work, including your second choice and autofill. The queue clock follows the time reported by League. Each action gets its own countdown. The wait shortens when planning or ban time runs low. Press Esc with the app focused to pause.

The gold icon shows which role you’re editing. A saved hover comes first. If it’s unavailable or you have no fixed pick, Veyra looks at your recent games in that role and your champion mastery. It skips teammates’ choices and leaves lock-in to you. Bans only use the champion you explicitly saved for the assigned role. The ban picker shows how often each champion’s team won when they faced each other, with a warning for small samples.

<p align="center">
  <img src="./assets/picker.png" width="920" alt="Champion search with portraits and names in a scrollable grid">
</p>

## Profile

Hover over the account name to browse saved profiles. Each day shows wins, losses, win rate, KDA and known LP changes. Click a game for its scoreboard. Veyra retrieves missing players when League has the match on the connected server. Your saved stats stay visible if the lookup fails. Use **Retry** to check again. Click a name to open a public profile with available recent games. Expand a match for damage, gold, vision and KDA. Click the portrait to see that player's match stats. The searchable champion pool combines roles and queues. The timeline shows recorded events. Graphs track gold, XP, CS and levels.

**Activity** shows play times and win rates. The streak next to a player’s name counts consecutive wins or losses. Season totals and recorded matches are shown separately. League can return the same 20 matches for multiple pages. Older results, individual LP changes and timelines may be unavailable.

![Player activity and play times](./assets/activity.png)

![Daily record and match cards with both teams](./assets/history.png)

![Selected champion’s rune page](./assets/match-runes.png)

![Ten-player scoreboard and individual stats](./assets/scoreboard.png)

**Rank comparison** inside a match lets you compare the same role across Iron through Challenger. The center mark is the selected benchmark. Opponent ranks reflect the standings at lookup time. The champion pool and LP chart use local records, with gaps left unfilled. Mouse side buttons and Alt+Left or Alt+Right move through the app.

![Role-specific benchmarks and tier selector](./assets/rank-compare.png)

Rank comparisons use historical benchmarks for CS, KDA and vision. Some benchmarks group Master and higher ranks together. The 15-minute estimate uses the gold difference and rank. Team compositions and objectives fall outside that estimate.

## Matchups

Choose a champion to see their most-played role and frequent opponents. Select any lane icon under either champion to compare that exact pair of roles. The percentage beside a role shows how often the champion played there. The meter shows how often the opponent’s team won. Red means above 50%, gold means exactly 50%, and green means below 50%. Each comparison shows the number of games and the difference from 50%.

Compare up to four alternative picks without changing your saved hover. Their win rates use each alternative’s perspective. Larger samples carry more weight in the ordering.

<p align="center">
  <img width="920" src="./assets/matchups.png" alt="Nautilus against Thresh with lane selectors, opponent frequencies and four alternative picks">
</p>

Search either side by name and click a portrait, or open the compact picker from the center of the matchup. Type a name or double-click a portrait to compare another champion.

<p align="center">
  <img width="920" src="./assets/matchpicker.png" alt="A compact champion search window with the matchup visible in the background">
</p>

Matchups use aggregate results from 840,431 EUW ranked games played from October 24 to November 22, 2026. Data credit goes to heyitsfahd’s LoLGamesDataset (MIT).

## Project status

**Windows test release · Version 0.11.1**

[Download the Windows x64 installer](https://github.com/GoetiaWW/Veyra/releases/download/v0.11.1/Veyra-0.11.1-Setup.msi) or check the [release notes and checksum](https://github.com/GoetiaWW/Veyra/releases/tag/v0.11.1). The installer is unsigned. Application source remains private. Screenshots use demonstration accounts and sample personal histories. Matchup percentages use the bundled dataset.

The experimental build includes automated ready checks, hovers, bans and spell selection. [Riot’s guidance on third-party applications](https://support-leagueoflegends.riotgames.com/hc/en-us/articles/225266848-Third-Party-Applications) warns that automation can put an account at risk. The project has no Riot endorsement.

## Privacy and credits

Settings, mastery order, ban history, scoreboards, LP records and timelines stay on your PC. This release uses external statistics services for standings and searches. Player searches send the requested Riot ID and region. Build lookups send the champion and role without an account ID. Champion pool requests and professional player photos also use external services. Update checks contact GitHub. Champion artwork and names come from Riot Games.

Veyra isn’t endorsed by Riot Games and doesn’t reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

<p align="center"><strong>By Dev.Goetia</strong> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW">GitHub</a> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW/Rift-Reset">Rift Reset</a></p>
