# The Home Game moved

The game is served only from https://homegame.suitedace.com (repo [ShystersApps/homegame](https://github.com/ShystersApps/homegame)), so every player gets the newest build as soon as it merges.

`homegame/index.html` here is a small forwarding page. The first time someone who played at suitedace.com/homegame/ comes back, it carries their save across in the link: browsers keep saves per address. The game only takes that save if it has none of its own, and it cleans it the same way it cleans a pasted backup.

The old copy-on-a-timer workflow (`sync-homegame.yml`) was removed, because GitHub's timer often ran hours late and players got stale builds.
