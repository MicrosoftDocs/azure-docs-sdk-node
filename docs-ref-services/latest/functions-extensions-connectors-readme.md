---
title: Azure Functions Connectors extension for TypeScript and JavaScript
description: Use the Azure Functions Connectors extension for TypeScript and JavaScript to handle strongly typed connector triggers in Azure Functions apps.
keywords: Azure, typescript, javascript, SDK, API, @azure/functions-extensions-connectors, connector-namespace
ms.date: 12/02/2026
ms.topic: reference
ms.devlang: javascript
ms.service: azure-functions
---
# Azure Functions Connectors extension for TypeScript and JavaScript

The Azure Functions Connectors extension provides strongly typed connector triggers for Azure Functions apps written in TypeScript or JavaScript. It normalizes connector trigger payloads and adds connector-specific context types for Office 365, SharePoint Online, Microsoft Teams, and other connectors.

Key links:

- [Source code](https://github.com/Azure/azure-functions-nodejs-extensions/tree/main/azure-functions-nodejs-extensions-connectors)
- [Package (npm)](https://www.npmjs.com/package/@azure/functions-extensions-connectors)
- [API reference documentation](/javascript/api/@azure/functions-extensions-connectors/)
- [TypeScript samples](https://github.com/Azure-Samples/functions-connectors-typescript)

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 24 or later
- An Azure Functions app that uses [@azure/functions](https://www.npmjs.com/package/@azure/functions) 4.17.0 or later
- A connector namespace with a connection. For more information, see [Create reusable connections for connector namespaces](/azure/connector-namespace/create-connector-namespace-connection).

### Install the packages

```bash
npm install @azure/functions-extensions-connectors @azure/functions
```

The extension installs [@azure/connectors](https://www.npmjs.com/package/@azure/connectors) as a dependency. Add it explicitly only if your code imports from it directly.

## Key concepts

- **Named triggers**: The `connectors` namespace provides registrations such as `connectors.office365.onNewEmail()` and `connectors.sharepoint.onNewFile()`.
- **Trigger context**: Handlers receive a typed context with an `items` array and connector-specific aliases, such as `emails` or `files`.
- **Generic trigger**: Use `connectorTrigger()` for connectors that don't have a named registration.
- **Delivery**: Triggers support webhook delivery by default, and polling and batching through the `@azure/functions` trigger options.

## TypeScript example

Handle new Office 365 Outlook email:

```typescript
import { connectors } from "@azure/functions-extensions-connectors";

connectors.office365.onNewEmail("OnNewEmail", {
    handler: async (context, invocationContext) => {
        for (const email of context.emails) {
            invocationContext.log(`Subject: '${email.subject}'.`);
        }
    },
});
```

## Next steps

- [Connector extension for Azure Functions overview](/azure/azure-functions/functions-bindings-connector)
- [Connector trigger for Azure Functions](/azure/azure-functions/functions-bindings-connector-trigger?pivots=programming-language-typescript)
- [Use managed connectors in Azure Functions](/azure/azure-functions/functions-connectors-overview)
- [Azure Connectors SDK for TypeScript and JavaScript](connectors-readme.md)
- [Package README](https://github.com/Azure/azure-functions-nodejs-extensions/tree/main/azure-functions-nodejs-extensions-connectors#readme) for all supported triggers and options
