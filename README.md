# Salesforce DX Project: Next Steps

Now that you’ve created a Salesforce DX project, what’s next? Here are some documentation resources to get you started.

## How Do You Plan to Deploy Your Changes?

Do you want to deploy a set of changes, or create a self-contained application? Choose a [development model](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models).

### REQ-C0033 RCA catalog and pricing setup

The following files under `scripts/data/REQ-C0033/` are staged CSV artifacts from the supplied workbook, not Salesforce metadata and not import-ready records:

- `Products.csv` — product source values and product-code review flags.
- `Price_Book_Entries.csv` — six workbook USD price book entries, including Standard Price Book and Enterprise APAC Book entries.
- `Bundle_Relationships.csv` — parent/child product codes, quantities, and Required/Optional values.
- `Catalog_Mappings.csv` — catalog, product, category, status, and notes values.

Every row is marked staged/unverified. Before preparing any reviewed import file, manually compare the staged rows against Salesforce and exclude records that already exist; the workbook's `Existing_In_Org_Hint` and notes are not verified org state. Use these exact-match keys:

- Products: product code.
- Price book entries: product, price book, and currency, plus applicable selling/billing dimensions.
- Bundle relationships: parent and child products plus relationship attributes (minimum quantity, default quantity, and requirement type).
- Catalog mappings: catalog, product, and category.

Explicitly check `SVC-ONB` for an existing product/mapping before including it. Preserve `ADDON-TAX` as Draft and on hold pending tax approval; do not activate its price book entry, bundle relationship, or catalog mapping while that approval is pending. Preserve the workbook's Review status for the `SVC-ONB` mapping pending its existing-record check. Ready/Active workbook labels do not mean the rows have been reviewed or verified.

Load only after review, in dependency order: establish or confirm products first; then load each product's Standard Price Book entry before any custom price book entry (including the Enterprise APAC Book entry); ensure referenced products, catalogs, and categories exist before loading bundle relationships and catalog mappings. Do not load a relationship or mapping whose referenced records have not been confirmed.

This task only prepares staging CSVs. It does not insert or update Salesforce records. Record loads are data steps, not metadata deployment; the manual duplicate checks and any subsequent approved data load remain outstanding.

## Configure Your Salesforce DX Project

The `sfdx-project.json` file contains useful configuration information for your project. See [Salesforce DX Project Configuration](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_ws_config.htm) in the _Salesforce DX Developer Guide_ for details about this file.

## Read All About It

- [Salesforce Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
- [Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)
