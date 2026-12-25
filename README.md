# Personal Finance Tools
个人财务规划小工具集

Two small, zero-dependency personal finance calculators that run entirely in the browser. Each tool is a single HTML file with inline CSS and JavaScript: no build step, no backend, no external libraries, and no data sent to a server.

两个零依赖的单文件 HTML 个人财务计算工具，全部在浏览器本地运行，不需要构建、后端或外部库，数据不会上传到服务器。

## Live Demo

| Page | URL |
| --- | --- |
| Hub | https://superbigw.github.io/personal-finance-tools/ |
| Personal FIRE Financial Planner (个人FIRE财务规划工具) | https://superbigw.github.io/personal-finance-tools/personal-fire-financial-planner/ |
| Mortgage & Prepayment Calculator (房贷与提前还款计算器) | https://superbigw.github.io/personal-finance-tools/mortgage-and-prepayment-calculator/ |

The interface is in Chinese, with currency units shown next to every money field (元 for RMB, 美元 for USD).

## Screenshots

Both screenshots below use example data only, not anyone's real finances.

以下截图均为示例数据，不代表任何真实财务信息。

### Personal FIRE Financial Planner

![Personal FIRE Financial Planner](./docs/fire-planner-demo.png)

### Mortgage & Prepayment Calculator

![Mortgage & Prepayment Calculator](./docs/mortgage-calculator-demo.png)

## Tools

### Personal FIRE Financial Planner

Plans the path to financial independence (FIRE) across RMB and USD holdings.

- **Multi-currency asset tracking**: RMB and USD assets are tracked separately, each with its own annual return, and combined through an adjustable USD/RMB exchange rate.
- **Inflation-adjusted expenses and FIRE targets**: annual living expenses and each retirement spending level (and its FIRE Number) grow with the expected inflation rate, compounded year by year.
- **Irregular lump-sum incomes**: add one or more one-off incomes, each with its own date and amount. Each income starts earning the RMB annual return from the date it is received, prorated by days to the end of that year.
- **Market drawdown stress tests**: see how a market decline affects the plan.
- **Spending-level comparison and yearly detail**: compare time-to-FIRE across retirement spending levels, and review end-of-year assets and net cash flow year by year.
- **Resilient default persistence**: saved defaults can live in the browser (localStorage), in the URL, or embedded inside a downloaded copy of the HTML file. When more than one copy exists, the most recently saved one is used.

### Mortgage & Prepayment Calculator

Works out the current state of a mortgage and what remains after one or more prepayments.

- **Month-by-month simulation** for both repayment methods: equal principal and interest (等额本息) and equal principal (等额本金).
- **Current loan status**: remaining principal, remaining interest, total remaining repayment, and current monthly payment.
- **Multiple irregular prepayments**: several prepayments within the same year or spread across years, entered as "year N, month M from now" or as calendar months.
- **Two prepayment modes**: shorten the term while keeping the monthly payment roughly the same, or reduce the monthly payment while keeping the term.
- **Remaining principal / interest breakdown**: the remaining loan after prepayments is split into total principal and total interest, and compared with the no-prepayment case to show the interest saved.
- **Annual and monthly repayment schedules**.

Assumptions: fixed interest rate; LPR adjustments and prepayment penalties are not modeled. Both tools are for education and personal planning only and are not investment advice.

## Built with Grok

These tools were built and iterated with Grok / Grok Bot, from the first version through later changes such as moving each tool to its own URL, labeling currency units, making expenses grow with inflation, and adding date-prorated returns on irregular lump-sum incomes.

## Run locally

- Double-click `index.html` (or either tool's `index.html`) to open it in a browser, or
- Serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Project structure

```
.
├── index.html                                  # Hub page linking to both tools
├── personal-fire-financial-planner/
│   └── index.html                              # Personal FIRE Financial Planner
├── mortgage-and-prepayment-calculator/
│   └── index.html                              # Mortgage & Prepayment Calculator
├── docs/
│   ├── fire-planner-demo.png                   # Example screenshot of the FIRE planner
│   └── mortgage-calculator-demo.png            # Example screenshot of the mortgage calculator
├── README.md
└── LICENSE
```

## Privacy

The pages ship with generic placeholder values only. Anything a user enters is kept in that user's own browser.

## License

[MIT](LICENSE)
