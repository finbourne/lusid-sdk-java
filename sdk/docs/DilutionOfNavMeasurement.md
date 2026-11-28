# com.finbourne.lusid.model.DilutionOfNavMeasurement
How the dilution of NAV a net cashflow causes was measured for a DilutionOfNav swing trigger or tier basis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **String** | The side the net cashflow trades at: Offer for a net inflow, Bid for a net outflow. | [default to String]
**struckNav** | **java.math.BigDecimal** | The fund&#39;s NAV as struck, the sum of its share classes&#39; NAVs in the fund currency. The spread is measured from it. | [optional] [default to java.math.BigDecimal]
**sideNavIncNdc** | **java.math.BigDecimal** | The fund&#39;s NAV at that side including notional dealing costs, in the fund currency, built from the market values and dealing costs the strike summed over its holdings. Absent when it could not be priced or the NAV type&#39;s valuation recipe does not publish it. | [optional] [default to java.math.BigDecimal]
**spreadToSidePct** | **java.math.BigDecimal** | The spread from the struck NAV to the side as a percentage of the side: |side - struck| / side x 100. Absent when the side could not be priced. | [optional] [default to java.math.BigDecimal]
**previousNav** | **java.math.BigDecimal** | The previous valuation point&#39;s NAV the dilution is a percentage of. Absent when there is none. | [optional] [default to java.math.BigDecimal]
**measure** | **java.math.BigDecimal** | The dilution of NAV: the net cashflow&#39;s magnitude times the spread to the side, as a percentage of the previous NAV. Absent when it could not be measured. | [optional] [default to java.math.BigDecimal]
**withheld** | **Boolean** | Whether the swing decision was withheld because the side could not be priced. A withheld decision blocks finalisation until a pricingMethodologyOverride is submitted. | [default to Boolean]
**note** | **String** | Why the dilution could not be measured. Absent when it was. | [optional] [default to String]

```java
import com.finbourne.lusid.model.DilutionOfNavMeasurement;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Side = "example Side";
@jakarta.annotation.Nullable java.math.BigDecimal StruckNav = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal SideNavIncNdc = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal SpreadToSidePct = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal PreviousNav = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable java.math.BigDecimal Measure = new java.math.BigDecimal("100.00");
Boolean Withheld = true;
@jakarta.annotation.Nullable String Note = "example Note";


DilutionOfNavMeasurement dilutionOfNavMeasurementInstance = new DilutionOfNavMeasurement()
    .Side(Side)
    .StruckNav(StruckNav)
    .SideNavIncNdc(SideNavIncNdc)
    .SpreadToSidePct(SpreadToSidePct)
    .PreviousNav(PreviousNav)
    .Measure(Measure)
    .Withheld(Withheld)
    .Note(Note);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
