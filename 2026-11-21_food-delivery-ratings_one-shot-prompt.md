You are editing a finished student group notebook, "What Drives Food-Delivery Ratings?" (FIN 41310, Group 4). I will paste the notebook below. Run its code against the real Kaggle data, fix the errors listed here, make the prose edits listed here, and return the refined notebook as an executed .ipynb.

## Ground rules
- Load the data with kagglehub: `luthfimuthathohirin/global-food-delivery-restaurant-market-2026` (version 2, file `global_food_delivery_enriched_market_2026.csv`, 8,000 rows, 26 columns). Run every code cell. Never quote a number from memory. Every figure in the prose must match the executed output.
- Keep the group's voice and structure. Light edits only. Do not rewrite sections that are correct.
- No em dashes, no spaced en dashes, no double hyphens. Keep minus signs as "−".
- Escape every `$` in markdown cells as `\$` so Jupyter does not render prices and price tiers as math. Do not put `$` inside backticks.
- Do not invent facts, sources, or numbers. If something cannot be verified, say so.
- Verify by executing the finished notebook end to end. It must run with zero errors. Report any cell that does not.

## Code changes
1. Add `from IPython.display import display` to the imports cell.
2. Outlier boxplot: change the suptitle from "Spread of the three most skewed numeric columns" to "Spread of order value, delivery distance, and total fulfillment time". The three plotted columns are not the three most skewed.
3. Section 3.1 code: before the final `describe()` expression, add `print("Share of delivery orders at exactly 8 minutes:", round((deliv["actual_delivery_time_min"] == 8).mean(), 3))`.
4. Section 3.6 code: after the existing prints, add the average `estimated_restaurant_net_margin_usd` for `$ Budget` orders with `discount_percentage == 0` and with `discount_percentage > 30`, plus the share of all orders with `discount_percentage == 0`.
5. Section 4.4 code: after the existing slope prints, add `print(f"Highest fitted rating in Model B: {results_b.fittedvalues.max():.2f}")`.
6. Section 4.5 code: keep the `compare` table (wrap it in `display(...)`). Then add (a) Model C slopes under and over 30 minutes (`actual_delivery_time_min` and `actual_delivery_time_min + over30`), and (b) a table with Model B coefficient, Model C coefficient, and Model C p-value for `["over30", "peak", "cloudy", "rainy", "storm"]`.

## Prose changes, with the verified numbers they must match
Section 1 (About the data)
- Replace the "[GROUP: check the About Dataset tab...]" placeholder. The Kaggle About Dataset tab (read 2026-11-21) says the transaction data was "synthesized and calibrated against real-world urban restaurant logistics telemetry," that two AI models labeled the data, and that Cleanlab reconciled "479 label noise discrepancies between 3.5-star and 4.0-star customer ratings." Conclude that these are simulated orders, not real customers. Keep the existing evidence (Indonesian auto-generated text, generated confidence score, columns calculated from others, total time = prep + delivery).
- Variables table: `estimated_prep_time_min` is "Estimated minutes the kitchen needs to prepare the order", not minutes the kitchen "took".

Section 2
- 2.5 text: "None of the delivery-app orders had a zero in those fields, so every zero belonged to an order that wasn't delivered."
- 2.6 text: replace "make us think the dataset may be simulated" with "fit the Kaggle page's statement that the data is synthetic."
- 2.7 text: 495 of the 558 order-value outliers come from $$$ restaurants.

Section 3
- 3.1: merge the two rating sentences into one ("...and their ratings vary more (standard deviation of 0.68 versus about 0.55 to 0.58). That is a reason to look more closely at delivery performance."). Add that 36.5% of delivery orders take exactly 8 minutes, the minimum. Replace "A typical delivery order has about $30..." with the averages ($29.92 food, 4.6 km, 12% discount) and the medians ($21.41, 3.4 km), noting a few large orders and long trips pull the averages up.
- 3.2: the last sentence should refer to the low ratings, especially the churn-risk group (2.5 stars or below), not "3 stars or below".
- 3.5: the 50+ minute group has about 76 times the churn-risk share of deliveries under 20 minutes (not 70).
- 3.6: remove "large discounts can leave margins close to $0". Replace with: within $ restaurants the average margin is $4.63 with no discount and $3.65 when the discount is above 30%. State that 42% of all orders have no discount.

Section 4
- 4.1: replace "We're trying to explain relationships, not build a prediction tool, so..." with "We want to explain relationships, so we focus on the coefficients, p-values, and R-squared."
- 4.2: add that the 30-minute cutoff was chosen by eye from Chart 4 and other cutoffs were not tested. Say "the row with index 6" for the 56.6-minute example.
- 4.4: rush-hour sentence becomes "...which suggests the lower rush-hour ratings track longer delivery times." (one hedge only).
- 4.5: keep the existing bullets, then add:
  * The faster drop after 30 minutes holds. `over30` is −0.032 (p < 0.001), so the Model C slope past 30 minutes is about −0.041 stars per minute versus −0.009 below 30.
  * The weather and rush-hour coefficients do not hold. Rush hour goes from +0.006 (not significant) to +0.17 (p < 0.001). Rainy goes from +0.02 to +0.16 (p < 0.001). Storm goes from −0.23 to +0.05 (p = 0.31). Offer one possible reason (weather and rush hour work mostly through delivery time, and distance and fee take over much of that variation) and say it was not tested.
  * Closing sentence: that is why Model B is the main model, and why the storm and rush-hour results are treated as less settled than the delivery-time results.

Section 5
- Finding 1: delivery time is significant "in both models that include it" (Model A does not include it).
- Finding 2: add that the pattern also holds in Model C.
- Finding 4: add "in the main model" to the storm claim, and add that both the storm and rush-hour results change once distance and fee enter (Section 4.5), so they are less settled than the delivery-time results.
- "What surprised us": add that the storm, rain, and rush-hour coefficients changed sharply when distance and fee entered the model.
- Storm recommendation: say storm ratings stay lower "in the main model".
- Limitations: replace "may be simulated" with: the dataset is synthetic, the Kaggle page says the orders were "synthesized and calibrated against real-world" data and that AI models labeled them, including a step that reconciled some 3.5 and 4.0 star ratings, so the estimates describe the rules that generated the data and need testing on real orders. Add that delivery time has a floor (36.5% of delivery orders take exactly 8 minutes, which likely reflects how the data was generated). Change the above-5 sentence to say a linear model could predict above 5, although Model B's highest fitted rating is 4.52.

## Numbers that must reproduce (spot check before returning)
Model A R² 0.044; Model B R² 0.224; Model C R² 0.234. Model B: delivery time −0.0113, over30 −0.0221 (slope past 30 = −0.0334), prep −0.0093, storm −0.2271, peak +0.0064 (p = 0.75), discount p = 0.92. Model C: distance +0.0853, fee −0.1711, delivery time −0.0087, over30 −0.0322. Delivery orders 5,255; non-delivery 2,745; mean delivery time 11.27 before the zero fix and 17.16 after.

## Return
1. The refined notebook as an executed .ipynb named `YYYY-MM-DD_food-delivery-ratings_final-notebook.ipynb`, with outputs and charts.
2. A short change list: what was wrong, what you changed, and anything you could not verify.
3. Flag anything that needs the group's judgment before submission (the Kaggle collection-method wording in Section 1 especially).
