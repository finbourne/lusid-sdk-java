# com.finbourne.lusid.model.RepurchaseOfferEvent
Representation of a repurchase offer corporate action.  Represents an offer by the issuer to repurchase its own shares from a shareholder at a given price.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | Payment date of the event.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**marketDeadlineDate** | [**OffsetDateTime**](OffsetDateTime.md) | Date set by the issuer or by an agent of the issuer as the latest date to respond to the offer. Must be before or equal to the PaymentDate.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**repurchaseQuantity** | **java.math.BigDecimal** | Optional.  The quantity of the security that the offer announces across all holders.  It does not scale the booking of a holder, which follows the units that the holder instructed.  If not set, nothing is booked for a holding with no election instruction, under any election. | [optional] [default to java.math.BigDecimal]
**cashOfferElections** | [**List&lt;CashOfferElection&gt;**](CashOfferElection.md) | List of possible CashOfferElections for this event.    - The event requires at least one election of any type.    - Any number of CashOfferElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [default to List<CashOfferElection>]
**lapseElections** | [**List&lt;LapseElection&gt;**](LapseElection.md) | List of possible LapseElections for this event. Allows the user to opt out of the offer.    - The event requires at least one election of any type.    - Any number of LapseElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [default to List<LapseElection>]
**tenderOfferElections** | [**List&lt;TenderOfferElection&gt;**](TenderOfferElection.md) | List of possible TenderOfferElections for this event.    - The event requires at least one election of any type.    - Any number of TenderOfferElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [default to List<TenderOfferElection>]
**prorationRate** | **java.math.BigDecimal** | The share of the units each holder instructed that the offeror accepts.  Defaults to 1 if not set. Must be greater than 0 and less than or equal to 1.  An entry in ElectionProrationRates replaces it for that election. | [optional] [default to java.math.BigDecimal]
**responseDeadlineDate** | [**OffsetDateTime**](OffsetDateTime.md) | Date set by the account servicer as the latest date to respond to the offer.  Optional. If set, must be before or equal to MarketDeadlineDate.  Defaults to MarketDeadlineDate if not set. | [optional] [default to OffsetDateTime]
**earlyResponseDeadline** | [**OffsetDateTime**](OffsetDateTime.md) | Optional CTEN early-tender deadline. If set, must be on or before ResponseDeadlineDate.  Used for bond tender offers where early tenders attract a premium. | [optional] [default to OffsetDateTime]
**minPieceSize** | **java.math.BigDecimal** | Bond-specific minimum instructable face amount. Optional.  Must be strictly positive when set. | [optional] [default to java.math.BigDecimal]
**minIncrement** | **java.math.BigDecimal** | Bond-specific increment above MinPieceSize. Optional.  When set, MinPieceSize must also be set. Must be strictly positive. | [optional] [default to java.math.BigDecimal]
**accruedInterestPerUnit** | **java.math.BigDecimal** | Optional per-unit accrued interest on the accepted face amount, from the last coupon date  up to (but excluding) PaymentDate. Bond-like instruments only. If left empty,  resolves it internally at event time from the bond&#39;s coupon schedule and market data. | [optional] [default to java.math.BigDecimal]
**consentAndTenderElections** | [**List&lt;ConsentAndTenderElection&gt;**](ConsentAndTenderElection.md) | List of possible consent-and-tender elections for this event (CTEN) — tender the holding and grant consent together.    - The event requires at least one election of any type.    - Any number of ConsentAndTenderElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] [default to List<ConsentAndTenderElection>]
**consentGrantedElections** | [**List&lt;ConsentGrantedElection&gt;**](ConsentGrantedElection.md) | List of possible consent-granted elections for this event (CONY) — vote in favour, optionally attracting a consent fee.    - The event requires at least one election of any type.    - Any number of ConsentGrantedElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] [default to List<ConsentGrantedElection>]
**consentDeniedElections** | [**List&lt;ConsentDeniedElection&gt;**](ConsentDeniedElection.md) | List of possible consent-denied elections for this event (CONN) — vote against the proposal.    - The event requires at least one election of any type.    - Any number of ConsentDeniedElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] [default to List<ConsentDeniedElection>]
**abstainElections** | [**List&lt;AbstainElection&gt;**](AbstainElection.md) | List of possible abstain elections for this event (ABST) — decline to vote on the consent.    - The event requires at least one election of any type.    - Any number of AbstainElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] [default to List<AbstainElection>]
**unknownProceedsElections** | [**List&lt;UnknownProceedsElection&gt;**](UnknownProceedsElection.md) | List of possible unknown-proceeds elections for this event (UNKNOWN) — the outturn is not yet known.    - The event requires at least one election of any type.    - Any number of UnknownProceedsElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] [default to List<UnknownProceedsElection>]
**securityOfferElections** | [**List&lt;SecurityOfferElection&gt;**](SecurityOfferElection.md) | List of possible security-offer elections for this event (SECU). The accepted units are paid out  in securities rather than cash.    - The event requires at least one election of any type.    - Any number of SecurityOfferElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen.    - NewInstrument is required on the event when any of these is present. | [optional] [default to List<SecurityOfferElection>]
**cashAndSecurityOfferElections** | [**List&lt;CashAndSecurityOfferElection&gt;**](CashAndSecurityOfferElection.md) | List of possible cash-and-security-offer elections for this event (CASE). The accepted units are  paid out as a mix of cash and securities, with CostFactor splitting the book cost between them.    - The event requires at least one election of any type.    - Any number of CashAndSecurityOfferElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen.    - NewInstrument is required on the event when any of these is present. | [optional] [default to List<CashAndSecurityOfferElection>]
**newInstrument** | [**NewInstrument**](NewInstrument.md) |  | [optional] [default to NewInstrument]
**fractionalUnitsCashPrice** | **java.math.BigDecimal** | The cash price per unit paid in lieu of a fractional securities entitlement. SECU and CASE only. | [optional] [default to java.math.BigDecimal]
**fractionalUnitsCashCurrency** | **String** | The currency of the cash paid in lieu of fractionalUnits. | [optional] [default to String]
**fractionalUnitsRoundingConvention** | **String** | The convention used to round the fractional units entitlement. Defaults to Floor. Available values: Floor, Ceiling, RoundHalfUp, RoundHalfDown, RoundToDecimalPlaces, BuyUp, BankerRounding. | [optional] [default to String]
**fractionalUnitsDecimalPlaces** | **Integer** | The number of decimal places to round to when FractionalUnitsRoundingConvention is RoundToDecimalPlaces. | [optional] [default to Integer]
**electionProrationRates** | [**List&lt;ElectionProrationRate&gt;**](ElectionProrationRate.md) | Optional proration rates per election, keyed by election key. An entry replaces ProrationRate for that  election. An election without an entry uses ProrationRate. Each key must name a CashOffer, TenderOffer,  ConsentAndTender, SecurityOffer or CashAndSecurityOffer election of this event, one time, with a rate  that is greater than 0 and less than or equal to 1. | [optional] [default to List<ElectionProrationRate>]
**acceptedQuantityRounding** | **String** | How the accepted quantity is placed on the tradable lot that MinPieceSize and MinIncrement set. RoundDown  rounds it down to the lot, or to a whole unit when no lot size is given, and the remainder stays in the  holding. CashInLieu accepts the unrounded quantity. When omitted, a quantity that is off the lot, or below  MinPieceSize, accepts nothing. Available values: RoundDown, CashInLieu. | [optional] [default to String]

```java
import com.finbourne.lusid.model.RepurchaseOfferEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime PaymentDate = OffsetDateTime.now();
OffsetDateTime MarketDeadlineDate = OffsetDateTime.now();
@jakarta.annotation.Nullable java.math.BigDecimal RepurchaseQuantity = new java.math.BigDecimal("100.00");
List<CashOfferElection> CashOfferElections = new List<CashOfferElection>();
List<LapseElection> LapseElections = new List<LapseElection>();
List<TenderOfferElection> TenderOfferElections = new List<TenderOfferElection>();
java.math.BigDecimal ProrationRate = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable OffsetDateTime ResponseDeadlineDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime EarlyResponseDeadline = OffsetDateTime.now();
@jakarta.annotation.Nullable java.math.BigDecimal MinPieceSize = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal MinIncrement = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal AccruedInterestPerUnit = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable List<ConsentAndTenderElection> ConsentAndTenderElections = new List<ConsentAndTenderElection>();
@jakarta.annotation.Nullable List<ConsentGrantedElection> ConsentGrantedElections = new List<ConsentGrantedElection>();
@jakarta.annotation.Nullable List<ConsentDeniedElection> ConsentDeniedElections = new List<ConsentDeniedElection>();
@jakarta.annotation.Nullable List<AbstainElection> AbstainElections = new List<AbstainElection>();
@jakarta.annotation.Nullable List<UnknownProceedsElection> UnknownProceedsElections = new List<UnknownProceedsElection>();
@jakarta.annotation.Nullable List<SecurityOfferElection> SecurityOfferElections = new List<SecurityOfferElection>();
@jakarta.annotation.Nullable List<CashAndSecurityOfferElection> CashAndSecurityOfferElections = new List<CashAndSecurityOfferElection>();
NewInstrument NewInstrument = new NewInstrument();
@jakarta.annotation.Nullable java.math.BigDecimal FractionalUnitsCashPrice = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable String FractionalUnitsCashCurrency = "example FractionalUnitsCashCurrency";
@jakarta.annotation.Nullable String FractionalUnitsRoundingConvention = "example FractionalUnitsRoundingConvention";
@jakarta.annotation.Nullable Integer FractionalUnitsDecimalPlaces = new Integer("100.00");
@jakarta.annotation.Nullable List<ElectionProrationRate> ElectionProrationRates = new List<ElectionProrationRate>();
@jakarta.annotation.Nullable String AcceptedQuantityRounding = "example AcceptedQuantityRounding";


RepurchaseOfferEvent repurchaseOfferEventInstance = new RepurchaseOfferEvent()
    .PaymentDate(PaymentDate)
    .MarketDeadlineDate(MarketDeadlineDate)
    .RepurchaseQuantity(RepurchaseQuantity)
    .CashOfferElections(CashOfferElections)
    .LapseElections(LapseElections)
    .TenderOfferElections(TenderOfferElections)
    .ProrationRate(ProrationRate)
    .ResponseDeadlineDate(ResponseDeadlineDate)
    .EarlyResponseDeadline(EarlyResponseDeadline)
    .MinPieceSize(MinPieceSize)
    .MinIncrement(MinIncrement)
    .AccruedInterestPerUnit(AccruedInterestPerUnit)
    .ConsentAndTenderElections(ConsentAndTenderElections)
    .ConsentGrantedElections(ConsentGrantedElections)
    .ConsentDeniedElections(ConsentDeniedElections)
    .AbstainElections(AbstainElections)
    .UnknownProceedsElections(UnknownProceedsElections)
    .SecurityOfferElections(SecurityOfferElections)
    .CashAndSecurityOfferElections(CashAndSecurityOfferElections)
    .NewInstrument(NewInstrument)
    .FractionalUnitsCashPrice(FractionalUnitsCashPrice)
    .FractionalUnitsCashCurrency(FractionalUnitsCashCurrency)
    .FractionalUnitsRoundingConvention(FractionalUnitsRoundingConvention)
    .FractionalUnitsDecimalPlaces(FractionalUnitsDecimalPlaces)
    .ElectionProrationRates(ElectionProrationRates)
    .AcceptedQuantityRounding(AcceptedQuantityRounding);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
