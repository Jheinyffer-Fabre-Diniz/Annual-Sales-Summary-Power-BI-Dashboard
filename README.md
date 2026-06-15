# Annual-Sales-Summary-Power-BI-Dashboard
An end-to-end Power BI report analyzing annual sales performance: data modeling, DAX measures with time intelligence, and an interactive two-page dashboard built to answer real business questions.
Built as a hands-on project while completing the Microsoft PL-300 (Power BI Data Analyst) certification path. Uses Microsoft's public sample sales dataset — no proprietary data.

Business question

The report was designed around one guiding question:


How have sales evolved year over year, and what is driving the result — by region, country and product category?



Every visual answers a piece of it. Nothing is decoration.


Dashboard

Page 1 — Executive view

KPI cards, annual sales trend, and a ranked breakdown by region.

Mostrar Imagem

Page 2 — Detail view

The Annual Sales Summary matrix, a choropleth map of sales by country, and a treemap by product category.

Mostrar Imagem


Data model

A star-schema model with a fact table (Sales) connected to dimensions for products, regions, salespeople and inventory, plus a dedicated date table for time intelligence.

TableRoleSalesFact — transactions, quantity, amountProductsDimension — product / categoryRegionDimension — region and countrySalespersonDimension — sales repsInventoryDimension — stock levelsCalendarioDate table (marked as date table) for YoY logicAnnual Sales SummaryCalculated table — user-defined annual summary


Key DAX measures

daxTotal de Vendas = SUM ( 'Sales'[Total Sales] )

Quantidade Total = SUM ( 'Sales'[Quantity] )

Ticket Médio = DIVIDE ( [Total de Vendas], [Quantidade Total] )

Vendas Ano Anterior =
CALCULATE ( [Total de Vendas], SAMEPERIODLASTYEAR ( 'Calendario'[Date] ) )

Crescimento YoY % =
DIVIDE ( [Total de Vendas] - [Vendas Ano Anterior], [Vendas Ano Anterior] )

Product Inventory = SUM ( 'Inventory'[StockLevel] )

The date table that powers the time intelligence:

daxCalendario =
ADDCOLUMNS (
    CALENDARAUTO (),
    "Ano", YEAR ( [Date] ),
    "Mês Núm", MONTH ( [Date] ),
    "Mês", FORMAT ( [Date], "mmm" ),
    "Trimestre", "T" & FORMAT ( [Date], "Q" )
)


Skills demonstrated


Data modeling — star schema, relationships, marked date table
DAX — aggregations, DIVIDE safe division, time intelligence (SAMEPERIODLASTYEAR), calculated tables
Report design — KPI cards, line/bar/treemap/map visuals, conditional formatting, cross-filtering, two-page executive + detail structure
Analytical storytelling — every visual maps to a defined business question



Tools

Microsoft Power BI Desktop · DAX · Power Query


How to open


Download Resumo_de_vendas_anuais.pbix
Open it in Power BI Desktop (free)
Click any year on the line chart or use the slicer to filter the whole report



Author: Jheinyffer Fabre — Data Analyst
