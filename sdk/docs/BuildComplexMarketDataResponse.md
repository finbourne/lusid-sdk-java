# com.finbourne.lusid.model.BuildComplexMarketDataResponse
A curve as built, read at its own nodes and at any further points asked for, with diagnostics on how well  the build reproduces its inputs. The values are those a valuation uses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**curveType** | **String** | The type of the built curve. | [optional] [default to String]
**curveFamily** | **String** | The family the curve belongs to, which decides the values returned at each point.  Rates: DiscountFactor, ZeroRate, ForwardRate.  Inflation: IndexLevel, ZeroCouponInflationRate, AnnualForwardInflationRate.  FxForward: ForwardFxRate, ForwardPoints.  Credit: SurvivalProbability, HazardRate.  Equity: ForwardPrice.     Available values are: [Rates, Inflation, FxForward, Credit, Equity]. | [optional] [default to String]
**baseDate** | [**OffsetDateTime**](OffsetDateTime.md) | The base date of the curve. Tenors are measured from it. | [optional] [default to OffsetDateTime]
**interpolation** | **String** | The interpolation in force between the curve&#39;s nodes. | [optional] [default to String]
**frontExtrapolation** | **String** | The extrapolation in force before the curve&#39;s first node. | [optional] [default to String]
**backExtrapolation** | **String** | The extrapolation in force after the curve&#39;s last node. | [optional] [default to String]
**points** | [**List&lt;BuiltCurvePoint&gt;**](BuiltCurvePoint.md) | The curve&#39;s own nodes in date order, followed by the points asked for in the order they were asked for. | [optional] [default to List<BuiltCurvePoint>]
**inputDiagnostics** | [**List&lt;BuiltCurveInputDiagnostic&gt;**](BuiltCurveInputDiagnostic.md) | For a curve built from instruments: for each input instrument, the quote given and the value the built  curve gives it. Empty for a curve stored as values. | [optional] [default to List<BuiltCurveInputDiagnostic>]
**diagnosticsNote** | **String** | Says why there are no input diagnostics, when there are none. | [optional] [default to String]
**fitDiagnostics** | [**BuiltCurveFitDiagnostics**](BuiltCurveFitDiagnostics.md) |  | [optional] [default to BuiltCurveFitDiagnostics]

```java
import com.finbourne.lusid.model.BuildComplexMarketDataResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String CurveType = "example CurveType";
@jakarta.annotation.Nullable String CurveFamily = "example CurveFamily";
OffsetDateTime BaseDate = OffsetDateTime.now();
@jakarta.annotation.Nullable String Interpolation = "example Interpolation";
@jakarta.annotation.Nullable String FrontExtrapolation = "example FrontExtrapolation";
@jakarta.annotation.Nullable String BackExtrapolation = "example BackExtrapolation";
@jakarta.annotation.Nullable List<BuiltCurvePoint> Points = new List<BuiltCurvePoint>();
@jakarta.annotation.Nullable List<BuiltCurveInputDiagnostic> InputDiagnostics = new List<BuiltCurveInputDiagnostic>();
@jakarta.annotation.Nullable String DiagnosticsNote = "example DiagnosticsNote";
BuiltCurveFitDiagnostics FitDiagnostics = new BuiltCurveFitDiagnostics();


BuildComplexMarketDataResponse buildComplexMarketDataResponseInstance = new BuildComplexMarketDataResponse()
    .CurveType(CurveType)
    .CurveFamily(CurveFamily)
    .BaseDate(BaseDate)
    .Interpolation(Interpolation)
    .FrontExtrapolation(FrontExtrapolation)
    .BackExtrapolation(BackExtrapolation)
    .Points(Points)
    .InputDiagnostics(InputDiagnostics)
    .DiagnosticsNote(DiagnosticsNote)
    .FitDiagnostics(FitDiagnostics);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
