# Robotaxi Service Areas and Airport Pickups Dataset (December 2026, CC BY 4.0)

Where driverless robotaxis carry public riders, city by city and airport by airport: Waymo, Zoox, Tesla Robotaxi, Motional, Baidu Apollo Go, WeRide, Pony.ai and others, with the booking app, hours, whether each serves the airport, and where robotaxis stop at each airport.

Every row names the page it was read from and the day it was read. Maintained by [Roboride.cc](https://roboride.cc), which shows each service area on a map and estimates the fare for a trip.

## Files

| File | Rows | What each row is |
| :--- | :--- | :--- |
| `data/robotaxi-cities.csv` | 44 | One operator in one city |
| `data/robotaxi-airports.csv` | 25 | One airport and its robotaxi pickups |

### `robotaxi-cities.csv`

`city, region, country_code, operator, status, driverless_mode, booking_app, hours, airport_pickups, roboride_page, source_url, verified_on`

- `status`: `live` (open to the public), `limited` (a waitlist, or riders added gradually), `testing`
- `driverless_mode`: `fully-driverless`, `waitlist-driverless`, `supervised-safety-driver`

### `robotaxi-airports.csv`

`airport_code, airport, city, country_code, robotaxi_status, operators_picking_up, pickup_location, transfer_from_usd, roboride_page, source_url, verified_on`

- `robotaxi_status`: `curbside-live`, `sky-train-or-offsite`, `testing`, `not-available`
- `transfer_from_usd`: the lowest pre-booked airport transfer price we found to the city center, for comparison

## Highlights (December 2026)

- **Waymo** serves riders in 15 US metro areas: Phoenix, San Francisco Bay Area, Los Angeles, San Diego, Las Vegas and Denver (both still adding riders gradually), Dallas, Houston, San Antonio, Miami, Orlando, Tampa, Nashville, and Austin and Atlanta through Uber only (Waymo's Service areas help page, read 11 December 2026).
- **Airport pickups** in the US: Phoenix (PHX), San Jose (SJC) and San Antonio (SAT) for every Waymo rider; Las Vegas (LAS) for Zoox riders and some Waymo riders; Nashville (BNA) and San Francisco (SFO) for some Waymo riders. LAX, Austin, Atlanta, Miami, Dallas and Denver have none.

## Guides built on this data

- [Where is Waymo available? Every city, December 2026](https://roboride.cc/blog/where-is-waymo-available-cities-list)
- [Which US airports have robotaxi pickups, December 2026](https://roboride.cc/blog/airport-robotaxi-pickup-guide-2026)
- [How much does a Waymo cost?](https://roboride.cc/blog/how-much-does-waymo-cost)
- [Tesla Robotaxi: how to ride, cities, prices and rules](https://roboride.cc/blog/tesla-robotaxi-how-to-ride-cities-price)

## License

Released under **CC BY 4.0** (Attribution 4.0 International). Credit: `Roboride.cc (https://roboride.cc)`.

Service areas change often. The `verified_on` column says when each row was last checked against its source; the live map at https://roboride.cc is updated first.
