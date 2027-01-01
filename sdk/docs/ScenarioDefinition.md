# com.finbourne.lusid.model.ScenarioDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **String** |  | [default to String]
**code** | **String** |  | [default to String]
**displayName** | **String** |  | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**shortCode** | **String** | A short, memorable identifier for the scenario, for use in reporting. Optional on upsert:  when omitted, reads return a value inferred from the display name (falling back to the  code) rather than null; the inferred value is computed fresh on every read and is never  persisted. When supplied, the value is stored and returned verbatim. Independent of  scenarioType. | [optional] [default to String]
**scenarioType** | **String** | Classifies the scenario. Required on upsert; supported string (enumeration) values are:  [Historical, Regulatory, Hypothetical]. Independent of shortCode. Available values: Historical, Regulatory, Hypothetical. | [default to String]
**shifts** | [**List&lt;ScenarioShiftDefinition&gt;**](ScenarioShiftDefinition.md) |  | [optional] [default to List<ScenarioShiftDefinition>]
**cashFlowRules** | [**List&lt;ScenarioCashFlowRule&gt;**](ScenarioCashFlowRule.md) | What the scenario does to cash flows: a haircut, a delay of the payment date, or both. Rules are read in order and only the first rule that matches a cash flow applies to it. At most 200. Empty when not given. | [optional] [default to List<ScenarioCashFlowRule>]
**liquiditySchedule** | [**List&lt;LiquidityScheduleRow&gt;**](LiquidityScheduleRow.md) | How fast holdings can be sold or redeemed under the scenario. Rows are read in order and only the first row that matches a holding applies to it. At most 200. Empty when not given. | [optional] [default to List<LiquidityScheduleRow>]
**cashFlowForecastOverrides** | [**List&lt;ScenarioCashFlowForecastOverride&gt;**](ScenarioCashFlowForecastOverride.md) | Documents this scenario&#39;s loaded cash flows are read from on the cash ladder, in order and ahead of the document the recipe names. At most 10. Empty when not given. | [optional] [default to List<ScenarioCashFlowForecastOverride>]
**factorSeries** | **List&lt;String&gt;** | Series of the pacing factor dataset default/PacingFactors read before series default, in order. At most 10. Empty when not given. | [optional] [default to List<String>]

```java
import com.finbourne.lusid.model.ScenarioDefinition;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Scope = "example Scope";
String Code = "example Code";
@jakarta.annotation.Nullable String DisplayName = "example DisplayName";
@jakarta.annotation.Nullable String Description = "example Description";
@jakarta.annotation.Nullable String ShortCode = "example ShortCode";
String ScenarioType = "example ScenarioType";
@jakarta.annotation.Nullable List<ScenarioShiftDefinition> Shifts = new List<ScenarioShiftDefinition>();
@jakarta.annotation.Nullable List<ScenarioCashFlowRule> CashFlowRules = new List<ScenarioCashFlowRule>();
@jakarta.annotation.Nullable List<LiquidityScheduleRow> LiquiditySchedule = new List<LiquidityScheduleRow>();
@jakarta.annotation.Nullable List<ScenarioCashFlowForecastOverride> CashFlowForecastOverrides = new List<ScenarioCashFlowForecastOverride>();
@jakarta.annotation.Nullable List<String> FactorSeries = new List<String>();


ScenarioDefinition scenarioDefinitionInstance = new ScenarioDefinition()
    .Scope(Scope)
    .Code(Code)
    .DisplayName(DisplayName)
    .Description(Description)
    .ShortCode(ShortCode)
    .ScenarioType(ScenarioType)
    .Shifts(Shifts)
    .CashFlowRules(CashFlowRules)
    .LiquiditySchedule(LiquiditySchedule)
    .CashFlowForecastOverrides(CashFlowForecastOverrides)
    .FactorSeries(FactorSeries);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
