# Abhi's Food Picks

A pastel map of my favourite places to eat in Bengaluru, with the Purple, Green and Yellow metro lines.

## Add a place

1. Open the map with `#edit` at the end of its address.
2. Tap **Add a place**, fill in the form and add it.
3. Tap **Save for everyone** and follow the steps. They copy your places into `my-places.json` in this repository.

If a new place has the same name as one already on the map, it is added as another branch.

## Rate a place

In the same edit mode, tap any pin, then **Rate it**. Choose 1 to 5 stars, add what to order if you like, and tap **Save for everyone**. A rating covers every branch of that place.

## Instant saving

Tap **Set up instant saving** in edit mode and follow the steps once. After that, this browser saves every change straight away and opens the map in edit mode by itself. Add `#view` to the address to see what visitors see. The GitHub key stays in that browser and is never stored in this repository.

## Visitor ratings

Visitors can tap **Rate it** on any place. Their ratings go to a private Google Form, not to this repository, and are not shown on the map. To turn this off, set `FORM` to `null` in `index.html`.

## Files

- `index.html`: the map
- `my-places.json`: the places I add and my ratings
- `preview.jpg`: the picture shown when the link is shared

If the repository is renamed, update the two addresses near the top of `index.html` (`og:url` and `og:image`), or the picture will stop showing.

Map data © OpenStreetMap contributors (ODbL). Ward shapes from DataMeet. Metro tracks from geohacker/namma-metro.
