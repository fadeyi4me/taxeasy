# services/reporting-service/src/

Source for the reporting service.

Suggested structure:
- `index.ts`
- `report.controller.ts`
- `report.service.ts` — orchestrate data fetching and renderer selection
- `renderers/pdf.ts` — Puppeteer-based PDF renderer
- `renderers/excel.ts` — ExcelJS-based Excel renderer
- `templates/` — HTML templates for PDF reports
- `report.schema.ts`
