# Focus Green solar PV feasibility tool: demo

A demo of the Focus Green solar PV feasibility tool, a WordPress plugin for commercial buildings. It opens a throwaway WordPress site in your browser with the tool on the front page.

**[Open the demo](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/jamescutter1980-portal/focus-green-pv-tool-demo/main/blueprint.json)**

The first load takes about a minute.

## Read this first

* **This is a draft, version 0.1.0.** The copy, the prices and the engineering assumptions have not been approved. Do not rely on any figure it shows.
* **The demo uses demonstration settings.** Maintenance cost, the yearly price change, the size bands and the grid connection amount are example values, not Focus Green prices. The page says "Demo mode" at the top.
* **The battery option uses published market figures.** Where a site would export part of its generation, the costs step offers a battery. Its installed cost is a typical UK market range for a battery of that size, not a Focus Green price, and its efficiency, life and upkeep are published reference figures. None of them has been approved.
* **Figures are indicative.** They are not a quote, a design or a guarantee of performance or savings.

## What happens to what you type

The demo site runs inside your own browser, using WordPress Playground. It is not a Focus Green website.

* A postcode you enter is sent to postcodes.io to find the location, and the location is sent to PVGIS (European Commission Joint Research Centre) for solar data.
* The map is a street map from OpenFreeMap, built on OpenStreetMap data. Your browser fetches it straight from OpenFreeMap, so that service sees your internet (IP) address and the area you look at. It shows building outlines to draw a roof over. It is not an aerial photo: the full tool uses Ordnance Survey and aerial imagery, which need keys that a public demo cannot hold.
* An enquiry you send through the form is stored in the demo site in your browser. It is not sent to Focus Green and nobody will reply to it.
* Closing the tab ends the demo. WordPress Playground may keep a copy of the site in your browser's storage; you can delete it from the Playground's own menu.

## What is in this repository

| File | What it is |
| --- | --- |
| `focus-green-pv-tool-0.1.0.zip` | The built plugin, as it would be uploaded to WordPress. |
| `blueprint.json` | The WordPress Playground recipe: it installs the zip, makes a page with `[fg_pv_tool hero="true"]`, and turns on demo mode with the demonstration settings. The key in it is a demo key for the throwaway site only. |

The plugin's source is kept elsewhere. When the plugin changes, the zip here is replaced.

## Licence

Proprietary. All rights reserved, Matt Dillon. The plugin is published here for demonstration only. Poppins font files inside the zip are included under the SIL Open Font License.
