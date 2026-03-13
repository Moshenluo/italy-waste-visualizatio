# Italy Waste Management Fee - Data Visualization Analysis
# 意大利垃圾管理费用数据可视化分析

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-1.5+-green.svg)](https://pandas.pydata.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📖 Project Overview / 项目概述

This project performs comprehensive exploratory data analysis and visualization on Italy municipal waste management fee data at the commune/municipality level.

本项目对意大利市镇（Commune/Municipality）级别的垃圾管理费用数据进行全面的探索性数据分析和可视化。

---

## 🎯 Research Objectives / 研究目标

| Objective / 目标 | Description / 描述 |
|----------------|-------------------|
| **Cost Analysis** | Explore relationship between waste management costs and various factors |
| **PAYT Policy Impact** | Analyze impact of Pay-As-You-Throw policy on costs |
| **Regional Comparison** | Compare differences across North, Center, and South regions |
| **Key Factors** | Identify key factors affecting waste management costs |

---

## 📊 Dataset / 数据集

| Attribute / 属性 | Value / 值 |
|----------------|-------------|
| **Records / 记录数** | 4,341 municipalities |
| **Variables / 变量数** | 39 features |
| **Data Type / 数据类型** | CSV |
| **File Size / 文件大小** | ~1.9 MB |
| **Geographic Coverage** | Italy (North, Center, South) |

### Variable Categories / 变量类别

| Category / 类别 | Variables / 变量 |
|---------------|-----------------|
| **Geographic** | Region, altitude, island, coastal |
| **Demographic** | Population, density, urbanization |
| **Economic** | GDP per capita, income, municipal revenue |
| **Waste Management** | Waste composition, recycling rate, disposal methods |
| **Policy** | PAYT adoption status |

---

## 🛠️ Technologies Used / 使用的技术

| Technology / 技术 | Purpose / 用途 | Version / 版本 |
|-----------------|---------------|--------------|
| **Python** | Programming language | 3.8+ |
| **Pandas** | Data manipulation | 1.5+ |
| **NumPy** | Numerical computing | 1.20+ |
| **Matplotlib** | Basic plotting | 3.5+ |
| **Seaborn** | Statistical visualization | 0.11+ |
| **SciPy** | Statistical analysis | 1.8+ |
| **Scikit-learn** | Machine learning (optional) | 1.0+ |

---

## 📁 Project Structure / 项目结构

```
italy-waste-visualization/
├── 📓 visualization.ipynb           # Main analysis notebook
├── 📄 visualization_报告.md         # Analysis report (Chinese)
├── 📊 public_data_waste_fee.csv     # Dataset
├── 📄 变量 Label.docx               # Variable labels documentation
├── 📄 README.md                     # This file
└── 📄 requirements.txt              # Python dependencies
```

---

## 🚀 Quick Start / 快速开始

### 1. Clone Repository / 克隆仓库

```bash
git clone https://github.com/Moshenluo/italy-waste-visualization.git
cd italy-waste-visualization
```

### 2. Create Virtual Environment / 创建虚拟环境

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies / 安装依赖

```bash
pip install -r requirements.txt
```

### 4. Run Analysis / 运行分析

**Option A: Jupyter Notebook (Recommended)**
```bash
jupyter notebook visualization.ipynb
```

**Option B: View Report**
```bash
# View markdown report
cat visualization_报告.md
```

---

## 📊 Analysis Components / 分析部分

### 1. Data Loading & Overview / 数据加载与概览
- Load dataset
- Display data shape and structure
- Variable types and basic information

### 2. Descriptive Statistics / 描述性统计
- Summary statistics for numerical variables
- Frequency distributions for categorical variables
- Missing value analysis

### 3. Geographic Analysis / 地理分析
- Regional distribution (North vs Center vs South)
- Coastal vs inland comparison
- Island municipalities analysis

### 4. Economic Analysis / 经济分析
- GDP per capita distribution
- Income levels by region
- Municipal revenue analysis

### 5. Waste Management Analysis / 垃圾管理分析
- Waste composition breakdown
- Recycling rates
- Disposal methods distribution

### 6. PAYT Policy Analysis / PAYT 政策分析
- PAYT adoption rates
- Cost comparison: PAYT vs non-PAYT
- Regional differences in PAYT implementation

### 7. Correlation Analysis / 相关性分析
- Correlation matrix
- Key factor identification
- Relationship visualization

### 8. Regional Comparisons / 区域比较
- North vs Center vs South
- Statistical significance testing
- Policy implications

---

## 📈 Key Visualizations / 主要可视化

| Visualization / 图表 | Description / 描述 |
|---------------------|------------------|
| **Regional Distribution Map** | Geographic distribution of municipalities |
| **Cost Distribution Histogram** | Waste management cost distribution |
| **PAYT Impact Box Plot** | Cost comparison with/without PAYT |
| **Correlation Heatmap** | Variable correlations |
| **Recycling Rate by Region** | Regional recycling performance |
| **Waste Composition Pie Chart** | Waste type breakdown |

---

## 🔍 Key Findings / 主要发现

### Regional Differences / 区域差异
- **North Italy**: Higher costs, better recycling rates
- **Center Italy**: Moderate costs, variable performance
- **South Italy**: Lower costs, lower recycling rates

### PAYT Impact / PAYT 政策影响
- PAYT municipalities show different cost structures
- Potential for cost optimization
- Regional variation in policy effectiveness

### Economic Factors / 经济因素
- GDP per capita correlates with waste management costs
- Urban areas face different challenges than rural areas

---

## 📝 Usage Instructions / 使用说明

### Run Complete Analysis / 运行完整分析

1. Open `visualization.ipynb` in Jupyter Notebook or JupyterLab
2. Ensure data file `public_data_waste_fee.csv` is in the same directory
3. Run all cells sequentially
4. All visualizations will display inline

### View Report / 查看报告

Open `visualization_报告.md` for detailed analysis report in Chinese.

---

## ⚠️ Notes / 注意事项

- Dataset contains 4,341 Italian municipalities
- All variable labels are in Chinese (see `变量 Label.docx`)
- Analysis focuses on exploratory data analysis and visualization
- Machine learning components are imported but not used in current analysis

---

## 📄 License / 许可证

This project is licensed under the MIT License.

本项目采用 MIT 许可证。

---

## 👤 Author / 作者

**Course:** Data Analysis / Visualization Course
**Project Type:** Academic Project
**Date:** 2025-11

---

## 📧 Contact / 联系方式

**GitHub:** https://github.com/Moshenluo
**Repository:** https://github.com/Moshenluo/italy-waste-visualization

---

**⭐ If you find this analysis helpful, please give it a star!**

**⭐ 如果觉得这个分析有帮助，请给一个 Star！**

---

*Last updated: 2026-03-13*
*最后更新：2026-03-13*
