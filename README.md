# Purr & Pour

A cozy pixel cat cafe in a snowy mountain village. One HTML file, no libraries. A sister to Stillwater.

Flip the door sign, tap a guest, tap the ingredients in order. Look after the cats, feed strays at the door, decorate, and build
a bakery, a reading lounge and a cat attic. There is no way to lose: quick cups earn tips, slow ones cost nothing.

Everything worth changing is in section 1, "TWEAK ME", of `index.html`:

* `CONFIG`: pace, tips, how fast cats and people bond, when strays come.
* `RECIPES`, `ROOMS`, `THINGS` (furniture), `START` and `GIFTS` (what stands where at the beginning).
* `GUESTS`: the regulars, how they look, and what they say on each visit. `LETTERS`: Mom's letters.
* `BUILDS`, `BUILD_OF`: how big and how round cats are, and who is what.
* `COATS`, `STRAYS`, `SHELTER`, `JOBS`: the cats.

* `RANKS` and `POUR`: how a drink is judged, from lazy to perfect, and what that pays. Hold an ingredient, let go at the gold line.
* `TREATS`, `BONDS`, `WEARS`: the treat jar, how friendships, love and kittens work, and what cats can wear.
* `DAILY` and `STORY`: three small tasks a day, and the notes on the board with their rewards.
* `MAKER`: the note from the one who made this game, on the board and once a day somewhere in the house.
* `WALLS`, `FLOORS`, `freeRoom`, `freeRooms`: the extra rooms, which are just for decorating.

* `TABLES`: where every ingredient stands, for ever. `amount` gives each ingredient its own gold line, the same in every drink.
* `COLOURS`, `MAIN`: the colours for furniture, and which colours of a piece change. `DINING`: the floors below the cafe. `crowd`: how many more guests they bring.
* `SCENES`, `SCENE_MIX`: the moods (season, hour, weather, and what is in the air).
* `SUSHI`, `FISH`, `UPGRADES`, `SUSHI_START`, `SUSHI_DINING`: the sushi place: dishes, market prices, tools, what stands in it, and its floors. `PLACES.sushi.price` is what it costs.
* `PACE`: how fast cats carry cups when their job is waiter.

Cats decide for themselves. Six laps with the same regular, and a cat wants to go home with them. Enough love for the cafe first,
and it stays for good. A good friend in the house usually makes it stay, too. `rel` and `grow` keep track of who likes whom.

The sky follows the clock of the village (`save.clock`) and the season of the week. To try other times: `?hour=21&weather=storm` (`clear`, `snow`, `rain`, `storm`), or a whole date with
`?date=2027-01-15T18:00`.

## A day, and the fish

A day in the village takes about a quarter of an hour (`DAY`, `tickDay`); the cafe is open from 7 to 6, the sushi place always. `evening`, `sleep` and `wakeUp` lead to
the next morning; after a longer while away it is simply morning again. `?hour=` holds the time still. On a festival evening time passes three times as slowly.

Only fish on ice can be cooked (`stock`, `spare`, `useFish`). `newMarket` makes the list of the morning: what there is, how much and for how much, one thing at half the
price. `save.ice` is fish from the market, `save.lots` fish from a crate with its species, size and who caught it; that one has a label on the board, tips better, and has
a dish of its own (`FISH_DISHES`, `spDish`, the fish book in `save.book`). `wishCode` turns her wish list into a code for Stillwater, which reads it in `crate.readWish`.
`WISH_KINDS` there and here have to stay in the same order.

## Seasons

Every week is a season, from Saturday to Friday (`SEASON_START`, `SEASON_ORDER`, `week`), and it turns at five in the morning. `SEASONS` says what each one brings:
recipes that are learned while serving (`SEASON_CUPS`) and stay, decorations that are in the shop only that week, a card, and a festival on Friday evening from
`FEST_FROM` on. In front of the cafe lies a garden for the cats (`garden`) next to a cherry tree with four coats. `dress` puts the guests into straw hats or scarves.
The festivals: `gameNight` (winter), a picnic, lantern night (`wishes`) and the harvest table (`FEST_THINGS`, `festSeats`). To see one: `?fest=summer&date=2027-01-22T21:00`.

## Two places

The old sauna up the path becomes a sushi place. Each place has its own house (`save.houses`); coins, cats, friends and recipes are shared, and the place you
are not in waits (`stash`, `travel`). Cats of the
cafe come by on their own when it smells of fish (`roam`), and some strays only ever come there (`place:'sushi'` in `STRAYS`).

**Making sushi** (`craft`): things are laid on by hand (`lay`, `guide`), rice is a little heap that is rubbed flat (`rub`, a field of `GW` by `GH` cells), then comes the
roll, the cut with its combo, and the look inside. `PICTURE` says which fillings draw which picture, `TASTE` what goes well together, for guests who say "surprise me".
Rolls that somebody loved go on the menu under her own name (`save.rolls`). `sushiGL` paints the board: a small ray marcher with real materials (rice grains, nori,
fish, bamboo, steel) in pixels. Without WebGL 2, `flat` draws the same scene simply. To try the board at another grain: `?sushipx=3`.

**Crates from Stillwater.** In Stillwater's basket somebody can pack fish and a note. That becomes a code (`CRATE`: version, number, up to eight fish with their
size, sender, note, checksum, in base 32), and the sushi place unpacks it. No server and no account. `CRATE_FISH` lists the fish of Stillwater in the order of its
`SPECIES`: new fish only ever go at the end, in both games. `FISH_ART` are their pictures, painted by Stillwater and made small.

## Outside

Section 5b paints everything outside on the graphics chip (WebGL 2), one dot of the landscape for one dot of the house. Phones without it get the
older painted landscape; `?plain=1` shows that one. To try things: `?aurora=1`, `?fog=1`.

* `DOMES`: six photographed skies (HDRI, Poly Haven, CC0: Qwantani Dusk 2, Kloofendal 48d, Belfast Sunset, Kloppenheim 02, Mud Road, Evening Road 01).
  `WHEN` says which one belongs to which hour, `light` how their colours reach the snow, the trees, the house and the people.
* The mountains are a real landscape of ridges, seen once; their light and shadows are worked out again as the sun moves.
* `windAt` is the wind everywhere, for trees, smoke, scarves, the sign and the lamps. `air.to` sets wind, snow, mist and northern lights by weather.
* `snowMap` is the deep snow with its tracks, `snowRoof` the load on the roofs and what slides down. Drag on snow to draw, on the roof to brush it, tap
  the ground three times for a snow cat, tap a big fir to shake it.

The cabin from outside is a real model (`MODEL`, `paint`): logs, boards, shingles, field stones, porch, firewood, garland. The chip looks at it once after
building or when the season changes, a few rows per picture, and then sun, moon, lantern and northern lights fall on it live (`pLit`). Its wood, log ends,
stones, boards, attic window and chimney are Stillwater's formulas, and so are the snow on the roofs with its slabs (`snowRoof`, `pRoof`), the drifts on
the ground, the fence and the flakes (`pFall`). `bankAt` is the line where the snow leans against the house: ground and house share it, so they meet.

`fillScreen` keeps the page as tall as the glass in an app on the iPhone's Home Screen. A height once found stays, whatever iOS reports later.

Inside, everything is drawn live in order of depth. What shines (fire, bulbs) has a sheet of its own, and whatever stands in front is cut out of it.
Cats stand on surfaces measured from the pictures of the furniture (`place`), jump with gravity (`jump`, `LEAP`), plan their way up (`wayUp`) and walk round things.

Everything is painted by code: `Sheet` in section 2 is the painter, cats and people are jointed figures (section 3), furniture is in
section 4, the landscape and the house in section 5. Sounds and music are played live (section 8).

When a mood changes the season, `seasonTurns` lets the snow come or thaw over `seasonChange` seconds, as in Stillwater: the roofs let go first, then the ground
clears in patches. Lumps heap up where they land and slump where the heap gets too steep.

Raise `VERSION` with every update, so that installed copies refresh themselves. Lettering: Jersey 10, see `FONT-LICENSE.txt`.
