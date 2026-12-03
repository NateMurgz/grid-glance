# Grid Glance – iCUE widget for XENEON EDGE

UK electricity prices and grid carbon on your XENEON EDGE, with the cheapest time to plug in highlighted.

<img width="1920" height="960" alt="1-thumbnail" src="https://github.com/user-attachments/assets/d376edb5-e383-47a4-ab85-908bed14ba7c" />


## Who it's for

- **Octopus Energy customers** on Agile, Go, Tracker or Agile Outgoing (export). The widget shows your tariff's live prices.
- **Anyone in Great Britain**, on any supplier, who wants to see when the grid is greenest. Use *Carbon only* mode.

Not supported: Northern Ireland, and Intelligent Octopus Go (its extra cheap slots are set per customer, so they aren't public).

## Requirements

- CORSAIR XENEON EDGE
- iCUE 5.45 or later (Windows)
- An internet connection

## Installing

1. Download the `.icuewidget` file from Elgato Marketplace.
2. Double-click it, or import it in iCUE.
3. In iCUE, open your XENEON EDGE dashboard and add **Grid Glance** to a slot.
4. Open the widget's settings and enter your **postcode**. The first part is enough, e.g. `RG14` or `M1`.

## Updating to a new version

iCUE keeps a copy of the old version on the Edge. After installing an update, **remove the widget from your Edge and add it again** (or restart iCUE).

## What you see

- **Now** – the current price, coloured Cheap, Normal or Expensive (purple when prices go negative), plus the grid's carbon level.
- **Chart** – prices for the hours ahead, with your current slot outlined and a carbon strip underneath.
- **Best window** – the cheapest run of time for the length you choose (or the highest-paying, for export), and when it starts.
- **Tap any bar** to see that slot's exact price, time and carbon.

## Settings

**Grid Glance**

| Setting | What it does |
|---|---|
| Postcode | The first part of your postcode, used to find your electricity region |
| Tariff | Agile, Go, Tracker or Agile Outgoing (export) |
| Tracker version | If you're on Tracker, the version you joined. *Latest* is right if you joined recently |
| Show | Prices and carbon, Prices only, or Carbon only |
| Display style | Bars, Line, Heat strip or Minimal (no chart, bigger text) |
| Time range | Next 12 hours, next 24 hours, or all published prices |
| Best window length | 30 minutes to 4 hours |
| Appliance cost | Shows what a dishwasher, washing machine, tumble dryer, EV charger or immersion heater costs now vs in the best window |
| Custom energy per run | kWh per run when Appliance cost is *Custom* |

**Prices and Alerts**

| Setting | What it does |
|---|---|
| Cheap below / Expensive above | Your price bands. For export, these are your *Low* and *Top rate* levels |
| Compare with price cap | Shows today's average against the Ofgem price cap, and a cap line on the chart |
| Price cap rate | The cap's electricity unit rate in p/kWh. Update it when Ofgem changes the cap each quarter |
| Pulse alerts | Glows when prices go negative (or export hits your top rate) and while the best window is running |

**Price Colours** – choose the colours for Negative, Cheap, Normal and Expensive.

**Widget Personalization** – text, accent and background colours, and transparency.

## How the numbers work

- **Best window:** the widget slides a frame of your chosen length along the prices and keeps the lowest average: (sum of the half-hour prices) ÷ (number of half-hours).
- **Appliance cost:** energy used × average price over the window. EV and immersion use power (kW) × window length (hours) for the energy.
- **Price cap comparison:** (cap − today's average) ÷ cap × 100.
- Prices include VAT and are per kWh. Standing charges aren't included.

## FAQ

**It says my postcode wasn't found.**
Use just the first part (e.g. `RG14`). Great Britain only – Northern Ireland isn't covered.

**It says it couldn't find the Tracker tariff.**
Pick your Tracker version in the settings. If Octopus has released a new version, an update will add it.

**The prices don't match my app.**
Check the tariff and Tracker version match yours. Prices include VAT; standing charges aren't shown. If they still differ, open an issue with a screenshot.

**When do tomorrow's prices appear?**
Octopus usually publishes them around 4pm. A *Tomorrow's prices are in* badge shows when they land.

**I changed a setting / updated and nothing happened.**
Remove the widget from the Edge and add it again.

## Privacy

Grid Glance only fetches public price and carbon data. No accounts, no tracking, nothing stored outside your PC.

It connects to two services only:
- `api.octopus.energy` – public tariff prices (no API key)
- `api.carbonintensity.org.uk` – public grid carbon forecasts

Your postcode's first part is sent to these services to find your region. Nothing else leaves your PC.

## Data and disclaimer

- Price data: Octopus Energy public API.
- Carbon data: [Carbon Intensity API](https://carbonintensity.org.uk/) by NESO, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Not affiliated with Octopus Energy.** Prices are for guidance; your bill is what counts.

## Support

- Report a bug or ask a question: open an **Issue** on this page (GitHub account needed)
- Or email **support@murgz.net**

## Changelog

**1.0.0** – First public release. Agile, Go, Tracker and Agile Outgoing prices; carbon intensity; four display styles; best window; appliance cost; price cap comparison; tap for details; pulse alerts; custom colours.
