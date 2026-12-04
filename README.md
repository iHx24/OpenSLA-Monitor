# OpenSLA-Monitor | مراقبة توفر الخدمات

**v0.1.0 — Initial release** · MIT

Calculate availability, downtime allowance and target compliance. A lightweight, bilingual, independent tool for security and IT teams.

## Features

- Service / reporting period, Eligible period (minutes), Eligible downtime (minutes), Availability target (%).
- Interactive records, calculated summaries, fictional examples, removal and reset.
- Arabic (RTL) and English interfaces; switching language preserves data.
- JSON report export and browser print.
- No dependencies, accounts, analytics, or external services required.

## Getting started

Open `index.html` in a modern browser, or enable GitHub Pages from `main` / `(root)`. Select the language, add a record, and export before closing the page. Examples are fictional and replace existing records after confirmation.

## Method and limitations

Availability = (eligible minutes − eligible downtime) ÷ eligible minutes × 100. Apply exclusions and avoid overlapping downtime before entering totals. Results use unrounded values; displayed results are rounded. This is not live monitoring or contractual interpretation.

All records are in memory only. Do not enter customer data, secrets, logs or personal information. This is a planning aid, not a compliance audit, certification or professional assessment.

## العربية

احسب توفر الخدمات والحد المسموح للتوقف وتحقيق الهدف. الأداة مجانية وتعمل من المتصفح باللغتين العربية والإنجليزية، مع تصدير JSON وطباعة التقارير.

التوفر = (الدقائق المؤهلة − التوقف المحتسب) ÷ الدقائق المؤهلة × ١٠٠. طبّق الاستثناءات وتجنب تداخل فترات التوقف قبل إدخال الإجماليات. التقييم يستخدم القيم غير المقربة. الأداة ليست مراقبة لحظية أو تفسيرًا للعقد.

البيانات مؤقتة وتُفقد عند إغلاق الصفحة أو تحديثها. لا تدخل معلومات سرية.

## Contributing

Report a reproducible issue or propose an improvement via GitHub. Test both languages, input validation, example records, calculations and JSON export. No confidential information in issues or pull requests.

## Background reference

- [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) — general background; this tool is not an official implementation or endorsement.

## Project status

Initial release. Adoption and impact have not been measured. AI-assisted initial implementation; further human review, real-world testing and maintenance are encouraged.

## License

MIT — see LICENSE.
