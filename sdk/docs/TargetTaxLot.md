# com.finbourne.lusid.model.TargetTaxLot
Used to specify holdings target amounts at the tax-lot level

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**units** | **java.math.BigDecimal** | The number of units of the instrument in this tax-lot. | [default to java.math.BigDecimal]
**cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**portfolioCost** | **java.math.BigDecimal** | The total cost of the tax-lot in the transaction portfolio&#39;s base currency. | [optional] [default to java.math.BigDecimal]
**price** | **java.math.BigDecimal** | The purchase price of each unit of the instrument held in this tax-lot. This forms part of the unique key required for multiple tax-lots. | [optional] [default to java.math.BigDecimal]
**purchaseDate** | [**OffsetDateTime**](OffsetDateTime.md) | The purchase date of this tax-lot. This forms part of the unique key required for multiple tax-lots. | [optional] [default to OffsetDateTime]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The settlement date of the tax-lot&#39;s opening transaction. | [optional] [default to OffsetDateTime]
**notionalCost** | **java.math.BigDecimal** | The notional cost of the tax-lot&#39;s opening transaction. | [optional] [default to java.math.BigDecimal]
**variationMargin** | **java.math.BigDecimal** | The variation margin of the tax-lot&#39;s opening transaction. | [optional] [default to java.math.BigDecimal]
**variationMarginPortfolioCcy** | **java.math.BigDecimal** | The variation margin in portfolio currency of the tax-lot&#39;s opening transaction. | [optional] [default to java.math.BigDecimal]
**amortisedCost** | **java.math.BigDecimal** | The amortised cost of the tax-lot in the settlement currency, for example a supplied amortised cost at migration. If supplied, this value seeds the tax-lot&#39;s amortised cost at the adjustment date and amortisation continues forward from it; if not supplied, the amortised cost defaults to the cost of the tax-lot. | [optional] [default to java.math.BigDecimal]
**currentFace** | **java.math.BigDecimal** | The current face of the tax-lot, i.e. its outstanding notional after any reduction by the instrument&#39;s pool factor. If supplied, this value seeds the tax-lot&#39;s current face, so that later paydowns on an asset-backed instrument reduce the cost against it; if not supplied, a tax-lot that already has a current face keeps its pool factor as its units change. | [optional] [default to java.math.BigDecimal]
**chargeableGainsTakeOn** | [**ChargeableGainsTakeOn**](ChargeableGainsTakeOn.md) |  | [optional] [default to ChargeableGainsTakeOn]
**variationMarginAccrued** | **java.math.BigDecimal** | The accrued interest already settled through variation margin on the tax-lot, in the settlement currency. | [optional] [default to java.math.BigDecimal]
**variationMarginAccruedPortfolioCcy** | **java.math.BigDecimal** | The accrued interest already settled through variation margin on the tax-lot, in the portfolio currency. | [optional] [default to java.math.BigDecimal]
**balance** | **java.math.BigDecimal** | The balance of the tax-lot in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the balance of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. | [optional] [default to java.math.BigDecimal]
**accruedInterest** | **java.math.BigDecimal** | The accrued interest of the tax-lot at the start of the effective date, in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the accrued interest of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. | [optional] [default to java.math.BigDecimal]
**suppliedEffectiveYield** | **java.math.BigDecimal** | The effective yield of the tax-lot, as an annual rate compounded on the bond&#39;s coupon frequency, for example 0.05 for 5%. If supplied, the tax-lot&#39;s cost is amortised at this yield from the adjustment date forward, in place of the yield LUSID solves, and any balance the yield leaves is recognised on the date the amortisation runs to; if not supplied, a tax-lot that already has a supplied effective yield keeps it. A yield supplied before a call or put date the tax-lot is amortised to ends with that date, after which the cost is amortised at the yield LUSID solves unless a yield is supplied on or after that date; a yield supplied on or after that date, whether or not its value has changed, is used from the day after it is supplied towards the next call, put or maturity. A valuation on the date of an adjustment that carries a yield reports no amortisation diagnostics for the tax-lot, because the tax-lot is stated on that date; this shows on a call or put date where the yield is restated, on the date a corrected yield arrives and on a take-on date. | [optional] [default to java.math.BigDecimal]
**washSaleTakeOn** | [**WashSaleTakeOn**](WashSaleTakeOn.md) |  | [optional] [default to WashSaleTakeOn]

```java
import com.finbourne.lusid.model.TargetTaxLot;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal Units = new java.math.BigDecimal("100.00");
CurrencyAndAmount Cost = new CurrencyAndAmount();
@jakarta.annotation.Nullable java.math.BigDecimal PortfolioCost = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Price = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime PurchaseDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime SettlementDate = OffsetDateTime.now();
@jakarta.annotation.Nullable java.math.BigDecimal NotionalCost = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal VariationMargin = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal VariationMarginPortfolioCcy = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal AmortisedCost = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal CurrentFace = new java.math.BigDecimal("100.00");
ChargeableGainsTakeOn ChargeableGainsTakeOn = new ChargeableGainsTakeOn();
@jakarta.annotation.Nullable java.math.BigDecimal VariationMarginAccrued = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal VariationMarginAccruedPortfolioCcy = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Balance = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal AccruedInterest = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal SuppliedEffectiveYield = new java.math.BigDecimal("100.00");
WashSaleTakeOn WashSaleTakeOn = new WashSaleTakeOn();


TargetTaxLot targetTaxLotInstance = new TargetTaxLot()
    .Units(Units)
    .Cost(Cost)
    .PortfolioCost(PortfolioCost)
    .Price(Price)
    .PurchaseDate(PurchaseDate)
    .SettlementDate(SettlementDate)
    .NotionalCost(NotionalCost)
    .VariationMargin(VariationMargin)
    .VariationMarginPortfolioCcy(VariationMarginPortfolioCcy)
    .AmortisedCost(AmortisedCost)
    .CurrentFace(CurrentFace)
    .ChargeableGainsTakeOn(ChargeableGainsTakeOn)
    .VariationMarginAccrued(VariationMarginAccrued)
    .VariationMarginAccruedPortfolioCcy(VariationMarginAccruedPortfolioCcy)
    .Balance(Balance)
    .AccruedInterest(AccruedInterest)
    .SuppliedEffectiveYield(SuppliedEffectiveYield)
    .WashSaleTakeOn(WashSaleTakeOn);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
