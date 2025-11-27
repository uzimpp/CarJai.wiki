# Price Estimation

CarJai provides vehicle price estimation based on official market data from the Department of Land Transport (DLT) in Thailand.

---

## Data Source

### DLT Market Price Data

CarJai uses the **Department of Land Transport (DLT) market price dataset** for price estimation.

- **Source**: [DLT Market Price Data (2568)](https://www.dlt-inspection.info/dlt/news/price2568.pdf)
- **Purpose**: This dataset is used by DLT for calculating vehicle taxes
- **Coverage**: Includes prices for various brands, models, submodels, and years
- **Update Frequency**: Updated annually by DLT

### Data Usage

The DLT price data serves as a **reference baseline** for:
- Calculating rough price estimates for uploaded cars
- Adjusting prices based on vehicle condition and history
- Providing fair market value guidance

---

## Calculation Formula

### Overview

The price estimation algorithm calculates a **Final Estimated Price** by:
1. Determining a **Base Price** from market data
2. Applying **Adjustment Factors** based on vehicle condition
3. Calculating the **Final Price** using the adjustment multiplier

---

## Definitions

| Variable | Description |
|----------|-------------|
| **Min/Max Price** | The lowest and highest prices of the same car model in the market |
| **Base Price** | The median price derived from averaging the maximum and minimum market prices |
| **Stars** | The car condition rating given by the seller (ranging from 1 to 5 stars) |
| **Adjustment Factor** | The price adjustment multiplier derived from the total score (Adjustment Points) |
| **Final Price** | The vehicle's final estimated price |

---

## Main Calculation Formula

The final estimated price is calculated by multiplying the Base Price by the Adjustment Factor:

```
Final Price = Base Price × Adjustment Factor
```

---

## Base Price Calculation

The Base Price is the average of the maximum and minimum market prices:

```
Base Price = (Max Price + Min Price) / 2
```

**Example:**
- Max Price: 500,000 THB
- Min Price: 400,000 THB
- Base Price = (500,000 + 400,000) / 2 = 450,000 THB

---

## Total Adjustment Points Calculation

The total adjustment points are derived from summing the scores of all factors:

```
Total Adjustment Points = Stars Points + Mileage Points + Inspection Points + Special Deductions
```

---

## Adjustment Factor Components

### 1. Stars Points

Based on the seller's condition rating (1-5 stars):

| Condition | Calculation | Points |
|-----------|-------------|--------|
| **Stars > 3** (e.g., 5 stars) | `(Stars - 3) × (+5)` | Positive points |
| **Stars = 3** | `0` | No adjustment |
| **Stars < 3** (e.g., 1 star) | `(3 - Stars) × (-5)` | Negative points |

**Examples:**
- 5 stars: `(5 - 3) × 5 = +10 points`
- 4 stars: `(4 - 3) × 5 = +5 points`
- 3 stars: `0 points`
- 2 stars: `(3 - 2) × (-5) = -5 points`
- 1 star: `(3 - 1) × (-5) = -10 points`

### 2. Mileage Points

Based on vehicle mileage:

| Mileage Range | Points |
|---------------|--------|
| **Less than 15,000 km** | `+5` |
| **15,000 - 30,000 km** | `0` |
| **More than 30,000 km** | `-5` |

### 3. Inspection Points

Based on failed inspection items:

| Criteria | Points |
|----------|--------|
| **Number of failed inspection items** | `Failed Items × (-1)` |
| **Maximum deduction** | `-20 points` (20 items max) |

**Example:**
- 3 failed items: `3 × (-1) = -3 points`
- 10 failed items: `10 × (-1) = -10 points`
- 20+ failed items: `-20 points` (capped)

### 4. Special Deductions

Based on vehicle history:

| Condition | Points |
|-----------|--------|
| **Flood Damage** (if checked) | `-30` |
| **Major Accident** (if checked) | `-40` |

**Note:** These are significant deductions due to their impact on vehicle value.

---

## Adjustment Factor Calculation

The Adjustment Factor converts the Total Adjustment Points into a percentage multiplier:

```
Adjustment Factor = 1 + (Total Adjustment Points / 100)
```

**Example:**
- Total Adjustment Points: `+15`
- Adjustment Factor = `1 + (15 / 100) = 1.15` (15% increase)

**Example:**
- Total Adjustment Points: `-25`
- Adjustment Factor = `1 + (-25 / 100) = 0.75` (25% decrease)

---

## Complete Calculation Example

### Input Data

- **Car Model**: Toyota Corolla 1.8E (2019)
- **Market Prices**: Min = 400,000 THB, Max = 500,000 THB
- **Condition Rating**: 4 stars
- **Mileage**: 20,000 km
- **Failed Inspection Items**: 2
- **Flood Damage**: No
- **Major Accident**: No

### Step 1: Calculate Base Price

```
Base Price = (400,000 + 500,000) / 2 = 450,000 THB
```

### Step 2: Calculate Adjustment Points

- **Stars Points**: `(4 - 3) × 5 = +5`
- **Mileage Points**: `0` (20,000 km is in 15k-30k range)
- **Inspection Points**: `2 × (-1) = -2`
- **Special Deductions**: `0` (no flood/accident)

**Total Adjustment Points**: `5 + 0 + (-2) + 0 = +3`

### Step 3: Calculate Adjustment Factor

```
Adjustment Factor = 1 + (3 / 100) = 1.03
```

### Step 4: Calculate Final Price

```
Final Price = 450,000 × 1.03 = 463,500 THB
```

---

## Edge Cases

### Maximum Adjustment

- **Best Case**: `+10 (stars) + 5 (mileage) + 0 (inspection) + 0 (special) = +15 points`
  - Adjustment Factor: `1.15` (15% increase)

- **Worst Case**: `-10 (stars) + (-5) (mileage) + (-20) (inspection) + (-40) (accident) = -75 points`
  - Adjustment Factor: `0.25` (75% decrease)

### Missing Data

- If market price data is unavailable, estimation returns "unavailable"
- If inspection data is missing, inspection points default to `0`
- If condition rating is missing, stars points default to `0`

---

## API Endpoint

### Get Price Estimate

**Endpoint**: `GET /api/cars/{id}/estimate`

**Authentication**: Required (authenticated users)

**Response**:
```json
{
  "success": true,
  "code": 200,
  "data": {
    "estimatedPrice": 463500
  }
}
```

**Error Response** (if estimation unavailable):
```json
{
  "success": false,
  "code": 400,
  "message": "Price estimation unavailable"
}
```

---

## Limitations

### Estimation Accuracy

- Estimates are **guidelines only**, not binding prices
- Actual market prices may vary based on:
  - Local market conditions
  - Negotiation between buyer and seller
  - Urgency of sale
  - Additional factors not captured in formula

### Data Coverage

- Estimation available only for vehicles with DLT market price data
- Newer models may not have market data
- Rare or imported vehicles may not have accurate estimates

### User Responsibility

- Sellers set their own asking price
- Buyers negotiate final price
- CarJai estimates are advisory only

---

## Future Enhancements

Potential improvements to the estimation algorithm:

- **Location-based adjustments**: Adjust for provincial price differences
- **Seasonal factors**: Account for market seasonality
- **Market trends**: Incorporate recent sales data
- **Machine learning**: Improve accuracy with historical data

---

*For API details, see [API Documentation](API-Documentation)*  
*For data source, see [DLT Market Price Data](https://www.dlt-inspection.info/dlt/news/price2568.pdf)*

