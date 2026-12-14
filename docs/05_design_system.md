# Design system

## Canvas
Custom 2400 x 1180 px, vertical alignment Middle. Each page uses a baked background image from `assets/backgrounds/` (sidebar, cards, tiles and slicer plates are part of the image; visuals sit on top with their own backgrounds turned off).

## Colours
| Use | Hex |
|---|---|
| Accent orange | #FF7A45 |
| Secondary navy | #1B2A78 |
| Text | #1F2430 |
| Secondary text | #8A90A0 |
| Positive | #1FA971 |
| Negative | #E5484D |
| Canvas | soft grey to pale peach gradient |
| Cards | white |

## Typography
Poppins (labels) and Poppins SemiBold (titles and big numbers). The theme sets sizes: callout 40, title 16, header 14, label 12.

## Layout principles
- Reading order on page 1: hero KPI, supporting KPIs, margins, exposure, then trend charts.
- Page navigation, Quarter, Scenario and Date range slicers live in the left sidebar and are synced across pages.
- Colour is used for meaning only: orange for accents, green and red only for good and bad.

## Files
- `theme/Meridian_SmartFinance_Theme.json` - colours, fonts, hidden visual headers, table and chart styling.
- `assets/backgrounds/` - one background per page.
- `assets/intro/Intro_Final_Poppins_Light.gif` - animated intro (plays once, ends with an "Explore Financial Report" button).
