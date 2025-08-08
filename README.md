# AI-Smart-SupplyChainManagement

AI-Smart-SCM is a Streamlit app that helps forecast product demand and manage inventory using Facebook Prophet. It predicts sales for the next 7 days and tells you if your stock is enough or if you need to restock.

---

## Features

- Choose a product to see its demand forecast
- Visual 7-day sales forecast chart
- Current inventory status for the product
- Alerts if inventory is insufficient for forecasted demand

---

## How to Use

Run the app and select a product from the dropdown. The app shows the forecasted demand and your current inventory, helping you decide when to restock.

---

## Data Files

Place these CSV files in the `Data/` folder:

- `inventory_data.csv` — current stock levels
- `product_catalog.csv` — product details
- `sales_data.csv` — historical sales

---

## Requirements

- Python packages: streamlit, pandas, matplotlib, prophet

See `requirements.txt` for exact versions.

---

## License

MIT License

---

**Happy forecasting!** 🚀
