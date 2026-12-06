This project investigates the creative relationship between Mesut Özil and Olivier Giroud during the 2015/16 Premier League season. Having registered 19 assists, seven of which were converted by Giroud, Özil fell one assist short of equalling the then-standing Premier League single-season assist record. The analysis explores the extent to which unconverted opportunities contributed to Özil falling short of this milestone.

The analysis was conducted in Python using StatsBomb's open event-level data, with Pandas and NumPy utilised for data preparation, event filtering and spatial coordinate extraction. Chance-creating passes made by Özil to Giroud were isolated and linked to their corresponding shot events, enabling an assessment of chance volume, conversion rates and the spatial distribution of both passing and shooting activity.

The accompanying visualisations were developed using Matplotlib and mplsoccer, illustrating the spatial distribution of Özil's chance-creating passes to Giroud and the locations and outcomes of Giroud's subsequent shots. The analysis focuses on observed chance creation and conversion rather than Expected Goals (xG), meaning unconverted opportunities are not necessarily indicative of poor finishing without accounting for their underlying quality.

This repository contains the complete analytical workflow, underlying Python implementation and accompanying spatial visualisations, facilitating transparency and reproducibility.

Data source: StatsBomb Open Data.

Developed by Hasan Ali Ahmad, MSc Sports Analytics and Technologies, Loughborough University London.
