day 3

Revenue and delivery analysis uses delivered orders only. Filter with orders[orders["order_status"] == "delivered"]. Say why: undelivered orders have no delivery date and may never bring in revenue.
Products with no category are kept but labelled "unknown", not dropped, because they still earn revenue. Fill them with products["product_category_name"].fillna("unknown").
Repeat customers use customer_unique_id, not customer_id.
Multiple reviews per order: write what you'll do (for example, keep the most recent review per order).