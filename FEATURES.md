# Dashboard Features & Pages

## Overview

The Financial Dashboard includes multiple integrated pages providing comprehensive financial analysis and reporting capabilities.

## Dashboard Pages

### 1. **Data Health Checks** (Screenshot 1)
Monitors data quality and reconciliation status with detailed validation checks:
- **Reconciliation Checks**: 17+ automated data validation checks
  - Balance sheet balances
  - P&L net income ties
  - Retained earnings movements
  - Unmapped accounts classification
  - And more...
- **Status Indicators**: Pass/Warning/Info classifications for quick visibility
- **Acknowledged Adjustments**: Track and document period adjustments
- **File Log**: Monitor data import timestamps and coverage periods

### 2. **Executive Summary** (Screenshot 2)
High-level financial performance dashboard with:
- **Key Performance Indicators**:
  - Revenue: $179.7K (month) | $1.9M (YTD)
  - Gross Profit: $81.3K with profitability metrics
  - Net Income: $13.1K with margin analysis
  - Operating Expenses breakdown by category

- **Interactive Visualizations**:
  - Revenue and Net Income trends (Last 13 Months)
  - Operating Expenses breakdown by department
  - Largest Variances analysis (This Month)
  - Budget comparison indicators
  - Advisor Notes for context and insights

### 3. **Financial Statements** (Screenshot 3)
Detailed profit & loss analysis with dual-view comparison:
- **Monthly Analysis**: Actual vs Budget comparison
- **Fiscal Year-to-Date**: YTD performance metrics
- **Line Item Detail**: 
  - Revenue breakdown
  - Cost of Goods Sold
  - Operating Expenses (by category)
  - Depreciation & Amortization
  - Other Income/Expense
  - Net Income calculations

- **Variance Analysis**:
  - Favorable/Unfavorable indicators
  - Variance percentages
  - Notes for partial budgets or adjustments
  - Largest Unfavorable Variances panel

### 4. **Balance Sheet & Liquidity** (Screenshot 4)
Comprehensive balance sheet analysis with key metrics:
- **Liquidity Metrics**:
  - Cash: $168.5K
  - Working Capital: $310.1K
  - Current Ratio: 4.38
  - Quick Ratio: 4.27
  - DSO (Days Sales Outstanding): 32 days
  - Debt-to-Equity: 0.14x

- **Balance Sheet Components**:
  - Current Assets ($401.952K)
  - Fixed Assets ($102.848K)
  - Current Liabilities ($91.851K)
  - Long-term Liabilities ($50.593K)
  - Equity ($362.356K)

- **Trend Analysis**:
  - 13-month cash flow trends
  - Cash & Accounts Receivable tracking
  - Change in Cash analysis
  - Prior month and prior year comparisons

## Data Model Features

### Context Parameters (Measure Folders)
The dashboard uses sophisticated context-based filtering:
- **Context Parameters**: AsOf MonthEnd, AsOf MonthIndex, AsOf FiscalYear, etc.
- **Measure Organization**: 50+ measures organized in logical folders
  - Base measures for core calculations
  - Context-adjusted measures for period-specific analysis
  - Variance measures for budget comparison
  - Ratio measures for liquidity and profitability

### Sample Data
- **Company**: Ridgeline Grounds & Home Co.
- **Period**: October 2026 (Fiscal YTD data available Oct 2025 - Oct 2026)
- **Data Source**: QuickBooks Online
- **Last Updated**: November 19, 2026

## Filter & Interaction Controls

- **As-Of Month Selector**: Choose analysis period
- **Compare To Selector**: Compare against Budget, Prior Year, or other periods
- **Interactive Drill-Down**: Click metrics to explore detail
- **Dynamic Calculations**: Measures adjust based on selected context
- **Status Indicators**: Color-coded pass/warning/fail indicators

## Key Benefits

✅ **Comprehensive Financial Visibility**: All key metrics in one place  
✅ **Budget vs Actual Analysis**: Variance reporting and trend analysis  
✅ **Data Quality Assurance**: Automated reconciliation checks  
✅ **Professional Design**: Clean, organized layout with strategic use of color  
✅ **Flexible Context**: Dynamic filtering for multi-period analysis  
✅ **Executive Ready**: Summary and detailed views for different audiences  

## Technical Details

- **Format**: PBIP (Power BI Project)
- **Model Type**: Import with scheduled refresh capabilities
- **Measure Count**: 50+ calculated measures
- **Tables**: Fact and dimension tables for financial data
- **Relationships**: Star schema optimized for analysis

---

**Dashboard developed for**: Financial analysis and stakeholder reporting  
**Use cases**: Monthly close processes, budget analysis, performance tracking, executive reporting
