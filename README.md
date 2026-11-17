# Crypto-Analytics-Pipeline
Real-Time Crypto Market Analytics Pipeline using Azure and Power BI

# Real-Time Crypto Market Analytics Pipeline

## Project Objective
To collect cryptocurrency market data, process it using Azure services, store curated data in Azure SQL Database, and visualize market insights through Power BI.

## Architecture
CoinGecko API
→ Azure Function (Timer)
→ Azure Blob Storage (Raw JSON)
→ Azure Data Factory
→ Azure SQL Database
→ Power BI Dashboard

Additional Components:
- n8n: Alerting Layer
- Azure ML: Optional Anomaly Detection

## Initial Configuration
- Initial polling interval: 10 minutes
- API provider: CoinGecko Demo API
- Repository: crypto-analytics-pipeline

## Planned Analytics
- Cryptocurrency price trends
- Market capitalization
- Trading volume
- Price changes
-
