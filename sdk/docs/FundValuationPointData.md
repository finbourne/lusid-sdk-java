# com.finbourne.lusid.model.FundValuationPointData
The Valuation Point Data for a Fund on a specified date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backOut** | [**Map&lt;String, FundAmount&gt;**](FundAmount.md) | Bucket of detail for the Valuation Point where data points have been &#39;backed out&#39;. | [default to Map<String, FundAmount>]
**dealing** | [**Map&lt;String, FundAmount&gt;**](FundAmount.md) | Bucket of detail for any &#39;Dealing&#39; that has occurred inside the queried period. | [default to Map<String, FundAmount>]
**pnL** | [**FundPnlBreakdown**](FundPnlBreakdown.md) |  | [default to FundPnlBreakdown]
**gav** | **java.math.BigDecimal** | The Gross Asset Value of the Fund or Share Class at the Valuation Point. This is effectively a summation of all Trial balance entries linked to accounts of types &#39;Asset&#39; and &#39;Liabilities&#39;. | [default to java.math.BigDecimal]
**fees** | [**Map&lt;String, FeeAccrual&gt;**](FeeAccrual.md) | Bucket of detail for any &#39;Fees&#39; that have been charged in the selected period. | [default to Map<String, FeeAccrual>]
**nav** | **java.math.BigDecimal** | The Net Asset Value of the Fund or Share Class at the Valuation Point. This represents the GAV with any fees applied in the period. | [default to java.math.BigDecimal]
**miscellaneous** | [**Map&lt;String, FundAmount&gt;**](FundAmount.md) | Not used directly by the LUSID engines but serves as a holding area for any custom derived data points that may be useful in, for example, fee calculations). | [optional] [default to Map<String, FundAmount>]
**previousValuationPointData** | [**PreviousFundValuationPointData**](PreviousFundValuationPointData.md) |  | [optional] [default to PreviousFundValuationPointData]
**partnershipAccounting** | [**PartnershipAccountingValuationPointData**](PartnershipAccountingValuationPointData.md) |  | [optional] [default to PartnershipAccountingValuationPointData]
**closureResidual** | **java.math.BigDecimal** | The residual NAV written off the fund&#39;s zero-unit share classes at this valuation point, in the fund currency: the sum of the classes&#39; written-off closure residuals, apportioned to the remaining classes by capital ratio as fund-level P&amp;L and recorded by system journal entry lines on the NAV type&#39;s share class closure residual account, one under each class&#39;s key and one at fund level. Zero when none was written off. | [optional] [default to java.math.BigDecimal]
**unapportionedPnl** | **java.math.BigDecimal** | The fund-level P&amp;L no share class took, accumulated over valuation points: fund P&amp;L struck while no class had a share of the fund&#39;s capital and none was known to have closed last. Fund P&amp;L struck once every class has closed goes to the share classes last to close, not here. The fund NAV carries it; the class NAVs do not. A share class&#39;s closure residual is never part of it: a residual no class can take stays on its class. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.FundValuationPointData;
import java.util.*;
import java.lang.System;
import java.net.URI;

Map<String, FundAmount> BackOut = new Map<String, FundAmount>();
Map<String, FundAmount> Dealing = new Map<String, FundAmount>();
FundPnlBreakdown PnL = new FundPnlBreakdown();
java.math.BigDecimal Gav = new java.math.BigDecimal("100.00");
Map<String, FeeAccrual> Fees = new Map<String, FeeAccrual>();
java.math.BigDecimal Nav = new java.math.BigDecimal("100.00");
@jakarta.annotation.Nullable Map<String, FundAmount> Miscellaneous = new Map<String, FundAmount>();
PreviousFundValuationPointData PreviousValuationPointData = new PreviousFundValuationPointData();
PartnershipAccountingValuationPointData PartnershipAccounting = new PartnershipAccountingValuationPointData();
java.math.BigDecimal ClosureResidual = new java.math.BigDecimal("100.00");
java.math.BigDecimal UnapportionedPnl = new java.math.BigDecimal("100.00");


FundValuationPointData fundValuationPointDataInstance = new FundValuationPointData()
    .BackOut(BackOut)
    .Dealing(Dealing)
    .PnL(PnL)
    .Gav(Gav)
    .Fees(Fees)
    .Nav(Nav)
    .Miscellaneous(Miscellaneous)
    .PreviousValuationPointData(PreviousValuationPointData)
    .PartnershipAccounting(PartnershipAccounting)
    .ClosureResidual(ClosureResidual)
    .UnapportionedPnl(UnapportionedPnl);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
