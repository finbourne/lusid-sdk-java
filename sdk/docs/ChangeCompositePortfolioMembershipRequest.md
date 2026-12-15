# com.finbourne.lusid.model.ChangeCompositePortfolioMembershipRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**fromDate** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date from which the constituent is a member of the composite portfolio. Defaults to the constituent&#39;s creation date. A date later than the constituent&#39;s creation date is accepted only when the constituent has every sub-holding key of the composite portfolio. The date must not be earlier than the end of an earlier membership of the same constituent. Must not be supplied together with ToDate. | [optional] [default to OffsetDateTime]
**toDate** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date at which the constituent&#39;s open membership of the composite portfolio ends. When supplied, FromDate must not be supplied. The constituent is a member up to but not including this date, which must be later than the date the membership starts and later than the creation date of the composite portfolio. An end is accepted only when the constituent has every sub-holding key of the composite portfolio. When not supplied, the constituent is added. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.lusid.model.ChangeCompositePortfolioMembershipRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId PortfolioId = new ResourceId();
@jakarta.annotation.Nullable OffsetDateTime FromDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime ToDate = OffsetDateTime.now();


ChangeCompositePortfolioMembershipRequest changeCompositePortfolioMembershipRequestInstance = new ChangeCompositePortfolioMembershipRequest()
    .PortfolioId(PortfolioId)
    .FromDate(FromDate)
    .ToDate(ToDate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
