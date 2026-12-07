# Türkiye Hourly Electricity Generation and Power Plant Outages, 2019–2023

| File | Contents | Period | Rows |
|---|---|---|---|
| `generation_realtime_hourly_2019_2023.csv` | Generation by source from licensed power plants, one row per hour | 2019-01-01 00:00 to 2023-12-31 23:00 | 43,824 |
| `outage_messages_2019_2023.csv` | Power plant fault and maintenance messages, one row per message | 2019-01-01 to 2024-01-01 | 155,013 |
| `outage_fault_hours_2019_2023.csv` | Fault messages split by hour, one row per message per hour | 2019-01-01 to 2024-01-01 | 987,818 |

Times are UTC+03:00. Generation and energy are in MWh, capacity and power in MW.

## Generation columns

| Column | Source |
|---|---|
| `date` | Hour timestamp |
| `total` | Total generation |
| `naturalGas` | Natural gas |
| `dammedHydro` | Dammed hydro |
| `lignite` | Lignite |
| `river` | Run-of-river hydro |
| `importCoal` | Imported coal |
| `wind` | Wind |
| `sun` | Solar |
| `fueloil` | Fuel oil |
| `geothermal` | Geothermal |
| `asphaltiteCoal` | Asphaltite coal |
| `blackCoal` | Black coal |
| `biomass` | Biomass |
| `naphta` | Naphtha |
| `lng` | LNG |
| `importExport` | Net import-export |
| `wasteheat` | Waste heat |

## Outage message columns

| Column | Meaning |
|---|---|
| `orgName` | Company |
| `powerPlantName` | Power plant |
| `uevcbName` | Generating unit (UEVÇB) |
| `caseStartDate` | Outage start |
| `caseEndDate` | Outage end |
| `operatorPower` | Capacity in operation |
| `capacityAtCaseTime` | Capacity left during the outage |
| `reason` | Reason given by the plant, in Turkish |
| `id` | Message ID |
| `uevcbId` | Unit ID |
| `regionId`, `regionName` | Region (always Türkiye) |
| `messageTypeId`, `messageType` | 0 = Santral Arızası (fault), 2 = Santral Bakımı (maintenance) |

## Fault hour columns

| Column | Meaning |
|---|---|
| `messageId` | Message ID, matches `id` in the outage messages file |
| `messageType` | Santral Arızası (fault) |
| `hour` | Hour timestamp |
| `remainingCapacity` | Capacity left in that hour |
| `preFaultPower` | Power before the fault |
| `faultCausedPowerLoss` | Power lost to the fault |
| `faultCausedEnergyLoss` | Energy lost in that hour |

Source: EPİAŞ (Enerji Piyasaları İşletme A.Ş.), [Transparency Platform](https://seffaflik.epias.com.tr), Real-Time Generation and Market Message System services, retrieved 29 November 2026.
