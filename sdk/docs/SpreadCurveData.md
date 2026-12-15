# com.finbourne.lusid.model.SpreadCurveData
A curve of spreads by tenor, to be added to a discount or projection curve.  A spread curve is not used on its own. A market data rule in a recipe that selects a rates curve names  the spread curve to add to it (see `spreadCurve` on MarketDataKeyRule and MarketDataSpecificRule),  and valuation and risk are then computed on the sum.  Between tenors the spread is interpolated linearly. Before the first tenor and after the last it is held flat.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**baseDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the spread curve was stored for. It does not move the spreads: a spread by tenor is a rolling  figure, so when the curve is added to a base curve its tenors are measured from that curve&#39;s build  date, whatever this date is. The same tenors and spreads stored with an earlier base date give the  same result. How old a spread curve may be and still be used is set by the quote interval of the  market data rule that names it, as for other market data. | [default to OffsetDateTime]
**domCcy** | **String** | The currency of the curves the spread applies to. | [default to String]
**tenors** | **List&lt;String&gt;** | The tenors at which spreads are given, in ascending order with no duplicates.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | [default to List<String>]
**spreads** | **List&lt;java.math.BigDecimal&gt;** | The spread at each tenor, as a decimal: 0.01 is 100 basis points. One for each tenor. | [default to List<java.math.BigDecimal>]
**spreadType** | **String** | The rate the spreads are added to.  ZeroRate: the zero rate at each tenor (the yield on a single cash flow at that maturity). Requires &#x60;compounding&#x60;.  ParRate: the par rate at each tenor (the coupon a bond of that maturity needs to price at 100 on the base curve).  Discount factors are rebuilt from the adjusted par rates. Requires &#x60;couponFrequency&#x60; and &#x60;dayCount&#x60;.  ForwardRate: the forward rate for a stated period starting at each tenor. Discount factors are rebuilt by  compounding the adjusted forward rates. Requires &#x60;forwardPeriod&#x60; and &#x60;dayCount&#x60;.     Supported string (enumeration) values are: [ZeroRate, ParRate, ForwardRate]. | [default to String]
**compounding** | **String** | For a ZeroRate spread: the compounding of the zero rate the spread is added to.     Supported string (enumeration) values are: [Continuous, Annual, SemiAnnual]. | [optional] [default to String]
**couponFrequency** | **String** | For a ParRate spread: the coupon period of the par bonds, as a tenor that divides a year into equal  periods, for example 6M or 1Y. | [optional] [default to String]
**dayCount** | **String** | The day count convention that turns dates into times for this curve, for example Act365F.  Required for ParRate and ForwardRate spreads. A ZeroRate spread without one uses Act365F. | [optional] [default to String]
**forwardPeriod** | **String** | For a ForwardRate spread: the period of the forward rates the spread is added to, as a tenor of whole  months or years, for example 3M. | [optional] [default to String]
**lineage** | **String** | Description of the complex market data&#39;s lineage e.g. &#39;FundAccountant_GreenQuality&#39;. | [optional] [default to String]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]

```java
import com.finbourne.lusid.model.SpreadCurveData;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime BaseDate = OffsetDateTime.now();
String DomCcy = "example DomCcy";
List<String> Tenors = new List<String>();
List<java.math.BigDecimal> Spreads = new List<java.math.BigDecimal>();
String SpreadType = "example SpreadType";
@jakarta.annotation.Nullable String Compounding = "example Compounding";
@jakarta.annotation.Nullable String CouponFrequency = "example CouponFrequency";
@jakarta.annotation.Nullable String DayCount = "example DayCount";
@jakarta.annotation.Nullable String ForwardPeriod = "example ForwardPeriod";
@jakarta.annotation.Nullable String Lineage = "example Lineage";
Version Version = new Version();


SpreadCurveData spreadCurveDataInstance = new SpreadCurveData()
    .BaseDate(BaseDate)
    .DomCcy(DomCcy)
    .Tenors(Tenors)
    .Spreads(Spreads)
    .SpreadType(SpreadType)
    .Compounding(Compounding)
    .CouponFrequency(CouponFrequency)
    .DayCount(DayCount)
    .ForwardPeriod(ForwardPeriod)
    .Lineage(Lineage)
    .Version(Version);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
