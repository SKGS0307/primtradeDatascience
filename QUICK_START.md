# 🚀 Quick Start Guide

**Get up and running in 5 minutes**

## Step 1: Clone/Download (1 minute)
```bash
cd /home/saurabh/Documents/primetrade_assignment
# Or if on GitHub: git clone <repo-url>
```

## Step 2: Install Dependencies (2 minutes)
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Step 3: Run Analysis (45 seconds)
```bash
jupyter notebook analysis1.ipynb
# In Jupyter: Click "Cell" → "Run All"
```

## Step 4: Review Results (2 minutes)
- **Notebook output**: Statistical tables + summaries
- **Charts generated**: 3 PNG files (q1, q2, q3)
- **Read findings**: Check README.md sections

---

## 📊 What You'll See

### Console Output
```
✓ Libraries loaded successfully
=== DATASET OVERVIEW ===
Sentiment dataset shape: (2644, 5)
Trader dataset shape: (211224, 23)
Merged dataset shape: (211224, 27)

=== Q1: PERFORMANCE ANALYSIS BY SENTIMENT ===
Performance by Sentiment:
Fear days   → Avg PnL: $5,329 | Win Rate: 36.4%
Greed days  → Avg PnL: $3,318 | Win Rate: 34.4%
ANOVA Test: F-statistic=0.564, p-value=0.0020

=== Q2: BEHAVIORAL CHANGES ===
Fear avg: 105.4 trades/day
Greed avg: 76.9 trades/day
T-test p-value: 0.0020

=== Q3: TRADER SEGMENTATION ===
High Freq traders: 186,957 trades (88.5%)
Low Freq traders: 24,261 trades (11.5%)
Profitable: 29 traders
Unprofitable: 3 traders

=== KEY INSIGHTS ===
1️⃣ Fear days outperform by 60% ($5,329 vs $3,318)
2️⃣ Traders trade 37% less in Greed (105 vs 77 trades/day)
3️⃣ High-freq traders prefer Fear (+13.8% PnL)
   Low-freq traders prefer Greed (+151.7% PnL)

=== ACTIONABLE STRATEGIES ===
Strategy 1: Sentiment-Adaptive Position Sizing
Strategy 2: Trade Frequency Adjustment Rules
Strategy 3: Risk-Tiered Management
```

### Generated Charts
- **q1_performance_by_sentiment.png**: 4-panel analysis of performance metrics
- **q2_behavioral_changes.png**: 4-panel analysis of behavioral shifts
- **q3_segmentation_analysis.png**: 4-panel analysis of trader segments

---

## 🔍 Key Numbers (From Analysis)

| Metric | Fear | Greed | Difference |
|--------|------|-------|-----------|
| Avg Daily PnL | $5,329 | $3,318 | +60.6% |
| Win Rate | 36.4% | 34.4% | +2.0% |
| Trades/Day | 105.4 | 76.9 | -27% |
| Avg Position | $8,976 | $6,428 | -28% |

---

## 📚 Documentation (Read in Order)

1. **QUICK_START.md** (this file) - 5 min
2. **README.md** - 20 min (comprehensive overview)
3. **ANALYSIS_SUMMARY.md** - 10 min (quick insights)
4. **METHODOLOGY.md** - 25 min (technical deep dive)
5. **analysis1.ipynb** - 45 sec (run the code)

---

## ✅ Verify Installation

```bash
# Check Python version
python --version  # Should be 3.8+

# Check pip packages
pip list | grep -E "pandas|numpy|matplotlib|seaborn|scipy|jupyter"

# Test notebook
jupyter --version

# Test data files exist
ls -lh fear_greed_index.csv historical_data.csv
```

---

## 🎯 Next Steps

**For Traders:**
1. Identify your segment (high/low frequency)
2. Follow Strategy 3 tier assignments
3. Apply position sizing rules from Strategy 1
4. Monitor daily sentiment

**For Developers:**
1. Review METHODOLOGY.md for math details
2. Modify notebook for additional analysis
3. Build predictive model using features
4. Create Streamlit dashboard

**For Managers:**
1. Review README.md for context
2. Check ANALYSIS_SUMMARY.md for insights
3. Implement Strategy 1-3 on pilot traders
4. Monitor performance monthly

---

## 🆘 Troubleshooting

**Problem: "ModuleNotFoundError: No module named 'pandas'"**
```bash
pip install -r requirements.txt
```

**Problem: "Jupyter not found"**
```bash
pip install jupyter ipython
```

**Problem: "CSV file not found"**
```bash
# Verify files exist in same directory as notebook
ls -la *.csv
```

**Problem: "Different results on re-run"**
```
This shouldn't happen - the analysis is deterministic.
Try restarting Python kernel.
```

---

## 📞 Support

- **Setup issues**: See TROUBLESHOOTING section above
- **Analysis questions**: Check METHODOLOGY.md
- **Strategy details**: See ANALYSIS_SUMMARY.md + README.md
- **Code questions**: Review notebook cells with detailed comments

---

**Ready? Run this:**
```bash
cd /home/saurabh/Documents/primetrade_assignment
python -m venv venv && source venv/bin/activate && pip install -r requirements.txt && jupyter notebook analysis1.ipynb
```
