# Chat-with-azure-docs-promptflow

(*Work in progress*)

Chat with Azure Documentation (e.g. Azure Search) using promptflow.

## DEPENDENCIES

- Python (3.?, developed with 3.11) with dependencies from requirements.txt installed
- Azure CLI
- Azure Subscription and Account with permissions to create resources
- (Optional, but recommended) Create GitHub Personal Access Token (PAT) to increase rate limits (otherwise the copy process will take long or might fail for some files)

## Use

Run the notebooks iteratively.

## Todos

### Must

- [ ] Implement AOAI on your data notebook.
- [ ] Implement promptflow.

### Should

- [ ] Document the notebooks.

### Could

- [ ] Create Bicep IaC templates for deployment (Currently I use notebooks to deploy infrastructure, because it explains the steps, was fast to write, works flawlessly, is the tooling of the target audience, and does not create additional dependencies).

### Would

- [ ] Create a GitHub Workflow to automatically deploy the resources given above IaC and frequently sync the data sources.
