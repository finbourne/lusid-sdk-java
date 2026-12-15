# com.finbourne.lusid.model.NextPeriodApportionment
The latest apportionment factors recalculated against a final valuation point, for the period after it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **Integer** | The version of the factors. Each recalculation against the valuation point adds a version; earlier ones are kept. | [default to Integer]
**calculatedAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the factors were recalculated at. | [default to OffsetDateTime]
**nodes** | [**List&lt;NextPeriodApportionmentNode&gt;**](NextPeriodApportionmentNode.md) | The factors for the fund, and for each allocation group the fund apportions within. | [default to List<NextPeriodApportionmentNode>]

```java
import com.finbourne.lusid.model.NextPeriodApportionment;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer Version = new Integer("100.00");
OffsetDateTime CalculatedAsAt = OffsetDateTime.now();
List<NextPeriodApportionmentNode> Nodes = new List<NextPeriodApportionmentNode>();


NextPeriodApportionment nextPeriodApportionmentInstance = new NextPeriodApportionment()
    .Version(Version)
    .CalculatedAsAt(CalculatedAsAt)
    .Nodes(Nodes);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
