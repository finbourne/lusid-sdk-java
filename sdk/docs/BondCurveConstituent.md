# com.finbourne.lusid.model.BondCurveConstituent
One bond of a BondCurveData: which bond it is, its price, and optionally the band inside which a miss by  the fitted curve costs nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instrumentIdentifiers** | **Map&lt;String, String&gt;** | The identifiers of a mastered bond, written as on a transaction: a map from an identifier key such as  &#39;Instrument/default/Isin&#39; to its value. Several identifiers can be given. The definition of the bond is  read from the instrument master when the curve is built, at the effective date and as-at time of the  valuation, and the identifiers are resolved as they are for a transaction, in the instrument scopes of  the curve. Identifiers that match no instrument, or more than one, fail the curve.  At most 10 identifiers, each key and each value at most 256 characters long.  Give exactly one of &#x60;instrumentIdentifiers&#x60; and &#x60;instrument&#x60;. | [optional] [default to Map<String, String>]
**instrument** | [**LusidInstrument**](LusidInstrument.md) |  | [optional] [default to LusidInstrument]
**quote** | [**MarketQuote**](MarketQuote.md) |  | [optional] [default to MarketQuote]
**bidOfferSpread** | **java.math.BigDecimal** | The full width of the band from bid to offer, in the units of the quote, centred on the quote.  A quote of 97.10 with a spread of 0.50 gives a band of 96.85 to 97.35.  Cannot be given together with &#x60;bid&#x60; or &#x60;ask&#x60;. When no band is given, the fit tolerance of the curve applies. | [optional] [default to java.math.BigDecimal]
**bid** | [**MarketQuote**](MarketQuote.md) |  | [optional] [default to MarketQuote]
**ask** | [**MarketQuote**](MarketQuote.md) |  | [optional] [default to MarketQuote]

```java
import com.finbourne.lusid.model.BondCurveConstituent;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable Map<String, String> InstrumentIdentifiers = new Map<String, String>();
LusidInstrument Instrument = new LusidInstrument();
MarketQuote Quote = new MarketQuote();
@jakarta.annotation.Nullable java.math.BigDecimal BidOfferSpread = new java.math.BigDecimal("100.00");
MarketQuote Bid = new MarketQuote();
MarketQuote Ask = new MarketQuote();


BondCurveConstituent bondCurveConstituentInstance = new BondCurveConstituent()
    .InstrumentIdentifiers(InstrumentIdentifiers)
    .Instrument(Instrument)
    .Quote(Quote)
    .BidOfferSpread(BidOfferSpread)
    .Bid(Bid)
    .Ask(Ask);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
