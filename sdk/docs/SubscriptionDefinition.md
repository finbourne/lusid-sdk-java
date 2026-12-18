# com.finbourne.lusid.model.SubscriptionDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **String** |  | [default to String]
**code** | **String** |  | [default to String]
**displayName** | **String** |  | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**timelineId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**timelineProperty** | **String** | A portfolio property key (Portfolio/scope/code) naming a perpetual portfolio property whose value  (scope/code) identifies the timeline for each portfolio. Mutually exclusive with timelineId.  The property must be defined, with a data type of value type ResourceId or String. | [optional] [default to String]
**portfolioFilter** | **String** | A filter, in the syntax of the list portfolios filter, that narrows a wildcard portfolioId to the portfolios  of the scope that match it. Only valid when portfolioId.code is \&quot;*\&quot;. It may use the portfolio&#39;s own fields and  its perpetual Portfolio properties; time-variant and derived properties and relationships are not supported.  A portfolio that starts or stops matching joins or leaves the subscription. | [optional] [default to String]
**addressKeys** | **List&lt;String&gt;** | The set of addresses the subscriber wishes to receive. | [optional] [default to List<String>]
**byTaxLots** | **Boolean** |  | [optional] [default to Boolean]
**subscriptionType** | **String** | Required. The kind of data the subscription streams: before/after effects per  holding (holdings), the transactions themselves (transactions), or each changed holding&#39;s  complete current state (positions). Address keys and byTaxLots are not valid for a  transactions subscription. Available values: Holdings, Transactions, Positions. | [default to String]
**startEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**endEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | Deprecated and no longer honoured: a fixed forward date stops being a forward view once  the live edge passes it. Use effectiveForwardDays instead. Still accepted and echoed back  so existing subscriptions keep round-tripping. | [optional] [default to OffsetDateTime]
**effectiveForwardDays** | **Integer** | How far forward the subscription reports, as a number of calendar days past the live  edge — a rolling forward view that advances as time passes. | [optional] [default to Integer]
**instrumentIdentifiers** | **List&lt;String&gt;** | The instrument identifiers each published change carries, as Instrument/default/{type} property keys, for  example Instrument/default/ClientInternal. Each must name an instrument identifier type. At most 5. | [optional] [default to List<String>]
**reportCurrency** | **String** | The currency the report-currency values are given in, as a three-letter ISO code stored upper-case. Required  when addressKeys names any key other than the quantity, cost, current face, notional cost, variation margin  and currency keys: Holding/Units, Holding/SettledUnits, Holding/Cost/Dom, Holding/Cost/Pfolio,  Holding/CurrentFace, Holding/NotionalCost, Holding/VariationMargin, Holding/VariationMarginInPortfolioCcy,  Holding/HoldingType, Holding/DomCcy and Holding/PortfolioCcy. Not valid for a transactions subscription. | [optional] [default to String]
**transactionProperties** | **List&lt;String&gt;** | The property keys each published transaction carries, as for propertyKeys on the transactions API, for example  Transaction/MyScope/Broker or Instrument/MyScope/Sector. Each must be defined, in the Transaction, Instrument,  Leg or Portfolio domain, and readable by the caller; a derived property is supported. Each transaction  carries these keys as well as its stored properties and the system properties, each key once. At most 20.  Only valid for a transactions subscription. | [optional] [default to List<String>]
**periodNotificationsTimelineId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]

```java
import com.finbourne.lusid.model.SubscriptionDefinition;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Scope = "example Scope";
String Code = "example Code";
@jakarta.annotation.Nullable String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
ResourceId PortfolioId = new ResourceId();
ResourceId TimelineId = new ResourceId();
@jakarta.annotation.Nullable String TimelineProperty = "example TimelineProperty";
@jakarta.annotation.Nullable String PortfolioFilter = "example PortfolioFilter";
@jakarta.annotation.Nullable List<String> AddressKeys = new List<String>();
Boolean ByTaxLots = true;
String SubscriptionType = "example SubscriptionType";
@jakarta.annotation.Nullable OffsetDateTime StartEffectiveAt = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime EndEffectiveAt = OffsetDateTime.now();
@jakarta.annotation.Nullable Integer EffectiveForwardDays = new Integer("100.00");
@jakarta.annotation.Nullable List<String> InstrumentIdentifiers = new List<String>();
@jakarta.annotation.Nullable String ReportCurrency = "example ReportCurrency";
@jakarta.annotation.Nullable List<String> TransactionProperties = new List<String>();
ResourceId PeriodNotificationsTimelineId = new ResourceId();


SubscriptionDefinition subscriptionDefinitionInstance = new SubscriptionDefinition()
    .Scope(Scope)
    .Code(Code)
    .DisplayName(DisplayName)
    .Description(Description)
    .PortfolioId(PortfolioId)
    .TimelineId(TimelineId)
    .TimelineProperty(TimelineProperty)
    .PortfolioFilter(PortfolioFilter)
    .AddressKeys(AddressKeys)
    .ByTaxLots(ByTaxLots)
    .SubscriptionType(SubscriptionType)
    .StartEffectiveAt(StartEffectiveAt)
    .EndEffectiveAt(EndEffectiveAt)
    .EffectiveForwardDays(EffectiveForwardDays)
    .InstrumentIdentifiers(InstrumentIdentifiers)
    .ReportCurrency(ReportCurrency)
    .TransactionProperties(TransactionProperties)
    .PeriodNotificationsTimelineId(PeriodNotificationsTimelineId);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
