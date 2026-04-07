📈 Page View Time Series Visualizer

📌 Project Description

This project visualizes time series data to understand patterns and trends in daily page views.

The dataset contains daily page views over multiple years. Using this data, different visualizations are created to analyze growth and seasonal behavior.

---

⚙️ Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn

---

📊 Features

🔹 Line Plot

- Displays daily page views over time
- Shows overall growth trend

📁 Output:
line_plot.png

---

🔹 Bar Plot

- Shows average monthly page views grouped by year
- Helps compare yearly performance

📁 Output:
bar_plot.png

---

🔹 Box Plots

- Year-wise: shows trend over years
- Month-wise: shows seasonal patterns

📁 Output:
box_plot.png

---

🧮 Data Processing

- Converted date column into index
- Removed extreme values (top 2.5% and bottom 2.5%)
- Prepared data for visualization

---

▶️ How to Run

1. Install required libraries:
   pip install pandas matplotlib seaborn

2. Run the program:
   python main.py

---

📁 Project Structure

time-series-visualizer/
│
├── time_series_visualizer.py
├── main.py
├── fcc-forum-pageviews.csv
├── line_plot.png
├── bar_plot.png
├── box_plot.png
└── README.md

---

👩‍💻 Author

Harini Periyannan
