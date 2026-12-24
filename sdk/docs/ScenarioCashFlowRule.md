# com.finbourne.lusid.model.ScenarioCashFlowRule
What a scenario does to the cash flows it matches: a haircut, a delay of the payment date, or both. Rules are  read in order and only the first rule that matches a cash flow applies to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleId** | **String** | The identifier of the rule, unique within the scenario and compared exactly. Reported on each cash flow the rule applies to. | [default to String]
**filter** | **String** | An instrument filter in the language of a price shift&#39;s filter: eq, neq, gt, gte, lt, lte, in, and and or over name, lusidInstrumentId, assetClass, instrumentDefinition.instrumentType, domCcy, scope, identifiers[...] and properties[Instrument/{scope}/{code}]. When omitted the rule matches every instrument. | [optional] [default to String]
**flowType** | **String** | The name of the cash flow type the rule matches, built in (such as &#39;Coupon&#39;) or the client&#39;s own. When omitted the rule matches every type. | [optional] [default to String]
**direction** | **String** | Which cash flows the rule matches by direction. One of &#39;Receive&#39;, &#39;Pay&#39; or &#39;Both&#39;. Defaults to &#39;Both&#39;. Available values: Both, Receive, Pay. | [optional] [default to String]
**haircutType** | **String** | The form of the haircut. One of &#39;Flat&#39; or &#39;CumulativeAnnualised&#39;, as on a cash flow haircut rule. Requires exactly one of Rate and TermStructure. Available values: CumulativeAnnualised, Flat. | [optional] [default to String]
**rate** | **java.math.BigDecimal** | The haircut rate as a fraction in the range [0, 1]. Requires HaircutType; exactly one of Rate and TermStructure may be given. | [optional] [default to java.math.BigDecimal]
**termStructure** | [**List&lt;CashFlowHaircutTermPoint&gt;**](CashFlowHaircutTermPoint.md) | The haircut rate term structure, with a distinct positive tenor on each point, all in business days (BD), all in days or weeks (D, W), or all in months or years (M, Y). Requires HaircutType; exactly one of Rate and TermStructure may be given. | [optional] [default to List<CashFlowHaircutTermPoint>]
**delay** | **String** | How much later each matching payment is made, as a positive tenor such as &#39;3M&#39; or &#39;5BD&#39;, where BD counts weekdays. A rule needs a haircut, a delay or both. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ScenarioCashFlowRule;
import java.util.*;
import java.lang.System;
import java.net.URI;

String RuleId = "example RuleId";
@jakarta.annotation.Nullable String Filter = "example Filter";
@jakarta.annotation.Nullable String FlowType = "example FlowType";
@jakarta.annotation.Nullable String Direction = "example Direction";
@jakarta.annotation.Nullable String HaircutType = "example HaircutType";
@jakarta.annotation.Nullable java.math.BigDecimal Rate = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable List<CashFlowHaircutTermPoint> TermStructure = new List<CashFlowHaircutTermPoint>();
@jakarta.annotation.Nullable String Delay = "example Delay";


ScenarioCashFlowRule scenarioCashFlowRuleInstance = new ScenarioCashFlowRule()
    .RuleId(RuleId)
    .Filter(Filter)
    .FlowType(FlowType)
    .Direction(Direction)
    .HaircutType(HaircutType)
    .Rate(Rate)
    .TermStructure(TermStructure)
    .Delay(Delay);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
