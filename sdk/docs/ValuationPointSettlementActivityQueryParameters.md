# com.finbourne.lusid.model.ValuationPointSettlementActivityQueryParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | [**DateOrDiaryEntry**](DateOrDiaryEntry.md) |  | [optional] [default to DateOrDiaryEntry]
**end** | [**DateOrDiaryEntry**](DateOrDiaryEntry.md) |  | [default to DateOrDiaryEntry]
**variant** | **String** | The variant of the end valuation point, which can only be given when it is an Estimate. | [optional] [default to String]
**filter** | **String** | Expression to filter the results. Every field returned can be filtered on, as can every property asked for, for example \&quot;settlementActivity.activityBasis eq &#39;Instruction&#39;\&quot;. | [optional] [default to String]
**transactionPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;Transaction&#39; domain to decorate onto each row&#39;s transaction. | [optional] [default to List<String>]
**settlementInstructionPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;SettlementInstruction&#39; domain to decorate onto each row&#39;s settlement instruction. | [optional] [default to List<String>]
**custodianAccountPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;CustodianAccount&#39; domain to decorate onto each row&#39;s custodian account. | [optional] [default to List<String>]
**instrumentPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;Instrument&#39; domain to decorate onto each row, for the instrument it settles. | [optional] [default to List<String>]
**portfolioPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;Portfolio&#39; domain to decorate onto each row, for its portfolio. | [optional] [default to List<String>]
**limit** | **Integer** | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] [default to Integer]
**page** | **String** | The pagination token to use to continue listing settlement activity from a previous call. The other fields must be as they were in that call. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ValuationPointSettlementActivityQueryParameters;
import java.util.*;
import java.lang.System;
import java.net.URI;

DateOrDiaryEntry Start = new DateOrDiaryEntry();
DateOrDiaryEntry End = new DateOrDiaryEntry();
@jakarta.annotation.Nullable String Variant = "example Variant";
@jakarta.annotation.Nullable String Filter = "example Filter";
@jakarta.annotation.Nullable List<String> TransactionPropertyKeys = new List<String>();
@jakarta.annotation.Nullable List<String> SettlementInstructionPropertyKeys = new List<String>();
@jakarta.annotation.Nullable List<String> CustodianAccountPropertyKeys = new List<String>();
@jakarta.annotation.Nullable List<String> InstrumentPropertyKeys = new List<String>();
@jakarta.annotation.Nullable List<String> PortfolioPropertyKeys = new List<String>();
@jakarta.annotation.Nullable Integer Limit = new Integer("100.00");
@jakarta.annotation.Nullable String Page = "example Page";


ValuationPointSettlementActivityQueryParameters valuationPointSettlementActivityQueryParametersInstance = new ValuationPointSettlementActivityQueryParameters()
    .Start(Start)
    .End(End)
    .Variant(Variant)
    .Filter(Filter)
    .TransactionPropertyKeys(TransactionPropertyKeys)
    .SettlementInstructionPropertyKeys(SettlementInstructionPropertyKeys)
    .CustodianAccountPropertyKeys(CustodianAccountPropertyKeys)
    .InstrumentPropertyKeys(InstrumentPropertyKeys)
    .PortfolioPropertyKeys(PortfolioPropertyKeys)
    .Limit(Limit)
    .Page(Page);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
