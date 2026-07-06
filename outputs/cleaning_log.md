# Data Cleaning Log

## Cleaning Steps Performed

1. Removed 20 duplicate records.
2. Filled missing Region values with "Unknown".
3. Filled missing Ship Mode values with "Unknown".
4. Filled missing Discount values with 0 according to the business rules.
5. Identified 7 records with discounts greater than 50%.
6. Removed duplicate records and validated text fields.
7. Created calculated columns:
   - cleaned_discount
   - calculated_sales
   - calculated_profit
   - profit_margin

## Data Quality Issues Found

- Missing Region values
- Missing Ship Mode values
- Missing Discount values
- Invalid Discounts (>50%)
- Mixed Date Formats

## Assumptions

- Missing Region → Unknown
- Missing Ship Mode → Unknown
- Missing Discount → 0