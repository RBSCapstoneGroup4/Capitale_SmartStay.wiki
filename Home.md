# Capitale SmartStay

A data-driven recommendation and dynamic pricing platform for boutique hospitality in Rome.

> Capstone project, Group 4 (Master in Data Science, Rome Business School).
> **Status:** academic project under development. Prices, scenarios and expected results have not been validated yet.

## The problem

Capitale Stays, a portfolio of premium rooms and short-term rentals in Rome's historic centre, has high occupancy from May to September and weak revenue from November to March.

The goal is to increase off-peak demand without compromising guest experience, property suitability or contribution margin.

## The solution

| Component | What it does | Planned technologies |
|---|---|---|
| Review analysis (NLP) | Identifies themes, sentiment and traveller needs | BERTopic, Transformers |
| Recommendation engine | Matches travellers with properties, dates and experiences | Content-based, scikit-learn |
| Pricing | Estimates prices by comparing similar properties | Regression, XGBoost / LightGBM |
| Interface | Traveller view and manager dashboard | Streamlit, Plotly |

## Data

The primary source is **Inside Airbnb (Rome)**: listings, calendar and reviews, supplemented by neighbourhood data. Local events, weather and tourism flows will be added if available and compatible.

## Known limitations

- The pricing model predicts the **advertised nightly price**, not the revenue-maximising price.
- Calendar availability is not the same as bookings.
- Any RevPAR improvement is **simulated**.
- The property portfolio used by the prototype is simulated.

## Wiki pages

- [CSV File Analysis](CSV-File-Analysis)
- [Review Analysis (NLP)](Review-Analysis) (TBD)
- [Recommendation Engine](Recommendation-Engine) (TBD)
- [Pricing Model](Pricing-Model) (TBD)
- [Architecture](Architecture) (TBD)
- [Roadmap](Roadmap) (TBD)

## Team

Ioanna Kyrkoudi (Team Leader), Alice Davolio, Alessandro Lupo, Daniele Calabrese, Ena Karkelja, Isabela Rule Muñoz

**Programme Director & Coordinator:** Silvia Bellucci