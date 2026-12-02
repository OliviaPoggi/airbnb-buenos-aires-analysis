# Airbnb in Buenos Aires — what drives profitability?

**Program:** Data Analytics, Digital House (2025)

## Questions
1. Which room and property types generate the most estimated annual revenue?
2. Which neighborhoods have the highest revenue and occupancy?
3. Do price and guest ratings move together?

## Findings (from the notebook)
- Entire homes/apartments and hotel rooms lead estimated annual revenue; shared and private rooms have higher occupancy but lower prices.
- Highest-revenue neighborhoods include Villa Gral. Mitre, Constitución and Puerto Madero; highest occupancy: Mataderos, Parque Chas and La Paternal.
- Price shows practically no correlation with review scores (r ≈ −0.01).

## Data
Inside Airbnb, Buenos Aires snapshot (April 2020): `listings.csv`, `calendar.csv`, `reviews.csv`. Download them from [insideairbnb.com](http://insideairbnb.com/get-the-data/) into a `data/` folder; they are not included here.

## Stack
Python · pandas · NumPy · Matplotlib · seaborn
