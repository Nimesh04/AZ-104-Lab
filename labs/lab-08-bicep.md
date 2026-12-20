# Lab 8: Infrastructure as code with Bicep (OLY-009)

**Domain:** 3. Deploy and manage Azure compute resources (automate deployments with ARM templates and Bicep)

## Scenario
Olympus Corp wants every finance storage account to come from one reviewed file, so each one is identical, tagged, secure and easy to redeploy.

## What I built
- A Bicep file for a StorageV2 account with parameters, `@allowed` values, `uniqueString()` naming and an output
- Deployments from Cloud Shell with `az deployment group what-if` and `create`
- A change to the file: a blob container added as a **child** resource using `parent`
- A Complete-mode test against a resource group holding an extra NSG
- An exported resource group template, decompiled to Bicep with `az bicep decompile`
- Length decorators on the storage account name parameter

## What I learned
- Templates are declarative and idempotent. Deploying twice changes nothing the second time; no duplicates.
- `uniqueString()` is a hash, so the same input always gives the same name.
- `parent` sets the deployment order for child resources; no `dependsOn` needed.
- **Incremental** (the default) leaves resources that aren't in the template alone. **Complete** deletes them, and what-if shows them as `- Delete` first.
- A resource that *is* in the template is set to what the template says, so what-if can show modifications, and some of them are noise.
- Errors can come from three stages: the Bicep compiler (`BCP033`), template validation, or the resource provider's preflight check (`AccountNameInvalid`). All of them stop before anything is created.
- `@description` is documentation, not validation. `@minLength` and `@maxLength` limit length, but no parameter decorator can enforce lowercase letters or block hyphens.
- An exported template is a snapshot: hardcoded names and locations, every resource in the group, every property. It needs cleaning up before you can reuse it.

## Final Code
```bash
@description('Storage account name: 3-24 lowercase letters and numbers')
@minLength(3)
@maxLength(24)
param storageName string = 'stoly${uniqueString(resourceGroup().id)}'

param location string = resourceGroup().location

@allowed([
  'Standard_LRS'
  'Standard_GRS'
])
param skuName string = 'Standard_LRS'

resource sa 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: skuName
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
  }
  tags: {
    costcenter: 'study'
  }
}

resource blobServices 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
    parent: sa
    name: 'default'
}

resource container 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
    parent: blobServices
    name: 'invoices'
    properties: {
        publicAccess: 'None'
    }
}

output blobEndpoint string = sa.properties.primaryEndpoints.blob
```

```bash
az deployment group what-if -g <resource-group> -f main.bicep
az deployment group create  -g <resource-group> -f main.bicep
```
