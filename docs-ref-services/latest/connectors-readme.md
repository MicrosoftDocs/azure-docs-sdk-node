---
title: Azure Connectors SDK for TypeScript and JavaScript
description: Use the Azure Connectors SDK for TypeScript and JavaScript to work with connector actions and triggers through Connector Namespace in Node.js apps.
keywords: Azure, typescript, javascript, SDK, API, @azure/connectors, connector-namespace
ms.date: 12/02/2026
ms.topic: reference
ms.devlang: javascript
ms.service: connector-namespace
---
# Azure Connectors SDK for TypeScript and JavaScript - version 1.0.0

The Azure Connectors SDK provides strongly typed TypeScript and JavaScript clients for [Azure managed connectors](/connectors/connector-reference/), such as Office 365 Outlook, SharePoint Online, Microsoft Teams and many more. Use it to work with connector actions and triggers through [Connector Namespace](/azure/connector-namespace/connector-namespace-overview) from any Node.js app.

For triggers in Azure Functions, use the [Azure Functions Connectors extension for TypeScript and JavaScript](functions-extensions-connectors-readme.md), which builds on this SDK and provides typed bindings and payload normalization.

Key links:

- [Source code](https://github.com/Azure/Connectors-NodeJS-SDK)
- [Package (npm)](https://www.npmjs.com/package/@azure/connectors)
- [API reference documentation](/javascript/api/@azure/connectors/)
- [Azure Functions TypeScript samples](https://github.com/Azure-Samples/functions-connectors-typescript)

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 20 or later
- An Azure subscription and a connector namespace with a connection. For more information, see [Create reusable connections for connector namespaces](/azure/connector-namespace/create-connector-namespace-connection).

### Install the package

```bash
npm install @azure/connectors @azure/identity
```

## Key concepts

- **Connector clients**, such as `Office365Client`, expose typed async methods for each connector action. Import them from `@azure/connectors/generated/<Connector>Extensions`.
- **Connection URL**: Each client is created with the runtime URL of a connector connection.
- **Authentication**: Clients accept any `TokenCredential`, such as `ManagedIdentityCredential` from `@azure/identity`.
- **Errors**: Failed connector operations throw `ConnectorError`, which includes the status code and response body.

## TypeScript example

Send an email with the Office 365 Outlook connector:

```typescript
import { ManagedIdentityCredential } from "@azure/identity";
import { Office365Client } from "@azure/connectors/generated/Office365Extensions";

const client = new Office365Client(
    "<connection-runtime-url>",
    new ManagedIdentityCredential(),
);

await client.sendEmail({
    To: "recipient@example.com",
    Subject: "Hello from Azure Connectors",
    Body: "<p>Sent with the Azure Connectors SDK.</p>",
});
```

## Next steps

- [What is Connector Namespace?](/azure/connector-namespace/connector-namespace-overview)
- [Use managed connectors in Azure Functions](/azure/azure-functions/functions-connectors-overview)
- [Azure Functions Connectors extension for TypeScript and JavaScript](functions-extensions-connectors-readme.md)
- [Package README](https://github.com/Azure/Connectors-NodeJS-SDK#readme) for authentication options, configuration, and troubleshooting
