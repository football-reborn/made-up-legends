# Made-Up Legends

Made-Up Legends is the almanac Football Reborn ships with: about eleven thousand invented football people (players, coaches and referees) and nearly two thousand invented clubs, in the [Open Football Almanac](https://github.com/football-reborn/open-football-almanac) format 1.1. Every name, club, colour, crest and date in it is invented, and none of the people or clubs is a real one. Its parameters recall real football from the 1920s to the 2020s.

It is licensed under CC BY 4.0, the Creative Commons Attribution 4.0 International licence (see `LICENSE`): copy it, change it and publish what you make from it, giving the attribution "Made-Up Legends, by the Football Reborn contributors, CC BY 4.0" and saying whether you changed it.

## What is in it

- `manifest.json`: the almanac's name, the year it describes, its licence and language.
- `people/<id>.json`: one file a person. A player holds his role, positions, foot, stature, the six category ratings and 60 sub-attributes, his prime year, his main club, his career season by season and his national-team years. A coach holds his stature, formations, characteristics and spells. Every person has a name, birth year and nationality, and a player his height; a referee has nothing more.
- `clubs/<id>.json`: one file a club, with its country, founding year, colours, crest, kit and its Latin name for the game's clone world.
- `build/almanac.json`: the whole almanac in one file, the one a game downloads. It is rebuilt from the folders by the validator and committed with them. Football Reborn reads it at the commit of the almanac's latest published release.

There are no biographies, honours, trophies, sources or looks: a game draws a look from each person's seed, and a career's honours come from the seasons the game plays.

## Starting your own almanac from it

This repository is a GitHub template. Press **Use this template** to make your own copy, or clone it, then:

1. Change `manifest.json`: your almanac's name, description, authors, the year it describes and its licence.
2. Add, edit or remove files in `people/` and `clubs/`. The format, file by file, is in the standard's [`docs/format.md`](https://github.com/football-reborn/open-football-almanac/blob/main/docs/format.md), and what the game does with each field is in its [`docs/authors-guide.md`](https://github.com/football-reborn/open-football-almanac/blob/main/docs/authors-guide.md). A file's name is its id: once others use your almanac, do not rename a file, because the id keeps a person across versions.
3. Check and build it with the validator, which needs Node.js 22.18 or later and nothing else:

   ```
   git clone https://github.com/football-reborn/open-football-almanac
   node open-football-almanac/src/cli.ts validate path/to/your-almanac
   node open-football-almanac/src/cli.ts build path/to/your-almanac
   ```

   `validate` lists every refusal with its code, file and place, and says which world sizes the almanac fills alone. `build` writes `build/almanac.json`; commit it with the change that produced it. `format` rewrites the files in the canonical form, so a diff shows only real changes.
4. Add the topic `open-football-almanac` to your repository and publish a release on the commit that holds the rebuilt `build/almanac.json`. Football Reborn lists an almanac only once it has a published release, shows the release's name, and downloads the build at the commit of the latest one; drafts and pre-releases are skipped.
