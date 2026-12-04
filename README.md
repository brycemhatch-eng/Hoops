# BNAN 430: Data Visualization Portfolio

**Bryce Hatch** · Business Analytics, Eller College of Management, University of Arizona (May 2027)

Coursework from BNAN 430, Data Visualization. Each project starts from a business question, answers it with a dashboard or visual story, and ends with a recommendation for a named decision maker. Tools: Excel, Tableau, Power BI (DAX), Adobe Express and generative AI.

📄 **[Resume (PDF)](Resume/Bryce_Hatch_Resume.pdf)** · 📊 **[Tableau Public profile](https://public.tableau.com/app/profile/bryce.hatch)** · 🏈 **[Sports analytics projects](https://github.com/brycemhatch-eng)**

## Projects

| Date | Project | Tool | Link |
|---|---|---|---|
| Fall 2026 | E-Commerce Profitability, Part 1: profitability dashboards and design justification | Tableau | [Dashboard](https://public.tableau.com/app/profile/bryce.hatch/viz/Bnan_430_Assignment3/DesignJustification) |
| Fall 2026 | E-Commerce Profitability, Part 2: Account Portfolio Dashboard | Tableau | [Dashboard](https://public.tableau.com/app/profile/bryce.hatch/viz/Bryce_Hatch_Bnan_430_Flex4/AccountPortfolioDashboard) |
| Fall 2026 | Power BI path: when to use Excel, Tableau or Power BI | Tableau story | [Story](https://public.tableau.com/app/profile/bryce.hatch/viz/BNAN430Portfolio/PowerBIPath-nSouthwestOfficeSolutions) |
| Fall 2026 | DAX measures vs calculated columns | Tableau story | [Story](https://public.tableau.com/app/profile/bryce.hatch/viz/BNAN430Portfolio/PowerBIDaxCertification) |
| Oct 12, 2026 | Data Visualization in Power BI | Tableau story | [Story](https://public.tableau.com/app/profile/bryce.hatch/viz/BNAN430Portfolio/IntrotoPowerBI) |
| Oct 19, 2026 | Bear Down Bank card replacement | Excel + Tableau | [Dashboard](https://public.tableau.com/app/profile/bryce.hatch/viz/BearDownBankCardPortfolioReview/PortfolioOverview) |
| Oct 26, 2026 | Wildcat Rewards Card pilot targeting | Excel + Tableau | [Dashboard](https://public.tableau.com/app/profile/bryce.hatch/viz/Bnan430Flex9/ExploratoryDashboard) |
| Nov 2, 2026 | PIN-reset campaign data story | Adobe Express | [PDF](adobe/hatch-data-storytelling.pdf) · [Adobe Express](https://new.express.adobe.com/publishedV2/urn:aaid:sc:VA6C2:169fa485-a0fb-5187-b7e4-5ad5a5ce381d) |
| Nov 17, 2026 | PIN-reset product pitch with generative AI | Adobe Express | [PDF](adobe/hatch-product-pitch-draft.pdf) · [Adobe Express](https://new.express.adobe.com/publishedV2/urn:aaid:sc:VA6C2:85c6bc86-6354-5200-80e8-763c3cbbcb4d) |
| Nov 23, 2026 | Brand standards applied to an IMDb movie dashboard | Tableau | [Workbook](https://public.tableau.com/app/profile/bryce.hatch/viz/Hatch_Flex12/IMDbMovieExplorer) |

## Project notes

### E-Commerce Profitability (Parts 1 and 2)
Built a set of profitability dashboards, explained each design choice, then extended the work into an Account Portfolio Dashboard. Net Contribution for each account is Sum of Profit minus Cost to Serve, rolled up by tier: Managed $24,150, Self-Serve $15,397, Inside Sales -$16,822.

### Power BI and DAX
Using the Account Portfolio Dashboard as the example, I showed how Power BI would improve it. Conditional formatting on Net Contributions would flag slipping accounts before anyone reads a number. The tier total belongs in a DAX **measure**, not a calculated column, because it has to recalculate whenever a reader changes the Segment or Tier filter; written once with `CALCULATE`, the same measure can feed the scatterplot, the Top 10 chart and the account list.

When I'd use each tool: Excel for one-off reconciliations and anything finance audits cell by cell; Tableau for exploratory analysis and presentation stories; Power BI for shared data models, scheduled refresh and Microsoft 365 reporting. My honest gap: my Power BI work so far has used prepared course data. I'd close it by connecting Power BI Desktop to live company data and checking every total against the Excel figures finance already trusts.

### Bear Down Bank card replacement
**Question:** which non-contactless cards should the bank replace early this quarter to maximize customer benefit while avoiding unnecessary replacement costs?
**Lesson:** next time I would perfect each sheet before building the dashboard.

### Wildcat Rewards Card pilot
**Question:** which customers should receive the pilot mailing, and how many qualify under Credit Risk's guardrails at a 670 FICO cutoff?
**Lesson:** I would test more pilot groups, such as generation within region, before choosing the five-state group.

### PIN-reset data story (Adobe Express)
Work sample for Bear Down Bank's Director of Fraud Prevention: run the PIN-reset campaign, starting with the 150 customers whose PINs are 20+ years old.
**Design choice:** three ranked bars labeled by contact order instead of a histogram of PIN age across all 5,802 cards, because the decision is who to contact first. The bars turn the 594 long-unchanged customers into a clear sequence of 150, 187 and 257. I dropped the debit/credit split because the team contacts customers, not card types.

### PIN-reset product pitch (Adobe Express + generative AI)
Pitch to approve a six-week first phase contacting those 150 customers.
**Toughest objection:** "Your data has no fraud losses in it, so how do I know old PINs are worth the effort?" Slide 6 answers it: the deck makes no savings claim, and phase 1 ends with a before-and-after exposure count, so the decision on the other 444 customers rests on measured results.

### Brand standards in Tableau
Rebranded a public IMDb movie dashboard and built a brief for an advertiser-partnerships manager: do family-friendly (G, PG, PG-13) movies draw enough audience engagement to support their own ad package?
**Lesson:** pick the theme and build the brand palette before touching any chart; switching themes mid-build means redoing every text and mark color.

## Certificates

| Certificate | Provider | Completed |
|---|---|---|
| [Introduction to Power BI](Certificates/DataCamp%20-%20Introduction%20to%20Power%20BI.pdf) | DataCamp | Sep 29, 2026 |
| [Introduction to DAX in Power BI](Certificates/DAX%20certificate.pdf) | DataCamp | Oct 6, 2026 |
| [Data Visualization in Power BI](Certificates/Power%20BI%20Data%20VIz.pdf) | DataCamp | Oct 12, 2026 |
| [AI Fluency: Framework & Foundations](Certificates/Claude%20Academy%20-%20AI%20Fluency.pdf) | Anthropic Claude Academy | Sep 8, 2026 |

## Repository layout

```
Resume/          current resume (PDF)
Certificates/    DataCamp and Claude Academy certificates
adobe/           Adobe Express work samples (PDF)
```

## More of my work

- **[Hatch's Picks](https://github.com/brycemhatch-eng/Hatch-s-Picks)**: machine-learning NFL model with a live, auto-updating picks site
- **[Hatch's Hoops](https://github.com/brycemhatch-eng/Hoops)**: machine-learning men's college basketball model and ratings site
