# com.finbourne.lusid.model.RecResultDecisionUpdate
The decision update within a batch review item. Omitting the object leaves the existing decision  untouched; a null value nullifies it (dissolving any group).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **String** | The decision value. Null nullifies the decision. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate. | [optional] [default to String]
**affirm** | **Boolean** | Whether to affirm an existing decision (e.g. after revisions were requested). | [optional] [default to Boolean]
**coreRulesExcused** | **List&lt;String&gt;** | The ruleNames of the core rules excused by a ForceMatch. Identical on every group member; non-null only for ForceMatch. | [optional] [default to List<String>]
**propagateUntil** | **String** | A date-time or cut label up to which the decision propagates to later instances. Exclusive: an instance instantiated on it does not receive the decision. Allowed with any decision value, not with affirm or without a value. Must be later than the asAtInstantiated of the result&#39;s instance. Identical on every member of a group decision. Recording a decision again replaces it; omitting it leaves none. | [optional] [default to String]
**closeStreak** | **Boolean** | Close the open earlier members of the target&#39;s streak as ClosedBySuccessor too. Allowed only with value Accept or ForceMatch. Defaults to false. Recording the decision again reopens the members it closed. Affirming closes any member that has become eligible since. | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.RecResultDecisionUpdate;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String Value = "example Value";
Boolean Affirm = true;
@jakarta.annotation.Nullable List<String> CoreRulesExcused = new List<String>();
@jakarta.annotation.Nullable String PropagateUntil = "example PropagateUntil";
@jakarta.annotation.Nullable Boolean CloseStreak = true;


RecResultDecisionUpdate recResultDecisionUpdateInstance = new RecResultDecisionUpdate()
    .Value(Value)
    .Affirm(Affirm)
    .CoreRulesExcused(CoreRulesExcused)
    .PropagateUntil(PropagateUntil)
    .CloseStreak(CloseStreak);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
