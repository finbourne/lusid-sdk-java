# com.finbourne.lusid.model.LoanOptions
Options for loan facilities and their contracts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enhancedRounding** | **Boolean** | If true, loan facility figures are kept at full precision. A principal repayment that pays a contract down to  within its currency&#39;s smallest unit (for example, under a cent) repays it in full: the leftover below that  precision, the contract&#39;s remaining limit and the undrawn commitment are written off, so the position closes  rather than staying open with a fraction of a cent, and a term facility repaid to that precision has its  remaining units and limit booked out. A facility trade&#39;s share of each contract is also computed without  rounding dust. If false, these figures are calculated as before. Defaults to false. | [optional] [default to Boolean]
**preciseInterestCalculation** | **Boolean** | If true, loan interest payments follow the principal that earned the interest. A principal repayment made  without interest holds back the interest that principal has earned in the current interest period, and that  interest is paid on the next scheduled interest date. A later repayment with interest, or a partial rollover  with interest, in the same period then pays interest only on the principal it repays. If false, interest is  calculated as before. Defaults to false. | [optional] [default to Boolean]
**updateCostAtZeroForPik** | **Boolean** | If true, a loan interest capitalisation does not change the position&#39;s cost: the capitalised principal is carried  at zero cost rather than at par, while balance and units move as before. Defaults to false. | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.LoanOptions;
import java.util.*;
import java.lang.System;
import java.net.URI;

Boolean EnhancedRounding = true;
Boolean PreciseInterestCalculation = true;
Boolean UpdateCostAtZeroForPik = true;


LoanOptions loanOptionsInstance = new LoanOptions()
    .EnhancedRounding(EnhancedRounding)
    .PreciseInterestCalculation(PreciseInterestCalculation)
    .UpdateCostAtZeroForPik(UpdateCostAtZeroForPik);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
