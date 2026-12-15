# Bird Sounds quiz

A small bird-song quiz for the browser: listen to a recording, pick the bird.

This was a learning exercise from May 2022, built to try out
[Create React App](https://github.com/facebook/create-react-app) with TypeScript
and Material UI. **It is not maintained.** Dependencies are pinned to what was
current in 2022 and have not been updated since. You are free to use it however
you like (see [License](#license)).

## Why "Nature in the City"?

I made the quiz to practice identifying birds by ear before volunteering for
the bird surveys run by [Nature in the City](https://www.fcgov.com/natureinthecity/),
a program of the City of Fort Collins Natural Areas Department. Its Community
Science Biodiversity Project trains volunteers to count the birds and
butterflies they see and hear at assigned sites around the city, several times
each between mid-May and mid-August. The counts help the city track how well
its network of parks and open spaces works as habitat for wildlife. The birds
in the quiz are ones a volunteer is likely to meet on those surveys.

## How the quiz works

1. Press **Start**. The score resets and the app picks a bird at random.
2. The right side shows an audio player for each recording available for that
   bird, labeled by type (song, call, alarm, flight, and so on). Play as many as
   you like.
3. The left side lists every bird in the quiz as a button. Click the one you
   think you are hearing.
4. The app tells you how you did (a green thumbs-up, or a red thumbs-down with
   the correct answer), updates the score, and moves on to another bird.
5. Press **Stop** whenever you are done.

## Features

- 15 birds common to Fort Collins, Colorado, with 35 recordings between them
- Several recording types per bird where available: song, call, alarm, flight,
  drumming, begging
- Running score: correct, incorrect, and percent correct
- Immediate feedback after every answer, including the right answer when you
  miss
- Tries not to ask about the same bird twice in a row
- Data-driven: the bird list lives in one JSON file, so adding a bird needs no
  code changes
- No backend, accounts or tracking. It builds to static files that can be
  hosted anywhere.

### Birds included

| Code | Bird | Recordings |
|---|---|---|
| AMGO | American Goldfinch | song, call |
| AMRO | American Robin | song, call, alarm |
| BARS | Barn Swallow | song |
| BCCH | Black-capped Chickadee | song, call, alarm |
| BLJA | Blue Jay | song, call, alarm |
| COGR | Common Grackle | call |
| DOWO | Downy Woodpecker | drumming |
| HOFI | House Finch | song, call |
| HOWR | House Wren | song, call, alarm |
| NOFL | Northern Flicker | song, call, begging |
| RWBB | Red-winged Blackbird | song, call, alarm, flight |
| SOSP | Song Sparrow | song, call, alarm, flight |
| WEKI | Western Kingbird | call |
| WEME | Western Meadowlark | call |
| YWAR | Yellow Warbler | song, call, flight |

## Running it

The app is in the `my-app` folder. You need Node.js and npm. It was written
against Node 16; newer versions may need extra flags or dependency updates.

```sh
cd my-app
npm install
npm start        # development server at http://localhost:3000
npm run build    # static site in my-app/build
```

## Project layout

```
my-app/
  public/birds/<CODE>/*.mp3   recordings, one folder per four-letter bird code
  src/birds.json              the bird list: code, name, and recordings
  src/App.tsx                 game state: start/stop, random pick, scoring
  src/GameControls.tsx        Start/Stop buttons and answer feedback
  src/GameScore.tsx           score display
  src/GameQuestion.tsx        answer buttons and audio players
  src/interfaces/             TypeScript types for birds and the score
```

To add a bird, put its MP3 files in `public/birds/<CODE>/` and add an entry to
`src/birds.json`:

```json
{
  "code": "MODO",
  "name": "Mourning Dove",
  "calls": [
    { "type": "Song", "src": "/birds/MODO/song.mp3" }
  ]
}
```

## License

The code is released under the [MIT License](LICENSE).

The MIT License covers the source code only. The source of the bird recordings
in `my-app/public/birds` was not recorded in this repository, and they may be
subject to their original owners' terms. If you plan to republish this project,
replace them with recordings you have the right to use.
