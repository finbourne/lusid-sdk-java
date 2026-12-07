# com.finbourne.lusid.model.PricingMethodologyAudit
The working behind a share class's dealing price: the net cashflow it was decided on, the spread applied and  what the methodology alone proposed, with how any Market swing triggers were evaluated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**netCashflow** | **java.math.BigDecimal** | The fund&#39;s net dealing cashflow for the valuation point, in the fund currency. An inflow is positive and an outflow negative. | [default to java.math.BigDecimal]
**netCashflowPctOfNav** | **java.math.BigDecimal** | The net cashflow as a percentage of the previous valuation point&#39;s NAV. Absent when there is no previous NAV to measure it against. | [optional] [default to java.math.BigDecimal]
**spreadsApplied** | [**SwingSpreadApplied**](SwingSpreadApplied.md) |  | [optional] [default to SwingSpreadApplied]
**engineProposal** | [**PricingMethodologyEngineProposal**](PricingMethodologyEngineProposal.md) |  | [default to PricingMethodologyEngineProposal]
**override** | [**PricingMethodologyOverride**](PricingMethodologyOverride.md) |  | [optional] [default to PricingMethodologyOverride]
**inflowTrigger** | [**SwingTriggerEvaluation**](SwingTriggerEvaluation.md) |  | [optional] [default to SwingTriggerEvaluation]
**outflowTrigger** | [**SwingTriggerEvaluation**](SwingTriggerEvaluation.md) |  | [optional] [default to SwingTriggerEvaluation]
**dealingFlows** | [**DealingFlowSummary**](DealingFlowSummary.md) |  | [optional] [default to DealingFlowSummary]
**estimateValuation** | [**EstimateValuation**](EstimateValuation.md) |  | [optional] [default to EstimateValuation]
**approvalStatus** | **String** | Where a manually approved swing decision stands. Pending until a manager approves or overrides the engine&#39;s proposal, or when the proposal has changed since the decision was taken; Approved when the decision equals the proposal; Overridden when it differs. Under an Instructed swing policy, Pending until an instruction is recorded and Instructed once it is. Absent when the swing policy approves automatically. | [optional] [default to String]
**dealingLinesNotValued** | [**List&lt;DealingLineNotValued&gt;**](DealingLineNotValued.md) | The dealing lines read for the swing decision that could not be valued into the share class currency: an amount in a currency that is neither the fund&#39;s nor any share class&#39;s, or a weight-only line. While any are present and no pricingMethodologyOverride has been submitted, no swing decision is taken, the dealing price is absent and the valuation point cannot be finalised; under an override the override&#39;s price stands and the lines remain listed here. Under an Instructed swing policy the lines are listed for information and withhold nothing, as no decision is taken from the net cashflow they are missing from. Absent when every line was valued or the methodology does not swing. | [optional] [default to List<DealingLineNotValued>]
**completeness** | [**DealingBookCompleteness**](DealingBookCompleteness.md) |  | [optional] [default to DealingBookCompleteness]
**dilutionOfNav** | [**DilutionOfNavMeasurement**](DilutionOfNavMeasurement.md) |  | [optional] [default to DilutionOfNavMeasurement]
**decisionBasis** | **String** | Instructed when the fund&#39;s swing policy is instructed, so the engine made no proposal and the dealing price moves only on a manager&#39;s instruction. Absent when the engine decides by the fund&#39;s rules. | [optional] [default to String]
**sideHoldingsNotPriced** | [**List&lt;SideHoldingNotPriced&gt;**](SideHoldingNotPriced.md) | The holdings the bid or offer side could not price, for each side the NAV type&#39;s recipe has its own market rules for. One unpriced holding leaves that side&#39;s price absent for every share class, so each entry names the holding, its units, the side, the recipe rules it was looked for in and the market data that was missing. A short position, which leaves both sides unpublished, is listed too. Absent when every holding was priced on both sides. | [optional] [default to List<SideHoldingNotPriced>]
**sideHoldingsReadAtMid** | [**List&lt;SideHoldingReadAtMid&gt;**](SideHoldingReadAtMid.md) | The holdings whose own price the bid or offer side read at mid or derived from mid, for each side the NAV type&#39;s recipe has its own market rules for: the side&#39;s missing price policy took the mid price, a rule in the side&#39;s market rules itself reads the mid field, or a Spread rule derived the price from mid. Curves, volatility surfaces and yield quotes read at mid are listed in sideMarketDataReadAtMid, not here. Absent when no holding&#39;s price on a side was the mid price or derived from it. | [optional] [default to List<SideHoldingReadAtMid>]
**sideMarketDataReadAtMid** | [**List&lt;SideMarketDataReadAtMid&gt;**](SideMarketDataReadAtMid.md) | The curves, volatility surfaces and yield or rate quotes the bid or offer side read at their mid values, for each side the NAV type&#39;s recipe has its own market rules for. Each is listed once for the side, with how many holdings depend on it, however many those are. A holding that depends on one is valued on that side with mid market data behind its price, so its value there is not wholly a side value. Absent when neither side read any at mid. | [optional] [default to List<SideMarketDataReadAtMid>]

```java
import com.finbourne.lusid.model.PricingMethodologyAudit;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal NetCashflow = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal NetCashflowPctOfNav = new java.math.BigDecimal("100.00");
SwingSpreadApplied SpreadsApplied = new SwingSpreadApplied();
PricingMethodologyEngineProposal EngineProposal = new PricingMethodologyEngineProposal();
PricingMethodologyOverride Override = new PricingMethodologyOverride();
SwingTriggerEvaluation InflowTrigger = new SwingTriggerEvaluation();
SwingTriggerEvaluation OutflowTrigger = new SwingTriggerEvaluation();
DealingFlowSummary DealingFlows = new DealingFlowSummary();
EstimateValuation EstimateValuation = new EstimateValuation();
@jakarta.annotation.Nullable String ApprovalStatus = "example ApprovalStatus";
@jakarta.annotation.Nullable List<DealingLineNotValued> DealingLinesNotValued = new List<DealingLineNotValued>();
DealingBookCompleteness Completeness = new DealingBookCompleteness();
DilutionOfNavMeasurement DilutionOfNav = new DilutionOfNavMeasurement();
@jakarta.annotation.Nullable String DecisionBasis = "example DecisionBasis";
@jakarta.annotation.Nullable List<SideHoldingNotPriced> SideHoldingsNotPriced = new List<SideHoldingNotPriced>();
@jakarta.annotation.Nullable List<SideHoldingReadAtMid> SideHoldingsReadAtMid = new List<SideHoldingReadAtMid>();
@jakarta.annotation.Nullable List<SideMarketDataReadAtMid> SideMarketDataReadAtMid = new List<SideMarketDataReadAtMid>();


PricingMethodologyAudit pricingMethodologyAuditInstance = new PricingMethodologyAudit()
    .NetCashflow(NetCashflow)
    .NetCashflowPctOfNav(NetCashflowPctOfNav)
    .SpreadsApplied(SpreadsApplied)
    .EngineProposal(EngineProposal)
    .Override(Override)
    .InflowTrigger(InflowTrigger)
    .OutflowTrigger(OutflowTrigger)
    .DealingFlows(DealingFlows)
    .EstimateValuation(EstimateValuation)
    .ApprovalStatus(ApprovalStatus)
    .DealingLinesNotValued(DealingLinesNotValued)
    .Completeness(Completeness)
    .DilutionOfNav(DilutionOfNav)
    .DecisionBasis(DecisionBasis)
    .SideHoldingsNotPriced(SideHoldingsNotPriced)
    .SideHoldingsReadAtMid(SideHoldingsReadAtMid)
    .SideMarketDataReadAtMid(SideMarketDataReadAtMid);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
