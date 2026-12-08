# Shebayan Retail · ERP / POS case study

A cashier sells the last unit at one counter while a colleague is billing at another. Which bill gets the stock? Shebayan Retail makes the decision inside a database transaction. A successful sale records the receipt, payment, inventory movement and balanced journal together.

[Try the live demo](https://pos.shebayantechnology.com/) · [Interactive gallery](https://thisrobiul.github.io/shebayan-erp-pos-case-study/) · [Screen index](docs/SCREEN_INDEX.md) · [বাংলায় পড়ুন](docs/CASE_STUDY_BN.md)

![Shebayan Retail point of sale with its product catalog and current bill](screens/desktop-pos.jpg)

## Project

| | |
|---|---|
| Product | Browser-based retail management and point of sale for Bangladeshi shops |
| Product owner | Robiul Islam, Shebayan technology |
| Audience | Shop owners, cashiers, branch managers and accountants |
| Implementation | Python WSGI, SQLite, HTML, CSS and JavaScript |
| Delivery | Customer demonstration with isolated sample workspaces and BDT accounting |
| Evidence | Six real interface captures from desktop and mobile regression tests |

## The problem

A shop can take part of a payment today and collect the rest later. A customer may return an item after checkout. A second branch may receive goods from the first. Keeping a separate spreadsheet for each task makes it difficult to explain where an outstanding balance or stock count came from.

## Follow one sale

1. Open the demo as **Admin**, choose **বিক্রয়**, and search for SKU **RC-101**. Press Enter to add a unit of rice priced at ৳74.
2. Select a customer to record a partial payment, or use the walk-in customer to record a fully paid sale.
3. Open the receipt. The sale reduces stock by one. The paid portion appears in the tender account and the unpaid portion in receivables.
4. Use the receipt to collect the balance or return an item. A saleable return restores stock. A damaged return follows a separate accounting path.
5. Open **রিপোর্ট** to inspect net merchandise sales, gross margin and collections for the selected branch and dates.

## Explore the product

| Surface | What to look for |
|---|---|
| Product entrance | Start a new session as admin, manager, cashier or accountant |
| Branch dashboard | Daily sales, cash and receivables where permitted, seven-day trend, recent documents |
| Sales counter | Product photos, keyboard or barcode lookup, quantity controls, receipt printing and PDF via browser print |
| Stock and purchasing | Separate purchase orders and goods receipts, branch stock, transfers and stock movements |
| Accounts and reports | Balanced journals, invoice-level settlement, gross margin and product ranking |
| Mobile workspace | Role-aware module picker, touch controls and labeled record cards |

![Branch dashboard with a sales chart and inventory watchlist](screens/desktop-overview.jpg)

<p><img src="screens/mobile-overview.jpg" width="235" alt="Mobile branch dashboard"> <img src="screens/mobile-pos.jpg" width="235" alt="Mobile cashier catalog"></p>

## Engineering decisions and evidence

| Decision | Behaviour exercised |
|---|---|
| Integer paisa and moving weighted-average inventory cost | Sales and linked returns reconcile revenue, cost and stock without floating-point money calculations |
| One posting transaction and request key | A repeated request returns its original result. Conflicting reuse is rejected. A rejected posting rolls back |
| Serialize stock writes | Two cashiers competing for limited stock cannot both sell the same units |
| Check workspace and branch on the server | A demo cashier cannot open an unassigned branch or another visitor’s workspace |
| Derive reports from postings | Totals reflect sales, returns and settlements in the selected Dhaka business dates |

## Delivery and scope

The demo runs on its own HTTPS subdomain. Regression checks cover ten posting/report scenarios and browser flows at 1440 × 940 and 390 × 844. The gallery uses sample records from those tests. The product is available for customer demonstrations. Permanent merchant accounts, cashier shifts and backup restoration acceptance remain commercial-release milestones.

This showcase contains product documentation, screenshots and the gallery presentation. Shebayan technology maintains the application source in its private engineering repository.

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam on GitHub](https://github.com/ThisRobiul)

## Engineering case study

[Technical design, workflows, API contracts and acceptance scenarios](engineering-study/README.md) · [Public portfolio page](https://thisrobiul.github.io/shebayantechnology-software-portfolio/studies/shebayan-erp-pos-case-study/)
