# com.finbourne.lusid.model.ShareClassClosure
What became of a share class's residual NAV at a valuation point where it holds no units in issue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**residualNav** | **java.math.BigDecimal** | The NAV the share class carried at the valuation point after its dealing, P&amp;L and fees, before any write-off, in the fund currency. | [default to java.math.BigDecimal]
**shareClassCcyResidualNav** | **java.math.BigDecimal** | The residual NAV in the share class currency. The closure tolerance is measured against the fund currency residual, not this one. | [default to java.math.BigDecimal]
**status** | **String** | What became of the residual: &#39;WrittenOff&#39; (within the tolerance and moved to the fund, leaving the class at a NAV of zero), &#39;AboveTolerance&#39; (the class keeps it and the valuation point carries a diagnostic), &#39;ClassKeyedBalances&#39; (the class still carries a holding keyed by it other than its own units line at zero, or a fee accrual struck at the valuation point, of at least one minor unit of its currency, so nothing was written off and the valuation point carries a diagnostic naming each), &#39;ResidualAccountNotConfigured&#39; (the NAV type names no share class closure residual account, so the class keeps the residual), or &#39;NoReceivingShareClass&#39; (no share class holding units can take the residual, so the class keeps it and it is written off at the first later valuation point where one can). | [default to String]
**residualAccountCode** | **String** | The NAV type&#39;s P&amp;L account both write-off lines post to: one under the class&#39;s key, taking the residual off the class, and one at fund level, giving it to the fund. Absent where the NAV type names none. | [optional] [default to String]

```java
import com.finbourne.lusid.model.ShareClassClosure;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal ResidualNav = new java.math.BigDecimal("100.00");
java.math.BigDecimal ShareClassCcyResidualNav = new java.math.BigDecimal("100.00");
String Status = "example Status";
@jakarta.annotation.Nullable String ResidualAccountCode = "example ResidualAccountCode";


ShareClassClosure shareClassClosureInstance = new ShareClassClosure()
    .ResidualNav(ResidualNav)
    .ShareClassCcyResidualNav(ShareClassCcyResidualNav)
    .Status(Status)
    .ResidualAccountCode(ResidualAccountCode);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
