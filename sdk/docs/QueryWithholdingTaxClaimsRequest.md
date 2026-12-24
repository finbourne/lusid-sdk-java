# com.finbourne.lusid.model.QueryWithholdingTaxClaimsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioEntityIds** | [**List&lt;PortfolioEntityId&gt;**](PortfolioEntityId.md) | The portfolios and portfolio groups to list claims for. The request is refused if the caller may not read one of them, or one of their sub-holding keys. | [default to List<PortfolioEntityId>]
**tradeDateFrom** | **String** | The earliest dividend trade date to list closed claims for, as a datetime or cut label. A claim that still owes money or holds cash at the effective datetime is listed even when its trade date is earlier. Defaults to the claims of every dividend up to tradeDateTo. | [optional] [default to String]
**tradeDateTo** | **String** | The latest dividend trade date to list claims for, as a datetime or cut label. Defaults to the effective datetime, and a later date also lists up to the effective datetime. A claim is listed by the earliest trade date of its dividends, so a listed claim also shows its dividends that trade after this date. | [optional] [default to String]
**effectiveAt** | **String** | The effective datetime or cut label of the list. Each claim shows what was received and written off up to this datetime, and its age at this datetime. Defaults to the current LUSID system datetime. | [optional] [default to String]
**includeYearEnd** | **Boolean** | Whether each claim gets its yearEnd block: the claim as the last year-end of the portfolio&#39;s fund reported it. The block makes the list read each portfolio that has a fund year-end two more times, so ask for it only when it is shown. Defaults to false. | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.QueryWithholdingTaxClaimsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<PortfolioEntityId> PortfolioEntityIds = new List<PortfolioEntityId>();
@jakarta.annotation.Nullable String TradeDateFrom = "example TradeDateFrom";
@jakarta.annotation.Nullable String TradeDateTo = "example TradeDateTo";
@jakarta.annotation.Nullable String EffectiveAt = "example EffectiveAt";
Boolean IncludeYearEnd = true;


QueryWithholdingTaxClaimsRequest queryWithholdingTaxClaimsRequestInstance = new QueryWithholdingTaxClaimsRequest()
    .PortfolioEntityIds(PortfolioEntityIds)
    .TradeDateFrom(TradeDateFrom)
    .TradeDateTo(TradeDateTo)
    .EffectiveAt(EffectiveAt)
    .IncludeYearEnd(IncludeYearEnd);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
