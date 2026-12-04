# Data Acquisition Agent Toolkit

These 12 original SKILL.md workflows are agent instructions, not bundled executables. Review and install required tools separately in an isolated project.

## Workflow

1. scraping-compliance-auditor → website-discovery → api-discovery
2. document-repository-scraper or dynamic-web-scraper → bulk-file-downloader
3. pdf-content-extractor → ocr-document-processor as needed; web-content-to-markdown for HTML
4. data-deduplication → dataset-quality-validator → incremental-web-crawler for ongoing updates

## Pilot: Parliament Digital Library

Target https://elibrary.sansad.in/ for a 20-document pilot only after confirming access and reuse policies. Discover documented endpoints, generate a manifest, estimate storage, and obtain approval before bulk collection. Do not assume API availability or reuse rights.

## Suggested manifest

JSON Lines fields: source_id, title, published_at, source_url, file_url, rights, discovered_at. Download results add local_path, bytes, sha256, status, error. Preserve source IDs throughout processing.

## Adoption

Use the individual SKILL.md files with an agent supporting the Agent Skills format. Review dependencies and instructions before enabling. No live crawling or runtime tests have been performed.
