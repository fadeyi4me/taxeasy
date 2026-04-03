# services/inventory-service/

Stock and product catalogue management.

Responsibilities:
- Product/SKU catalogue with cost price and selling price
- Stock level tracking (increase on purchase, decrease on sale)
- Low-stock alerts (emits events consumed by `notification-service`)
- Cost of Goods Sold (COGS) calculation used by `profit-engine`
- Supports FIFO and weighted-average inventory valuation methods
