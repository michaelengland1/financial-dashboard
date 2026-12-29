# Financial Dashboard

A comprehensive Power BI financial analytics dashboard built with PBIP (Power BI Project) format.

## Overview

This dashboard provides detailed financial analysis and performance metrics, designed for portfolio demonstration and practical business analytics applications.

## Project Structure

```
Financial Dashboard/
├── Financial_Dashboard_PBIP.pbip/     # PBIP project configuration file
├── Financial_Dashboard_PBIP.Report/   # Power BI report definition
├── README.md                           # This file
├── .gitignore                          # Git ignore rules
└── docs/                               # Documentation (optional)
```

## Features

- **Financial Performance Tracking**: Monitor key financial metrics and KPIs
- **Data Analysis**: Interactive visualizations for financial data exploration
- **Dashboard Organization**: Structured measure folders and report pages
- **Context-Based Filtering**: Advanced filtering using context parameters

### Dashboard Pages
1. **Data Health Checks** - Automated reconciliation and data quality validation
2. **Executive Summary** - KPI dashboard with trend analysis and variances
3. **Financial Statements** - Detailed P&L with budget comparison
4. **Balance Sheet & Liquidity** - Balance sheet detail and financial ratios

📸 **See the [Dashboard Screenshots](./docs/SCREENSHOTS.md) for a visual tour!**

## Requirements

- **Power BI Desktop** (Latest version recommended)
- **Power BI Service** (Optional, for cloud publishing)

## Getting Started

### Opening the Dashboard

1. Clone or download this repository
2. Open Power BI Desktop
3. Open the `Financial_Dashboard_PBIP.pbip` file
4. The dashboard will load with all reports and visualizations

### Connecting Data

The dashboard is configured to connect to your data sources. Update the connection strings as needed:

1. In Power BI Desktop, go to **Transform Data** → **Data Source Settings**
2. Update your data source connections
3. Apply changes and refresh the data

## Usage

- Use interactive filters to explore financial data by time period, department, or other dimensions
- Export reports for stakeholder presentations
- Publish to Power BI Service for cloud-based access and collaboration

## Customization

To modify this dashboard:

1. Open the PBIP project in Power BI Desktop
2. Edit reports, measures, and visualizations as needed
3. Save your changes
4. Commit to Git for version control

### Adding New Measures

Measures are organized in folders by category. When adding new measures:

1. Right-click the **Measures** folder in the Model panel
2. Create a new measure and assign it to the appropriate folder
3. Follow the existing naming conventions and DAX patterns

## Documentation

For detailed information about the dashboard:
- **[FEATURES.md](./FEATURES.md)** - Comprehensive feature overview and technical details
- **[docs/SCREENSHOTS.md](./docs/SCREENSHOTS.md)** - Visual tour with dashboard screenshots
- **[England_Analytics_Dashboard_Setup_Guide.pdf](./docs/)** - Setup and configuration (if included)

## License

[Specify your license - e.g., MIT, Apache 2.0, Proprietary]

## Author

Michael England
- GitHub: [@michaelengland1](https://github.com/michaelengland1)
- Portfolio: [England Analytics](https://englandanalytics.com)

## Support

For questions or issues, please open an issue on GitHub or contact the maintainer.

---

**Last Updated**: December 2026
