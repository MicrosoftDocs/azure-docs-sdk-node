---
title: Azure Connectors SDK for JavaScript
keywords: Azure, javascript, SDK, API, @azure/connectors, connector-namespace
ms.date: 12/02/2026
ms.topic: reference
ms.devlang: javascript
ms.service: connector-namespace
---
# Azure Connectors SDK for JavaScript - version 1.0.0

Type-safe TypeScript/JavaScript clients for [Azure connectors](/connectors/connector-reference/). Use them to call Office 365, SharePoint, Teams, Azure Resource Manager, Azure Blob Storage, and more than 1,000 other connectors directly from Azure Functions and other Node.js apps.

Version 1.0.0 is the first stable release of the SDK. If you're upgrading from a preview version, see the [changelog](https://github.com/Azure/Connectors-NodeJS-SDK/blob/main/CHANGELOG.md) and the [naming migration guide](https://github.com/Azure/Connectors-NodeJS-SDK/blob/main/docs/naming-migration.md).

Key links:

- [Source code](https://github.com/Azure/Connectors-NodeJS-SDK)
- [Package (npm)](https://www.npmjs.com/package/@azure/connectors)
- [API reference documentation (0.4.0-preview)](/javascript/api/@azure/connectors/?view=azure-node-preview)
- [Samples](https://github.com/Azure/Connectors-NodeJS-SDK/tree/main/samples)

> [!NOTE]
> This overview describes version 1.0.0. The linked API reference documentation currently covers the earlier 0.4.0-preview release, so some names and signatures differ from 1.0.0. For the 1.0.0 API surface, see the [source code](https://github.com/Azure/Connectors-NodeJS-SDK) and the [naming migration guide](https://github.com/Azure/Connectors-NodeJS-SDK/blob/main/docs/naming-migration.md).

## Why use this SDK?

Azure provides a rich ecosystem of [managed connectors](/connectors/connector-reference/) that bridge your code to SaaS services, PaaS resources, and on-premises systems. These connectors originally powered Azure Logic Apps and Power Automate. They're now available as standalone, strongly typed TypeScript/JavaScript clients for any Node.js application, without a workflow service.

- **Fully typed**: Generated async methods with TypeScript interfaces and JSDoc for full IntelliSense.
- **ESM and CommonJS**: Dual-format package with separate entry points for both module systems.
- **Standard authentication**: Azure `TokenCredential` support through `@azure/core-auth` and `@azure/identity`.
- **Resilient HTTP**: Azure Core pipeline with configurable retries, timeouts, tracing, and request correlation.
- **Lazy pagination**: Paginated list operations follow validated `nextLink` URLs as you iterate.
- **1,000+ connectors**: Any Azure managed connector available through API Hub can be generated.

A [Python SDK](https://github.com/Azure/Connectors-Python-SDK) and a [.NET SDK](https://github.com/Azure/Connectors-NET-SDK) are also available.

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 20 or later
- An Azure subscription and a connector connection. For instructions on creating connections, see [connection setup](https://github.com/Azure/Connectors-NodeJS-SDK/blob/main/docs/connection-setup.md).

### Install the package

```bash
npm install @azure/connectors
```

## Key concepts

```text
┌─────────────────────────────────────┐
│  Your Azure Function / Node.js App  │
│                                     │
│  const client = new Office365Client │
│  await client.sendEmail(...)        │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│   Generated Connector Clients       │
│   (Office365, Teams, etc.)          │
│                                     │
│  • Typed async methods per action   │
│  • Interface models from Swagger    │
│  • JSDoc from connector metadata    │
└──────────────┬──────────────────────┘
               │ depends on
               ▼
┌─────────────────────────────────────┐
│   Azure Connectors Node.js SDK      │
│   @azure/connectors                 │
│                                     │
│  • Standard TokenCredential         │
│  • ConnectorHttpClient pipeline     │
│  • ConnectorClientBase              │
└─────────────────────────────────────┘
```

Generated connector clients are imported from `@azure/connectors/generated/<Connector>Extensions`, for example `@azure/connectors/generated/Office365Extensions`. Shared infrastructure, such as `ConnectorError`, `ConnectorClientOptions`, and the compatibility token providers, is imported from `@azure/connectors`.

## Examples

### Send an email with Office 365

```typescript
import { ManagedIdentityCredential } from "@azure/identity";
import { Office365Client, SendEmailInput } from "@azure/connectors/generated/Office365Extensions";

async function sendEmailExample(): Promise<void> {
    // Connection runtime URL from the Azure portal
    const connectionUrl = "https://example.azure.com/connections/office365";

    // Use managed identity for authentication
    const credential = new ManagedIdentityCredential();

    const client = new Office365Client(connectionUrl, credential);

    const email: SendEmailInput = {
        To: "recipient@example.com",
        Subject: "Hello from Node.js SDK",
        Body: "<p>This email was sent using the Azure Connectors Node.js SDK!</p>",
    };

    await client.sendEmail(email);
    console.log("Email sent successfully!");
}

sendEmailExample().catch(console.error);
```

### List SharePoint items

```typescript
import { ManagedIdentityCredential } from "@azure/identity";
import { SharePointOnlineClient } from "@azure/connectors/generated/SharePointOnlineExtensions";

async function listSharePointItems(): Promise<void> {
    const connectionUrl = "https://example.azure.com/connections/sharepointonline";
    const credential = new ManagedIdentityCredential();
    const client = new SharePointOnlineClient(connectionUrl, credential);

    for await (const item of client.getItems(
        "https://contoso.sharepoint.com/sites/MySite",
        "MyList",
    )) {
        console.log(`Item: ${item.Title}`);
    }
}

listSharePointItems().catch(console.error);
```

### Iterate paginated results

Paginated list operations return a lazy `PagedAsyncIterableIterator`. Requests are made only as items or pages are consumed, and continuation links are routed through the connector connection URL.

```typescript
import { ManagedIdentityCredential } from "@azure/identity";
import { ArmClient } from "@azure/connectors/generated/ArmExtensions";

const connectionUrl = "https://example.azure.com/connections/arm";
const client = new ArmClient(connectionUrl, new ManagedIdentityCredential());

for await (const subscription of client.listSubscriptions()) {
    console.log(subscription.displayName);
}

for await (const page of client.listSubscriptions().byPage()) {
    console.log(`Received ${page.length} subscriptions`);
}
```

### Post a Teams message

```typescript
import { ManagedIdentityCredential } from "@azure/identity";
import { TeamsClient } from "@azure/connectors/generated/TeamsExtensions";

async function postTeamsMessage(): Promise<void> {
    const connectionUrl = "https://example.azure.com/connections/teams";
    const credential = new ManagedIdentityCredential();
    const client = new TeamsClient(connectionUrl, credential);

    await client.postMessageToConversation("team-group-id", "19:channel-id", {
        body: {
            content: "Hello from Node.js!",
            contentType: "text",
        },
    });

    console.log("Message posted to Teams!");
}

postTeamsMessage().catch(console.error);
```

For complete TypeScript and JavaScript samples in ESM and CommonJS formats, see the [samples folder](https://github.com/Azure/Connectors-NodeJS-SDK/tree/main/samples).

## Authentication

Generated clients accept any `TokenCredential` from `@azure/core-auth`, so you can pass credentials from `@azure/identity` directly. The `ManagedIdentityTokenProvider` and `ConnectionStringTokenProvider` classes remain available as compatibility credentials.

### Managed identity (recommended for Azure)

```typescript
import { ManagedIdentityCredential } from "@azure/identity";

// System-assigned managed identity
const credential = new ManagedIdentityCredential();

// User-assigned managed identity
const userAssignedCredential = new ManagedIdentityCredential("your-client-id");
```

### Connection string or API key

```typescript
import { ConnectionStringTokenProvider } from "@azure/connectors";

const credential = new ConnectionStringTokenProvider("your-api-key");
```

## Configuration options

Customize client behavior with `ConnectorClientOptions`:

```typescript
import { ConnectorClientOptions } from "@azure/connectors";
import { Office365Client } from "@azure/connectors/generated/Office365Extensions";

const options: ConnectorClientOptions = {
    retryOptions: {
        maxRetries: 4,
        retryDelayInMs: 1000,
        maxRetryDelayInMs: 60000,
    },
    telemetryOptions: {
        clientRequestIdHeaderName: "x-custom-request-id",
    },
    applicationId: "contoso-app/1.0.0",
};

const client = new Office365Client(connectionUrl, credential, options);
```

Connector requests include the Azure SDK identifier `azsdk-js-connectors/<version>` and Azure Core runtime and platform information by default. Set `applicationId` to an optional application identifier of at most 24 characters with no whitespace. Invalid values throw during client construction.

To opt out of automatic SDK-identification telemetry, pass `{ telemetryEnabled: false }` in the client options, or set the `AZURE_TELEMETRY_DISABLED` environment variable to `true` or `1`. An explicit `telemetryEnabled` value takes precedence over the environment variable.

For testing or a custom host transport, set `httpClient` to an implementation of `HttpClient` from `@azure/core-rest-pipeline`.

## Troubleshooting

### Logging

Connector requests, responses, retries, and terminal errors use the standard `azure:connectors` logger. Logging is disabled by default. Enable it by setting an Azure SDK log level:

```powershell
$env:AZURE_LOG_LEVEL = "info"
```

Request URLs are logged without query strings, so credentials and signed query parameters aren't written to diagnostics.

### Error handling

All connector errors are thrown as `ConnectorError` with structured details:

```typescript
import { ConnectorError } from "@azure/connectors";

try {
    await client.sendEmail(email);
} catch (error) {
    if (error instanceof ConnectorError) {
        console.error(`Operation: '${error.message}'.`);
        console.error(`Status code: '${error.statusCode}'.`);
        console.error(`Response: '${error.responseBody}'.`);
    } else {
        throw error;
    }
}
```

## Next steps

- Review the list of [validated and generated connectors](https://github.com/Azure/Connectors-NodeJS-SDK#validated-connectors) in the source repository.
- Use [@azure/functions-extensions-connectors](functions-extensions-connectors-readme.md) to receive strongly typed connector triggers in Azure Functions.
- See the [Azure Functions connector extension](https://github.com/Azure/azure-functions-connector-extension) for receiving webhook callbacks from Connector Namespace.

## Contributing

This project welcomes contributions and suggestions. For details, see the [contributing guide](https://github.com/Azure/Connectors-NodeJS-SDK/blob/main/CONTRIBUTING.md).

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information, see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.
