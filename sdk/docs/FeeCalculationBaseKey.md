# com.finbourne.lusid.model.FeeCalculationBaseKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | The key as it is written in the CalculationBase of a Fee, for example &#39;GAV&#39; or &#39;ShareClass.Previous.Dealing[{index}]&#39;. Where the key takes an index, replace &#39;{index}&#39; with the value to index by. A holding-level index is a quoted string, so write any single quote within it twice. A key that names a bucket set, for example &#39;BucketSets[tax].PnL[{index}]&#39;, reads the buckets of that bucket set alone, and is listed once for each bucket set that applies to the NAV Type the keys are listed for. | [default to String]
**feeLevel** | **String** | The Fees that can use the key: &#39;Fund&#39; for a Fee with no ShareClasses, &#39;ShareClass&#39; for a Fee with ShareClasses. | [default to String]
**isPrevious** | **Boolean** | True when the key is read from the previous valuation point through the &#39;Previous.&#39; prefix. | [default to Boolean]
**indexType** | **String** | What the &#39;{index}&#39; of the key takes: &#39;FundConfigurationId&#39; (an id the Fund&#39;s FundConfiguration defines, listed in IndexValues), &#39;FeeCode&#39; (the code of another Fee of the Fund), &#39;PropertyKey&#39; (the key of a numeric property), &#39;HoldingsFilter&#39; (a filter over the Fund&#39;s holdings), &#39;HoldingIdentifier&#39; (comma-separated key&#x3D;value pairs naming one holding: an instrument identifier, optionally followed by sub-holding keys) or &#39;Text&#39;. Absent when the key takes no index. | [optional] [default to String]
**indexValues** | **List&lt;String&gt;** | The values the &#39;{index}&#39; of the key accepts, when the Fund&#39;s FundConfiguration defines them. On a FundConfiguration with bucket sets they are, for a key that names a bucket set, the bucket ids of that bucket set, and for any other key the bucket ids that exactly one of the bucket sets applying to the NAV Type the keys are listed for defines: a bucket id that several of them define is listed only under the keys that name its bucket set. Empty when the FundConfiguration defines none, in which case no Fee of the Fund on that NAV Type can use the key. Absent for every other IndexType. | [optional] [default to List<String>]
**filterPropertyDomains** | **List&lt;String&gt;** | The domains of the properties a holding-level index can match holdings on. Absent when the key is not holding-level. | [optional] [default to List<String>]
**filterBuiltInKeys** | **List&lt;String&gt;** | The keys a holding-level index can match holdings on without a property definition. Absent when the key is not holding-level. | [optional] [default to List<String>]
**valueType** | **String** | The kind of value the key yields: &#39;Amount&#39; (a money value), &#39;Ratio&#39; (a proportion, such as a share class&#39;s capital ratio of 0.25), &#39;Rate&#39; (a rate applied to an amount, such as an FX rate), &#39;Units&#39; (a number of units) or &#39;Price&#39; (a price per unit). A Ratio, Rate, Units or Price is multiply only: it can multiply or divide an Amount, for example ShareClass.GAV docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk ShareClass.CapitalRatio &#x3D; 1,000,000 docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk 0.25 &#x3D; 250,000, and a new Fee whose CalculationBase adds it to an Amount or subtracts it from an Amount is refused. Absent where the kind depends on what the key refers to: a property key, or the CalculationBase of another Fee. Available values: Amount, Ratio, Rate, Units, Price. | [optional] [default to String]
**currency** | **String** | The currency of an Amount or a Price: &#39;Fund&#39; (the base currency of the Fund) or &#39;ShareClass&#39; (the share class&#39;s own currency, for example GBP for a GBP share class of a USD Fund). Absent for a Ratio, a Rate and Units, and where the ValueType is absent. Available values: Fund, ShareClass. | [optional] [default to String]
**propertyDomain** | **String** | The domain of the properties a &#39;PropertyKey&#39; index reads: &#39;Fund&#39; or &#39;Instrument&#39; (the share class instrument). A property of another domain is accepted but resolves to zero. Absent for every other key. Available values: Fund, Instrument. | [optional] [default to String]
**isDeprecated** | **Boolean** | True when the key is still accepted but has been superseded. It should not be offered when a new Fee is created, and should be shown, marked as deprecated, on an existing Fee that uses it. | [default to Boolean]
**displayName** | **String** | The default name to show the key under, for example &#39;GAV before management fees&#39;. Where the key takes an index the name ends with what the index is: &#39;(bucket)&#39;, &#39;(fee)&#39;, &#39;(property)&#39;, &#39;(filter)&#39; or &#39;(holding)&#39;. &#39;(class currency)&#39; marks an amount in the share class&#39;s own currency. The name of a key that names a bucket set starts with the code of the bucket set, for example &#39;tax / P&amp;L (bucket)&#39;. A name is unique within its DisplayGroup. | [default to String]
**displayGroup** | **String** | The group to show the key in: &#39;Current / Fund&#39;, &#39;Previous / Fund&#39;, &#39;Current / Share class&#39; or &#39;Previous / Share class&#39;. &#39;Previous&#39; holds the keys read from the previous valuation point, and &#39;Share class&#39; the keys of a Fee with ShareClasses. | [default to String]

```java
import com.finbourne.lusid.model.FeeCalculationBaseKey;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Key = "example Key";
String FeeLevel = "example FeeLevel";
Boolean IsPrevious = true;
@jakarta.annotation.Nullable String IndexType = "example IndexType";
@jakarta.annotation.Nullable List<String> IndexValues = new List<String>();
@jakarta.annotation.Nullable List<String> FilterPropertyDomains = new List<String>();
@jakarta.annotation.Nullable List<String> FilterBuiltInKeys = new List<String>();
@jakarta.annotation.Nullable String ValueType = "example ValueType";
@jakarta.annotation.Nullable String Currency = "example Currency";
@jakarta.annotation.Nullable String PropertyDomain = "example PropertyDomain";
Boolean IsDeprecated = true;
String DisplayName = "example DisplayName";
String DisplayGroup = "example DisplayGroup";


FeeCalculationBaseKey feeCalculationBaseKeyInstance = new FeeCalculationBaseKey()
    .Key(Key)
    .FeeLevel(FeeLevel)
    .IsPrevious(IsPrevious)
    .IndexType(IndexType)
    .IndexValues(IndexValues)
    .FilterPropertyDomains(FilterPropertyDomains)
    .FilterBuiltInKeys(FilterBuiltInKeys)
    .ValueType(ValueType)
    .Currency(Currency)
    .PropertyDomain(PropertyDomain)
    .IsDeprecated(IsDeprecated)
    .DisplayName(DisplayName)
    .DisplayGroup(DisplayGroup);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
