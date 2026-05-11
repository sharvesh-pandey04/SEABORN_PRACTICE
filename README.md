# 📊 Seaborn Data Visualization Mastery

This repository is dedicated to my journey of learning and practicing **Seaborn**, a Python data visualization library based on matplotlib. It provides a high-level interface for drawing attractive and informative statistical graphics.

## 🛠️ Environment Setup

To recreate these plots, ensure you have the following libraries installed:

```bash
pip install seaborn matplotlib pandas
import seaborn as sns
import matplotlib.pyplot as plt

# My standard configuration
sns.set_theme(style="darkgrid", palette="muted", context="notebook")
Visualizations Catalog
1. Relational Plots (Finding Patterns)
Scatter Plot: sns.scatterplot() - Visualizing the relationship between two numbers.
Line Plot: sns.lineplot() - Tracking changes over time.
2. Distribution Plots (Understanding Spread)
Histograms: sns.histplot() - Viewing the frequency of data.
KDE Plots: sns.kdeplot() - Smoothing the distribution for a "density" view.
3. Categorical Plots (Comparing Groups)
Bar Plots: sns.barplot() - Comparing averages across categories.
Box Plots: sns.boxplot() - Detecting outliers and showing quartiles (25th, 50th, 75th).
Violin Plots: sns.violinplot() - A combination of box plots and density plots.
4. Matrix Plots (The "Big Picture")
Heatmaps: sns.heatmap() - Displaying correlation matrices. Useful for feature selection in Machine Learning.
📂 Datasets Used
I primarily practice using Seaborn's built-in datasets to keep the focus on visualization logic:
tips: Restaurant tipping data (Regression/Categorical)
iris: Flower measurements (Classification)
penguins: Species and island data (Distribution)
💡 Key Learnings
The hue parameter: Adding a third dimension to 2D plots through color.
The col & row parameters: Creating "Facet Grids" to split one plot into multiple subplots based on a category.
Color Palettes: Experimenting with magma, viridis, and coolwarm.
