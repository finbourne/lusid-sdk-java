# com.finbourne.lusid.model.ComplianceBreachV3Response
A post-trade compliance breach as returned by the API: one episode of a V3 compliance rule breaching for one  portfolio and one group of the rule's grouping, from the instant it was first raised, with every run that has seen it, oldest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**ruleId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**group** | **String** |  | [optional] [default to String]
**type** | **String** | Available values: Warning, Failure. | [optional] [default to String]
**breachedLimitLevels** | **List&lt;String&gt;** |  | [optional] [default to List<String>]
**status** | **String** | Available values: Open, Resolved, Closed. | [optional] [default to String]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**runs** | [**List&lt;ComplianceBreachV3RunResponse&gt;**](ComplianceBreachV3RunResponse.md) |  | [optional] [default to List<ComplianceBreachV3RunResponse>]
**closedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**closeReason** | **String** |  | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**workflowTaskDefinitionId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**workflowTaskId** | **String** |  | [optional] [default to String]
**properties** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) |  | [optional] [default to Map<String, PerpetualProperty>]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.lusid.model.ComplianceBreachV3Response;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId Id = new ResourceId();
ResourceId RuleId = new ResourceId();
ResourceId PortfolioId = new ResourceId();
@jakarta.annotation.Nullable String Group = "example Group";
@jakarta.annotation.Nullable String Type = "example Type";
@jakarta.annotation.Nullable List<String> BreachedLimitLevels = new List<String>();
@jakarta.annotation.Nullable String Status = "example Status";
OffsetDateTime EffectiveAt = OffsetDateTime.now();
OffsetDateTime AsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable List<ComplianceBreachV3RunResponse> Runs = new List<ComplianceBreachV3RunResponse>();
@jakarta.annotation.Nullable OffsetDateTime ClosedAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String CloseReason = "example CloseReason";
@jakarta.annotation.Nullable String Description = "example Description";
ResourceId WorkflowTaskDefinitionId = new ResourceId();
@jakarta.annotation.Nullable String WorkflowTaskId = "example WorkflowTaskId";
@jakarta.annotation.Nullable Map<String, PerpetualProperty> Properties = new Map<String, PerpetualProperty>();
Version Version = new Version();
@jakarta.annotation.Nullable List<Link> Links = new List<Link>();


ComplianceBreachV3Response complianceBreachV3ResponseInstance = new ComplianceBreachV3Response()
    .Id(Id)
    .RuleId(RuleId)
    .PortfolioId(PortfolioId)
    .Group(Group)
    .Type(Type)
    .BreachedLimitLevels(BreachedLimitLevels)
    .Status(Status)
    .EffectiveAt(EffectiveAt)
    .AsAt(AsAt)
    .Runs(Runs)
    .ClosedAt(ClosedAt)
    .CloseReason(CloseReason)
    .Description(Description)
    .WorkflowTaskDefinitionId(WorkflowTaskDefinitionId)
    .WorkflowTaskId(WorkflowTaskId)
    .Properties(Properties)
    .Version(Version)
    .Links(Links);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
