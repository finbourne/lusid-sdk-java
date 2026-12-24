# com.finbourne.lusid.model.LoanFacilityContractRolloverEvent
Event for rolling over one or more FlexibleLoan contracts into one or more different FlexibleLoan contracts against the same facility.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | [**OffsetDateTime**](OffsetDateTime.md) | Effective date of the event.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**rolloverConstituents** | [**List&lt;RolloverConstituent&gt;**](RolloverConstituent.md) | Source and target contracts of the rollover. That is, a set of contracts and their respective changes to balance  Expect at least one contract to as the source of the rollover and at least one target contract. | [default to List<RolloverConstituent>]
**withInterest** | **Boolean** | If set to true, then active contracts whose balance is reduced by the rollover will have their accrued interest  repaid pro rata to the balance reduction. | [default to Boolean]
**agencyFxRate** | **java.math.BigDecimal** | Agency FX rate the contracts rolled into take, as facility currency per unit of contract currency. When set,  the rolled balance is carried at this rate and the facility&#39;s unfunded amount moves by the difference from  the rate the sources gave it up at. When absent the balance keeps the sources&#39; rate.  The rate is read only when the recipe books rollovers by template (UseLoanFacilityRolloverTemplate), and is  ignored otherwise. Must be positive and at most 10,000,000.  This is an optional field. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.lusid.model.LoanFacilityContractRolloverEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime Date = OffsetDateTime.now();
List<RolloverConstituent> RolloverConstituents = new List<RolloverConstituent>();
Boolean WithInterest = true;
@jakarta.annotation.Nullable java.math.BigDecimal AgencyFxRate = new java.math.BigDecimal("100.00");


LoanFacilityContractRolloverEvent loanFacilityContractRolloverEventInstance = new LoanFacilityContractRolloverEvent()
    .Date(Date)
    .RolloverConstituents(RolloverConstituents)
    .WithInterest(WithInterest)
    .AgencyFxRate(AgencyFxRate);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
