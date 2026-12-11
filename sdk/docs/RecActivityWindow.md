# com.finbourne.lusid.model.RecActivityWindow
Base class for the activity windows that give the date range a rec definition's activity-based  reconciliations cover. Polymorphic by windowType; each supported type has a corresponding inherited class.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**windowType** | **String** | Polymorphic discriminator. Supported types: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback. Contiguous requires effectiveAtProgression Series; the lookback types are accepted under any progression. Available values: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback, Explicit, ClosedPeriod, ContiguousAsAt. | [default to String]
**initialActivitySinceEffectiveAt** | [**RecActivitySinceEffectiveAt**](RecActivitySinceEffectiveAt.md) |  | [default to RecActivitySinceEffectiveAt]
**left** | [**RecBusinessDayLookbackSide**](RecBusinessDayLookbackSide.md) |  | [default to RecBusinessDayLookbackSide]
**right** | [**RecBusinessDayLookbackSide**](RecBusinessDayLookbackSide.md) |  | [default to RecBusinessDayLookbackSide]
**lookbackPeriod** | **String** | The period each side&#39;s window reaches back from its effectiveAt. It applies to both sides. An ISO 8601 period of years, months, days, hours, minutes and seconds (P[n]Y[n]M[n]DT[n]H[n]M[n]S), e.g. P1D, P7D, PT12H or PT0.5S. Only the seconds can carry a fraction, to six places. Weeks are not supported: write P7D for P1W. Must be greater than zero, with no negative component. Evaluated in UTC, so P1D is exactly 24 hours. The since bound is exclusive. | [default to String]

```java
import com.finbourne.lusid.model.RecActivityWindow;
import java.util.*;
import java.lang.System;
import java.net.URI;

// Example with ContiguousActivityWindow RecActivityWindow
ContiguousActivityWindow recActivityWindow = new ContiguousActivityWindow();
recActivityWindow.setType(ContiguousActivityWindow.TypeEnum.CONTIGUOUSACTIVITYWINDOW);
RecActivityWindow config = new RecActivityWindow(recActivityWindow);

```
 See all compatible oneOf types with RecActivityWindow
* [ContiguousActivityWindow](./ContiguousActivityWindow.md)

* [FixedBusinessDayLookbackActivityWindow](./FixedBusinessDayLookbackActivityWindow.md)

* [FixedPeriodLookbackActivityWindow](./FixedPeriodLookbackActivityWindow.md)


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
