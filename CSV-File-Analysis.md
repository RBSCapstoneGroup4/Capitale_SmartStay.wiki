# Introduction

This page describes the data used by Capitale SmartStay. All files come from [Inside Airbnb](https://insideairbnb.com/it/get-the-data/), Rome snapshot of **17 September 2026**.

| Dataset | Content | Used for | Status | Summary file | Detailed file |
|---|---|---|---|---|---|
| Listings | Properties and their characteristics | Recommendation, pricing | Pending | [listings.csv](https://data.insideairbnb.com/italy/lazio/rome/2026-09-17/visualisations/listings.csv) | [listings.csv.gz](https://data.insideairbnb.com/italy/lazio/rome/2026-09-17/data/listings.csv.gz) |
| Calendar | Daily availability and stay rules | Availability, date matching | Pending | N/A | [calendar.csv.gz](https://data.insideairbnb.com/italy/lazio/rome/2026-09-17/data/calendar.csv.gz) |
| Reviews | Guest reviews | NLP analysis | Pending | [reviews.csv](https://data.insideairbnb.com/italy/lazio/rome/2026-09-17/visualisations/reviews.csv) | [reviews.csv.gz](https://data.insideairbnb.com/italy/lazio/rome/2026-09-17/data/reviews.csv.gz) |
| Neighbourhoods | List of city areas | Geographic filter | Pending | [neighbourhoods.csv](https://data.insideairbnb.com/italy/lazio/rome/2026-09-17/visualisations/neighbourhoods.csv) | N/A |
| Neighbourhood map | Area boundaries (GeoJSON) | Maps | Pending | N/A | [neighbourhoods.geojson](https://data.insideairbnb.com/italy/lazio/rome/2026-09-17/visualisations/neighbourhoods.geojson) |

# Dataset Analysis - listings.csv (detailed)

## 1. General Information

| Metric | Value |
|---|---:|
| File name | listings.csv |
| Number of rows | 37,451 |
| Number of columns | 90 |
| Duplicate rows | 0 |
| Missing values | 667,150 |
| Memory usage | 186240.19 KB |

## 2. Column Description

| Column | Description | Example |
|---|---|---|
| id | int64, 0 missing, 37451 unique values | 99620 |
| listing_url | str, 0 missing, 37451 unique values | https://www.airbnb.com/rooms/99620 |
| scrape_id | int64, 0 missing, 1 unique values | 20260917204750 |
| last_scraped | str, 0 missing, 4 unique values | 2026-09-20 |
| source | str, 33174 missing, 1 unique values | previous scrape |
| name | str, 0 missing, 36565 unique values | VATICAN/TRASTEVERE GOLDEN ROOM... |
| description | str, 46 missing, 33291 unique values | <b>The space</b><br />A peaceful oasis of elegance, comfort and privacy situated in Rome's verdant Monteverde neighbourhood, in close proximity to a number of major attractions including St Peter's, Villa Pamphili, Villa Sciarra and Gianicolo, where guests can admire stunning views over Rome, and Portaportese, the city's popular flea-market.<br /><br />The characteristic Trastevere neighbourhood is nearby and surrounding the property are an array of bars, pubs and restaurants. The area is also well served by public transport, providing guests will quick and easy connections to Rome's historic city-centre, the Termini railway station and the Fiumicino airport.<br /><br />The elegant and spacious property features a finely-decorated environment characterised by antiques and artwork. Common areas include a cosy living room with TV, and balcony. Use of the fully equipped kitchen is restricted to breakfast preparation only, or upon request. Laundry facilities are available on-site. All comf |
| neighborhood_overview | float64, 37451 missing, 0 unique values | N/A |
| picture_url | str, 0 missing, 37160 unique values | https://a0.muscache.com/pictures/744265/aba567e9_original.jpg |
| host_id | int64, 0 missing, 19779 unique values | 524498 |
| host_url | str, 0 missing, 19779 unique values | https://www.airbnb.com/users/show/524498 |
| host_profile_id | int64, 0 missing, 19779 unique values | 1462520730906374181 |
| host_profile_url | str, 0 missing, 19779 unique values | https://www.airbnb.com/users/profile/1462520730906374181 |
| host_name | str, 0 missing, 4892 unique values | Alina |
| host_since | float64, 37451 missing, 0 unique values | N/A |
| hosts_time_as_user_years | int64, 0 missing, 19 unique values | 15 |
| hosts_time_as_user_months | int64, 0 missing, 12 unique values | 4 |
| hosts_time_as_host_years | int64, 0 missing, 16 unique values | 15 |
| hosts_time_as_host_months | int64, 0 missing, 12 unique values | 4 |
| host_location | str, 10230 missing, 526 unique values | Rome, Italy |
| host_about | str, 19500 missing, 7722 unique values | Simpatica e socievole, non perdo mai la pazienza. Vieni a trovami, ti sentirai come a casa!
Friendly and sociable, I never lose my patience. Come and see me! You will feel like at home ..
Amical et sociable. 
Amable y alegre, nunca pierdo la paciencia. Ven a verme! Se sentirá como en casa
Дружелюбный и общительный, я никогда не потеряю терпение. Приходите ко мне! Он будет чувствовать себя как дома ..
友好，善于交际，我永远失去了我的耐心。来见我！它会觉得像在家里..
フレンドリーで社交的、私は自分の忍耐を失うことはありません。来て、私を参照してください！これは、自宅のように感じるでしょう.. |
| host_response_time | float64, 37451 missing, 0 unique values | N/A |
| host_response_rate | float64, 37451 missing, 0 unique values | N/A |
| host_acceptance_rate | float64, 37451 missing, 0 unique values | N/A |
| host_is_superhost | str, 0 missing, 2 unique values | f |
| host_thumbnail_url | float64, 37451 missing, 0 unique values | N/A |
| host_picture_url | str, 0 missing, 18355 unique values | https://a0.muscache.com/im/pictures/user/User-524498/original/2e7faece-28d4-4e95-ad2b-85d498b26e6a.jpeg?aki_policy=profile_x_medium |
| host_neighbourhood | float64, 37451 missing, 0 unique values | N/A |
| host_listings_count | int64, 0 missing, 144 unique values | 4 |
| host_total_listings_count | float64, 37451 missing, 0 unique values | N/A |
| host_verifications | float64, 37451 missing, 0 unique values | N/A |
| host_has_profile_pic | str, 0 missing, 2 unique values | t |
| host_identity_verified | str, 0 missing, 2 unique values | t |
| neighbourhood | float64, 37451 missing, 0 unique values | N/A |
| neighbourhood_cleansed | str, 0 missing, 15 unique values | XII Monte Verde |
| neighbourhood_group_cleansed | float64, 37451 missing, 0 unique values | N/A |
| latitude | float64, 0 missing, 20705 unique values | 41.87318 |
| longitude | float64, 0 missing, 23319 unique values | 12.45721 |
| property_type | str, 0 missing, 62 unique values | Private room in rental unit |
| room_type | str, 0 missing, 4 unique values | Private room |
| accommodates | int64, 0 missing, 16 unique values | 3 |
| bathrooms | float64, 37451 missing, 0 unique values | N/A |
| bathrooms_text | str, 26 missing, 41 unique values | Shared half-bath |
| bedrooms | float64, 13 missing, 21 unique values | 1.0 |
| beds | float64, 664 missing, 25 unique values | 2.0 |
| amenities | str, 0 missing, 34498 unique values | ["Coffee", "Freezer", "Clothing storage: closet and dresser", "Portable fans", "Wifi", "Free street parking", "Dining table", "Lock on bedroom door", "Elevator", "Shower gel", "Iron", "Kitchen", "Laundromat nearby", "Air conditioning", "Bed linens", "Hangers", "Cooking basics", "Hair dryer", "Other induction stove", "Refrigerator", "Microwave", "Free parking on premises", "Essentials", "Host greets you", "Pets allowed", "Luggage dropoff allowed", "TV", "Housekeeping available 3 hours a day, every day - available at extra cost", "Hot water", "Paid parking on premises", "Toaster", "Drying rack for clothing", "Carbon monoxide alarm", "Shampoo", "Single level home", "Heating", "First aid kit", "Bathtub", "Paid parking garage off premises", "Fire extinguisher", "Wine glasses", "Extra pillows and blankets", "Bidet", "Dedicated workspace", "Washer", "Children\u2019s books and toys for ages 0-2 years old, 2-5 years old, and 5-10 years old", "Hot water kettle", "Body soap"] |
| price | str, 3518 missing, 8678 unique values | $66.00 |
| price_quote_checkin_date | str, 2799 missing, 323 unique values | 2026-10-31 |
| price_quote_checkout_date | str, 2799 missing, 336 unique values | 2026-11-02 |
| price_quote_total_price | float64, 3924 missing, 8455 unique values | 132.0 |
| price_quote_price_per_night | float64, 3924 missing, 8577 unique values | 66.0 |
| price_quote_raw | str, 2799 missing, 31925 unique values | {"quote": {"taxes": null, "currency": "EUR", "date_match": null, "service_fee": null, "total_price": "132.00", "cleaning_fee": null, "is_available": true, "discount_amount": null, "price_per_night": "66.00", "nightly_subtotal": "132.00", "is_monthly_priced": false, "discounted_subtotal": null, "raw_price_line_items": [{"amount": "132.00", "item_type": "nightly_subtotal", "description": "2 nights x €66.00", "price_string": "€132.00"}], "returned_checkin_date": null, "requested_checkin_date": "2026-10-31", "returned_checkout_date": null, "requested_checkout_date": "2026-11-02"}} |
| minimum_nights | float64, 991 missing, 60 unique values | 2.0 |
| maximum_nights | float64, 991 missing, 138 unique values | 365.0 |
| minimum_minimum_nights | float64, 991 missing, 60 unique values | 2.0 |
| maximum_minimum_nights | float64, 991 missing, 70 unique values | 2.0 |
| minimum_maximum_nights | float64, 991 missing, 140 unique values | 365.0 |
| maximum_maximum_nights | float64, 991 missing, 138 unique values | 365.0 |
| minimum_nights_avg_ntm | float64, 0 missing, 248 unique values | 2.0 |
| maximum_nights_avg_ntm | float64, 0 missing, 1860 unique values | 365.0 |
| calendar_updated | float64, 37451 missing, 0 unique values | N/A |
| has_availability | str, 65 missing, 2 unique values | t |
| availability_30 | int64, 0 missing, 31 unique values | 0 |
| availability_60 | int64, 0 missing, 61 unique values | 19 |
| availability_90 | int64, 0 missing, 91 unique values | 49 |
| availability_365 | int64, 0 missing, 366 unique values | 294 |
| calendar_last_scraped | str, 0 missing, 4 unique values | 2026-09-20 |
| number_of_reviews | int64, 0 missing, 721 unique values | 27 |
| number_of_reviews_ltm | int64, 0 missing, 137 unique values | 8 |
| number_of_reviews_l30d | int64, 0 missing, 33 unique values | 0 |
| availability_eoy | int64, 0 missing, 105 unique values | 62 |
| number_of_reviews_ly | int64, 0 missing, 135 unique values | 6 |
| estimated_occupancy_l365d | int64, 0 missing, 85 unique values | 48 |
| estimated_revenue_l365d | float64, 3518 missing, 12880 unique values | 3168.0 |
| first_review | str, 4461 missing, 4515 unique values | 2011-05-25 |
| last_review | str, 4461 missing, 1950 unique values | 2026-04-17 |
| review_scores_rating | float64, 4461 missing, 147 unique values | 4.6 |
| review_scores_accuracy | float64, 4462 missing, 148 unique values | 4.68 |
| review_scores_cleanliness | float64, 4462 missing, 161 unique values | 4.8 |
| review_scores_checkin | float64, 4463 missing, 133 unique values | 4.64 |
| review_scores_communication | float64, 4462 missing, 140 unique values | 4.48 |
| review_scores_location | float64, 4463 missing, 150 unique values | 4.36 |
| review_scores_value | float64, 4463 missing, 161 unique values | 4.68 |
| license | str, 5272 missing, 26096 unique values | IT058091C2MMIECQ8Z |
| instant_bookable | float64, 37451 missing, 0 unique values | N/A |
| calculated_host_listings_count | int64, 0 missing, 61 unique values | 4 |
| calculated_host_listings_count_entire_homes | int64, 0 missing, 56 unique values | 1 |
| calculated_host_listings_count_private_rooms | int64, 0 missing, 26 unique values | 3 |
| calculated_host_listings_count_shared_rooms | int64, 0 missing, 10 unique values | 0 |
| reviews_per_month | float64, 4461 missing, 851 unique values | 0.14 |

## 3. Missing Values Analysis

| Column | Missing Values | Percentage |
|---|---:|---:|
| id | 0 | 0.00% |
| listing_url | 0 | 0.00% |
| scrape_id | 0 | 0.00% |
| last_scraped | 0 | 0.00% |
| source | 33174 | 88.58% |
| name | 0 | 0.00% |
| description | 46 | 0.12% |
| neighborhood_overview | 37451 | 100.00% |
| picture_url | 0 | 0.00% |
| host_id | 0 | 0.00% |
| host_url | 0 | 0.00% |
| host_profile_id | 0 | 0.00% |
| host_profile_url | 0 | 0.00% |
| host_name | 0 | 0.00% |
| host_since | 37451 | 100.00% |
| hosts_time_as_user_years | 0 | 0.00% |
| hosts_time_as_user_months | 0 | 0.00% |
| hosts_time_as_host_years | 0 | 0.00% |
| hosts_time_as_host_months | 0 | 0.00% |
| host_location | 10230 | 27.32% |
| host_about | 19500 | 52.07% |
| host_response_time | 37451 | 100.00% |
| host_response_rate | 37451 | 100.00% |
| host_acceptance_rate | 37451 | 100.00% |
| host_is_superhost | 0 | 0.00% |
| host_thumbnail_url | 37451 | 100.00% |
| host_picture_url | 0 | 0.00% |
| host_neighbourhood | 37451 | 100.00% |
| host_listings_count | 0 | 0.00% |
| host_total_listings_count | 37451 | 100.00% |
| host_verifications | 37451 | 100.00% |
| host_has_profile_pic | 0 | 0.00% |
| host_identity_verified | 0 | 0.00% |
| neighbourhood | 37451 | 100.00% |
| neighbourhood_cleansed | 0 | 0.00% |
| neighbourhood_group_cleansed | 37451 | 100.00% |
| latitude | 0 | 0.00% |
| longitude | 0 | 0.00% |
| property_type | 0 | 0.00% |
| room_type | 0 | 0.00% |
| accommodates | 0 | 0.00% |
| bathrooms | 37451 | 100.00% |
| bathrooms_text | 26 | 0.07% |
| bedrooms | 13 | 0.03% |
| beds | 664 | 1.77% |
| amenities | 0 | 0.00% |
| price | 3518 | 9.39% |
| price_quote_checkin_date | 2799 | 7.47% |
| price_quote_checkout_date | 2799 | 7.47% |
| price_quote_total_price | 3924 | 10.48% |
| price_quote_price_per_night | 3924 | 10.48% |
| price_quote_raw | 2799 | 7.47% |
| minimum_nights | 991 | 2.65% |
| maximum_nights | 991 | 2.65% |
| minimum_minimum_nights | 991 | 2.65% |
| maximum_minimum_nights | 991 | 2.65% |
| minimum_maximum_nights | 991 | 2.65% |
| maximum_maximum_nights | 991 | 2.65% |
| minimum_nights_avg_ntm | 0 | 0.00% |
| maximum_nights_avg_ntm | 0 | 0.00% |
| calendar_updated | 37451 | 100.00% |
| has_availability | 65 | 0.17% |
| availability_30 | 0 | 0.00% |
| availability_60 | 0 | 0.00% |
| availability_90 | 0 | 0.00% |
| availability_365 | 0 | 0.00% |
| calendar_last_scraped | 0 | 0.00% |
| number_of_reviews | 0 | 0.00% |
| number_of_reviews_ltm | 0 | 0.00% |
| number_of_reviews_l30d | 0 | 0.00% |
| availability_eoy | 0 | 0.00% |
| number_of_reviews_ly | 0 | 0.00% |
| estimated_occupancy_l365d | 0 | 0.00% |
| estimated_revenue_l365d | 3518 | 9.39% |
| first_review | 4461 | 11.91% |
| last_review | 4461 | 11.91% |
| review_scores_rating | 4461 | 11.91% |
| review_scores_accuracy | 4462 | 11.91% |
| review_scores_cleanliness | 4462 | 11.91% |
| review_scores_checkin | 4463 | 11.92% |
| review_scores_communication | 4462 | 11.91% |
| review_scores_location | 4463 | 11.92% |
| review_scores_value | 4463 | 11.92% |
| license | 5272 | 14.08% |
| instant_bookable | 37451 | 100.00% |
| calculated_host_listings_count | 0 | 0.00% |
| calculated_host_listings_count_entire_homes | 0 | 0.00% |
| calculated_host_listings_count_private_rooms | 0 | 0.00% |
| calculated_host_listings_count_shared_rooms | 0 | 0.00% |
| reviews_per_month | 4461 | 11.91% |

## 4. Numerical Statistics

|       |              id |       scrape_id |   neighborhood_overview |         host_id |   host_profile_id |   host_since |   hosts_time_as_user_years |   hosts_time_as_user_months |   hosts_time_as_host_years |   hosts_time_as_host_months |   host_response_time |   host_response_rate |   host_acceptance_rate |   host_thumbnail_url |   host_neighbourhood |   host_listings_count |   host_total_listings_count |   host_verifications |   neighbourhood |   neighbourhood_group_cleansed |   latitude |   longitude |   accommodates |   bathrooms |   bedrooms |     beds |   price_quote_total_price |   price_quote_price_per_night |   minimum_nights |   maximum_nights |   minimum_minimum_nights |   maximum_minimum_nights |   minimum_maximum_nights |   maximum_maximum_nights |   minimum_nights_avg_ntm |   maximum_nights_avg_ntm |   calendar_updated |   availability_30 |   availability_60 |   availability_90 |   availability_365 |   number_of_reviews |   number_of_reviews_ltm |   number_of_reviews_l30d |   availability_eoy |   number_of_reviews_ly |   estimated_occupancy_l365d |   estimated_revenue_l365d |   review_scores_rating |   review_scores_accuracy |   review_scores_cleanliness |   review_scores_checkin |   review_scores_communication |   review_scores_location |   review_scores_value |   instant_bookable |   calculated_host_listings_count |   calculated_host_listings_count_entire_homes |   calculated_host_listings_count_private_rooms |   calculated_host_listings_count_shared_rooms |   reviews_per_month |
|:------|----------------:|----------------:|------------------------:|----------------:|------------------:|-------------:|---------------------------:|----------------------------:|---------------------------:|----------------------------:|---------------------:|---------------------:|-----------------------:|---------------------:|---------------------:|----------------------:|----------------------------:|---------------------:|----------------:|-------------------------------:|-----------:|------------:|---------------:|------------:|-----------:|---------:|--------------------------:|------------------------------:|-----------------:|-----------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------:|------------------:|------------------:|------------------:|-------------------:|--------------------:|------------------------:|-------------------------:|-------------------:|-----------------------:|----------------------------:|--------------------------:|-----------------------:|-------------------------:|----------------------------:|------------------------:|------------------------------:|-------------------------:|----------------------:|-------------------:|---------------------------------:|----------------------------------------------:|-----------------------------------------------:|----------------------------------------------:|--------------------:|
| count | 37451           | 37451           |                       0 | 37451           |   37451           |            0 |                   37451    |                    37451    |                   37451    |                    37451    |                    0 |                    0 |                      0 |                    0 |                    0 |              37451    |                           0 |                    0 |               0 |                              0 |   37451    |    37451    |       37451    |           0 |   37438    | 36787    |                  33527    |                      33527    |         36460    |         36460    |                 36460    |                 36460    |                 36460    |                 36460    |                 37451    |                 37451    |                  0 |          37451    |          37451    |          37451    |           37451    |            37451    |                37451    |                 37451    |           37451    |               37451    |                    37451    |            33933          |               32990    |                 32989    |                    32989    |                32988    |                      32989    |                 32988    |              32988    |                  0 |                         37451    |                                      37451    |                                       37451    |                                      37451    |            32990    |
| mean  |     8.6539e+17  |     2.02609e+13 |                     nan |     3.65824e+16 |       1.47957e+18 |          nan |                       7.07 |                        5.34 |                       5.73 |                        5.45 |                  nan |                  nan |                    nan |                  nan |                  nan |                 18.07 |                         nan |                  nan |             nan |                            nan |      41.89 |       12.48 |           3.82 |         nan |       1.49 |     2.26 |                    855.57 |                        254.96 |             4.34 |           537.59 |                     4.34 |                     6.02 |                   480.51 |                   537.59 |                     4.8  |                   507.92 |                nan |              6.77 |             22.73 |             43.55 |             207.43 |               70.02 |                   15.63 |                     1.15 |              51.49 |                  13.96 |                       85.1  |            21367.5        |                   4.77 |                     4.8  |                        4.78 |                    4.84 |                          4.85 |                     4.76 |                  4.68 |                nan |                            10.04 |                                          8.28 |                                           1.7  |                                          0.03 |                1.78 |
| std   |     6.30475e+17 |     0           |                     nan |     2.47813e+17 |       4.86486e+16 |          nan |                       4.5  |                        3.43 |                       4.45 |                        3.37 |                  nan |                  nan |                    nan |                  nan |                  nan |                 73.69 |                         nan |                  nan |             nan |                            nan |       0.03 |        0.05 |           2.02 |         nan |       0.89 |     1.47 |                   6982.3  |                        465.06 |            15.2  |           480.07 |                    15.2  |                    28.13 |                   471.97 |                   480.07 |                    15.46 |                   463.53 |                nan |              7.86 |             16.69 |             26.27 |             122.28 |              109.16 |                   19.65 |                     2.08 |              30.4  |                  19.5  |                       92.47 |            46078.8        |                   0.34 |                     0.31 |                        0.32 |                    0.29 |                          0.3  |                     0.3  |                  0.36 |                nan |                            29.21 |                                         28.7  |                                           4.09 |                                          0.45 |                1.71 |
| min   |  2737           |     2.02609e+13 |                     nan |  3022           |       1.46251e+18 |          nan |                       0    |                        0    |                       0    |                        0    |                  nan |                  nan |                    nan |                  nan |                  nan |                  1    |                         nan |                  nan |             nan |                            nan |      41.66 |       12.24 |           1    |         nan |       0    |     1    |                     17.12 |                         17.12 |             1    |             1    |                     1    |                     1    |                     1    |                     1    |                     1    |                     1    |                nan |              0    |              0    |              0    |               0    |                0    |                    0    |                     0    |               0    |                   0    |                        0    |                0          |                   1    |                     1    |                        1    |                    1    |                          1    |                     1    |                  1    |                nan |                             1    |                                          0    |                                           0    |                                          0    |                0.01 |
| 25%   |     4.39489e+07 |     2.02609e+13 |                     nan |     3.18414e+07 |       1.46298e+18 |          nan |                       3    |                        2    |                       2    |                        3    |                  nan |                  nan |                    nan |                  nan |                  nan |                  1    |                         nan |                  nan |             nan |                            nan |      41.88 |       12.46 |           2    |         nan |       1    |     1    |                    207    |                        135    |             1    |            30    |                     1    |                     2    |                    30    |                    30    |                     1.1  |                    30    |                nan |              1    |              9    |             25    |              92    |                4    |                    0    |                     0    |              31    |                   0    |                        0    |              962          |                   4.69 |                     4.75 |                        4.71 |                    4.81 |                          4.83 |                     4.67 |                  4.6  |                nan |                             1    |                                          1    |                                           0    |                                          0    |                0.43 |
| 50%   |     1.0709e+18  |     2.02609e+13 |                     nan |     2.03564e+08 |       1.46827e+18 |          nan |                       8    |                        5    |                       4    |                        5    |                  nan |                  nan |                    nan |                  nan |                  nan |                  3    |                         nan |                  nan |             nan |                            nan |      41.9  |       12.48 |           4    |         nan |       1    |     2    |                    334    |                        189    |             1    |           365    |                     1    |                     2    |                   365    |                   365    |                     2    |                   365    |                nan |              4    |             22    |             49    |             245    |               28    |                    7    |                     0    |              58    |                   4    |                       44    |             9720          |                   4.86 |                     4.89 |                        4.87 |                    4.92 |                          4.94 |                     4.85 |                  4.76 |                nan |                             2    |                                          1    |                                           0    |                                          0    |                1.29 |
| 75%   |     1.38689e+18 |     2.02609e+13 |                     nan |     5.34296e+08 |       1.47041e+18 |          nan |                      11    |                        8    |                      10    |                        8    |                  nan |                  nan |                    nan |                  nan |                  nan |                  8    |                         nan |                  nan |             nan |                            nan |      41.91 |       12.5  |           5    |         nan |       2    |     3    |                    556    |                        274    |             2    |          1125    |                     2    |                     3    |                  1125    |                  1125    |                     3    |                  1125    |                nan |              9    |             33    |             62    |             316    |               87    |                   26    |                     2    |              73    |                  23    |                      156    |            30690          |                   4.96 |                     4.97 |                        4.97 |                    4.99 |                          5    |                     4.96 |                  4.88 |                nan |                             6    |                                          4    |                                           2    |                                          0    |                2.7  |
| max   |     1.77633e+18 |     2.02609e+13 |                     nan |     1.77548e+18 |       1.77601e+18 |          nan |                      18    |                       11    |                      15    |                       11    |                  nan |                  nan |                    nan |                  nan |                  nan |               2308    |                         nan |                  nan |             nan |                            nan |      42.12 |       12.84 |          16    |         nan |      28    |    40    |                 416254    |                      37474    |           720    |          9999    |                   720    |                   999    |                  1825    |                  9999    |                   720    |                  1825    |                nan |             30    |             60    |             90    |             365    |             3189    |                  363    |                    54    |             104    |                 467    |                      255    |                3.2083e+06 |                   5    |                     5    |                        5    |                    5    |                          5    |                     5    |                  5    |                nan |                           276    |                                        276    |                                          43    |                                         12    |               45.45 |

## 5. Categorical Statistics

| Column | Unique Values | Most Frequent Value | Frequency |
|---|---:|---|---:|
| listing_url | 37451 | https://www.airbnb.com/rooms/1000039 | 1 |
| last_scraped | 4 | 2026-09-19 | 12127 |
| source | 1 | previous scrape | 4277 |
| name | 36565 | jadore monic | 16 |
| description | 33291 | Relax at this peaceful and centrally-located place. | 82 |
| picture_url | 37160 | https://a0.muscache.com/pictures/miso/Hosting-1369379501534761680/original/1364844e-ea42-4fd4-b806-b01302ee66a5.jpeg | 12 |
| host_url | 19779 | https://www.airbnb.com/users/show/23532561 | 276 |
| host_profile_url | 19779 | https://www.airbnb.com/users/profile/1462625619784877783 | 276 |
| host_name | 4892 | Andrea | 833 |
| host_location | 526 | Rome, Italy | 24398 |
| host_about | 7722 | iFlat is a Leading Property Management Company based in Rome since 2014. At your disposal: high-end apartments, hotel-style cleaning, 24/7 multi-lingual customer service, transfer and tour reservations. You pick your flat, we do all the rest | 278 |
| host_is_superhost | 2 | f | 22168 |
| host_picture_url | 18355 | https://a0.muscache.com/im/pictures/user/40642608-5c5f-43c6-bd60-adf3075629ba.jpg?aki_policy=profile_x_medium | 276 |
| host_has_profile_pic | 2 | t | 35515 |
| host_identity_verified | 2 | t | 37228 |
| neighbourhood_cleansed | 15 | I Centro Storico | 19119 |
| property_type | 62 | Entire rental unit | 18727 |
| room_type | 4 | Entire home/apt | 27886 |
| bathrooms_text | 41 | 1 bath | 19551 |
| amenities | 34498 | ["Air conditioning", "Wifi", "TV"] | 40 |
| price | 8678 | $160.00 | 197 |
| price_quote_checkin_date | 323 | 2026-09-20 | 2303 |
| price_quote_checkout_date | 336 | 2026-09-22 | 1784 |
| price_quote_raw | 31925 | {"quote": {"taxes": null, "currency": null, "date_match": null, "service_fee": null, "total_price": null, "cleaning_fee": null, "is_available": false, "discount_amount": null, "price_per_night": null, "nightly_subtotal": null, "is_monthly_priced": false, "discounted_subtotal": null, "raw_price_line_items": [], "returned_checkin_date": null, "requested_checkin_date": "2026-09-20", "returned_checkout_date": null, "requested_checkout_date": "2026-09-21"}} | 208 |
| has_availability | 2 | t | 35284 |
| calendar_last_scraped | 4 | 2026-09-21 | 12141 |
| first_review | 4515 | 2025-03-16 | 112 |
| last_review | 1950 | 2026-09-13 | 1131 |
| license | 26096 | I applied for a CIN, but haven’t received it yet | 236 |

# Dataset Analysis - reviews.csv (detailed)

## 1. General Information

| Metric | Value |
|---|---:|
| File name | reviews.csv |
| Number of rows | 2,622,221 |
| Number of columns | 6 |
| Duplicate rows | 0 |
| Missing values | 169 |
| Memory usage | 1458218.55 KB |

## 2. Column Description

| Column | Description | Example |
|---|---|---|
| listing_id | int64, 0 missing, 32990 unique values | 2737 |
| id | int64, 0 missing, 2552952 unique values | 24343517 |
| date | str, 0 missing, 5584 unique values | 2014-12-26 |
| reviewer_id | int64, 0 missing, 2368760 unique values | 24333039 |
| reviewer_name | str, 2 missing, 239951 unique values | Raphaell |
| comments | str, 167 missing, 2472076 unique values | This spot was in a great and nice area,walking a distance about 700 m: nearby from subway, train and bus connection to tourist spots. The room, that I rented, was clean and warm :) |

## 3. Missing Values Analysis

| Column | Missing Values | Percentage |
|---|---:|---:|
| listing_id | 0 | 0.00% |
| id | 0 | 0.00% |
| date | 0 | 0.00% |
| reviewer_id | 0 | 0.00% |
| reviewer_name | 2 | 0.00% |
| comments | 167 | 0.01% |

## 4. Numerical Statistics

|       |     listing_id |              id |   reviewer_id |
|:------|---------------:|----------------:|--------------:|
| count |    2.62222e+06 |     2.62222e+06 |   2.62222e+06 |
| mean  |    3.95897e+17 |     9.64085e+17 |   8.66439e+15 |
| std   |    5.38906e+17 |     6.06457e+17 |   1.21215e+17 |
| min   | 2737           | 42206           |  46           |
| 25%   |    1.22986e+07 |     5.38202e+17 |   5.24737e+07 |
| 50%   |    3.71777e+07 |     1.12667e+18 |   1.55812e+08 |
| 75%   |    8.96453e+17 |     1.47894e+18 |   3.86499e+08 |
| max   |    1.7741e+18  |     1.77976e+18 |   1.77753e+18 |

## 5. Categorical Statistics

| Column | Unique Values | Most Frequent Value | Frequency |
|---|---:|---|---:|
| date | 5584 | 2026-05-17 | 3220 |
| reviewer_name | 239951 | David | 14424 |
| comments | 2472076 | . | 4260 |