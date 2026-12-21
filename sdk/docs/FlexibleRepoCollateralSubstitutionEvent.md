# com.finbourne.lusid.model.FlexibleRepoCollateralSubstitutionEvent
Event representing the substitution of collateral on a repurchase agreement booked as a FlexibleRepo.  One or more outgoing collateral instruments are returned by the Buyer and replaced by one or more incoming  collateral instruments provided by the Seller, without closing or modifying the repo itself.  The outgoing instruments are held on the repo until the settlement date and the incoming instruments from it,  in the units given on each CollateralIn entry or, with AdjustCollateralUnits true, in the units of equal dirty  market value on the settlement date. Optional flags allow deferral of the manufactured and cash  payments to repo maturity, and payment of the repo interest accrued to the entitlement date.  Specific to a FlexibleRepo instrument.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entitlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | Required property.  The date on which the substitution takes effect. Must be on or before the settlement date.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | Required property.  The date on which the collateral transfers settle: the outgoing instruments are held on the repo until this  date and the incoming instruments from it. Must be on or after the entitlement date and strictly before the  repo maturity date.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**collateralOut** | [**List&lt;CollateralSubstitutionConstituent&gt;**](CollateralSubstitutionConstituent.md) | The collateral instruments being removed from the repo. If omitted, every collateral instrument held on the  repo on the settlement date is substituted in full. If provided, must contain at least one entry, each of an  instrument held on the repo from before the settlement date. | [optional] [default to List<CollateralSubstitutionConstituent>]
**collateralIn** | [**List&lt;CollateralSubstitutionConstituent&gt;**](CollateralSubstitutionConstituent.md) | The collateral instruments being added to the repo. Must contain at least one entry. With AdjustCollateralUnits  true, one entry when CollateralOut is omitted, otherwise one per CollateralOut entry, paired in list order. | [default to List<CollateralSubstitutionConstituent>]
**amount** | **java.math.BigDecimal** | Not supported: must be omitted. Partial substitution of the outgoing collateral is not available; the amounts  are given on each CollateralOut and CollateralIn entry. | [optional] [default to java.math.BigDecimal]
**amountType** | **String** | Not supported: must be omitted. See Amount.  Supported string (enumeration) values are: [Percentage, Units]. Available values: Percentage, Units. | [optional] [default to String]
**adjustCollateralUnits** | **Boolean** | Required property.  If true, the units of each incoming instrument are calculated automatically on the settlement date so that  its dirty market value equals that of the outgoing instrument it replaces, and no residual cash payment is  made; the Amount on each CollateralIn entry must be omitted and is populated with the calculated units, which  are not rounded. The dirty market values are read from market data on the settlement date, including the  fixings of floating-rate collateral. If false, the incoming instruments are held in the units given on each  CollateralIn entry and the residual cash payment settles the difference in value. | [default to Boolean]
**deferCashPayment** | **Boolean** | Only valid if AdjustCollateralUnits is false. If true, the residual cash payment is deferred to repo maturity.  Defaults to false. | [optional] [default to Boolean]
**accrueDeferredCashPayment** | **Boolean** | Only valid if DeferCashPayment is true. If true, the deferred cash payment accrues interest at the repo rate  until maturity. Defaults to false. | [optional] [default to Boolean]
**payAccruedRepoInterestAtSubstitution** | **Boolean** | If true, the repo interest accrued from the repo start date to the entitlement date is paid on the settlement  date, and repo interest resets and resumes from the entitlement date to maturity. Defaults to false. | [optional] [default to Boolean]
**cashPaymentAmount** | **java.math.BigDecimal** | The cash paid on the settlement date, per unit of the FlexibleRepo held, for the difference between the dirty  market value of the incoming collateral and that of the outgoing collateral. Signed from the repo holder&#39;s  point of view: positive is received, negative is paid.  Optional. If left empty, will be resolved internally from the collateral&#39;s market value on the settlement  date, which may need market data, including the fixings of floating-rate collateral. A supplied amount must be  given when the event is first upserted: a stored event cannot be amended. Must be omitted when  AdjustCollateralUnits is true: no residual cash is paid. | [optional] [default to java.math.BigDecimal]
**cashPaymentCurrency** | **String** | The currency of CashPaymentAmount. Must be the repo currency. Required when CashPaymentAmount is supplied;  otherwise optional, and resolved internally to the repo currency alongside the amount. Must be omitted when  AdjustCollateralUnits is true. | [optional] [default to String]

```java
import com.finbourne.lusid.model.FlexibleRepoCollateralSubstitutionEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime EntitlementDate = OffsetDateTime.now();
OffsetDateTime SettlementDate = OffsetDateTime.now();
@jakarta.annotation.Nullable List<CollateralSubstitutionConstituent> CollateralOut = new List<CollateralSubstitutionConstituent>();
List<CollateralSubstitutionConstituent> CollateralIn = new List<CollateralSubstitutionConstituent>();
@jakarta.annotation.Nullable java.math.BigDecimal Amount = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String AmountType = "example AmountType";
Boolean AdjustCollateralUnits = true;
Boolean DeferCashPayment = true;
Boolean AccrueDeferredCashPayment = true;
Boolean PayAccruedRepoInterestAtSubstitution = true;
@jakarta.annotation.Nullable java.math.BigDecimal CashPaymentAmount = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String CashPaymentCurrency = "example CashPaymentCurrency";


FlexibleRepoCollateralSubstitutionEvent flexibleRepoCollateralSubstitutionEventInstance = new FlexibleRepoCollateralSubstitutionEvent()
    .EntitlementDate(EntitlementDate)
    .SettlementDate(SettlementDate)
    .CollateralOut(CollateralOut)
    .CollateralIn(CollateralIn)
    .Amount(Amount)
    .AmountType(AmountType)
    .AdjustCollateralUnits(AdjustCollateralUnits)
    .DeferCashPayment(DeferCashPayment)
    .AccrueDeferredCashPayment(AccrueDeferredCashPayment)
    .PayAccruedRepoInterestAtSubstitution(PayAccruedRepoInterestAtSubstitution)
    .CashPaymentAmount(CashPaymentAmount)
    .CashPaymentCurrency(CashPaymentCurrency);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
