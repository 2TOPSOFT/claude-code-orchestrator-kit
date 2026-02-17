# Plan: Universal Dynamic Template System for Export

## Context

**Problem**: `ExportConsumerService` contains ~300 lines of hardcoded `if/else` chains for each `exportType` and `reportType`:
- `hasData` check (lines 253-272) - hardcoded for every type
- `templateData` preparation (lines 300-600+) - separate logic per exportType
- Adding new report type (e.g., WORK_CARD_MAINTENANCE) requires modifying consumer code

**Current error**: `WORK_CARD_MAINTENANCE` not handled in consumer -> "No data found" warning, empty PDF.

**Goal**: Make the system fully dynamic - no hardcoded reportTypes in consumer. Provider decides data format, consumer just passes it through.

## Approach: Provider-Driven Template Data

### Key Principle
Each `IExportDataProvider` is responsible for returning data **ready for the template**. The consumer becomes a thin orchestrator that doesn't need to know about specific report types.

---

## Step 1: Extend IExportDataProvider interface

**File**: `src/common/interfaces/export-data-provider.interface.ts`

Add optional method `prepareTemplateData`:

```typescript
interface IExportDataProvider {
  // ... existing fields ...

  /**
   * Prepare data for template rendering (PDF).
   * Returns data in the format expected by the Handlebars template.
   * If not implemented, consumer passes exportData directly.
   */
  prepareTemplateData?(
    exportData: any,
    reportType: string,
    metadata?: { customTitle?: string; userEmail?: string; language?: string }
  ): any;

  /**
   * Validate that export data is not empty.
   * If not implemented, consumer checks Object.keys(exportData).length > 0.
   */
  hasData?(exportData: any, reportType: string): boolean;
}
```

## Step 2: Implement in WorkOrderTaskExportDataService

**File**: `src/modules/work-order-task/services/work-order-task-export-data.service.ts`

Add `prepareTemplateData` and `hasData` methods:

```typescript
hasData(exportData: any, reportType: string): boolean {
  return !!(exportData && (exportData['Title'] || exportData['Task Number'] || Object.keys(exportData).length > 2));
}

prepareTemplateData(exportData: any, reportType: string, metadata?: any): any {
  return {
    title: metadata?.customTitle || exportData['Title'] || 'Work Card Report',
    generatedDate: new Date().toLocaleString(),
    generatedBy: metadata?.userEmail || 'System',
    ...exportData,  // Pass all data from provider directly
  };
}
```

## Step 3: Implement in existing providers (backward-compatible)

For each existing provider that has custom templateData logic in consumer:
- `AircraftExportDataService` - move aircraft templateData logic
- `ComponentExportDataService` - move component templateData logic
- `WorkPackageExportDataService` - move work-package templateData logic
- `WorkOrderExportDataService` - move work-order templateData logic
- etc.

Each gets `prepareTemplateData()` and `hasData()` methods.

## Step 4: Refactor ExportConsumerService

**File**: `src/common/services/export-consumer.service.ts`

### 4a. Replace hardcoded hasData (lines 253-272):

```typescript
// Universal hasData check - delegates to provider
const provider = this.exportDataProviderRegistry.getProvider(normalizedExportType);
const hasData = provider?.hasData
  ? provider.hasData(exportData, message.reportType)
  : exportData && Object.keys(exportData).length > 0;
```

### 4b. Replace hardcoded templateData preparation (lines 300-600+):

```typescript
let templateData: any;
if (message.format === 'PDF') {
  const provider = this.exportDataProviderRegistry.getProvider(normalizedExportType);
  if (provider?.prepareTemplateData) {
    templateData = provider.prepareTemplateData(exportData, message.reportType, {
      customTitle: message.customTitle,
      userEmail: requestParams.userEmail,
      language: requestParams.language,
    });
  } else {
    // Generic fallback - pass data directly
    templateData = {
      title: message.customTitle || message.filename || 'Report',
      generatedDate: new Date().toLocaleString(),
      generatedBy: requestParams.userEmail || 'System',
      ...exportData,
    };
  }
}
```

## Step 5: Ensure template resolution works for work-card

**File**: `src/modules/report-generation/report-generation.service.ts`

Verify that `sendToKafkaForProcessing`:
1. Correctly normalizes `work-order-task` -> `WORK_ORDER_TASK`
2. Finds template by `(WORK_ORDER_TASK, WORK_CARD_MAINTENANCE)`
3. Passes correct `reportType` in Kafka message

---

## Files to Modify

| File | Change |
|------|--------|
| `src/common/interfaces/export-data-provider.interface.ts` | Add `prepareTemplateData`, `hasData` methods |
| `src/common/services/export-consumer.service.ts` | Replace hardcoded hasData + templateData with provider calls |
| `src/common/services/export-data-provider-registry.service.ts` | Add `prepareTemplateData`, `hasData` proxy methods |
| `src/modules/work-order-task/services/work-order-task-export-data.service.ts` | Implement `prepareTemplateData`, `hasData` |
| `src/modules/aircraft/services/aircraft-export-data.service.ts` | Move templateData logic from consumer |
| `src/modules/component/services/component-export-data.service.ts` | Move templateData logic from consumer |
| `src/modules/work-package/services/work-package-export-data.service.ts` | Move templateData logic from consumer |
| `src/modules/work-order/services/work-order-export-data.service.ts` | Move templateData logic from consumer |

## Execution Order

1. **Step 1** - Extend interface (non-breaking, methods are optional)
2. **Step 2** - Implement in WorkOrderTaskExportDataService (fixes WORK_CARD_MAINTENANCE)
3. **Step 3** - Implement in other providers (moves logic from consumer)
4. **Step 4** - Refactor consumer (replaces hardcode with provider calls)
5. **Step 5** - Verify template resolution
6. **Build & test** after each step

## Verification

1. `npm run build` - must pass
2. Test POST `/api/report-generations` with WORK_CARD_MAINTENANCE
3. Verify no "No data found" warnings in logs
4. Verify PDF is generated with correct data
5. Verify existing report types still work (aircraft, component, work-package)
