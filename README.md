# Robotaxi Service Areas and Airport Pickups Dataset (December 2026, CC BY 4.0)

Where driverless robotaxis carry public riders, city by city and airport by airport: Waymo, Zoox, Tesla Robotaxi, Motional, Baidu Apollo Go, WeRide, Pony.ai and others, with the booking app, hours, whether each serves the airport, and where robotaxis stop at each airport.

Every row names the page it was read from and the day it was read. Maintained by [Roboride.cc](https://roboride.cc), which shows each service area on a map and estimates the fare for a trip.

## Files

| File | Rows | What each row is |
| :--- | :--- | :--- |
| `data/robotaxi-cities.csv` | 44 | One operator in one city |
| `data/robotaxi-airports.csv` | 38 | One airport and its robotaxi pickups |
| `data/airport-trips.csv` | 292 | One trip from an airport to a place its riders search for |

### `robotaxi-cities.csv`

`city, region, country_code, operator, status, driverless_mode, booking_app, hours, airport_pickups, roboride_page, source_url, verified_on`

- `status`: `live` (open to the public), `limited` (a waitlist, or riders added gradually), `testing`
- `driverless_mode`: `fully-driverless`, `waitlist-driverless`, `supervised-safety-driver`

### `robotaxi-airports.csv`

`airport_code, airport, city, country_code, robotaxi_status, operators_picking_up, pickup_location, transfer_price, transfer_currency, transfer_vehicle, transfer_to, transfer_source, roboride_page, source_url, verified_on`

- `robotaxi_status`: `curbside-live`, `sky-train-or-offsite`, `testing`, `not-available`
- `transfer_price`, `transfer_currency`, `transfer_vehicle`, `transfer_to`, `transfer_source`: the pre-booked transfer price Welcome Pickups publishes on its own page for the airport, to the place that page names, with the page and the day it was read; empty where no operator page states one

### `airport-trips.csv`

`airport_code, destination, destination_lng, destination_lat, road_miles, minutes_without_traffic, robotaxi_operators, robotaxi_fare, roboride_page`

- `road_miles` and `minutes_without_traffic`: a road estimate from the terminal, not a routed drive time
- `robotaxi_operators` and `robotaxi_fare`: operators that pick up at the airport and reach the destination, with the fare range we estimate; empty where none does

## Highlights (December 2026)

- **Waymo** serves riders in 15 US metro areas: Phoenix, San Francisco Bay Area, Los Angeles, San Diego, Las Vegas and Denver (both still adding riders gradually), Dallas, Houston, San Antonio, Miami, Orlando, Tampa, Nashville, and Austin and Atlanta through Uber only (Waymo's Service areas help page, read 11 December 2026).
- **Airport pickups** in the US: Phoenix (PHX), San Jose (SJC) and San Antonio (SAT) for every Waymo rider; Las Vegas (LAS) for Zoox riders and some Waymo riders; Nashville (BNA) and San Francisco (SFO) for some Waymo riders. LAX, Austin, Atlanta, Miami, Dallas and Denver have none.

## Every airport in the dataset

| Airport | Robotaxi at the airport | Operators | Full page |
| :--- | :--- | :--- | :--- |
| Phoenix Sky Harbor International Airport (PHX) | Curbside pickups | Waymo One | [PHX robotaxi and transfer guide](https://roboride.cc/airports/phx) |
| Harry Reid International Airport (LAS) | Curbside pickups | Zoox; Waymo One | [LAS robotaxi and transfer guide](https://roboride.cc/airports/las) |
| San Jose Mineta International Airport (SJC) | Curbside pickups | Waymo One | [SJC robotaxi and transfer guide](https://roboride.cc/airports/sjc) |
| San Francisco International Airport (SFO) | Pickups off the curb (AirTrain or nearby) | Waymo One | [SFO robotaxi and transfer guide](https://roboride.cc/airports/sfo) |
| Nashville International Airport (BNA) | Curbside pickups | Waymo One | [BNA robotaxi and transfer guide](https://roboride.cc/airports/bna) |
| San Antonio International Airport (SAT) | Curbside pickups | Waymo One | [SAT robotaxi and transfer guide](https://roboride.cc/airports/sat) |
| Los Angeles International Airport (LAX) | No robotaxi pickups | None | [LAX robotaxi and transfer guide](https://roboride.cc/airports/lax) |
| Oakland San Francisco Bay Airport (OAK) | No robotaxi pickups | None | [OAK robotaxi and transfer guide](https://roboride.cc/airports/oak) |
| San Diego International Airport (SAN) | No robotaxi pickups | None | [SAN robotaxi and transfer guide](https://roboride.cc/airports/san) |
| Austin-Bergstrom International Airport (AUS) | No robotaxi pickups | None | [AUS robotaxi and transfer guide](https://roboride.cc/airports/aus) |
| Hartsfield-Jackson Atlanta International Airport (ATL) | No robotaxi pickups | None | [ATL robotaxi and transfer guide](https://roboride.cc/airports/atl) |
| Miami International Airport (MIA) | Testing, no public pickups | None | [MIA robotaxi and transfer guide](https://roboride.cc/airports/mia) |
| George Bush Intercontinental Airport (IAH) | No robotaxi pickups | None | [IAH robotaxi and transfer guide](https://roboride.cc/airports/iah) |
| William P. Hobby Airport (HOU) | No robotaxi pickups | None | [HOU robotaxi and transfer guide](https://roboride.cc/airports/hou) |
| Dallas/Fort Worth International Airport (DFW) | No robotaxi pickups | None | [DFW robotaxi and transfer guide](https://roboride.cc/airports/dfw) |
| Dallas Love Field (DAL) | Testing, no public pickups | None | [DAL robotaxi and transfer guide](https://roboride.cc/airports/dal) |
| Orlando International Airport (MCO) | No robotaxi pickups | None | [MCO robotaxi and transfer guide](https://roboride.cc/airports/mco) |
| Tampa International Airport (TPA) | No robotaxi pickups | None | [TPA robotaxi and transfer guide](https://roboride.cc/airports/tpa) |
| Denver International Airport (DEN) | No robotaxi pickups | None | [DEN robotaxi and transfer guide](https://roboride.cc/airports/den) |
| Chicago O'Hare International Airport (ORD) | No robotaxi pickups | None | [ORD robotaxi and transfer guide](https://roboride.cc/airports/ord) |
| Boston Logan International Airport (BOS) | No robotaxi pickups | None | [BOS robotaxi and transfer guide](https://roboride.cc/airports/bos) |
| Hollywood Burbank Airport (BUR) | No robotaxi pickups | None | [BUR robotaxi and transfer guide](https://roboride.cc/airports/bur) |
| Long Beach Airport (LGB) | No robotaxi pickups | None | [LGB robotaxi and transfer guide](https://roboride.cc/airports/lgb) |
| John Wayne Airport, Orange County (SNA) | No robotaxi pickups | None | [SNA robotaxi and transfer guide](https://roboride.cc/airports/sna) |
| Fort Lauderdale-Hollywood International Airport (FLL) | No robotaxi pickups | None | [FLL robotaxi and transfer guide](https://roboride.cc/airports/fll) |
| Seattle-Tacoma International Airport (SEA) | No robotaxi pickups | None | [SEA robotaxi and transfer guide](https://roboride.cc/airports/sea) |
| Ronald Reagan Washington National Airport (DCA) | No robotaxi pickups | None | [DCA robotaxi and transfer guide](https://roboride.cc/airports/dca) |
| Washington Dulles International Airport (IAD) | No robotaxi pickups | None | [IAD robotaxi and transfer guide](https://roboride.cc/airports/iad) |
| LaGuardia Airport (LGA) | No robotaxi pickups | None | [LGA robotaxi and transfer guide](https://roboride.cc/airports/lga) |
| Newark Liberty International Airport (EWR) | No robotaxi pickups | None | [EWR robotaxi and transfer guide](https://roboride.cc/airports/ewr) |
| Zayed International Airport (Abu Dhabi) (AUH) | Curbside pickups | WeRide; Baidu Apollo Go | [AUH robotaxi and transfer guide](https://roboride.cc/airports/auh) |
| Dubai International Airport (DXB) | Pickups off the curb (AirTrain or nearby) | Baidu Apollo Go; WeRide | [DXB robotaxi and transfer guide](https://roboride.cc/airports/dxb) |
| Wuhan Tianhe International Airport (WUH) | Curbside pickups | Baidu Apollo Go | [WUH robotaxi and transfer guide](https://roboride.cc/airports/wuh) |
| London Heathrow Airport (LHR) | No robotaxi pickups | None | [LHR robotaxi and transfer guide](https://roboride.cc/airports/lhr) |
| Amsterdam Airport Schiphol (AMS) | No robotaxi pickups | None | [AMS robotaxi and transfer guide](https://roboride.cc/airports/ams) |
| John F. Kennedy International Airport (JFK) | No robotaxi pickups | None | [JFK robotaxi and transfer guide](https://roboride.cc/airports/jfk) |
| Tokyo Haneda Airport (HND) | Testing, no public pickups | None | [HND robotaxi and transfer guide](https://roboride.cc/airports/hnd) |
| Singapore Changi Airport (SIN) | No robotaxi pickups | None | [SIN robotaxi and transfer guide](https://roboride.cc/airports/sin) |

## Every city in the dataset

| City | Operators | Full page |
| :--- | :--- | :--- |
| Phoenix | Waymo One (live), May Mobility (live) | [Robotaxi map of Phoenix](https://roboride.cc/cities/phoenix) |
| San Francisco Bay Area | Waymo One (live), Zoox (limited), Tesla Robotaxi (limited) | [Robotaxi map of San Francisco Bay Area](https://roboride.cc/cities/san-francisco) |
| Los Angeles | Waymo One (live) | [Robotaxi map of Los Angeles](https://roboride.cc/cities/los-angeles) |
| Austin | Tesla Robotaxi (live), Waymo One (live) | [Robotaxi map of Austin](https://roboride.cc/cities/austin) |
| Las Vegas | Zoox (live), Waymo One (limited), Motional (live) | [Robotaxi map of Las Vegas](https://roboride.cc/cities/las-vegas) |
| Miami | Waymo One (live), Tesla Robotaxi (live) | [Robotaxi map of Miami](https://roboride.cc/cities/miami) |
| Atlanta | Waymo One (live), May Mobility (live) | [Robotaxi map of Atlanta](https://roboride.cc/cities/atlanta) |
| Dallas | Waymo One (live), Tesla Robotaxi (live), Avride (via Uber) (live) | [Robotaxi map of Dallas](https://roboride.cc/cities/dallas) |
| Houston | Waymo One (live), Tesla Robotaxi (live) | [Robotaxi map of Houston](https://roboride.cc/cities/houston) |
| San Antonio | Waymo One (live), Tesla Robotaxi (live) | [Robotaxi map of San Antonio](https://roboride.cc/cities/san-antonio) |
| San Diego | Waymo One (live) | [Robotaxi map of San Diego](https://roboride.cc/cities/san-diego) |
| Orlando | Waymo One (live), Tesla Robotaxi (live) | [Robotaxi map of Orlando](https://roboride.cc/cities/orlando) |
| Tampa | Waymo One (live), Tesla Robotaxi (live) | [Robotaxi map of Tampa](https://roboride.cc/cities/tampa) |
| Nashville | Waymo One (live) | [Robotaxi map of Nashville](https://roboride.cc/cities/nashville) |
| Denver | Waymo One (limited) | [Robotaxi map of Denver](https://roboride.cc/cities/denver) |
| Wuhan | Baidu Apollo Go (live), WeRide (live) | [Robotaxi map of Wuhan](https://roboride.cc/cities/wuhan) |
| Beijing | Baidu Apollo Go (live), Pony.ai (live) | [Robotaxi map of Beijing](https://roboride.cc/cities/beijing) |
| Shanghai | Pony.ai (live), Baidu Apollo Go (live) | [Robotaxi map of Shanghai](https://roboride.cc/cities/shanghai) |
| Shenzhen | Baidu Apollo Go (live), Pony.ai (live) | [Robotaxi map of Shenzhen](https://roboride.cc/cities/shenzhen) |
| Guangzhou | WeRide (live), Pony.ai (live) | [Robotaxi map of Guangzhou](https://roboride.cc/cities/guangzhou) |
| Abu Dhabi | WeRide (live), Baidu Apollo Go (live) | [Robotaxi map of Abu Dhabi](https://roboride.cc/cities/abu-dhabi) |
| Dubai | Baidu Apollo Go (live), WeRide (live) | [Robotaxi map of Dubai](https://roboride.cc/cities/dubai) |
| London | Wayve (via Uber) (limited) | [Robotaxi map of London](https://roboride.cc/cities/london) |
| Tokyo | None yet | [Robotaxi map of Tokyo](https://roboride.cc/cities/tokyo) |
| Amsterdam | None yet | [Robotaxi map of Amsterdam](https://roboride.cc/cities/amsterdam) |
| New York City | None yet | [Robotaxi map of New York City](https://roboride.cc/cities/new-york) |
| Paris | None yet | [Robotaxi map of Paris](https://roboride.cc/cities/paris) |
| Singapore | None yet | [Robotaxi map of Singapore](https://roboride.cc/cities/singapore) |
| Washington, D.C. | None yet | [Robotaxi map of Washington, D.C.](https://roboride.cc/cities/washington-dc) |
| Seattle | None yet | [Robotaxi map of Seattle](https://roboride.cc/cities/seattle) |
| Chicago | None yet | [Robotaxi map of Chicago](https://roboride.cc/cities/chicago) |
| Boston | None yet | [Robotaxi map of Boston](https://roboride.cc/cities/boston) |

## Closest airport to a place

Built from `airport-trips.csv`: every airport that serves the place, nearest first.

- [Closest airport to Disneyland](https://roboride.cc/closest-airport/disneyland): SNA 12.6 mi, LGB 17.1 mi, LAX 37.7 mi, BUR 47.1 mi, SAN 109.4 mi
- [Closest airport to Universal Studios Hollywood](https://roboride.cc/closest-airport/universal-studios-hollywood): BUR 5.5 mi, LAX 17.8 mi
- [Closest airport to Santa Monica](https://roboride.cc/closest-airport/santa-monica): LAX 8.8 mi, BUR 19.7 mi, LGB 30.4 mi, SNA 54.8 mi
- [Closest airport to Beverly Hills](https://roboride.cc/closest-airport/beverly-hills): LAX 11.3 mi, BUR 12 mi, LGB 28.9 mi, SNA 52.4 mi
- [Closest airport to West Hollywood](https://roboride.cc/closest-airport/west-hollywood): BUR 9.8 mi, LAX 13.6 mi, LGB 28.6 mi, SNA 51.5 mi
- [Closest airport to Downtown Los Angeles](https://roboride.cc/closest-airport/downtown-los-angeles): LAX 13.7 mi, BUR 15.5 mi, LGB 21.7 mi, SNA 43.8 mi
- [Closest airport to Pasadena](https://roboride.cc/closest-airport/pasadena): BUR 16.4 mi, LAX 26.2 mi
- [Closest airport to Huntington Beach](https://roboride.cc/closest-airport/huntington-beach): SNA 9.9 mi, LGB 18.2 mi, LAX 39 mi
- [Closest airport to the Long Beach Cruise Terminal](https://roboride.cc/closest-airport/long-beach-cruise-terminal): LGB 6.4 mi, LAX 23.2 mi
- [Closest airport to Palo Alto](https://roboride.cc/closest-airport/palo-alto): SJC 17.8 mi, SFO 21.8 mi, OAK 24 mi
- [Closest airport to Mountain View](https://roboride.cc/closest-airport/mountain-view): SJC 11.1 mi, SFO 29.3 mi
- [Closest airport to Downtown San Francisco](https://roboride.cc/closest-airport/downtown-san-francisco): OAK 14.7 mi, SFO 14.9 mi, SJC 50.3 mi
- [Closest airport to Berkeley](https://roboride.cc/closest-airport/berkeley): OAK 14.5 mi, SFO 23.7 mi
- [Closest airport to Downtown Oakland](https://roboride.cc/closest-airport/downtown-oakland): OAK 8.9 mi, SFO 17.9 mi
- [Closest airport to Miami Beach](https://roboride.cc/closest-airport/miami-beach): MIA 12.6 mi, FLL 25.1 mi
- [Closest airport to PortMiami](https://roboride.cc/closest-airport/portmiami): MIA 9.5 mi, FLL 26.3 mi
- [Closest airport to Brickell](https://roboride.cc/closest-airport/brickell): MIA 7.9 mi, FLL 27.4 mi
- [Closest airport to Wynwood](https://roboride.cc/closest-airport/wynwood): MIA 7 mi, FLL 24.5 mi
- [Closest airport to Coral Gables](https://roboride.cc/closest-airport/coral-gables): MIA 4.7 mi, FLL 30 mi
- [Closest airport to Fort Lauderdale (Las Olas)](https://roboride.cc/closest-airport/fort-lauderdale): FLL 4.1 mi, MIA 31 mi
- [Closest airport to Downtown Houston](https://roboride.cc/closest-airport/downtown-houston): HOU 12.3 mi, IAH 20.4 mi
- [Closest airport to the Houston Galleria](https://roboride.cc/closest-airport/houston-galleria): HOU 16.3 mi, IAH 24 mi
- [Closest airport to the Texas Medical Center](https://roboride.cc/closest-airport/texas-medical-center): HOU 10.7 mi, IAH 25.3 mi
- [Closest airport to Uptown Dallas](https://roboride.cc/closest-airport/uptown-dallas): DAL 6.3 mi, DFW 20.2 mi
- [Closest airport to Deep Ellum](https://roboride.cc/closest-airport/deep-ellum): DAL 7.5 mi, DFW 21.7 mi
- [Closest airport to Georgetown](https://roboride.cc/closest-airport/georgetown-washington-dc): DCA 5.5 mi, IAD 27.2 mi
- [Closest airport to Washington, DC](https://roboride.cc/closest-airport/washington-dc): DCA 3.4 mi, IAD 29.5 mi
- [Closest airport to Times Square](https://roboride.cc/closest-airport/times-square): LGA 7.7 mi, EWR 14 mi, JFK 17.3 mi
- [Closest airport to Wall Street](https://roboride.cc/closest-airport/wall-street): LGA 11.1 mi, EWR 11.1 mi, JFK 16.6 mi
- [Closest airport to Downtown Brooklyn](https://roboride.cc/closest-airport/downtown-brooklyn): LGA 10.8 mi, EWR 12.4 mi, JFK 14.9 mi
- [Closest airport to Walt Disney World](https://roboride.cc/closest-airport/walt-disney-world): MCO 17.3 mi, TPA 86.4 mi
- [Closest airport to the Galveston cruise port](https://roboride.cc/closest-airport/galveston-cruise-port): HOU 47.8 mi, IAH 73.4 mi
- [Closest airport to Penn Station](https://roboride.cc/closest-airport/penn-station-new-york): LGA 8.3 mi, EWR 13.3 mi, JFK 17.4 mi
- [Closest airport to Grand Central Terminal](https://roboride.cc/closest-airport/grand-central-terminal): LGA 7.2 mi, EWR 14.4 mi, JFK 17.3 mi
- [Closest airport to the Anaheim Convention Center](https://roboride.cc/closest-airport/anaheim-convention-center): SNA 11.6 mi, LGB 17.1 mi, LAX 37.7 mi, BUR 47.1 mi, SAN 109.4 mi
- [Closest airport to SoFi Stadium](https://roboride.cc/closest-airport/sofi-stadium): LAX 5.2 mi, BUR 21.9 mi
- [Closest airport to Downtown San Diego](https://roboride.cc/closest-airport/downtown-san-diego): SAN 3.2 mi, SNA 99.7 mi
- [Closest airport to AT&T Stadium](https://roboride.cc/closest-airport/att-stadium): DFW 14.1 mi, DAL 20.1 mi
- [Closest airport to Downtown Fort Worth](https://roboride.cc/closest-airport/downtown-fort-worth): DFW 25.1 mi, DAL 36.5 mi
- [Closest airport to MetLife Stadium](https://roboride.cc/closest-airport/metlife-stadium): EWR 12.8 mi, LGA 13.8 mi, JFK 25 mi
- [Closest airport to Dana Point](https://roboride.cc/closest-airport/dana-point): SNA 22.3 mi, LGB 45.6 mi, LAX 67 mi
- [Closest airport to Frisco](https://roboride.cc/closest-airport/frisco): DAL 26.9 mi, DFW 27.4 mi
- [Closest airport to Orlando](https://roboride.cc/closest-airport/orlando): MCO 11 mi, TPA 102.8 mi
- [Closest airport to Universal Orlando Resort](https://roboride.cc/closest-airport/universal-orlando): MCO 13 mi, TPA 94 mi
- [Closest airport to Kissimmee](https://roboride.cc/closest-airport/kissimmee): MCO 14.6 mi, TPA 92.1 mi
- [Closest airport to Hollywood, Florida](https://roboride.cc/closest-airport/hollywood-florida): FLL 5.7 mi, MIA 23.8 mi
- [Closest airport to Key Largo](https://roboride.cc/closest-airport/key-largo): MIA 64 mi, FLL 90.5 mi
- [Closest airport to Jersey City](https://roboride.cc/closest-airport/jersey-city): EWR 9.8 mi, LGA 11.9 mi, JFK 18.3 mi
- [Closest airport to Irvine](https://roboride.cc/closest-airport/irvine): SNA 9.4 mi, LGB 33.5 mi, LAX 55.3 mi
- [Closest airport to Newport Beach](https://roboride.cc/closest-airport/newport-beach): SNA 7 mi, LGB 26.8 mi, LAX 48.2 mi
- [Closest airport to Long Beach](https://roboride.cc/closest-airport/long-beach): LGB 5.2 mi, LAX 21.9 mi, SNA 25.4 mi
- [Closest airport to USC](https://roboride.cc/closest-airport/usc): LAX 11.5 mi, BUR 16.7 mi, LGB 20.6 mi
- [Closest airport to Katy](https://roboride.cc/closest-airport/katy): IAH 41.2 mi, HOU 43.7 mi
- [Closest airport to Old Town Alexandria](https://roboride.cc/closest-airport/old-town-alexandria): DCA 4.2 mi, IAD 31.1 mi

## Guides built on this data

- [Where is Waymo available? Every city, December 2026](https://roboride.cc/blog/where-is-waymo-available-cities-list)
- [Which US airports have robotaxi pickups, December 2026](https://roboride.cc/blog/airport-robotaxi-pickup-guide-2026)
- [How much does a Waymo cost?](https://roboride.cc/blog/how-much-does-waymo-cost)
- [Tesla Robotaxi: how to ride, cities, prices and rules](https://roboride.cc/blog/tesla-robotaxi-how-to-ride-cities-price)
- [How to use Waymo: your first ride, step by step](https://roboride.cc/blog/how-to-use-waymo-first-ride)
- [How to get a Waymo on Uber in Austin and Atlanta](https://roboride.cc/blog/how-to-get-a-waymo-on-uber)
- [How many people and bags fit in a Waymo](https://roboride.cc/blog/how-many-people-fit-in-a-waymo)
- [Does Waymo go on the freeway, run at night and drive in the rain?](https://roboride.cc/blog/does-waymo-go-on-the-freeway-rain-night)

## License

Released under **CC BY 4.0** (Attribution 4.0 International). Credit: `Roboride.cc (https://roboride.cc)`.

Service areas change often. The `verified_on` column says when each row was last checked against its source; the live map at https://roboride.cc is updated first.
