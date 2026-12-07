# com.finbourne.lusid.model.SwingPolicy
The baseline a Single fund's dealing price starts from, the spreads it swings by and, for a Market swing, the  triggers that say when it swings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**baseline** | [**SwingBaseline**](SwingBaseline.md) |  | [default to SwingBaseline]
**defaultSpreadSource** | **String** | Where the swing comes from. Stored swings by the tiers in spreads. Market swings to the bid or offer that the valuation recipe of each active NAV type publishes, including notional dealing costs unless marketSwingIncludeNdc is false, when the net cashflow passes inflowTrigger or outflowTrigger. Omit it for a fund that never swings and always deals at its baseline. Available values: Stored, Market. | [optional] [default to String]
**spreads** | [**SwingSpreads**](SwingSpreads.md) |  | [optional] [default to SwingSpreads]
**inflowTrigger** | [**SwingTrigger**](SwingTrigger.md) |  | [optional] [default to SwingTrigger]
**outflowTrigger** | [**SwingTrigger**](SwingTrigger.md) |  | [optional] [default to SwingTrigger]
**approvalMode** | **String** | Who settles the swing decision a valuation point deals at. Automatic, the default, finalises the valuation point on the engine&#39;s proposal. Manual holds the proposal: the valuation point cannot be finalised until a manager has submitted a pricingMethodologyOverride on it, equal to the proposal to approve it or different to overrule it. A valuation point keeps the approval mode in force when it was struck, with the rest of its pricing methodology, so a change reaches an open valuation point only once it is struck again. Must be Automatic when defaultSpreadSource is omitted, because a price that never swings has no decision to approve. Available values: Automatic, Manual. | [optional] [default to String]
**decisionBasis** | **String** | How the swing is decided. Rules, the default, has the engine propose a swing from the net cashflow by the fund&#39;s triggers or tiers. Instructed has the engine propose nothing: the valuation point deals at its baseline until a manager&#39;s instruction is recorded as a pricingMethodologyOverride on it. An Instructed policy needs a defaultSpreadSource and takes no triggers; under Stored, each direction in spreads lists the factors an instruction to that side may swing by, each with basis Amount, lowerBoundExclusive 0 and no upperBoundInclusive; basis must be sent as Amount, and lowerBoundExclusive is 0 when left out. Its dealingEstimates are optional and never withhold the price. Under approvalMode Manual the valuation point cannot be finalised until an instruction is recorded; under Automatic it finalises at the baseline without one. Available values: Rules, Instructed. | [optional] [default to String]
**marketSwingIncludeNdc** | **Boolean** | Whether a Market swing to the bid or offer reads that side including notional dealing costs. Defaults to true when omitted. A fund with Market spreads always returns it, as true when it was omitted; other funds leave it out. Every Market swing reads it: one a trigger fires, and an override to Bid or Offer. False reads the side alone and needs no notional dealing cost table; true needs one on every active NAV type. It does not change a Bid or Offer baseline, stored spreads or how a DilutionOfNav trigger is measured, which is always to the side including notional dealing costs. Must be omitted unless defaultSpreadSource is Market. | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.SwingPolicy;
import java.util.*;
import java.lang.System;
import java.net.URI;

SwingBaseline Baseline = new SwingBaseline();
@jakarta.annotation.Nullable String DefaultSpreadSource = "example DefaultSpreadSource";
SwingSpreads Spreads = new SwingSpreads();
SwingTrigger InflowTrigger = new SwingTrigger();
SwingTrigger OutflowTrigger = new SwingTrigger();
@jakarta.annotation.Nullable String ApprovalMode = "example ApprovalMode";
@jakarta.annotation.Nullable String DecisionBasis = "example DecisionBasis";
@jakarta.annotation.Nullable Boolean MarketSwingIncludeNdc = true;


SwingPolicy swingPolicyInstance = new SwingPolicy()
    .Baseline(Baseline)
    .DefaultSpreadSource(DefaultSpreadSource)
    .Spreads(Spreads)
    .InflowTrigger(InflowTrigger)
    .OutflowTrigger(OutflowTrigger)
    .ApprovalMode(ApprovalMode)
    .DecisionBasis(DecisionBasis)
    .MarketSwingIncludeNdc(MarketSwingIncludeNdc);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
