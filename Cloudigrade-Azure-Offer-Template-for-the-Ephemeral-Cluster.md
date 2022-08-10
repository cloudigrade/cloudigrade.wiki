
Here is a copy of an azure offer template json we can use to register an Azure tenant
with the Cloudigrade Ephemeral tenant via Lighthouse:

```
{
  "$schema": "https://schema.management.azure.com/schemas/2019-08-01/subscriptionDeploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "mspOfferName": {
      "type": "string",
      "defaultValue": "cloudigrade-ephemeral",
      "allowedValues": [
        "cloudigrade-ephemeral"
      ]
    },
    "mspOfferDescription": {
      "type": "string",
      "defaultValue": "",
      "allowedValues": [
        ""
      ]
    },
    "managedByTenantId": {
      "type": "string",
      "defaultValue": "eb5ee39f-c5eb-4c3f-a2ef-4c1b71a63457",
      "allowedValues": [
        "eb5ee39f-c5eb-4c3f-a2ef-4c1b71a63457"
      ]
    },
    "authorizations": {
      "type": "array",
      "defaultValue": [
        {
          "principalId": "1e5c961c-6fcf-414d-b36c-0ee7f25086a2",
          "roleDefinitionId": "acdd72a7-3385-48ef-bd42-f606fba81ae7",
          "principalIdDisplayName": "cloudigrade-ephemeral"
        }
      ],
      "allowedValues": [
        [
          {
            "principalId": "1e5c961c-6fcf-414d-b36c-0ee7f25086a2",
            "roleDefinitionId": "acdd72a7-3385-48ef-bd42-f606fba81ae7",
            "principalIdDisplayName": "cloudigrade-ephemeral"
          }
        ]
      ]
    }
  },
  "variables": {
    "mspRegistrationName": "[guid(parameters('mspOfferName'))]",
    "mspAssignmentName": "[guid(parameters('mspOfferName'))]"
  },
  "resources": [
    {
      "type": "Microsoft.ManagedServices/registrationDefinitions",
      "apiVersion": "2020-02-01-preview",
      "name": "[variables('mspRegistrationName')]",
      "properties": {
        "registrationDefinitionName": "[parameters('mspOfferName')]",
        "description": "[parameters('mspOfferDescription')]",
        "managedByTenantId": "[parameters('managedByTenantId')]",
        "authorizations": "[parameters('authorizations')]"
      }
    },
    {
      "type": "Microsoft.ManagedServices/registrationAssignments",
      "apiVersion": "2020-02-01-preview",
      "name": "[variables('mspAssignmentName')]",
      "dependsOn": [
        "[resourceId('Microsoft.ManagedServices/registrationDefinitions/', variables('mspRegistrationName'))]"
      ],
      "properties": {
        "registrationDefinitionId": "[resourceId('Microsoft.ManagedServices/registrationDefinitions/', variables('mspRegistrationName'))]"
      }
    }
  ],
  "outputs": {
    "mspOfferName": {
      "type": "string",
      "value": "[concat('Managed by', ' ', parameters('mspOfferName'))]"
    },
    "authorizations": {
      "type": "array",
      "value": "[parameters('authorizations')]"
    }
  }
}
```
