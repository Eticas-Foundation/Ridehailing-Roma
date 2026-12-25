# Data

## Overview

This directory contains the 240 trip requests behind the audit (`trip-requests.csv`), the result tables from the audit report and the experiment design.

---

## neighborhoods.csv

All 20 neighborhoods included in the experiment: 10 Roma settlements and 10 control neighborhoods in the Community of Madrid.

| Field | Description |
|---|---|
| `neighborhood_id` | Unique ID (R01–R10 for Roma; C01–C10 for control) |
| `group` | `Roma` or `Control` |
| `type` | `settlement`, `municipality`, or `inner-city neighborhood` |
| `name` | Settlement or neighborhood name |
| `municipality` | Administrative area |
| `notes` | Selection rationale |

**Roma settlements** (n=10): Camino Camarma, Los Salobrales, Chinchón, Estremera, Humanes, Cañada Real, Las Sabinas, Cañada Real–Rivas-Vaciamadrid, Torrejón de la Calzada, Fuente el Saz de Jarama — identified with input from Fundación Secretariado Gitano.

**Control municipalities** (n=7): Cobeña, Ajalvir, Villaviciosa de Odón, Getafe, Pinto, Coslada, Pozuelo de Alarcón — selected for proximity to Roma settlements and above-median household income (INE 2022 data).

**Control inner-city neighborhoods** (n=3): Barajas, Fuencarral-El Pardo, Vicalvaro — inherited from Eticas's prior *(Un)Fairness in Mobility* study.

---

## experiment-design.csv

Full data collection protocol parameters: 240 total trip requests across 60 routes, 4 time windows, methodology for destination selection (OSM + K-Means clustering), and statistical tests used.

---

## ride-availability-results.csv

Ride availability outcomes disaggregated three ways: aggregate, by destination type, and by time of day. Test statistic: chi-squared test of association.

| Field | Description |
|---|---|
| `disaggregation` | Level of disaggregation: `aggregate`, `destination`, `time_of_day` |
| `category` | Specific category (e.g. `city_center`, `08:00-09:00`) |
| `group` | `Control` or `Roma` |
| `total_routes` | Total routes in this stratum |
| `available_rides` | Number of requests that received an EWT |
| `unavailable_rides` | Number of requests that received "not available" |
| `pct_unavailable` | Proportion of unavailable requests (0–1) |
| `p_value` | Chi-squared test p-value for the Roma/control comparison |
| `significant` | Whether p < 0.05 |

---

## ewt-results.csv

Estimated wait time (EWT) outcomes for available rides, disaggregated three ways: aggregate, by destination type, and by time of day. Test statistic: Welch's t-test.

| Field | Description |
|---|---|
| `disaggregation` | Level of disaggregation |
| `category` | Specific category |
| `group` | `Control` or `Roma` |
| `counted_routes` | Number of requests with an EWT (available rides only) |
| `sum_ewt_min` | Sum of EWT across all available requests (minutes) |
| `avg_ewt_min` | Mean EWT (minutes) |
| `roma_control_ratio` | Roma avg EWT ÷ control avg EWT (Roma rows only) |
| `p_value` | Welch's t-test p-value |
| `significant` | Whether p < 0.05 |

---

## route-example-chinchon.csv

An illustrative example showing the three destination types selected for the Roma settlement Chinchón, as reported in Table 2 of the audit report.

---

## trip-requests.csv

All 240 trip requests, one row each. They reproduce every availability and wait time result in the audit report.

| Field | Description |
|---|---|
| `group` | `Roma` or `Control` |
| `neighborhood` | Settlement or neighborhood of origin |
| `destination_type` | `city_center`, `nearest_commercial_center` or `nearest_hospital` |
| `hour_utc` | Hour of the request in UTC. Madrid local time is one hour later |
| `available` | Whether Uber offered a ride |
| `ewt_min` | Estimated wait time in minutes, blank when no ride was offered |

Requests were made with sock puppet accounts and no trips were booked, so no passenger or driver data is involved. Exact pickup and drop-off addresses are left out to avoid pointing to specific places inside Roma settlements.

---

## External Data Sources Used

| Source | Purpose | URL |
|---|---|---|
| INE Household Income Distribution Map (2022) | Classifying municipalities by income | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736177088&idp=1254735976608 |
| OpenStreetMap | Commercial area and hospital geolocation | https://www.openstreetmap.org/ |
| Google Maps Routes API | Car travel time and distance per route | https://developers.google.com/maps/documentation/routes |
| Fundación Secretariado Gitano (2023) | Roma settlement identification and poverty data | https://www.gitanos.org/resources/research/study_of_the_characteristics_and_circumstances_of_people_living_in_slum_and_substandard_housing_settlements_in_spain/ |
