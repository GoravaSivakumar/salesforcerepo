# Salesforce DX Project: Next Steps

Now that you’ve created a Salesforce DX project, what’s next? Here are some documentation resources to get you started.

## How Do You Plan to Deploy Your Changes?

Do you want to deploy a set of changes, or create a self-contained application? Choose a [development model](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models).

## REQ-C0032 RCA Candidate CSV Exports

The four files under `exports/REQ-C0032/` are source-derived candidate exports from the workbook worksheets: Products, Price Book Entries, Bundle Relationships, and Catalog Mappings. Their source values and statuses are retained as provided; the `Existing_In_Org_Hint` column is workbook content, not a verified Salesforce comparison. These files are **not Salesforce-load-ready**: no exact org-record comparisons or Salesforce field/relationship mapping confirmation were performed, and no rows are represented as confirmed present or absent.

Before any separate manual load, confirm Salesforce field and relationship mappings and check for existing records using these natural keys; exclude any confirmed existing matches:

- Products: product code and/or product name.
- Price book entries: product + price book + currency.
- Bundle relationships: parent product + child product.
- Catalog mappings: catalog + category + product.

No Salesforce records were inserted or updated for this delivery. The recorded approver username `ganeshloko@streamforcesolutions.com` is not evidence of approval for a future data load.

## Configure Your Salesforce DX Project

The `sfdx-project.json` file contains useful configuration information for your project. See [Salesforce DX Project Configuration](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_ws_config.htm) in the _Salesforce DX Developer Guide_ for details about this file.

## Read All About It

- [Salesforce Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
- [Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)
