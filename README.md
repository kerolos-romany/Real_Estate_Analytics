🏠 Property Finder Real Estate Data Analysis
End-to-end Business Intelligence solution analyzing the Egyptian real estate market using web-scraped Property Finder data, a SQL Server data warehouse, SSIS ETL pipelines, and Power BI dashboards.


📊 Project Overview
This project builds a **complete Business Intelligence pipeline** to analyze the Egyptian real estate market using real-world data.
The solution integrates multiple datasets including **property listings, agents, campaigns, leads, sales, and customer reviews** into a centralized **data warehouse**, enabling advanced analytics and business insights through **SQL and Power BI dashboards**.
The system supports decision-making for real estate companies by evaluating:
- Agent performance
- Lead conversion efficiency
- Marketing campaign ROI
- Property market trends
- Customer satisfaction


🏗️ Project Architecture
The project follows a modern **data engineering workflow**:
Data Sources
↓
Web Scraping (Python)
↓
Data Cleaning & Preparation
↓
Data Modeling (Galaxy Schema)
↓
Data Warehouse (SQL Server)
↓
ETL Pipelines (SSIS)
↓
SQL Analytics (Oracle SQL)
↓
Power BI Dashboards


🗂️ Data Sources
| Property Finder | Real estate listings (Web Scraped) |
| Kaggle | Marketing campaigns & reviews datasets |
| Fastbase | Real estate agents dataset |

Data Volume
- **99,000+ property listings**
- **38,000 marketing campaigns**
- **49,000 customer reviews**
- **3,600 agents**

 
# 🧠 Data Model
The project uses a **Galaxy Schema (Fact Constellation Model)** to analyze multiple business processes.

<img width="2925" height="1625" alt="image" src="https://github.com/user-attachments/assets/e6cb64b8-7f3d-4d10-bcba-9a8a24231ace" />

Fact Tables
- Fact Sales
- Fact Leads

Dimension Tables
- Dim Agents
- Dim Listings
- Dim Leads
- Dim Campaigns
- Dim Reviews
- Dim Date

This structure enables **cross-functional analytics across sales, marketing, and customer data.**


🔍 Key Business Questions
The project answers several real estate business questions:
- What marketing campaigns generate the highest ROI?
- Which agents achieve the highest conversion rates?
- Which cities generate the highest revenue?
- What property types drive the most sales?
- How effective are marketing channels in generating leads?
- What factors influence customer satisfaction?


📈 Dashboard Insights
The Power BI dashboard provides insights into:
### Market Performance
- Listings distribution by city
- Property type performance
- Sales trends over time

### Agent Performance
- Conversion rates
- Revenue generation
- Commission analysis

### Marketing Analytics
- Campaign ROI
- Lead source effectiveness
- Cost per lead

### Customer Insights
- Review sentiment
- Repeat customers
- Conversion funnel


🛠️ Technologies Used
| Data Collection | Python (Web Scraping) |
| Data Cleaning | Excel |
| Data Modeling | Draw.io |
| Data Warehouse | SQL Server |
| ETL | SSIS (Visual Studio) |
| BI Queries | Oracle SQL / PL-SQL |
| Visualization | Power BI |
| Documentation | GitHub |


💡 Key Insights
- Cairo and Giza dominate real estate market activity
- Apartments and villas generate the majority of revenue
- Experienced agents show significantly higher conversion rates
- High-performing marketing campaigns deliver strong ROI
- Seasonal trends influence sales performance

# 👥 Team
- **Kerolos Romany**
- Rahma Yasser
- Ereny Naeem
- Ahmed Saad

Supervisor: **Eng. Tasneem Atta**


📷 Dashboard Preview

<img width="2340" height="1389" alt="image" src="https://github.com/user-attachments/assets/1b68468f-3171-4be0-96d8-e8f92f33dcc9" />

<img width="2325" height="1393" alt="image" src="https://github.com/user-attachments/assets/a8cd68f3-0f37-40c6-a584-d2491876d260" />

<img width="2300" height="1394" alt="image" src="https://github.com/user-attachments/assets/55e0622e-d4b2-41e1-9365-3ca2f832e560" />

<img width="2312" height="1393" alt="image" src="https://github.com/user-attachments/assets/05c22638-d7cd-42ef-8850-70b676c1cd9f" />

<img width="2312" height="1394" alt="image" src="https://github.com/user-attachments/assets/8afe9e70-ac2f-485e-ad7f-e307d2d7498f" />

<img width="2374" height="1393" alt="image" src="https://github.com/user-attachments/assets/2e6a1f36-5b3d-4e10-a8e5-21ceaaf4600e" />

<img width="2262" height="1394" alt="image" src="https://github.com/user-attachments/assets/88d0d21c-e90e-4325-b58d-a99bb1afc728" />

<img width="2324" height="1393" alt="image" src="https://github.com/user-attachments/assets/b6a38d84-ec21-436b-851f-2b12398acbc5" />

<img width="2238" height="1393" alt="image" src="https://github.com/user-attachments/assets/528083d9-cedc-447b-a12f-bc102b13c813" />

<img width="2388" height="1393" alt="image" src="https://github.com/user-attachments/assets/44483e57-86ad-4a1f-bfe2-d11e3c7f3788" />

<img width="2300" height="1393" alt="image" src="https://github.com/user-attachments/assets/bf5e7558-a784-43c2-97ac-fcc461b2a260" />

<img width="2332" height="1394" alt="image" src="https://github.com/user-attachments/assets/75207443-588d-4696-98f6-178ddd740c99" />

<img width="2362" height="1393" alt="image" src="https://github.com/user-attachments/assets/03e56897-5baa-4920-a13c-0299a74e38c7" />

<img width="2300" height="1393" alt="image" src="https://github.com/user-attachments/assets/975b8886-3b3b-46b3-abe7-9d442e08183a" />

<img width="2276" height="1393" alt="image" src="https://github.com/user-attachments/assets/7f9dc0da-ccdb-4c96-8197-c91a93472370" />

<img width="2350" height="1393" alt="image" src="https://github.com/user-attachments/assets/71f80003-621f-4164-b8b8-a222175426a0" />

<img width="2375" height="1393" alt="image" src="https://github.com/user-attachments/assets/9e1bded5-f31f-47eb-afed-a1cbe7d1c56a" />

<img width="2388" height="1393" alt="image" src="https://github.com/user-attachments/assets/8513cb98-e8fc-46b4-8f03-52c783bce54e" />


🚀 Future Improvements
- Automate data pipelines with Airflow
- Deploy dashboards to Power BI Service
- Add machine learning models for price prediction
- Build real-time data pipelines


📜 License
This project is for **educational and portfolio purposes**.
