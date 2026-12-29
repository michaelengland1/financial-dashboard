# Quick Start Guide

Get up and running with the Financial Dashboard in minutes.

## Prerequisites

- **Power BI Desktop** (Latest version recommended)
  - Download from [powerbi.microsoft.com](https://powerbi.microsoft.com/desktop/)
- **Git** (for cloning the repository)
  - Download from [git-scm.com](https://git-scm.com/)

## Getting Started

### Step 1: Clone the Repository

```bash
git clone https://github.com/michaelengland1/financial-dashboard.git
cd financial-dashboard
```

### Step 2: Open in Power BI Desktop

1. Open **Power BI Desktop**
2. Click **File** → **Open**
3. Navigate to the cloned folder
4. Select `Financial_Dashboard_PBIP.pbip`
5. Click **Open**

The dashboard will load with all pages and visualizations ready to explore.

### Step 3: Explore the Dashboard

Navigate through the four main pages:

#### 📊 Page 1: Data Health Checks
- Review reconciliation status
- Check data quality indicators
- Validate account mappings

#### 📈 Page 2: Executive Summary
- Review key KPIs
- Analyze trends over 13 months
- Identify largest variances

#### 💰 Page 3: Financial Statements
- Compare actual vs budget
- Review monthly and YTD results
- Analyze P&L details by line item

#### 🏦 Page 4: Balance Sheet & Liquidity
- Monitor cash position
- Review key ratios (Current Ratio, Quick Ratio, DSO, etc.)
- Track balance sheet trends

## Connecting Your Own Data

### Update Data Sources

1. Click **Transform Data** (or **Edit Queries** in older versions)
2. Go to **Data Source Settings**
3. Update connection strings for your data sources:
   - QuickBooks Online
   - Excel files
   - Other accounting systems

### Refresh Data

```
Click Refresh in the Home ribbon
or
Press Ctrl + Shift + R
```

## Customization

### Adding New Measures

1. In the **Model** pane (right side), navigate to your table
2. Right-click and select **New Measure**
3. Enter your DAX formula
4. Assign to an appropriate measure folder

**Naming Convention:**
- Use camelCase for measure names
- Prefix with the category (e.g., `fin_NetRevenue`, `liq_CurrentRatio`)

### Modifying Visuals

1. Click on any visual to select it
2. Use the **Visualizations** pane to change:
   - Chart type
   - Fields and aggregations
   - Formatting and colors

### Creating New Pages

1. Right-click on the page tabs at the bottom
2. Select **New Page**
3. Add visuals by dragging fields from the data model

## Publishing to Power BI Service

1. Click **Publish** (Home ribbon)
2. Select your Power BI workspace
3. Click **Select**
4. The dashboard is now available in Power BI Service
5. Set up scheduled refresh for automatic data updates

## Troubleshooting

### "File not found" error
- Ensure all data sources are accessible
- Check file paths in connection settings
- Verify credentials if connecting to cloud services

### Measures showing blanks
- Confirm all dimension tables are properly related
- Check DAX formula syntax
- Verify data exists for selected periods

### Slow performance
- Reduce data volume by adding filters
- Archive older periods
- Consider creating aggregation tables for large datasets
- Split dashboard into multiple focused reports

## File Structure

```
financial-dashboard/
├── Financial_Dashboard_PBIP.pbip/        # Main PBIP project file
├── Financial_Dashboard_PBIP.Report/      # Report definition
├── README.md                              # Main documentation
├── FEATURES.md                            # Detailed feature list
├── QUICKSTART.md                          # This file
├── docs/
│   ├── SCREENSHOTS.md                    # Visual tour
│   └── screenshots/                      # Dashboard screenshots
└── .gitignore                            # Git ignore rules
```

## Resources

- **Power BI Documentation**: [learn.microsoft.com/power-bi](https://learn.microsoft.com/power-bi)
- **DAX Function Reference**: [dax.guide](https://dax.guide)
- **Power BI Community**: [community.powerbi.com](https://community.powerbi.com)

## Support

- For questions about the dashboard, open an issue on GitHub
- For Power BI help, visit the Power BI Community forums
- Check the [FEATURES.md](./FEATURES.md) for detailed documentation

## Next Steps

1. ✅ Explore the existing dashboard pages
2. ✅ Connect to your own data sources
3. ✅ Customize visuals to match your branding
4. ✅ Add new measures and pages as needed
5. ✅ Publish to Power BI Service for sharing

---

**Happy analyzing! 📊**

For more details, see [FEATURES.md](./FEATURES.md) or [docs/SCREENSHOTS.md](./docs/SCREENSHOTS.md)
