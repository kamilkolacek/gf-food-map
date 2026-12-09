# Gluten Free Storybook: Info

An interactive sticker map of 10 gluten-free friendly spots in and around San Jose.

**Live map:** https://kamilkolacek.github.io/gf-food-map/

## Using the map

- Tap a pin to see a spot, with links for Google Maps directions and a YouTube search.
- Filter by gluten-free level with the chips; **Show all** clears the filter.
- Track places you've been. **Hide visited** removes them from view and **Reset progress** clears your list.
- Use the **♪ Play** button for music.

## Before you go

Ratings come from gluten-free community sources, researched in November 2026. Kitchens change, so always confirm with staff, especially if you have celiac disease.

## Privacy and connectivity

Your visited list is saved only in your browser (`localStorage`). The page loads fonts and the Leaflet library from public CDNs, so it needs an internet connection.

## Editing

Change `src/data.js` or `src/template.html`, then run `python3 src/build.py` to rebuild `index.html`. See the [README](README.md) for the project layout.

## License

MIT. See [LICENSE](LICENSE).
