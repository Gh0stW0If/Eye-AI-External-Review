# Public Information

This folder contains public release materials for the Eye-AI External Review project.

## Files

- `searching strategy.xlsx`: database-specific search strategies used to identify ophthalmic AI studies.
  - Sheet: `Sheet1`.
  - Columns: `Database`, `Topic`, `Search terms`, `Records retrieved (N)`.
  - Databases: PubMed, Web of Science, and Scopus.
  - Topics: diabetic retinopathy or diabetic macular edema, age-related macular degeneration, glaucoma using retinal images, glaucoma using anterior-segment images, retinopathy of prematurity, ocular surface disease, cataract, and oculomics.
  - Database-specific limits and filters are included in the recorded search queries.
- `includeList.xlsx`: list of 2,515 included articles.
  - `Sheet1`: 2,515 rows.
  - Columns: `ID`, `title`, `DOI`.
- `commercial_ai_benchmark_sources.xlsx`: source references used to identify the internal-validation benchmarks of commercial ophthalmic AI systems.
  - Sheet: `Commercial AI benchmarks`.
  - Rows: 20.
  - Columns: `Title`, `DOI`, `AI system`, `Disease`, `Metric`, `Source type`, `Source reference`.
  - AI systems: AI-100, EyeWisdom, Medios AI, RetCAD, SELENA+, and VeriSee DR.
- `sensitivity analysis/screen_analysis.xlsx`: human gold-standard sensitivity-analysis file for the title/abstract Screen stage.
  - Sheet: `screen_analysis`.
  - Rows: 600.
  - Columns: `title`, `doi`, `LLM`, `Human`, `agreement`.
- `sensitivity analysis/external_identification.xlsx`: human gold-standard sensitivity-analysis file for the external-validation-identification stage.
  - `Sheet1`: 457 rows.
  - Columns: `No.`, `Title`, `DOI`, `LLM Classification`, `Human Gold-Standard Label`, `Agreement`.

## Notes

- `.env.example` is a local configuration template only. Copy it to the repository root as `.env` and fill in your own API keys.
- Do not commit real API keys or local `.env` files.
