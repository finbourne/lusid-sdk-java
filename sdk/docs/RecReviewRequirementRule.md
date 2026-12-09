# com.finbourne.lusid.model.RecReviewRequirementRule
What the results of one structural category need by way of review: the requirement they carry by default,  and an optional condition that flips it for the results it selects.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reviewRequirement** | **String** | Whether this category&#39;s results need reviewing. Available values: Required, NotRequired. | [default to String]
**overrideCondition** | **String** | A boolean expression over a rec result, e.g. \&quot;resultType eq &#39;Cross&#39;\&quot;. Where it holds for a result, that result is treated as the opposite of the category&#39;s reviewRequirement. Null means the requirement applies to every result in the category. Each run evaluates it after it stamps the result&#39;s streak, so a condition on streak fields sees this run&#39;s streak. Of the review it reads review.asAtDecided, review.propagateUntil and review.propagated as this run settles them, so a condition on review.propagated sees a decision this run propagated. It reads review.status, review.decision and review.decisionGroup as null, and review always exists. A run of a later instance writes exception.instanceNextAbsent, so a condition sees it only on the next run of the result&#39;s own instance. | [optional] [default to String]

```java
import com.finbourne.lusid.model.RecReviewRequirementRule;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ReviewRequirement = "example ReviewRequirement";
@jakarta.annotation.Nullable String OverrideCondition = "example OverrideCondition";


RecReviewRequirementRule recReviewRequirementRuleInstance = new RecReviewRequirementRule()
    .ReviewRequirement(ReviewRequirement)
    .OverrideCondition(OverrideCondition);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
