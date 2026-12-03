---
title: Azure Functions Connectors extension for JavaScript
keywords: Azure, javascript, SDK, API, @azure/functions-extensions-connectors, connector-namespace
ms.date: 12/02/2026
ms.topic: reference
ms.devlang: javascript
ms.service: connector-namespace
---
# Azure Functions Connectors extension for JavaScript - version 1.0.0

Azure Functions extension for Azure Logic Apps connectors. It provides strongly typed SDK bindings for connector triggers, with automatic payload normalization, connector-specific context types, and a first-class `connectors` namespace API.

Key links:

- [Source code](https://github.com/Azure/azure-functions-nodejs-extensions/tree/main/azure-functions-nodejs-extensions-connectors)
- [Package (npm)](https://www.npmjs.com/package/@azure/functions-extensions-connectors)
- [API reference documentation (0.2.0-preview)](/javascript/api/@azure/functions-extensions-connectors/?view=azure-node-preview)
- [Sample](https://github.com/Azure/azure-functions-nodejs-extensions/tree/main/azure-functions-nodejs-extensions-connectors/samples/connectorTriggerSample)

> [!NOTE]
> This overview describes version 1.0.0. The linked API reference documentation currently covers the earlier 0.2.0-preview release, so some names and signatures differ from 1.0.0. For the 1.0.0 API surface, see the [source code](https://github.com/Azure/azure-functions-nodejs-extensions/tree/main/azure-functions-nodejs-extensions-connectors).

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 24 or later
- [@azure/functions](https://www.npmjs.com/package/@azure/functions) 4.17.0 or later
- [@azure/connectors](connectors-readme.md) 1.0.0 or later

### Install the packages

```bash
npm install @azure/functions-extensions-connectors @azure/connectors @azure/functions
```

### Configure app settings

Add the connector connection runtime URL to your `local.settings.json` file:

```json
{
    "Values": {
        "Office365Connection": "<your-connector-runtime-url>"
    }
}
```

## Key concepts

1. `connectorTrigger()` wraps `app.connectorTrigger()` from `@azure/functions` and normalizes the payload into a typed `ConnectorTriggerContext`.
2. When the Connector Gateway fires the trigger callback, the wrapper parses the JSON payload and normalizes batch and single-item envelopes, and polling envelope arrays, into a consistent `items` array.
3. Connector-specific wrappers, such as `onNewEmail`, add named aliases (`emails`, `files`, and so on) to the context for better readability.
4. Malformed payloads are logged as warnings through `InvocationContext.warn()` and produce empty contexts. The handler still runs.

These helpers register Functions handlers. They don't create or select a remote connector subscription. Configure the matching SDK trigger operation and route it to the registered function name separately.

### Supported connectors

| Registration | Context type | Named property | Item type |
|---|---|---|---|
| `connectors.office365.onNewEmail()` | `EmailTriggerContext` | `emails` | `GraphClientReceiveMessage[]` |
| `connectors.office365.onNewCalendarEvent()` | `CalendarEventTriggerContext` | `calendarEvents` | `GraphCalendarEventClientReceive[]` |
| `connectors.sharepoint.onNewFile()` | `FileTriggerContext` | `files` | `BlobMetadata[]` |
| `connectors.sharepoint.onUpdatedFile()` | `FileTriggerContext` | `files` | `BlobMetadata[]` |
| `connectors.teams.onNewChannelMessage()` | `ChannelMessageTriggerContext` | `messages` | `ChatMessage[]` |
| `connectors.kusto.onQueryResult()` | `QueryResultTriggerContext` | `rows` | `Row[]` |

Each named property is an alias for `context.items`. The generic accessor still works.

Additional typed registrations cover every trigger callback payload alias that `@azure/connectors` 1.0.0 exports for the Office 365, SharePoint Online, OneDrive for Business, Teams, Planner, Salesforce, Azure DevOps (`vsts`), and Dataflows connectors. For the full list, see the [package README](https://github.com/Azure/azure-functions-nodejs-extensions/blob/main/azure-functions-nodejs-extensions-connectors/README.md#additional-typed-trigger-registrations).

## Examples

### Handle new Office 365 email

```typescript
import { connectors } from '@azure/functions-extensions-connectors';

connectors.office365.onNewEmail('OnNewEmail', {
    handler: async (context, invocationContext) => {
        // context.emails is GraphClientReceiveMessage[]
        for (const email of context.emails) {
            invocationContext.log(`Subject: '${email.subject}'.`);
        }
    },
});
```

With explicit type annotations:

```typescript
import { connectors, EmailTriggerContext } from '@azure/functions-extensions-connectors';
import { InvocationContext } from '@azure/functions';

connectors.office365.onNewEmail('OnNewEmail', {
    handler: async (context: EmailTriggerContext, invocationContext: InvocationContext) => {
        for (const email of context.emails) {
            invocationContext.log(`Subject: '${email.subject}'.`);
        }
    },
});
```

### Handle new Planner tasks

```typescript
import {
    connectors,
    PlannerOnNewTaskTriggerPayload,
} from '@azure/functions-extensions-connectors';

connectors.planner.onNewTask('OnPlannerTask', {
    handler: async (context, invocationContext) => {
        const payload: PlannerOnNewTaskTriggerPayload = context.payload;
        for (const task of context.tasks) {
            invocationContext.log(task.title, task.percentComplete);
        }
        return payload;
    },
});
```

### Generic registration

For connectors that aren't yet in the `connectors` namespace, use the generic `connectorTrigger()`:

```typescript
import { connectorTrigger } from '@azure/functions-extensions-connectors';

connectorTrigger<MyItemType>('MyFunction', {
    handler: async (context, invocationContext) => {
        for (const item of context.items) { /* fully typed */ }
    },
});
```

### Polling and batching

The generic `connectorTrigger()` and all named helpers accept the same polling and batching options from `@azure/functions` 4.17.0 or later:

```typescript
import { connectors } from '@azure/functions-extensions-connectors';

connectors.office365.onNewEmail('OnNewEmail', {
    deliveryMode: 'Poll',
    connection: 'ConnectorNamespace',
    triggerConfigName: 'email-poll',
    cardinality: 'many',
    maxBatchSize: 100,
    handler: async (context, invocationContext) => {
        for (const email of context.emails) {
            invocationContext.log(email.subject);
        }
    },
});
```

The host requires `connection` and `triggerConfigName` for `Poll` delivery. If you omit `deliveryMode`, the host uses its default `Webhook` behavior. Use `cardinality: 'many'` for batched invocations. Omit it or use `'one'` for single-event invocations.

Polling batches such as `[{ body: event1 }, { body: event2 }]` are normalized into one context with `items: [event1, event2]`. The handler runs once per invocation. The complete original parsed envelope array, including metadata, remains available through `rawPayload` and `toJSON()`.

## API overview

### `ConnectorTriggerContext<TItem>`

| Property | Type | Description |
|----------|------|-------------|
| `payload` | `TriggerCallbackPayload<TItem>` | Normalized envelope with `body.value` as `TItem[]` |
| `items` | `TItem[]` | Convenience accessor for `payload.body.value` |
| `rawPayload` | `unknown` | Original payload as received from the host |
| `toJSON()` | `string` | Serializes the full trigger payload to JSON |

### `ConnectorTriggerOptions<TItem, TContext>`

| Option | Type | Description |
|--------|------|-------------|
| `handler` | `ConnectorTriggerHandler<TItem, TContext>` | Async handler that receives the trigger context and `InvocationContext` |
| `deliveryMode` | `'Poll' \| 'Webhook'` | Optional delivery mode. The host defaults to `Webhook`. |
| `connection` | `string` | Connector connection setting. Required by the host for `Poll`. |
| `triggerConfigName` | `string` | Trigger configuration name or app setting expression. Required by the host for `Poll`. |
| `cardinality` | `'one' \| 'many'` | Set to `many` for batching. Defaults to `one`. |
| `maxBatchSize` | `number` | Optional per-function batch size limit. Otherwise, uses the host default. |
| `maxConcurrentCalls` | `number` | Optional concurrency limit for single-event invocations |
| `targetPendingEventThreshold` | `number` | Target pending event count per function instance for scaling |
| `extraInputs` | `FunctionInput[]` | Optional extra input bindings |
| `extraOutputs` | `FunctionOutput[]` | Optional extra output bindings |
| `return` | `FunctionOutput` | Optional return output binding |

Connector SDK item types and `*TriggerPayload` aliases from `@azure/connectors` are re-exported under their original SDK names. For the full list of 1.0.0 exported types, see the [package source](https://github.com/Azure/azure-functions-nodejs-extensions/tree/main/azure-functions-nodejs-extensions-connectors).

## Next steps

- Learn about the [Azure Connectors SDK for JavaScript](connectors-readme.md).
- Explore the [Azure Functions Node.js extensions repository](https://github.com/Azure/azure-functions-nodejs-extensions).

## License

This project is licensed under the [MIT License](https://github.com/Azure/azure-functions-nodejs-extensions/blob/main/LICENSE).
