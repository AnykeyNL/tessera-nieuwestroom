# NieuweStroom

The electricity price of [NieuweStroom](https://nieuwestroom.nl/energieprijzen)'s dynamic contract as a tile: the price
of this quarter of an hour, with the graph of today and tomorrow on bigger tiles and on a card of its own, and the price
now in the top bar. It needs no Home Assistant integration and no account.

It runs on every board Tessera supports (`boards: any`), from the CYD to the 10.1-inch screens.

## Set up

1. In Tessera, open **Plugins**, choose **Add with a link** and paste
   `https://github.com/AnykeyNL/tessera-nieuwestroom`. Tick your screens; each builds once.
2. In Layout, place the **NieuweStroom price** tile from the library's Plugins group, at any size from 1x1 up to 9x9.
   A tile smaller than 2x2 shows the price with a meter bar; from 2x2 up it adds the graph.
3. In the inspector, choose the unit, **EUR/kWh** (`0.213`) or **ct/kWh** (`21.3`), and the number of decimals.
4. Optionally type your tariff (below), so the tile shows what you really pay.
5. Tap a bar of the graph to see its price and time slot for a few seconds. Tap beside the bars to open the card: the
   price now, the lowest and highest still to come, the day's average and the graph.
6. Optionally, in the screen's top bar settings, add **NieuweStroom price** to see the price now on every page.

## Where the prices come from

NieuweStroom charges the day-ahead market price of the Netherlands (EPEX), per quarter of an hour, and its price page
shows it as **Marktprijs**, without VAT. That page reads NieuweStroom's own price service, which only answers its
website (it needs a key that the website keeps to itself), so this plugin reads the same market prices from
[Energy-Charts](https://energy-charts.info) by Fraunhofer ISE, which publishes them as open data (CC BY 4.0, from
Bundesnetzagentur | SMARD.de). They are the same numbers, quarter by quarter, to the cent.

Tomorrow's prices are set around 13:00 and show up within half an hour after that. The screen turns to the next day
at midnight on its own clock.

## Your tariff

The tile starts with the market price, as NieuweStroom's page shows it. In the inspector you can type what you really
pay, and what you get back, as a formula in p, the market price in euros per kWh without VAT:

| Field | Example | Means |
|---|---|---|
| **Delivery price** | `(p+0.02+0.09)*1.21` | A surcharge of 2 cents and an energy tax of 9 cents on top, then 21% VAT |
| | `0.25` | A fixed price |
| **Feed-in price** | `p-0.02` | The market price minus 2 cents |
| | `0,07` | A fixed feed-in price |

The amounts in the examples are only examples: take the surcharge (inkoopvergoeding) and the energy tax
(energiebelasting) from your own contract with NieuweStroom. A formula has p, numbers (`0.12` or `0,12`), `+ - * /` and
brackets, in euros per kWh (0.02, not 2), also when the tile shows cents. A formula with a typo shows "Check the
formula" on the screen in place of the price.

With a feed-in price each bar runs from the feed-in price to the delivery price, and the tile and the card show the
feed-in price of now under the price.

## More options

- **Price per**: every quarter of an hour, as NieuweStroom charges it, or each hour as the average of its quarters.
- **Graph**: bars, or a stepped line, with **Fill under the line** and **Grid lines**.
- **Next 24 hours only**: the 24 hours from now instead of today and tomorrow.
- **Cheapest hours**: mark 1 to 6 of the cheapest hours still to come, each on its own or in a row (for a dishwasher
  or a car); the card names them over the graph.
- **Show the name**: off gives the price the whole top row.

## Privacy

The Tessera app in Home Assistant asks `api.energy-charts.info` for the Dutch market prices, at most every 30 minutes,
with the same question for everyone. It sends nothing about you or your home: no location, no account, no entity.
Energy-Charts sees the address of your internet connection, as any website does. The screen itself connects to
nothing.

## Credits

The tile, the card and the graph come from [Electricity price](https://github.com/Heronimonimo/tessera-electricity-price)
by Heronimonimo (MIT), with parts from Andware's [Elpris](https://github.com/Andware/tessera-energidata-price). This
plugin is not made by or affiliated with NieuweStroom.
