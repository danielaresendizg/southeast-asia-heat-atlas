# Southeast Asia city heat atlas

An interactive map atlas of heat in the 844 urban centres of Southeast Asia. It covers Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, the Philippines, Singapore, Thailand, Timor-Leste and Vietnam. The title is a working title.

**Live site** https://danielaresendizg.github.io/southeast-asia-heat-atlas/

The atlas opens with the days of strong heat stress per year. The layers are chosen from the left rail and are grouped as heat, climate, people, urban form, risk and country context. The heat layers are drawn in black, with larger circles for more days. All circles are black, with a semi-transparent fill and a thin outline, so places where many cities overlap look darker. The climate layer colours the points. The people, urban form and risk layers are drawn by size. In people and in urban form, the two options can be shown together. The country layers colour the countries in a continuous orange ramp. A click on a city opens its profile on the right. The buttons at the top keep only the cities above one million people, only those that share the climate class of Singapore, or both at the same time.

## What is in the repo

- `index.html` is the whole app. It has no build step and no map library. The CSS and the JavaScript are inlined, and the Equal Earth projection is written in the page.
- `data/cities.js` holds the 844 city records with their time series.
- `data/land.js` holds the country outlines.
- `data/cities_profile.csv` and `data/cities.geojson` are the same data for download.

The page works when the file is opened directly, and also from any static server.

## Methods and caveats

- **Units.** Each point is an urban centre of the GHS Urban Centre Database R2024A. An urban centre is a continuous built-up area, so it can be much larger than the city government area. Jakarta has 40.5 million people in this database.
- **Strong heat stress.** It means a day with a maximum UTCI above 32 °C. The two heat layers draw black circles that grow with the number of days. The sizes are stretched so that the differences between cities can be seen, and they do not show population in those layers. Cities with fewer days than in the 1970s are drawn as hollow circles. The values are decade averages derived from ERA5-HEAT, as published in the GHS database. The 2020s decade is not complete in the source.
- **Climate class.** It is the Köppen-Geiger class that covers most of the urban centre, after Beck et al. (2018). The database gives a number and the class name was decoded with the legend of that paper.
- **Coordinates.** The database gives centroids in Mollweide metres. They were converted to degrees for this atlas.
- **Projections to 2050.** They come from the UN World Urbanization Prospects 2025. UN cities were matched to urban centres by distance between centroids inside the same country. 822 of 844 have a match, and the pairs were not checked one by one.
- **Risk scores.** They come from the supplementary material of Jayaratne Kariyawasam, Lizana and Khosla (2026), table S3.6. The study covers only cities above one million people, so 15 urban centres have a score. Manila and Quezon City share one set of values in the study, and so do Bangkok and Samut Prakan. In the risk layer the circle sizes are stretched so that the differences between cities can be seen, so their area is not proportional to the score.
- **Country context.** The two country layers and the last block of each profile use the Lancet Countdown 2026 indicators 1.1.2 and 1.1.3, averaged over 2016 to 2025. They are national values and are the same for every city in a country. Walking risk counts daylight hours only. Work hours lost count formal employment only and assume that services and manufacturing take place in the shade, so people who work on the street are not represented. The profile also shows the hours lost in heavy work in the sun and in the shade, which are the mean of 2016 to 2025 of the columns `WHLpp400sun` and `WHLpp400shade`. Outdoor workers are WHO and ILO estimates of people aged 15 or more with occupational exposure to the sun, for 2025, and Laos has no value.
- **Greenness.** It is the mean greenness index of the GHS database. Its exact definition was not reviewed, so it is best read as a comparison between cities and over time.
- **People, by size.** The filled circle shows the people added between 2000 and 2025, from the GHS database. With both options on, the ring adds the UN projection to 2050, so it is larger than the circle where growth is projected and smaller where decline is projected. The two periods come from different sources.
- **Urban form, by size.** The black circle shows built-up surface added between 2000 and 2025. The green circle shows the change in the greenness index. It is an outline where greenness was lost and filled where it was gained. The two measures use different units.
- **Risk, by size.** Circle area shows the composite risk score. Cities without a score are hidden in that layer.
- **No single priority index.** The atlas shows each variable on its own and does not combine them.

## Sources and licences

- **GHS Urban Centre Database R2024A**, European Commission, Joint Research Centre, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Mari Rivero et al. (2024), doi 10.2905/1a338be6-7eaf-480c-9664-3a8ade88cbcd.
- **World Urbanization Prospects, the 2025 Revision**, United Nations, Department of Economic and Social Affairs, Population Division, under [CC BY 3.0 IGO](http://creativecommons.org/licenses/by/3.0/igo/).
- **Jayaratne Kariyawasam, N., J. Lizana, and R. Khosla. 2026.** "Moving beyond exposure. A globally comparable framework for heat risk assessment in cities." *Sustainable Cities and Society* 147, 107535. Open access under CC BY.
- **The 2026 report of the Lancet Countdown on health and climate change**, Romanello et al. (2026), doi 10.1016/S0140-6736(26)01779-4. The data are under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), so the country values in this repo keep that licence.
- **Country outlines** from [Natural Earth](https://www.naturalearthdata.com/), 1:50m, public domain.
- **Map projection** Equal Earth, Šavrič, Patterson and Jenny (2018).

This is a research draft. It is not an official product of any of the sources.
