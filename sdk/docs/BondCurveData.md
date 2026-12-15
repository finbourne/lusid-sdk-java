# com.finbourne.lusid.model.BondCurveData
A curve defined by a list of bonds, each with its price stated on the curve. LUSID fits one smooth curve to  them: by default a spline on the instantaneous forward rate with a penalty on its curvature.  A bond is named by its identifiers, and its definition is then read from the instrument master when the  curve is built, or it is given as a full definition. Prices, and bids and asks where they are known, are  always stated on the curve and never read from the quote store.  The fitted curve can be used wherever a discount or projection curve is used. It is always fitted to the  quote of each bond, whatever the pricing basis of the valuation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**baseDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the curve is for. Discount factors read from the curve are from this date. | [default to OffsetDateTime]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the prices settle on. Optional: the base date when omitted. It must not be before the base date.  It is where the fitted curve starts: its discount factor is 1 there, each quote is turned into a dirty price  on it (a clean price has the accrued interest of this date added), and each bond&#39;s cash flows after it are  discounted to it. The days from the base date to the settlement date are covered by carrying the fitted  curve back over them, so a value on the base date is the value on the settlement date carried back. | [optional] [default to OffsetDateTime]
**domCcy** | **String** | The currency of the bonds and of the curve. | [default to String]
**instrumentScopes** | **List&lt;String&gt;** | The instrument scopes in which a bond named by identifiers is looked up, as on a portfolio. The scopes  are searched in order and the default scope is searched last. When omitted or empty, only the default  scope is searched. | [optional] [default to List<String>]
**constituents** | [**List&lt;BondCurveConstituent&gt;**](BondCurveConstituent.md) | The bonds the curve is fitted to. If any of them cannot be resolved or priced, the curve fails as a whole:  no bond is left out to let the rest of the curve build. | [default to List<BondCurveConstituent>]
**lineage** | **String** | Description of the complex market data&#39;s lineage e.g. &#39;FundAccountant_GreenQuality&#39;. | [optional] [default to String]
**marketDataOptions** | [**MarketDataOptions**](MarketDataOptions.md) |  | [optional] [default to MarketDataOptions]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]

```java
import com.finbourne.lusid.model.BondCurveData;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime BaseDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime SettlementDate = OffsetDateTime.now();
String DomCcy = "example DomCcy";
@jakarta.annotation.Nullable List<String> InstrumentScopes = new List<String>();
List<BondCurveConstituent> Constituents = new List<BondCurveConstituent>();
@jakarta.annotation.Nullable String Lineage = "example Lineage";
MarketDataOptions MarketDataOptions = new MarketDataOptions();
Version Version = new Version();


BondCurveData bondCurveDataInstance = new BondCurveData()
    .BaseDate(BaseDate)
    .SettlementDate(SettlementDate)
    .DomCcy(DomCcy)
    .InstrumentScopes(InstrumentScopes)
    .Constituents(Constituents)
    .Lineage(Lineage)
    .MarketDataOptions(MarketDataOptions)
    .Version(Version);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
