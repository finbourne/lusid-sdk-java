# com.finbourne.lusid.model.RecResultReview
The per-result review axis: the workflow state and the recorded review decision. Always present,  including on Match and Cross.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **String** | The review workflow state: NotRequired, Required or Reviewed. The review configuration sets it. A run sets it to Required when a Force Match no longer holds. Available values: NotRequired, Required, Reviewed. | [default to String]
**decision** | **String** | The recorded review decision. Null until a decision is made. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate. | [optional] [default to String]
**decisionGroup** | [**RecResultDecisionGroup**](RecResultDecisionGroup.md) |  | [optional] [default to RecResultDecisionGroup]
**asAtDecided** | [**OffsetDateTime**](OffsetDateTime.md) | When the decision was last recorded or affirmed. Null while there is no decision, and on results decided before this field was introduced until they are next decided or affirmed. Filterable and sortable. A null sorts last in either direction. | [optional] [default to OffsetDateTime]
**propagateUntil** | [**OffsetDateTime**](OffsetDateTime.md) | The propagation date given with the decision, or null if none was given. Filterable and sortable. A null sorts last in either direction. | [optional] [default to OffsetDateTime]
**propagated** | **Boolean** | Whether the decision was propagated from the previous instance rather than recorded by a person. Filterable and sortable. | [default to Boolean]
**adoptedBy** | [**RecResultAdoptedBy**](RecResultAdoptedBy.md) |  | [optional] [default to RecResultAdoptedBy]
**closeStreak** | **Boolean** | Whether the standing decision was recorded with closeStreak. False after the decision is cleared and on a propagated decision. Filterable and sortable. | [default to Boolean]
**reviewingInstance** | [**RecResultReviewingInstance**](RecResultReviewingInstance.md) |  | [default to RecResultReviewingInstance]

```java
import com.finbourne.lusid.model.RecResultReview;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Status = "example Status";
@jakarta.annotation.Nullable String Decision = "example Decision";
RecResultDecisionGroup DecisionGroup = new RecResultDecisionGroup();
@jakarta.annotation.Nullable OffsetDateTime AsAtDecided = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime PropagateUntil = OffsetDateTime.now();
Boolean Propagated = true;
RecResultAdoptedBy AdoptedBy = new RecResultAdoptedBy();
Boolean CloseStreak = true;
RecResultReviewingInstance ReviewingInstance = new RecResultReviewingInstance();


RecResultReview recResultReviewInstance = new RecResultReview()
    .Status(Status)
    .Decision(Decision)
    .DecisionGroup(DecisionGroup)
    .AsAtDecided(AsAtDecided)
    .PropagateUntil(PropagateUntil)
    .Propagated(Propagated)
    .AdoptedBy(AdoptedBy)
    .CloseStreak(CloseStreak)
    .ReviewingInstance(ReviewingInstance);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
