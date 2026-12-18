# com.finbourne.lusid.model.ComplianceRunV3RuleBreakdown
What one V3 compliance rule did for one portfolio in one run: every group it made with its figures and limits, every  item in each group and what it contributed, and every item it left out and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**ruleId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**schedule** | **String** | Available values: PreTrade, PostTrade. | [optional] [default to String]
**instigatedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**completedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**subject** | **String** | Available values: Holdings, Orders. | [optional] [default to String]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**unit** | **String** | Available values: Absolute, Percentage. | [optional] [default to String]
**portfolioDenominator** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**denominatorProperty** | **String** |  | [optional] [default to String]
**denominatorDescription** | **String** |  | [optional] [default to String]
**missingData** | **List&lt;String&gt;** |  | [optional] [default to List<String>]
**affectedOrders** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**reportCurrency** | **String** |  | [optional] [default to String]
**groups** | [**List&lt;ComplianceRunV3BreakdownGroup&gt;**](ComplianceRunV3BreakdownGroup.md) |  | [optional] [default to List<ComplianceRunV3BreakdownGroup>]
**advancedFilterGroups** | [**List&lt;ComplianceRunV3BreakdownAdvancedFilterGroup&gt;**](ComplianceRunV3BreakdownAdvancedFilterGroup.md) |  | [optional] [default to List<ComplianceRunV3BreakdownAdvancedFilterGroup>]
**excludedItems** | [**List&lt;ComplianceRunV3BreakdownExcludedItem&gt;**](ComplianceRunV3BreakdownExcludedItem.md) |  | [optional] [default to List<ComplianceRunV3BreakdownExcludedItem>]

```java
import com.finbourne.lusid.model.ComplianceRunV3RuleBreakdown;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId RunId = new ResourceId();
ResourceId PortfolioId = new ResourceId();
ResourceId RuleId = new ResourceId();
OffsetDateTime EffectiveAt = OffsetDateTime.now();
OffsetDateTime AsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String Schedule = "example Schedule";
OffsetDateTime InstigatedAt = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime CompletedAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String Subject = "example Subject";
@jakarta.annotation.Nullable String Outcome = "example Outcome";
@jakarta.annotation.Nullable String Description = "example Description";
@jakarta.annotation.Nullable String Unit = "example Unit";
@jakarta.annotation.Nullable java.math.BigDecimal PortfolioDenominator = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String DenominatorProperty = "example DenominatorProperty";
@jakarta.annotation.Nullable String DenominatorDescription = "example DenominatorDescription";
@jakarta.annotation.Nullable List<String> MissingData = new List<String>();
@jakarta.annotation.Nullable List<ResourceId> AffectedOrders = new List<ResourceId>();
@jakarta.annotation.Nullable String ReportCurrency = "example ReportCurrency";
@jakarta.annotation.Nullable List<ComplianceRunV3BreakdownGroup> Groups = new List<ComplianceRunV3BreakdownGroup>();
@jakarta.annotation.Nullable List<ComplianceRunV3BreakdownAdvancedFilterGroup> AdvancedFilterGroups = new List<ComplianceRunV3BreakdownAdvancedFilterGroup>();
@jakarta.annotation.Nullable List<ComplianceRunV3BreakdownExcludedItem> ExcludedItems = new List<ComplianceRunV3BreakdownExcludedItem>();


ComplianceRunV3RuleBreakdown complianceRunV3RuleBreakdownInstance = new ComplianceRunV3RuleBreakdown()
    .RunId(RunId)
    .PortfolioId(PortfolioId)
    .RuleId(RuleId)
    .EffectiveAt(EffectiveAt)
    .AsAt(AsAt)
    .Schedule(Schedule)
    .InstigatedAt(InstigatedAt)
    .CompletedAt(CompletedAt)
    .Subject(Subject)
    .Outcome(Outcome)
    .Description(Description)
    .Unit(Unit)
    .PortfolioDenominator(PortfolioDenominator)
    .DenominatorProperty(DenominatorProperty)
    .DenominatorDescription(DenominatorDescription)
    .MissingData(MissingData)
    .AffectedOrders(AffectedOrders)
    .ReportCurrency(ReportCurrency)
    .Groups(Groups)
    .AdvancedFilterGroups(AdvancedFilterGroups)
    .ExcludedItems(ExcludedItems);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
