# Hotel Booking Analysis

I cleaned a hotel booking dataset and explored what separates a booking that gets cancelled from one that does not.

> **Screenshot placeholder:** drop your Power BI dashboard image here, for example `![Cancellations dashboard](images/dashboard.png)`.

## Data

`hotel_bookings.csv`: 119,390 bookings and 32 columns, covering a resort hotel and a city hotel with arrival dates from 2015 to 2017. It is the `jessemostipak/hotel-booking-demand` dataset from Kaggle. Each row has the lead time in days, arrival date parts, nights stayed, adults, children and babies, meal, country, market segment, distribution channel, previous cancellations, reserved and assigned room type, deposit type, agent, average daily rate, and whether the booking was cancelled.

`cleaned_data (1).csv` in this repo is the output of the notebook, with 87,389 rows.

## Stack

Python with pandas and numpy for cleaning, matplotlib and seaborn for the charts, scikit-learn for `MinMaxScaler`, Power BI for the report (`TASK4NTI.pbix`), and `kagglehub` to pull the dataset.

## How it works

1. **Missing values.** Filled `children` and `agent` with the median, and `country` with the most common value. Dropped the `company` column, which was empty for 112,593 of 119,390 rows and so carried almost nothing.
2. **Duplicates.** Found 32,001 duplicate rows and dropped them, leaving 87,389.
3. **Scaling.** Applied `MinMaxScaler(feature_range=(-1, 1))` to `lead_time` as preparation for modelling.
4. **Exploration.** A correlation heatmap across the numeric columns, a count plot of cancelled against not cancelled, and a scatter of lead time against average daily rate, coloured by whether the booking was cancelled.

## Results

No model was trained here, so there is no accuracy number to quote. What the data itself shows:

- 119,390 bookings, 32 columns, two hotel types.
- Lead time in days: mean 104.0, median 69, maximum 737. Half of all bookings are made more than two months before arrival.
- 32,001 duplicate rows removed, which is 27% of the file.

One caution about that duplicate removal. This dataset has no unique booking ID, so a large share of those "duplicates" are separate bookings that happen to share every value, which is normal when two people book the same room type on the same day at the same rate. Dropping them removes a quarter of the data and shifts the cancellation rate. Keeping the rows and adding a row ID before any modelling is the safer route, and it is what I would do differently now.

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kagglehub
```

1. Open `Task_Hotel_bookings.ipynb` and run the first cells to download the dataset with `kagglehub`, or download it yourself from Kaggle.
2. Point the `read_csv` path at `hotel_bookings.csv`.
3. Run all cells. The cleaned file is written out as a CSV.
4. Open `TASK4NTI.pbix` in Power BI Desktop for the report.
