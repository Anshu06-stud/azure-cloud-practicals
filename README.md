# Microsoft Azure Practicals (Tasks 1 to 5)

Hands-on cloud computing practicals completed on Microsoft Azure, covering web hosting, storage, workflow automation, data recovery and security.

**Name:** Anshu
**Programme:** BBA and MBA Integrated

## Full Report

All five task reports are combined, in order, in one document:

📄 [Azure_Tasks_1_to_5_Combined_Report.docx](Azure_Tasks_1_to_5_Combined_Report.docx)

Each task in the report includes an introduction, objectives, tools used, step-by-step implementation and screenshots.

## Tasks at a Glance

| # | Task | Main Azure Services | What was done |
|---|------|--------------------|---------------|
| 1 | Hosting the GreenCart Market Website | Resource Group, App Service (Web App, Free F1), Kudu | Deployed a ready-made grocery store website from a ZIP package using ZIP Push Deploy and got a public URL. |
| 2 | Cloud File Storage with Blob Storage | Resource Group, Storage Account (StorageV2, LRS), Blob Container | Created a private container `supplier-documents` and uploaded business PDFs with anonymous access disabled. |
| 3 | Logic App: Purchase Amount Checker | Logic Apps (Consumption), Recurrence trigger, Variable, Condition, Compose | Built a workflow that flags purchases above Rs. 5,000 for manager review and tested it with Rs. 4,000, 5,000 and 8,000. |
| 4 | Storage Recovery | Blob Storage, Soft Delete (7 days), Undelete | Deleted a procurement PDF on purpose, found it in the deleted blobs view and restored it. |
| 5 | Storage Security Settings | Secure transfer (HTTPS), anonymous access disabled, Tags, RBAC | Secured a storage account, tagged resources and studied the Reader, Contributor and Owner roles. |

## Task Details

### Task 1: Hosting the GreenCart Market Website
- Created a Resource Group and an Azure Web App (Windows, .NET v4.0, Free F1 plan).
- Uploaded the website ZIP package through Kudu.
- Result: the site is live on a public `azurewebsites.net` URL.

### Task 2: Cloud File Storage Using Azure Blob Storage
- Created Resource Group `Rg-procurement-recovery-0026` and Storage Account `azprocrec0026`.
- Settings: Standard performance, LRS redundancy, anonymous access disabled.
- Uploaded `Supplier_Quotation.pdf` and `Purchase_Request.pdf` to a private container.

### Task 3: Azure Logic App, Purchase Amount Checker
- Workflow: Recurrence trigger, then Initialize variable (`PurchaseAmount`), then Condition (greater than 5000), then a Compose message in each branch.
- True branch: "Manager review required". False branch: "Proceed for routine processing".
- Verified using the Run history.

### Task 4: Azure Storage Recovery
- Enabled Blob Soft Delete with a 7-day retention period; Blob Versioning and Point-in-Time Restore kept disabled.
- Uploaded two PDFs, deleted one, and recovered it with Undelete.
- Verified that both documents were available again.

### Task 5: Azure Storage Security Settings
- Enabled secure transfer (HTTPS only) and disabled anonymous container access.
- Added tags: Department = Retail, Environment = Training, Owner.
- Created a private Blob container and reviewed RBAC roles in Access Control (IAM).

## Tools Used
- Microsoft Azure Portal
- Azure App Service and Kudu
- Azure Storage (Blob Storage)
- Azure Logic Apps
- Google Chrome

## Repository Structure

```
.
├── README.md
└── Azure_Tasks_1_to_5_Combined_Report.docx
```# azure-cloud-practicals
