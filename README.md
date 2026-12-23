<div align="center">

# Aman Pharmacies - FY2025 Sales, Inventory & Supply Chain Report

### EGP 6.92M of sales at a 29.3% margin, and 95.1% of branch-months still ran out of at least one item.

**An eight-page Power BI-style report for a ten-branch pharmacy chain: sales and margin, branch performance, products and categories, inventory and stockouts, suppliers and purchasing, customers and channels, and returns and quality, January to December 2025.**

</div>

<p align="center">
  <img src="assets/01-overview.png" alt="Overview page with net sales, gross margin, units sold, days out of stock, late orders and return rate cards, a monthly sales trend, category share and the top five branches" width="92%" />
</p>

<p align="center">
  <a href="https://momahmoud02.github.io/aman-pharmacies-report-2025/"><strong>▶ Open the live report</strong></a><br />
  <sub>Runs in the browser, no install. Built on a synthetic dataset, as noted below.</sub>
</p>

---

## About the project

I built this as a portfolio case study for pharmacy retail. A pharmacy sells, stocks, buys and takes returns at the same time, and in most companies each of those lives in its own report. The sales page says the month was fine, the inventory page says the shelves were empty, and nobody can tell whether the sales that did not happen were demand or availability. I wanted one model where sales, stock, purchasing and returns all come from the same numbers, so "why did we not sell more" has one answer instead of four.

The headline is easy: EGP 6.92M of net sales at a 29.3% gross margin. The interesting part sits under it. 95.1% of the 7,800 branch-month records carried at least one day out of stock, 1,159 items sat below their reorder point, and a quarter of purchase orders arrived late. On this dataset availability, not demand, is what holds the chain back.

> **Data note:** every figure comes from a **synthetic dataset** I generated for this case study: 22,000 sales lines, 7,800 monthly inventory records, 2,500 purchase orders and 900 returns across ten branches, 400 products, 30 suppliers and 3,500 customers. They are not the reported results of any real pharmacy chain.

## The problem

A single sales number hides the thing that costs money. Revenue can grow while shelves empty out, and a stockout never shows up in the sales report as a lost sale: it simply is not there. I wanted a model that keeps sales, availability and purchasing apart and still lets you move between them, so a branch with a 29.7% margin and 8,013 stockout days can be read in one place.

## How I solved it

1. **Excel.** I started from the source workbook (sales, monthly inventory, purchase orders, returns and the branch, product, customer, supplier and date tables) and checked row counts, keys and totals before building anything: 10 branches, 400 products, 30 suppliers, 3,500 customers, 12 months.
2. **Star Schema.** One fact table per process (sales, inventory, purchase orders, returns) sharing the same dimensions for date, branch, product, supplier, customer and channel, so a filter means the same thing on every page.
3. **DAX-style measures.** Net sales, gross profit and margin, average basket, units, days out of stock, share of records below the reorder point, on-time delivery, return rate and refund value, each defined once and reused across pages.
4. **Report.** Eight pages in the Power BI look: four global filters (branch, category, channel, month) plus page-level filters, hover detail on every chart, and a light and a dark theme.

## What the report shows

| Page | Question it answers |
| :--- | :--- |
| **Overview** | How did 2025 land, and where does the chain lose money first? |
| **Executive summary** | The eight analysis questions in one place, each with the number that answers it. |
| **Branch performance** (Q1) | Which branches contribute the most to net sales and gross profit? |
| **Products & categories** (Q2, Q3) | Which categories grow and which slip, and does discounting buy volume or cost margin? |
| **Inventory & stockouts** (Q4, Q6) | Which items drop below the reorder point, and where do stockouts cluster by branch, month and category? |
| **Suppliers & purchasing** (Q5) | Which suppliers take longest to deliver and miss their dates most often? |
| **Customers & channels** (Q7) | Which customer segments and channels contribute the most to sales? |
| **Returns & quality** (Q8) | What drives returns, and which categories are hit hardest? |

## Key numbers (FY2025, synthetic data)

| Metric | Value |
| :--- | :--- |
| Net sales | EGP 6.92M across 22,000 sales lines |
| Gross profit and margin | EGP 2.03M at 29.3% |
| Units sold | 39,266, average basket EGP 314.57 |
| Days out of stock | 77,102, and 95.1% of 7,800 branch-month records carry at least one |
| Items below the reorder point | 1,159 items, 14.9% of records |
| Late purchase orders | 25.0% of 2,500 orders |
| Return rate | 3.04% of units, EGP 144K refunded |
| Top branch | Haram Main, EGP 726K, 10.5% of sales |
| Margin across branches | 29.0% to 29.7%, so no single branch is the profit engine |
| Largest category | First Aid, 16.4% of sales |

## What I learned

A stockout is a reporting problem before it is an operations problem. The 120 branch-month cells run between 508 and 744 days out of stock every single month, the heaviest month is only 5.2% above the calmest, and 55.2% of stock records sit over the reorder point at the same time. That pattern points at the reorder rules rather than at a bad month, and it is the kind of thing a sales-only report never shows. The figures describe what changed; they do not prove why, so I kept causes out of the conclusions.

## Pages

| Overview | Branch performance |
| :---: | :---: |
| ![Overview](assets/01-overview.png) | ![Branch performance](assets/03-branch-performance.png) |

| Inventory & stockouts |
| :---: |
| ![Inventory and stockouts](assets/05-inventory-stockouts.png) |

## Repository contents

| File / folder | Purpose |
| :--- | :--- |
| [`index.html`](index.html) | The interactive report, a single self-contained page. |
| [`assets/`](assets/) | Page screenshots at 1920 x 1080. |
| `README.md` | This file. |

---

## الملخص بالعربي

تقرير داشبورد بشكل Power BI لسلسلة صيدليات بـ١٠ فروع، على داتا **صناعية** أنا عاملها للمشروع، من يناير لديسمبر ٢٠٢٥.

- **٨ صفحات:** نظرة عامة، ملخص تنفيذي، أداء الفروع، المنتجات والأقسام، المخزون ونفاد الأصناف، الموردين والمشتريات، العملاء والقنوات، المرتجعات والجودة.
- **أهم الأرقام:** صافي مبيعات 6.92 مليون جنيه بهامش 29.3%، و39,266 وحدة، ومتوسط سلة 314.57 جنيه.
- **الملاحظة الأهم:** 95.1% من الـ7,800 سجل (فرع × شهر) فيها يوم نفاد واحد على الأقل، و1,159 صنف تحت نقطة إعادة الطلب، و25% من أوامر الشراء وصلت متأخرة. يعني اللي مأثر على السلسلة هو الإتاحة مش الطلب.
- **اللي اتعلمته:** الأرقام بتوصف اللي اتغير في الداتا، مش بتثبت سببه، فمحطتش استنتاجات عن الأسباب.
