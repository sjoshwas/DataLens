
# 🔬 DataLens — High-Performance Data Analyzer

A production-grade Streamlit-based data analysis platform designed to handle datasets from kilobytes to **2GB+** with optimized memory management, efficient computation, and beautiful visualizations.

---

## ✨ Features

### 📤 **Upload & Ingest**
- **Multi-format support**: CSV, Excel, Parquet, JSON
- **Streaming ingestion**: Process files larger than available RAM
- **Progress tracking**: Real-time loading feedback
- **Schema detection**: Automatic dtype inference

### 🧹 **Data Cleaning**
- Drop null rows or fill with mean/median/constant
- Remove duplicates with smart subset selection
- Trim string whitespace
- Remove outliers (IQR method)
- Cast column data types
- Rename columns with ease
- **Non-destructive workflow**: Reset to original anytime

### 📊 **Statistics & Profiling**
- **Descriptive statistics**: Mean, std, min, max, quartiles
- **Column profiling**: Deep dive into individual columns
- **Normality testing**: Shapiro-Wilk & Kolmogorov-Smirnov
- **Distribution analysis**: Skewness, kurtosis, histograms
- **Value counts**: Top N unique values with frequencies
- **Q-Q plots**: Visual normality assessment

### 📈 **Interactive Dashboard**
- **Chart builder**: Histogram, box plot, scatter, bar, line charts
- **Intelligent sampling**: Auto-downsample large datasets for performance
- **Trendlines**: OLS regression on scatter plots
- **SQL sandbox**: Run DuckDB queries directly on your data
- **Real-time interactions**: Update charts on-the-fly

### 🔗 **Correlation Analysis**
- **Pearson correlation**: Linear relationships
- **Spearman correlation**: Rank-based associations
- **Categorical association**: Cramér's V for nominal variables
- **Chi-square tests**: Statistical significance testing
- **Visual heatmaps**: Color-coded correlation matrices
- **Top pairs ranking**: Automatically find strongest associations

### 💾 **Export**
- **Multiple formats**: CSV, Excel, Parquet, JSON
- **Styled Excel output**: Professional formatting with colors
- **Batch operations**: Export cleaned datasets at scale

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.10+
- 4GB+ RAM recommended (works with less for smaller datasets)

### Quick Start

```bash
# Clone or extract the project
cd data-analyzer

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run app.py
```

The app will open at `http://localhost:8501`

---

## 🏗️ Project Structure

```
data-analyzer/
├── app.py                    # Main Streamlit entry point
├── requirements.txt          # Python dependencies
├── pages/
│   ├── upload.py            # File ingestion & schema preview
│   ├── cleaning.py          # Interactive data cleaning
│   ├── statistics.py        # Descriptive stats & profiling
│   ├── dashboard.py         # Chart builder & SQL sandbox
│   ├── correlation.py       # Correlation & association analysis
│   └── export.py            # Export to multiple formats
├── services/
│   ├── loader.py            # Optimized file reading (streaming)
│   ├── cleaner.py           # Data cleaning operations
│   ├── stats.py             # Statistical computations (DuckDB)
│   ├── charts.py            # Plotly visualization (with sampling)
│   ├── correlation.py       # Correlation & association tests
│   └── exporter.py          # Export handlers (CSV, Excel, Parquet, JSON)
├── data/
│   ├── raw/                 # (Optional) Raw datasets
│   └── cleaned/             # (Optional) Cleaned datasets
└── exports/                 # Exported files
```

---

## 🔥 Performance Optimizations

### For Large Datasets (2GB+)

1. **Streaming File Loading**
   - CSV files are read with chunk-based progress tracking
   - Memory usage scales with file size, not dataset size

2. **Efficient Statistics Computation**
   - DuckDB handles aggregations off-disk
   - Sampling for normality tests (Shapiro-Wilk on 5K samples)
   - Percentile computation via SQL

3. **Smart Chart Sampling**
   - Auto-downsample to 10,000 points for scatter/histogram
   - Preserve distribution characteristics
   - Maintains statistical validity

4. **Memory-Aware Operations**
   - Column-by-column processing
   - In-memory connections closed immediately
   - Garbage collection hints after large operations

5. **Lazy Evaluation**
   - Polars lazy API for complex queries
   - DuckDB pushdown filtering and aggregation

### Recommended Settings by Dataset Size

| Size | RAM | Notes |
|------|-----|-------|
| < 100MB | 2GB | Full in-memory analysis |
| 100MB - 1GB | 4GB | Stream large files, sample for viz |
| 1GB - 2GB | 8GB | Aggressive sampling, DuckDB for stats |
| > 2GB | 12GB+ | Streaming + chunked processing |

---

## 📖 Usage Guide

### 1. Upload a Dataset
- Go to the **📤 Upload** page
- Drag & drop your file (CSV, Excel, Parquet, JSON)
- Preview the first N rows and schema

### 2. Clean Your Data
- Navigate to **🧹 Cleaning**
- View null analysis automatically
- Apply operations step-by-step
- Reset anytime with the "Reset to original" button

### 3. Explore Statistics
- Go to **📊 Statistics**
- View full descriptive summary (count, mean, std, quartiles)
- Profile individual columns (normality, skewness, kurtosis)
- Analyze value frequencies with pie charts

### 4. Build Charts
- Visit **📈 Dashboard**
- Select chart type (histogram, scatter, bar, line, box)
- Customize axes, colors, aggregations
- Run custom SQL queries with the DuckDB sandbox

### 5. Analyze Correlations
- Open **🔗 Correlation**
- Compare Pearson (linear) vs Spearman (rank) correlations
- Test categorical associations with Cramér's V
- View top correlation pairs automatically

### 6. Export Results
- Go to **💾 Export**
- Choose format: CSV, Excel, Parquet, or JSON
- Download cleaned dataset

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **UI Framework** | Streamlit 1.32+ | Multi-page app interface |
| **Data Engine** | Polars 0.20+ | Lightning-fast DataFrame operations |
| **Query Engine** | DuckDB 0.10+ | SQL-based aggregations |
| **Statistics** | NumPy, SciPy | Advanced statistical tests |
| **Visualization** | Plotly 5.19+ | Interactive charts |
| **Export** | OpenPyXL | Professional Excel output |

### Why These Technologies?

- **Polars**: 10-100x faster than Pandas, memory-efficient
- **DuckDB**: In-process SQL for aggregations without loading entire dataset
- **Plotly**: Beautiful, interactive charts; sampling-aware
- **OpenPyXL**: Direct Excel generation with styling

---

## ⚙️ Configuration

### Environment Variables
None required! The app works out-of-the-box.

### Customization

Edit `app.py` to customize:
- **Theme colors**: Modify CSS variables in the `<style>` block
- **Sample size**: Change `SAMPLE_SIZE` in `services/charts.py` (default: 10,000)
- **Cache behavior**: Adjust Streamlit cache decorators

---

## 🧪 Testing with Large Files

### Generate a 1GB+ CSV for testing:

```python
import polars as pl
import random
import string

n_rows = 5_000_000  # 5 million rows ≈ 1GB for numeric data
n_cols = 20

data = {
    f"col_{i}": [random.gauss(100, 15) for _ in range(n_rows)]
    for i in range(n_cols)
}

df = pl.DataFrame(data)
df.write_csv("large_test_data.csv")
```

Then upload in the app — observe streaming progress and performance!

---

## 📊 Example Workflows

### Workflow 1: Clean and Export Sales Data
1. Upload `sales.csv` (500MB)
2. Remove rows with null `amount`
3. Fill null `description` with "Unknown"
4. Drop duplicate `order_id` entries
5. View summary statistics
6. Export as Parquet for downstream analysis

### Workflow 2: Exploratory Data Analysis (EDA)
1. Load customer dataset
2. Profile each numeric column (distribution, outliers)
3. Check correlations between features
4. Build scatter plots with regression lines
5. Identify top categorical associations
6. Export cleaned dataset

### Workflow 3: Time-Series Visualization
1. Upload transaction log (200MB+)
2. Create line chart with date grouping
3. Query time-windows with SQL sandbox
4. Export results for reporting

---

## 🐛 Troubleshooting

### "Memory Error" on large files
- Restart Streamlit: `streamlit run app.py`
- Upload file in Parquet format (more efficient)
- Reduce sample size in `services/charts.py`

### Slow statistics computation
- Automatic sampling kicks in for large datasets
- If still slow, use SQL sandbox for custom aggregations
- DuckDB is designed for this — queries scale well

### Charts not displaying
- Check that your numeric columns have valid values
- Look for NaN/Inf values that may break visualizations
- Use **Cleaning** page to remove outliers

### Export file is too large
- Use Parquet format (10-20x smaller than CSV)
- Filter columns before exporting
- Export in batches if needed

---

## 📝 API Reference

### Core Services

#### `services/loader.py`
```python
load_uploaded(file) -> pl.DataFrame
load_csv_chunked(file_obj) -> pl.DataFrame  # Streaming CSV
schema_summary(df) -> list[dict]
```

#### `services/stats.py`
```python
descriptive(df) -> pl.DataFrame  # Full stats summary
column_profile(df, col) -> dict  # Deep column analysis
normality_test(series) -> dict
value_counts(df, col, limit) -> pl.DataFrame
```

#### `services/charts.py`
```python
histogram(df, col, bins) -> go.Figure
scatter(df, x, y, color, trendline) -> go.Figure
heatmap_correlation(corr_df) -> go.Figure
```

#### `services/exporter.py`
```python
to_csv(df) -> bytes
to_excel(df, sheet_name) -> bytes
to_parquet(df) -> bytes
to_json(df) -> bytes
```

---

## 🎨 Design Philosophy

DataLens follows these principles:

1. **Performance First**: Optimize for datasets > 1GB
2. **User-Friendly**: No SQL required (but SQL available)
3. **Non-Destructive**: Always preserve original data
4. **Beautiful**: Dark theme with accent colors (#00e5a0)
5. **Modular**: Independent pages, reusable services

---

## 📄 License

Use freely for personal and commercial projects.

---

## 🙋 FAQ

**Q: Can it handle real-time streaming?**
A: No, but you can upload updated CSV files repeatedly. For streaming use Kafka + custom sink.

**Q: Does it store my data?**
A: No! Data stays in session memory. Clear browser cache and data is gone. Optional `data/` directories for manual saving.

**Q: Can I deploy this?**
A: Yes! Use [Streamlit Cloud](https://streamlit.io/cloud), AWS EC2, Docker, or any server with Python.

**Q: What about privacy?**
A: All processing is local. No data sent externally unless you manually export.

---

## 🚀 Advanced Usage

### Deploy with Docker

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["streamlit", "run", "app.py"]
```

```bash
docker build -t datalens .
docker run -p 8501:8501 datalens
```

### Custom SQL Queries

Use the **Dashboard** SQL Sandbox:
```sql
SELECT col_a, AVG(col_b) as avg_b
FROM tbl
WHERE col_c > 100
GROUP BY col_a
ORDER BY avg_b DESC
LIMIT 20
```

### Extend with Custom Pages

Add a new file `pages/custom.py`:
```python
def render():
    st.markdown("## 🎨 Custom Analysis")
    df = st.session_state.df
    # Your logic here
```

Then add to sidebar navigation in `app.py`.

---

## 📞 Support

For issues or feature requests:
1. Check the troubleshooting section
2. Review Polars/DuckDB/Streamlit documentation
3. Inspect the service files for implementation details

---

**Made with ❤️ for data lovers**

*Last updated: June 2026*


## Analysis Report Export

The Export page now has two separate outputs:

- **Download Original CSV** — returns the original uploaded CSV bytes without adding report columns or changing dataset values.
- **Download DataLens PDF Report** — generates a separate PDF containing dataset overview, data quality, descriptive statistics, embedded charts, easy-to-understand interpretations, and key findings.

Dashboard charts are also retained for the PDF report when they have been created in the Dashboard page.

### Install and run

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

If `streamlit` is not recognized on Windows, use `python -m streamlit run app.py`.
   =======
   
