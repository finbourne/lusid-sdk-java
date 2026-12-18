# com.finbourne.lusid.model.MarketDataKeyRule
When performing analytics, instruments and models have dependencies on market data.  A market data key rule essentially tells lusid to \"resolve dependencies matching the pattern 'X' using data of the form 'Y'\".  The parameter 'X' is defined by the key of the key rule, and might specify \"all USD rates curves\" or \"all RIC-based prices\".  The parameter 'Y' is defined by the remaining fields of the key rule, and allows the user to configure things such as  where to look for data, what sort of data should be looked for (e.g. bid/mid/ask), and how old the data is allowed to be.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | A dot-separated string that defines a pattern for matching market data dependencies.  The form of the string depends on the type of the dependency; see below for basic types and the Knowledge Base for further info.  Quote lookup: \&quot;Quote.{CodeType}.*\&quot; e.g. \&quot;Quote.RIC.*\&quot; refers to &#39;any RIC quote&#39;  Fx rates: \&quot;Fx.CurrencyPair.*\&quot;, which refers to &#39;any FX rate&#39;  Discounting curves: \&quot;Rates.{Currency}.{Currency}OIS e.g. \&quot;Rates.USD.USDOIS\&quot; refers to the OIS USD discounting curve     For non-fx and non-quote rules, trailing parameters can be replaced by the wildcard character &#39;*&#39;.  e.g. \&quot;Rates.*.*\&quot; matches any dependency on a discounting curve. | [default to String]
**supplier** | **String** | The market data supplier (where the data comes from) | [default to String]
**dataScope** | **String** | The scope in which the data should be found when using this rule. | [default to String]
**quoteType** | **String** | Available values: Price, Spread, Rate, LogNormalVol, NormalVol, ParSpread, IsdaSpread, Upfront, Index, Ratio, Delta, PoolFactor, InflationAssumption, DirtyPrice, PrincipalWriteOff, InterestDeferred, InterestShortfall, ConstituentWeightFactor, ForwardPrice, DiscountFactor, PrincipalDistributed, EffectiveYield, WeightedAverageCoupon, WeightedAverageMaturity, ConstantPrepaymentRate, InterestPaid. | [default to String]
**field** | **String** | The conceptual qualification for the field, typically &#39;bid&#39;, &#39;mid&#39; (default), or &#39;ask&#39;, but can also be &#39;open&#39;, &#39;close&#39;, etc.  When resolving quotes from LUSID&#39;s database, only quotes whose Field is identical to the Field specified here  will be accepted as market data.  When resolving data from an external supplier, the Field must be one of a defined set for the given supplier.     Note: Applies to the retrieval of quotes only. Has no impact on the resolution of complex market data. | [optional] [default to String]
**quoteInterval** | **String** | Shorthand for the time interval used to select market data. This must be a dot-separated string   nominating a start and end date, for example &#39;5D.0D&#39; to look back 5 days from today (0 days ago). The syntax   is &lt;i&gt;int&lt;/i&gt;&lt;i&gt;char&lt;/i&gt;.&lt;i&gt;int&lt;/i&gt;&lt;i&gt;char&lt;/i&gt;, where &lt;i&gt;char&lt;/i&gt; is one of   D(ay), Bd(business day), W(eek), M(onth) or Y(ear).   Business days are calculated using the calendars specified on the Valuation Request.   If no calendar is provided in the request, then it will default to only skipping weekends.   For example, if the valuation date is a Monday, then a quote interval of \&quot;1Bd\&quot; would behave as \&quot;3D\&quot;,   looking back to the Friday. Data with effectiveAt on the weekend will still be found in that window. | [optional] [default to String]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | Deprecated field which no longer has any effect on market data resolution. | [optional] [default to OffsetDateTime]
**priceSource** | **String** | The source of the quote. For a given provider/supplier of market data there may be an additional qualifier, e.g. the exchange or bank that provided the quote | [optional] [default to String]
**mask** | **String** | Allows for partial or complete override of the market asset resolved for a dependency  Either a named override or a dot separated string (A.B.C.D.*).  e.g. for Rates curve &#39;EUR.*&#39; will replace the resolve MarketAsset &#39;GBP/12M&#39;, &#39;GBP/3M&#39; with the EUR equivalent, if there  are no wildcards in the mask, the mask is taken as the MarketAsset for any dependency matching the rule. | [optional] [default to String]
**sourceSystem** | **String** | If set, this parameter will seek an external source of market data.  Optional and, if omitted, will default to \&quot;Lusid\&quot;.  This means that data will be retrieved from the LUSID Quote Store and LUSID Complex Market Data Store.     This can be set to \&quot;MarketDataOverrides\&quot; if Supplier is set to \&quot;Client\&quot;. | [optional] [default to String]
**fallThroughOnAccessDenied** | **Boolean** | When a user attempts to use a rule to access data to which they are not entitled,  the rule will fail to resolve any market data.  By default, such an access denied failure will stop any further attempts to resolve market data.  This is so that differently entitled users always receive the same market data from market data resolution,  if they have sufficient entitlements to retrieve the required data.  If set to true, then an access denied failure will not stop further market data resolution,  and resolution will continue with the next specified MarketDataKeyRule.  Optional, and defaults to false. | [optional] [default to Boolean]
**spreadCurves** | [**List&lt;SpreadCurveReference&gt;**](SpreadCurveReference.md) | The stored spread curves to add to the rates curve this rule selects, in order. Valuation and risk are  then computed on the sum, for the instruments this rule applies to.  Optional. It is only valid on a rule whose key selects a rates curve, i.e. a key that starts with \&quot;Rates.\&quot;.  If given it must name at least one spread curve. A single spread curve may be of any kind. More than one  can be added together only when each is a ZeroRate spread with Continuous compounding. | [optional] [default to List<SpreadCurveReference>]
**quoteMetadataFilters** | [**List&lt;QuoteMetadataFilter&gt;**](QuoteMetadataFilter.md) | Optional filters on quote metadata, at most 5. When given, the rule uses the latest quote in its quote interval only  if that quote passes every filter; otherwise the rule has found no quote and the next rule is tried.  A quote with no value for a filtered field does not pass. A field that is not declared in the Quote market data  field configuration fails the rule for every dependency it would serve, and the next rule is tried.  Only valid on a rule whose Key starts with \&quot;Quote.\&quot; and whose SourceSystem is \&quot;Lusid\&quot;.  When the recipe sets Market.Options.DefaultScope, the default rule LUSID adds behind the recipe&#39;s rules carries  no filters, so it can serve a quote that a filtered rule on the same series rejected. Leave DefaultScope unset  in a recipe that must never use a quote that does not pass. | [optional] [default to List<QuoteMetadataFilter>]

```java
import com.finbourne.lusid.model.MarketDataKeyRule;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Key = "example Key";
String Supplier = "example Supplier";
String DataScope = "example DataScope";
String QuoteType = "example QuoteType";
@jakarta.annotation.Nullable String Field = "example Field";
@jakarta.annotation.Nullable String QuoteInterval = "example QuoteInterval";
@jakarta.annotation.Nullable OffsetDateTime AsAt = OffsetDateTime.now();
@jakarta.annotation.Nullable String PriceSource = "example PriceSource";
@jakarta.annotation.Nullable String Mask = "example Mask";
@jakarta.annotation.Nullable String SourceSystem = "example SourceSystem";
Boolean FallThroughOnAccessDenied = true;
@jakarta.annotation.Nullable List<SpreadCurveReference> SpreadCurves = new List<SpreadCurveReference>();
@jakarta.annotation.Nullable List<QuoteMetadataFilter> QuoteMetadataFilters = new List<QuoteMetadataFilter>();


MarketDataKeyRule marketDataKeyRuleInstance = new MarketDataKeyRule()
    .Key(Key)
    .Supplier(Supplier)
    .DataScope(DataScope)
    .QuoteType(QuoteType)
    .Field(Field)
    .QuoteInterval(QuoteInterval)
    .AsAt(AsAt)
    .PriceSource(PriceSource)
    .Mask(Mask)
    .SourceSystem(SourceSystem)
    .FallThroughOnAccessDenied(FallThroughOnAccessDenied)
    .SpreadCurves(SpreadCurves)
    .QuoteMetadataFilters(QuoteMetadataFilters);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
