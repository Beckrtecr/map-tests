# Map tests

Geography map quizzes in the style of Seterra: Washington tribes, counties and cities, US states, capitals and flags, tribal lands of 21 states, the Great Lakes, seas and lakes, countries, capitals and major cities of every continent, continents, oceans, mountains and world flags.

Every test has four modes:

- **Study** – an answer sheet with names on the map
- **Label** – fill in the numbered boxes, with or without a word bank (typed answers get half credit for close misspellings)
- **Quiz** – click the place that is named (read out loud); green, yellow and orange for first, second and third try
- **Speed drill** – one at a time, missed ones come back

It is a static site: open `index.html` through any web server (GitHub Pages works). Each test is a JSON file in `tests/`, listed in `tests/index.json`.

## Data credits

- State, county and country outlines: [us-atlas](https://github.com/topojson/us-atlas) and [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth and US Census data)
- Country names and capitals: [world-countries](https://github.com/mledoze/countries) (ODbL)
- Canada, Australia and UK boundaries: [world-geojson](https://github.com/georgique/world-geojson) (GPL-3.0)
- Rivers and lakes: [@geo-maps](https://github.com/simonepri/geo-maps) (Natural Earth)
- Tribal land names and locations: US Census Bureau 2016 gazetteer of American Indian areas (public domain), via [usgazetteer](https://github.com/bhaskarvk/usgazetteer)
- City locations: [all-the-cities](https://github.com/zeke/all-the-cities) (GeoNames, CC BY 4.0)
- Country flags: [flag-icons](https://github.com/lipis/flag-icons) (MIT); US state flags: [us-state-flags](https://www.npmjs.com/package/us-state-flags) (ISC)
