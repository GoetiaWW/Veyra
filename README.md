<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Veyra for Windows — By Dev.Goetia">
</p>

<p align="center"><strong>League of Legends companion for Windows</strong><br>Version 0.11.1 · C# · WPF · WebView2</p>

<p align="center"><a href="https://github.com/GoetiaWW/Veyra/releases/download/v0.11.1/Veyra-0.11.1-Setup.msi"><strong>Download for Windows x64</strong></a> · <a href="https://github.com/GoetiaWW/Veyra/releases/tag/v0.11.1">Release notes and checksum</a></p>

Veyra checks GitHub weekly while it’s running and idle. **Update** opens the release page in your browser. Download the MSI and open it to install the new version. You can also choose **Check for updates** from the tray menu.

## In testing · 0.11.8

Select the **UK** or **Kuwait** flag beside your account to switch between English and Arabic. Veyra remembers your choice on this PC.

Press **Ctrl**, then **X** to see both teams. Your row is highlighted in gold. Open **Overlays** while League is idle and select **Try the overlay** to practice with fictional players.

![English overlay preview showing five lane matchups and fictional players](./assets/panel.png)

<details>
<summary>Compact rows in Arabic</summary>

![Arabic preview of the same five matchups with compact rows](./assets/panel-ar.png)

</details>

**LP history** opens on the full season. Follow the colors as you move between ranks, switch between Solo/Duo and Flex, or zoom in on the last 20 or 100 points. Hover a solid point for its rank, LP and date. Select a linked point to open its match.

![Season LP history on a demonstration account, from Gold through Platinum to Emerald](./assets/lp-history.png)

Your season record includes every ranked game League counts. The chart shows the rank readings Veyra has available. Solid dots mark recorded ranks. Hollow dots mark earlier estimates, which you can hide. Net LP uses the first and last recorded ranks in view. When a local season archive is available, expand a month to see recorded LP gains and losses. Daily readings stay separate from individual matches.

**Season** breaks down your recorded matches by role and champion. **Next game** links one practice suggestion to the Solo/Duo games behind it.

**Timeline** lines up purchases, fights and objectives with a slider for the recorded snapshots. Select a player in **Graphs** to compare gold, CS, XP or levels with their lane opponent.

Choose a player’s name or portrait to open their public profile, recent matches and champion pool. Select **My profile** to return. Match and rank coverage depends on the server and the player’s privacy settings.

The leaderboard checks the connected server every minute while open and idle. When a live table is unavailable, Veyra shows the date of the most recent available standings. Screenshots below include the test build and demonstration players. The public download remains 0.11.1.

## In a match

Select **Live** in the champion guide to compare both teams. In draft, lane assignments are estimates based on visible picks. In game, Veyra uses available live stats.

![Live match preview with demo champions](./assets/live.png)

<details>
<summary>Arabic matchup preview</summary>

![Both teams in the Arabic champion guide with the lane estimate and matchup win rate](./assets/matchup-ar.png)

</details>

In the test build, use **Ctrl+X** in a windowed or borderless match. Each row shows champions, levels, KDA, kill participation, CS and items. Public ranks, LP and win rates appear when available. Hover over a player for their season record, vision score, keystone and spells. Select a name to view the profile in Veyra.

Drag the header to move the panel. Press **Ctrl+X** again or click outside to close it. In a live match that click also reaches the game.

Under **Overlays**, turn on **Compact rows** for a smaller panel. Enable **Show for 12 seconds when players load** for a single automatic preview at match start. Reconnecting to the same match won’t trigger a second preview. Choose a corner and opacity for the tracker. The optional tracker shows farming pace, estimated inventory value, objective reminders and a recommended skill order. The vision reminder uses time since the last vision score change. Choose up to three augments on the Mayhem page to pin during a game. These tiers measure popularity.

![Player board and tracker controls with fictional players](./assets/overlays.png)

## Players and news

Select the Veyra logo to search for a player by server, open a champion guide or browse League news. Select a title in Patch notes to read the full article in Veyra.

![Player search, latest news and champions](./assets/start.png)

## Tier list

Choose **Solo/Duo**, **Flex**, **ARAM**, **ARAM Mayhem** or **URF**. Filter ranked picks by rank, server and role. Veyra ranks eligible picks by the lower bound of a 95% Wilson interval, then assigns tiers by percentile within each role. Patch changes are measured in percentage points for the worldwide Emerald+ Solo/Duo sample. URF uses the last available snapshot from patch 26.04.

![Champion rankings with champion portraits and win rates](./assets/01-Tier-board.png)

Select a champion to compare rune pages, spells, items, matchups and a four-row ability order. Veyra estimates the opposing lane from visible locked picks and historical role frequencies. You can correct it manually. Build suggestions display pick rates and win rates where data is available. Each component has its own sample.

**Save item set** sends the previewed build to **Collection → Items** and checks the result. The guide, overlay and export share the same champion and role data. Item sets use patch 26.24 samples. Fewer than 100 core builds count as a small sample. Builds without reliable item data cannot be saved. Later item groups show options for each slot. Rune pages have their own controls. Every Jungle pair includes Smite. Choose D or F for Smite in Jungle and Flash in other roles. Keep preserves your current key where possible.

In the test build, **Rune match** means the item path and your complete rune page appear in the same recommended build. The offline guide includes 684 such pairs across 173 champions. When a page has no match, the guide labels the available general or matchup build. Choose **Builds** to set a different path for that page and matchup during this session. Select **Use auto** to restore the recommendation.

![Fizz Jungle guide](./assets/jungle-build.png)

<details>
<summary>Preview an item set before saving</summary>

**Save item set** shows the items in purchase order. You can include the selected rune page. Summoner spells stay unchanged.

![Sion Jungle item set with the optional rune checkbox and Save item set button](./assets/save-items.png)

</details>

Edit either rune tree and the three stat shards. **Apply runes** checks the active page in League. Automatic rune and summoner spell imports have separate switches. A change made directly in League pauses automatic replacement of that page.

![Rune editor](./assets/rune-editor.png)

Support guides show the World Atlas quest and all five reward options.

![Nautilus Support guide](./assets/support-build.png)

### Champion research

Explore 1,723 pro matches across 173 champions. Filter by role and region, then open a match to see both teams, spells, runes and final items. One-tricks shows champion specialists and their reported builds where available.

Synergies shows published duo results alongside recorded matches, with a separate sample size for each. Abilities includes video previews where available.

### Counters

Choose an opponent by name or portrait. The left column shows threats to your champion. The right suggests other picks into your opponent. Each pair has at least 100 recorded games. Opening a different build keeps the opponent selected. Abilities includes the passive, Q/W/E/R descriptions, cooldowns and a level-by-level order where available.

![Sion against Lee Sin with threats and alternative jungle picks](./assets/06-Counters.png)

### Leaderboard

Switch between EUW, EUNE, NA and KR to see the top 20 standings, LP, wins and losses. Use **Refresh** to check for changes. In the test build, hover over the portraits to see the champion names and whether they represent recent Solo/Duo picks, most played champions or mastery. Public standings refresh every 15 minutes while you’re viewing that server and League is idle. Availability varies by server. The screenshot uses demonstration names and champion selections.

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

Hover over the account name to browse saved profiles. Each day shows wins, losses, win rate and KDA. Green and red pills show recorded LP gains and losses. Click a game for its scoreboard. Veyra retrieves missing players when League has the match on the connected server. Your saved stats stay visible if the lookup fails. Use **Retry** to check again. Click a name or portrait to open the player’s public profile. Choose **Stats** in a match to inspect damage, gold, vision and KDA. The searchable champion pool combines roles and queues. The timeline shows recorded events. Graphs track gold, XP, CS and levels.

**Activity** shows play times and win rates. The streak next to a player’s name counts consecutive wins or losses. Season totals and recorded matches are shown separately. League can return the same 20 matches for multiple pages. Older results, individual LP changes and timelines may be unavailable.

![Player activity and play times](./assets/activity.png)

![Daily record and match cards with both teams](./assets/history.png)

![Selected champion’s rune page](./assets/match-runes.png)

![Ten-player scoreboard and individual stats](./assets/scoreboard.png)

**Rank comparison** inside a match lets you compare the same role across Iron through Challenger. The center mark is the selected benchmark. Opponent ranks reflect the standings at lookup time. The champion pool and LP chart use local records, with gaps left unfilled. Mouse side buttons and Alt+Left or Alt+Right move through the app.

![Role-specific benchmarks and tier selector](./assets/rank-compare.png)

Compare your results with published rank averages and role medians. Some samples group Master and higher ranks together as Master+. The 15-minute win estimate uses historical gold differences by rank. Team compositions and objectives can change the outcome.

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

The matchup table covers 840,431 EUW ranked games from October 24 through November 22, 2026. These historical averages come from heyitsfahd’s LoLGamesDataset (MIT).

## Project status

**Windows test release · Version 0.11.1**

[Download the Windows x64 installer](https://github.com/GoetiaWW/Veyra/releases/download/v0.11.1/Veyra-0.11.1-Setup.msi) or check the [release notes and checksum](https://github.com/GoetiaWW/Veyra/releases/tag/v0.11.1). The installer is unsigned. Application source remains private. Screenshots use demonstration accounts and sample personal histories. Matchup percentages use the bundled dataset.

The experimental build includes automated ready checks, hovers, bans and spell selection. [Riot’s guidance on third-party applications](https://support-leagueoflegends.riotgames.com/hc/en-us/articles/225266848-Third-Party-Applications) warns that automation can put an account at risk. The project has no Riot endorsement.

## Privacy and credits

Settings, champion mastery order, ban history, saved scoreboards, LP records and timelines stay on your PC. The current test build reads public profiles and standings through the connected League client. Optional regional lookups send the requested Riot ID and region to Riot. Checking online champion totals shares the selected profile and server with a statistics service. The public download uses external statistics providers for player searches. Build searches send the champion and role without your account ID. Weekly update checks contact GitHub. Champion portraits and names come from Riot Games.

Veyra isn’t endorsed by Riot Games and doesn’t reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

<p align="center"><strong>By Dev.Goetia</strong> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW">GitHub</a> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW/Rift-Reset">Rift Reset</a></p>
