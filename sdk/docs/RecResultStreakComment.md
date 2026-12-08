# com.finbourne.lusid.model.RecResultStreakComment
The latest comment on an earlier member of a streak, with the member it was written on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | [**RecAgedResult**](RecAgedResult.md) |  | [default to RecAgedResult]
**streakTypes** | **List&lt;String&gt;** | That member&#39;s streaks relative to this result: always Core, Difference if every link from that member to this result is Difference, and Open if that member is in the open sub-streak. Available values: Core, Difference, Open. | [default to List<String>]
**comment** | [**RecUserComment**](RecUserComment.md) |  | [default to RecUserComment]

```java
import com.finbourne.lusid.model.RecResultStreakComment;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecAgedResult Result = new RecAgedResult();
List<String> StreakTypes = new List<String>();
RecUserComment Comment = new RecUserComment();


RecResultStreakComment recResultStreakCommentInstance = new RecResultStreakComment()
    .Result(Result)
    .StreakTypes(StreakTypes)
    .Comment(Comment);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
