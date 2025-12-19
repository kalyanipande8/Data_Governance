# Metadata Management User Guide

## Introduction
Effective metadata management is crucial for data discoverability, lineage, and trust. This guide outlines the procedures for managing technical and business metadata.

## Key Concepts
- **Technical Metadata**: Database schemas, table names, column types, data lineage.
- **Business Metadata**: Business definitions, data owners, data quality rules.
- **Operational Metadata**: Execution logs, data freshness, access patterns.

## Procedures

### 1. Registering a New Data Asset
1.  Connect the data source to the Metadata Catalog.
2.  Run the automated scanner to ingest technical metadata.
3.  Assign a Data Steward to the asset.

### 2. Enriching Metadata
- **Description**: Add a clear, business-friendly description to tables and columns.
- **Tagging**: Apply relevant tags (e.g., PII, GDPR, Confidential) to classify data.
- **Ownership**: Designate Technical and Business Owners.

### 3. Managing Data Lineage
- Verify automated lineage extraction.
- Manually link business terms to technical assets to establish a semantic layer.

## Best Practices
- Update metadata immediately when schema changes occur.
- Use standardized naming conventions.
- Regularly review data quality scores associated with the metadata.

## Training Resources
- [Video Tutorial: Navigating the Metadata Catalog](#)
- [Workshop: Writing Effective Data Definitions](#)
