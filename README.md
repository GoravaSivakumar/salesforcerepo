# Salesforce DX Project: Next Steps

Now that you’ve created a Salesforce DX project, what’s next? Here are some documentation resources to get you started.

## How Do You Plan to Deploy Your Changes?

Do you want to deploy a set of changes, or create a self-contained application? Choose a [development model](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models).

### RCA product workbook data load (REQ-C0028)

This is an approved-plan data operation, not a metadata deployment. **Do not load or update records until the responsible business/admin approver has explicitly approved the manual run.** The implementation agent did not inspect business records or change org data. After approval, an authorized admin should use the org's supported product/catalog/attribute setup interface or an approved import process, first confirming the actual field and relationship mappings and required fields in that org. Do not infer API field names or overwrite existing records. Record the outcome of each check and creation/update for auditability.

#### Manual run order

1. **Inventory before creating anything.** Check for matches in the org using the workbook's product codes (`ProductCode` or the equivalent configured identifier), attribute codes or exact definition identifiers, assignment IDs, and the exact catalog/selling-model names. For relationship records without a supplied ID field in the org, check the full identifying tuple (for example product + attribute, or bundle + child). Treat an existing match as already present and skip it; do not recreate it or change its values just to match the workbook. If identity is ambiguous, stop that row and resolve it before proceeding.
2. **Resolve prerequisites.** Resolve or create only missing catalogs `Enterprise SaaS Catalog`, `AI Solutions Catalog`, and `Support Services Catalog`, and selling models `Evergreen Subscription`, `Term-Based Subscription`, `Usage-Based`, and `Annual Subscription`. Check by exact name and preserve existing matches. Confirm that the org's product configuration supports the workbook's product types and selling-model associations before continuing.
3. **Resolve/create attribute definitions.** Use the `ProductAttributeDefinition` data model and the org's supported attribute configuration for these rows (types, required/default values, allowed values and descriptions):

   | Code | Definition | Type | Required | Default | Allowed values |
   | --- | --- | --- | --- | --- | --- |
   | ATTR-REGION | Deployment Region | Picklist | Yes | US-East | US-East; EU-Central; AP-South |
   | ATTR-SEATS | Seat Quantity | Number | Yes | 10 | 1 - 10000 |
   | ATTR-TERM | Contract Term (Months) | Picklist | Yes | 12 | 12; 24; 36 |
   | ATTR-SSO | SSO Enabled | Checkbox | No | True | True; False |
   | ATTR-SLA | Support SLA Tier | Picklist | No | Standard | Standard; Gold; Platinum |
   | ATTR-STORAGE | Storage Limit (GB) | Number | No | 500 | 100 - 10000 |

   Keep each worksheet description with its definition. Where the org does not provide a unique code field, use the exact definition name and verify it is the intended definition before treating it as a match.
4. **Resolve/create products** in the `Product2` model, associating each with the named catalog and selling model. Use the worksheet's type, status, base price and description. Products and starting values are:

   | Code | Name | Type | Initial status | Catalog | Selling model | Base price |
   | --- | --- | --- | --- | --- | --- | ---: |
   | CLOUD-PRO | Cloud Workspace Pro | Simple Product | Active | Enterprise SaaS Catalog | Evergreen Subscription | 49 |
   | SEC-SHIELD | Endpoint Security Shield | Simple Product | Active | Enterprise SaaS Catalog | Term-Based Subscription | 25 |
   | BUNDLE-ENT | Enterprise Digital Suite | Bundle Product | Active | Enterprise SaaS Catalog | Evergreen Subscription | 120 |
   | ADDON-AI | AI Assistant Add-On | Add-On | Draft | AI Solutions Catalog | Usage-Based | 15 |
   | SUP-PREM | 24x7 Premier Support | Service | Active | Support Services Catalog | Annual Subscription | 299 |

   Preserve the descriptions verbatim from the Products worksheet. Before entering prices, confirm the org's applicable currency and product price-list/pricebook configuration; the worksheet does not specify a currency. Do not invent one. If price setup cannot be resolved, pause the affected product rather than entering an unverified amount.
5. **Resolve/create the eight `ProductAttribute` assignments**, matching first by the worksheet assignment ID when supported and otherwise by the product/attribute pair. Apply the worksheet display order, read-only flag and override default only when creating a missing assignment, except for PA-008's explicit update below:

   | Assignment | Product | Attribute | Order | Read-only | Override default |
   | --- | --- | --- | ---: | --- | --- |
   | PA-001 | CLOUD-PRO | ATTR-REGION | 1 | No | US-East |
   | PA-002 | CLOUD-PRO | ATTR-SEATS | 2 | No | 25 |
   | PA-003 | CLOUD-PRO | ATTR-SSO | 3 | No | True |
   | PA-004 | SEC-SHIELD | ATTR-SEATS | 1 | No | 10 |
   | PA-005 | SEC-SHIELD | ATTR-TERM | 2 | No | 12 |
   | PA-006 | BUNDLE-ENT | ATTR-REGION | 1 | No | EU-Central |
   | PA-007 | BUNDLE-ENT | ATTR-STORAGE | 2 | No | 2000 |
   | PA-008 | SUP-PREM | ATTR-SLA | 1 | **Yes** | Platinum |

   **PA-008 is the workbook's explicit Update action:** after confirming the matched assignment is SUP-PREM / ATTR-SLA, set it read-only and set its override default to `Platinum`. If no assignment exists, create it with those settings. Do not update any other existing assignment.
6. **Create missing bundle relationships** in `ProductRelatedComponent`: connect `BUNDLE-ENT` to both `CLOUD-PRO` and `SEC-SHIELD` as child components. Check each bundle/child pair first and skip any relationship already present. The workbook's bundle description also mentions Analytics, but the explicit setup task specifies only CLOUD-PRO and SEC-SHIELD; do not add an Analytics relationship from that description alone.
7. **Apply the ADDON-AI pricing gate.** Keep `ADDON-AI` in Draft unless pricing verification has been established during this approved manual run. If it has not, leave it Draft and record activation as pending. If verified, activate only after an authorized admin confirms the price setup; do not infer that verification from the worksheet's price alone.
8. **Reconcile and document.** Confirm the five product codes, six definition codes, eight assignments, and two bundle-child relationships. Record which rows were skipped as existing, created as missing, which explicit PA-008 update was made, any unresolved price/setup items, and whether ADDON-AI remains Draft or was activated after verification. Stop and escalate any unresolved identity, required-field, or supported-configuration issue; do not improvise mappings or change unrelated existing data.

## Configure Your Salesforce DX Project

The `sfdx-project.json` file contains useful configuration information for your project. See [Salesforce DX Project Configuration](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_ws_config.htm) in the _Salesforce DX Developer Guide_ for details about this file.

## Read All About It

- [Salesforce Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
- [Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)
