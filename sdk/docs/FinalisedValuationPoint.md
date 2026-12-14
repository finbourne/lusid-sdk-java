# com.finbourne.lusid.model.FinalisedValuationPoint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **String** | The unique code of the Valuation Point. The Valuation Point Code, together with the Fund Scope and Code, uniquely identifies a Valuation Point. | [default to String]
**finalisedFromVariant** | **String** | The variant of the Estimate Valuation Point that was finalised to create the Finalised Valuation Point. | [optional] [default to String]
**displayName** | **String** | The name of the Fund Calendar entry. | [default to String]
**description** | **String** | A description for the Fund Calendar entry. | [optional] [default to String]
**navTypeCode** | **String** | The navTypeCode of the Fund Calendar Entry. This is the code of the NAV type that this Calendar Entry is associated with. | [default to String]
**timelineId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**previousEntry** | [**PreviousFundCalendarEntry**](PreviousFundCalendarEntry.md) |  | [optional] [default to PreviousFundCalendarEntry]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective at of the Calendar Entry. | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime for the Calendar Entry. | [default to OffsetDateTime]
**entryType** | **String** | The type of the Fund Calendar Entry. Available values: FinalisedValuationPoint, FundEstimateValuationPoint, FundBookmark. | [default to String]
**status** | **String** | The status of the Fund Calendar Entry. Can be &#39;Estimate&#39;, &#39;Unofficial&#39;, &#39;Final&#39; or, on a back-filled follower Nav Type&#39;s reporting-from point, &#39;Initialising&#39;. | [optional] [default to String]
**applyClearDown** | **Boolean** | Set to true if that closed period should have the clear down applied. | [default to Boolean]
**holdingsAsAtOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt. | [optional] [default to OffsetDateTime]
**valuationsAsAtOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt. | [optional] [default to OffsetDateTime]
**applyDeemedDisposals** | [**List&lt;DeemedDisposalSelection&gt;**](DeemedDisposalSelection.md) | The deemed disposal definitions the Valuation Point applies, in the order they run, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none. | [optional] [default to List<DeemedDisposalSelection>]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | The properties for the Calendar Entry. These will be from the &#39;ClosedPeriod&#39; domain. | [optional] [default to Map<String, Property>]
**version** | [**Version**](Version.md) |  | [default to Version]
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested asAt datetime. | [optional] [default to URI]
**leaderNavTypeCode** | **String** | The code of the Nav Type that this Nav Type will follow when set. | [optional] [default to String]
**dateOfLastPcaScan** | [**OffsetDateTime**](OffsetDateTime.md) | The last date a PCA scan was conducted for a Valuation Point | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.FinalisedValuationPoint;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Code = "example Code";
@jakarta.annotation.Nullable String FinalisedFromVariant = "example FinalisedFromVariant";
String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
String NavTypeCode = "example NavTypeCode";
ResourceId TimelineId = new ResourceId();
PreviousFundCalendarEntry PreviousEntry = new PreviousFundCalendarEntry();
OffsetDateTime EffectiveAt = OffsetDateTime.now();
OffsetDateTime AsAt = OffsetDateTime.now();
String EntryType = "example EntryType";
@jakarta.annotation.Nullable String Status = "example Status";
Boolean ApplyClearDown = true;
@jakarta.annotation.Nullable OffsetDateTime HoldingsAsAtOverride = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ValuationsAsAtOverride = OffsetDateTime.now();
@jakarta.annotation.Nullable List<DeemedDisposalSelection> ApplyDeemedDisposals = new List<DeemedDisposalSelection>();
@jakarta.annotation.Nullable Map<String, Property> Properties = new Map<String, Property>();
Version Version = new Version();
@jakarta.annotation.Nullable URI Href = URI.create("http://example.com/Href");
@jakarta.annotation.Nullable String LeaderNavTypeCode = "example LeaderNavTypeCode";
@jakarta.annotation.Nullable OffsetDateTime DateOfLastPcaScan = OffsetDateTime.now();


FinalisedValuationPoint finalisedValuationPointInstance = new FinalisedValuationPoint()
    .Code(Code)
    .FinalisedFromVariant(FinalisedFromVariant)
    .DisplayName(DisplayName)
    .Description(Description)
    .NavTypeCode(NavTypeCode)
    .TimelineId(TimelineId)
    .PreviousEntry(PreviousEntry)
    .EffectiveAt(EffectiveAt)
    .AsAt(AsAt)
    .EntryType(EntryType)
    .Status(Status)
    .ApplyClearDown(ApplyClearDown)
    .HoldingsAsAtOverride(HoldingsAsAtOverride)
    .ValuationsAsAtOverride(ValuationsAsAtOverride)
    .ApplyDeemedDisposals(ApplyDeemedDisposals)
    .Properties(Properties)
    .Version(Version)
    .Href(Href)
    .LeaderNavTypeCode(LeaderNavTypeCode)
    .DateOfLastPcaScan(DateOfLastPcaScan);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
