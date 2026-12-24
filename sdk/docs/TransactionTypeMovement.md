# com.finbourne.lusid.model.TransactionTypeMovement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**movementTypes** | **String** | Movement types determine the impact of the movement on the holdings. Available values: Settlement, Traded, StockMovement, FutureCash, Commitment, Receivable, CashSettlement, CashForward, CashCommitment, CashReceivable, Accrual, CashAccrual, ForwardFx, CashFxForward, Carry, CarryAsPnl, VariationMargin, Capital, Fee, LimitAdjustment, BalanceAdjustment, Deferred, CashDeferred, VariationMarginAccrued. | [default to String]
**side** | **String** | The Side determines which of the fields from our transaction are used to generate the Movement. Side1 means the &#39;security&#39; side of the transaction, ie the Instrument and Units; Side2 means the &#39;cash&#39; side, ie the Total Consideration | [default to String]
**direction** | **Integer** |  A multiplier to apply to Transaction amounts; the values are -1 to indicate to reverse the signs and 1 to indicate to use the signed values from the Transaction directly. For a typical Transaction with unsigned values, 1 means increase, -1 means decrease | [default to Integer]
**properties** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | The properties associated with the underlying Movement | [optional] [default to Map<String, PerpetualProperty>]
**mappings** | [**List&lt;TransactionTypePropertyMapping&gt;**](TransactionTypePropertyMapping.md) | This allows you to map a transaction property to a property on the underlying holding | [optional] [default to List<TransactionTypePropertyMapping>]
**name** | **String** | The movement name (optional) | [optional] [default to String]
**movementOptions** | **List&lt;String&gt;** | Allows extra specifications for the movement. The options currently available are &#39;DirectAdjustment&#39;, &#39;IncludesTradedInterest&#39;, &#39;Virtual&#39;, &#39;Income&#39;, &#39;Expense&#39;, &#39;Bought&#39;, &#39;Sold&#39;, &#39;Coupon&#39;, &#39;Dividend&#39;, &#39;Fee&#39;, &#39;Tax&#39;, &#39;TaxLotAdjustment&#39;, &#39;Registry&#39; and &#39;ReturnOfCapital&#39;. More than one option may be given. A movement type of &#39;StockMovement&#39; with an option of &#39;DirectAdjusment&#39; will allow you to adjust the units of a holding without affecting its cost base. You will, therefore, be able to reflect the impact of a stock split by loading a Transaction. A movement type of &#39;Carry&#39; with the option as &#39;Expense&#39; will not impact the interest accrual for cash-type holdings such loans, loan facilities and deposits. &#39;Bought&#39; and &#39;Sold&#39; declare the direction of traded interest and are only valid alongside &#39;IncludesTradedInterest&#39; on a &#39;Carry&#39; or &#39;CarryAsPnl&#39; movement; without them the direction is inferred from the sign of the amount. &#39;Coupon&#39; and &#39;Dividend&#39; declare the kind of income and are valid alongside &#39;Income&#39; for the gross income line, or alongside &#39;Fee&#39; or &#39;Tax&#39; on a &#39;Carry&#39; or &#39;CarryAsPnl&#39; movement for a charge taken out of that income, such as withholding tax on a dividend. &#39;Fee&#39; and &#39;Tax&#39; declare the kind of charge and are valid on &#39;Fee&#39;, &#39;Capital&#39;, &#39;Carry&#39; and &#39;CarryAsPnl&#39; movements; on a &#39;Carry&#39; or &#39;CarryAsPnl&#39; movement they must be declared alongside &#39;Expense&#39;, &#39;Coupon&#39; or &#39;Dividend&#39;, and they cannot be combined with &#39;Income&#39; or &#39;IncludesTradedInterest&#39;. &#39;Income&#39;, &#39;Expense&#39; and &#39;IncludesTradedInterest&#39; are mutually exclusive, as are &#39;Bought&#39; and &#39;Sold&#39;, &#39;Coupon&#39; and &#39;Dividend&#39;, and &#39;Fee&#39; and &#39;Tax&#39;. &#39;TaxLotAdjustment&#39; is valid only on its own on a &#39;StockMovement&#39;. It sets the amortised cost of the tax lot named by &#39;Transaction/default/TargetTaxlotId&#39;, or of each of the holding&#39;s open lots when no lot is named, from &#39;Transaction/default/TargetAmortisedCostPerUnit&#39; or &#39;Transaction/default/TargetIncomeToAmortisePerUnit&#39;, anchored at the transaction&#39;s date or, given in &#39;Transaction/default/AmortisationAnchorDate&#39; for a named lot, at the lot&#39;s amortisation start date, and books no units, cost or cash. An amortised cost per unit given for a whole holding is apportioned across its open lots pro rata by their amortised cost, so the lots sum to the figure. An income per unit given for a whole holding is not apportioned: each lot takes it from its own anchor, on its own units. The outcome is reported on the output transaction as &#39;Transaction/system/TaxLotAdjustmentResult&#39;. &#39;Registry&#39; applies the movement to the portfolio&#39;s registry collection, where the partner register lines of a partnership live, instead of its holdings: the line takes the units, cost and capital balances but is never a holding, is never valued and never appears in the holdings output. It is valid only on a movement type that includes &#39;Traded&#39;, such as &#39;StockMovement&#39;; declared beside &#39;Virtual&#39; on a zero-unit movement with holding property deltas it moves the line&#39;s capital balances without booking cost. &#39;ReturnOfCapital&#39; is valid only alongside &#39;Registry&#39;, and not with &#39;Virtual&#39;. It books the cost the movement takes off a partner register line to the &#39;CA_Capital&#39; economic bucket in place of &#39;NA_Cost&#39;: the partners&#39; capital a fund returns, so that a valuation lowers NAV by the amount paid. | [optional] [default to List<String>]
**settlementDateOverride** | **String** | Optional property key that must be in the Transaction domain when specified. When the movement is processed and the transaction has this property set to a valid date, then the property value will override the SettlementDate of the transaction. | [optional] [default to String]
**condition** | **String** | The condition that the transaction must satisfy to generate the movement, such as: Portfolio.BaseCurrency eq &#39;GBP&#39;. The condition can contain fields and properties from transactions and portfolios, and the fund and NAV type being processed as Fund.Id.Scope, Fund.Id.Code and NavType.Code, which are absent outside a fund NAV type, so only &#39;not exists&#39; is true there. If no condition is provided, the movement will apply for all transactions of this type. | [optional] [default to String]
**settlementMode** | **String** | Configures how movements should settle. Allowed values: &#39;Internal&#39; and &#39;External&#39;. A movement with &#39;Internal&#39; settlement mode will settle automatically on the contractual settlement date regardlesss of portfolio configuration or settlement instruction. An &#39;External&#39; movement can be settled automatically or by a settlement instruction. Available values: Internal, External. | [optional] [default to String]
**calculateTradeDateToSettlementFxPnL** | **Boolean** | Configures whether Trade To Settlement Date Realised Gain Loss should be calculated. This overrides the value set at the Portfolio level.If null, then the Portfolio Settlement Configuration TradeToSettlementDateRealisedFxPnl setting will be used.If false, then no TradeToSettlementDateRealisedFxPnl will apply for this movement and if true, then TradeToSettlementDateRealisedFxPnlwill be calculated for this movement. | [optional] [default to Boolean]
**custodianAccountType** | **String** | The type of custodian account this movement targets, e.g. Cash or Margin. Free text, optional. | [optional] [default to String]
**accountSelector** | **String** | An optional selector expression used to identify the specific account this movement targets. Available values: From, To. | [optional] [default to String]
**holdingPropertyDeltas** | [**List&lt;HoldingPropertyDelta&gt;**](HoldingPropertyDelta.md) | An optional list of running balances on the holding that this movement adjusts, for example the committed, funded and unfunded capital balances maintained by the private equity transaction types. Each delta names the balance to adjust, the transaction field that sources the adjustment amount, and the direction in which to apply it. | [optional] [default to List<HoldingPropertyDelta>]

```java
import com.finbourne.lusid.model.TransactionTypeMovement;
import java.util.*;
import java.lang.System;
import java.net.URI;

String MovementTypes = "example MovementTypes";
String Side = "example Side";
Integer Direction = new Integer("100.00");
@jakarta.annotation.Nullable Map<String, PerpetualProperty> Properties = new Map<String, PerpetualProperty>();
@jakarta.annotation.Nullable List<TransactionTypePropertyMapping> Mappings = new List<TransactionTypePropertyMapping>();
@jakarta.annotation.Nullable String Name = "example Name";
@jakarta.annotation.Nullable List<String> MovementOptions = new List<String>();
@jakarta.annotation.Nullable String SettlementDateOverride = "example SettlementDateOverride";
@jakarta.annotation.Nullable String Condition = "example Condition";
@jakarta.annotation.Nullable String SettlementMode = "example SettlementMode";
@jakarta.annotation.Nullable Boolean CalculateTradeDateToSettlementFxPnL = true;
@jakarta.annotation.Nullable String CustodianAccountType = "example CustodianAccountType";
@jakarta.annotation.Nullable String AccountSelector = "example AccountSelector";
@jakarta.annotation.Nullable List<HoldingPropertyDelta> HoldingPropertyDeltas = new List<HoldingPropertyDelta>();


TransactionTypeMovement transactionTypeMovementInstance = new TransactionTypeMovement()
    .MovementTypes(MovementTypes)
    .Side(Side)
    .Direction(Direction)
    .Properties(Properties)
    .Mappings(Mappings)
    .Name(Name)
    .MovementOptions(MovementOptions)
    .SettlementDateOverride(SettlementDateOverride)
    .Condition(Condition)
    .SettlementMode(SettlementMode)
    .CalculateTradeDateToSettlementFxPnL(CalculateTradeDateToSettlementFxPnL)
    .CustodianAccountType(CustodianAccountType)
    .AccountSelector(AccountSelector)
    .HoldingPropertyDeltas(HoldingPropertyDeltas);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
