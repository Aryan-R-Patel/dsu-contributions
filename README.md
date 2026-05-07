This repository documents my contributions during my [internship](https://digital.utsc.utoronto.ca/aryan-patel) at the Digital Scholarship Unit (DSU), University of Toronto Scarborough Library.\
Tech Stack: **Python, PHP, Drupal, Google Cloud Platform (GCP), Gemini API**

## Islandora (open source digital repository platform)
- EDTF seasonal date formatter ([PR](https://github.com/Islandora/controlled_access_terms/pull/154))
- Fixed AJAX dependency issue (infinite spinner) ([PR](https://github.com/Islandora/advanced_search/pull/92))
- Added `rel="nofollow"` option to links ([PR](https://github.com/Islandora/advanced_search/pull/90))
- Fixed AJAX reset button errors ([PR](https://github.com/Islandora/advanced_search/pull/88))
- Text Overlay configuration refactor (dependency injection) ([PR](https://github.com/Islandora/islandora_mirador/pull/62))

## Digital UTSC - Internal Modules
- Custom Drupal module for storing XML metadata records into nodes ([Repo](https://github.com/digitalutsc/static_metadata_records))
- Gemini Batch Processor ([Repo](https://github.com/digitalutsc/gemini-batch-processor))
- Improve functionaly for object citations in the **citation_select** module (develop tests, patch review, bug fixes) ([Repo](https://github.com/digitalutsc/citation_select))
- Generalized Advanced Search (Default sort override functionality) ([PR](https://github.com/digitalutsc/advanced_search_default_sort_override/pull/1))
- Reusable CI workflow (used in 35+ modules) ([CI](https://github.com/digitalutsc/reusable_workflows/blob/main/.github/workflows/islandora-module-ci.yml))
- AI hOCR correction pipeline + Article ([Article](https://digital.utsc.utoronto.ca/developing-and-assessing-ai-assisted-hocr-correction-workflow))
- Additional: several bug fixes and refactoring across 35+ modules
