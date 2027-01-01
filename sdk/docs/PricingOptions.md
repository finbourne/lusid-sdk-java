# com.finbourne.lusid.model.PricingOptions
Options for controlling the default aspects and behaviour of the pricing engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**modelSelection** | [**ModelSelection**](ModelSelection.md) |  | [optional] [default to ModelSelection]
**useInstrumentTypeToDeterminePricer** | **Boolean** | If true then use the instrument type to set the default instrument pricer  This applies where no more specific set of overrides are provided on a per-vendor and instrument basis. | [optional] [default to Boolean]
**allowAnyInstrumentsWithSecUidToPriceOffLookup** | **Boolean** | By default, one would not expect to price and exotic instrument, i.e. an instrument with a complicated  instrument definition simply through looking up a price as there should be a better way of evaluating it.  To override that behaviour and allow lookup for a price from the instrument identifier(s), set this to true. | [optional] [default to Boolean]
**allowPartiallySuccessfulEvaluation** | **Boolean** | If true then a failure in task evaluation doesn&#39;t cause overall failure.  results will be returned where they succeeded and annotation elsewhere | [optional] [default to Boolean]
**riskEngine** | **String** | Which engine computes first-order Risk/_* measures. One of \&quot;Bump\&quot; (default: central  finite differences by bump-and-revalue - the historical behaviour, used when this is  absent), \&quot;Parity\&quot; (bump computes and is reported, the adjoint engine independently checks  every calculator and any disagreement fails the measure loudly - the recommended  enablement gate), or \&quot;Adjoint\&quot; (algorithmic differentiation where an evaluator exists,  with silent fallback to Bump elsewhere - selecting it can never reduce coverage). Available values: Bump, Adjoint, Parity. | [optional] [default to String]
**findOrCalculate** | **String** | Whether Risk/_* measures may be served from stored results instead of being recomputed.  A stored result is used only when the identity it was computed under (instrument version,  recipe, model and bump configuration, measure options, analytics version, and the content  of every market data dependency) exactly matches the identity computed fresh for this  request - a stale stored result is simply never matched. One of \&quot;Off\&quot; (default: compute  everything - the historical behaviour, used when this is absent), \&quot;Parity\&quot; (look up and  verify stored results but still compute everything, logging any divergence between stored  and computed values - the recommended enablement gate), or \&quot;Enabled\&quot; (serve verified  stored values and recompute only the measures with no verified stored result). Available values: Off, Parity, Enabled. | [optional] [default to String]
**produceSeparateResultForLinearOtcLegs** | **Boolean** | If true (default), when pricing an Fx-Forward or Interest Rate Swap, Future and other linearly separable products, product two results, one for each leg  rather than a single line result with the amalgamated/summed pv from both legs. | [optional] [default to Boolean]
**fxForwardContractsAsUnitsInBothLegs** | **Boolean** | When true, Holding/Units on both legs of an instrument-booked FxForward valued with  ProduceSeparateResultForLinearOtcLegs reports the number of forward contracts held (the  non-split holding units), so that Holding/Units docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk Valuation/InstrumentPV &#x3D;&#x3D; Valuation/PV  holds on each leg. When false (default), the foreign leg reports  &lt;non-split units&gt; docker-compose.yml Dockerfile Dockerfile.cicd docs generate justfile LICENSE.md publish README.md resources test_sdk (fgnAmount / domAmount). | [optional] [default to Boolean]
**enableUseOfCachedUnitResults** | **Boolean** | If true, when pricing using a model or for an instrument that supports use of intermediate cached-results, use them.  Default is that this caching is turned off. | [optional] [default to Boolean]
**windowValuationOnInstrumentStartEnd** | **Boolean** | If true, when valuing an instrument outside the period where it is &#39;alive&#39; (the start-maturity window) it will return a valuation of zero | [optional] [default to Boolean]
**removeContingentCashflowsInPaymentDiary** | **Boolean** | When creating a payment diary, should contingent cash payments (e.g. from exercise of a swaption into a swap) be included or not.  i.e. Is exercise or default being assumed to happen or not. | [optional] [default to Boolean]
**useChildSubHoldingKeysForPortfolioExpansion** | **Boolean** | Should fund constituents inherit subholding keys from the parent subholding keyb | [optional] [default to Boolean]
**validateDomesticAndQuoteCurrenciesAreConsistent** | **Boolean** | Do we validate that the instrument domestic currency matches the quote currency (unless unknown/zzz) when using lookup pricing. | [optional] [default to Boolean]
**mbsValuationUsingHoldingCurrentFace** | **Boolean** |  | [optional] [default to Boolean]
**fixedIncomeValuationsUsingCurrentFace** | **Boolean** | Scale holding-level fixed-income results by the holding&#39;s current face over the instrument&#39;s  face per unit, rather than by the holding&#39;s traded units. Applies to Bond, ComplexBond and  InflationLinkedBond. Defaults to false.     Governs scaling basis only, and only for bonds outside the asset-backed family. An asset-backed  bond keeps its own machinery and its own option, MbsValuationUsingHoldingCurrentFace: because a  current face is defined as poolFactor x contractSize x units, the two are the same arithmetic at  the contract size of 1 that convention recommends, so there is nothing for this option to add  there. Neither option implies the other.     Turning this on without supplying current-face data changes no published number: a holding with  no current face scales by a quantity equal to its unit count. Numbers move only where a current  face has been supplied, whether on a transaction or by a face-moving instrument event. | [optional] [default to Boolean]
**convertSrsCashFlowsToPortfolioCurrency** | **Boolean** | In the case upserted structured result store (SRS) cashflows are not   in the portfolio currency, set this parameter to True to convert said  cashflows into the portfolio currency. By default, this flag is set   to False and Lusid will not do any FX conversion.    Please note that FX conversion is dependent on the data available in  the quote store - ensure that all relevant FX quotes have been loaded  for cashflow currency conversion. | [optional] [default to Boolean]
**conservedQuantityForLookthroughExpansion** | **String** | When performing lookthrough portfolio expansion with ScalingMethodology set to \&quot;Sum\&quot; or \&quot;AbsoluteSum\&quot;,  the quantity specified here will be conserved and apportioned to lookthrough constituents.  For example, an equal-weighting index with 100 constituents can be modelled as a reference portfolio with 1% weights on each equity.  When expanding a $9000 holding of that index into its constituents while conserving PV, we end up with $90 of each equity.  The number of units of each equity held is then implied.  Note that conservation of one quantity may imply non-conservation of others, especially when some constituents are OTCs.     Allowed values are: \&quot;PV\&quot; (default), \&quot;Exposure\&quot;. Available values: PV, Exposure. | [optional] [default to String]
**returnZeroPv** | [**ReturnZeroPvOptions**](ReturnZeroPvOptions.md) |  | [optional] [default to ReturnZeroPvOptions]
**enableLegLevelInferenceForCustomSrsColumns** | **Boolean** | When enabled, allows inference between leg-level and  instrument-level data during portfolio valuation. If  data is missing at one level, it may be inferred from  the other level. For example, missing leg-level data   may be inferred from existing leg-level and instrument-  level data when ProduceSeparateResultForLinearOtcLegs  is enabled, and vice versa. Explicitly provided data  always takes precedence. | [optional] [default to Boolean]
**useInstrumentScaleFactorAsDefault** | **Boolean** | When enabled, priceScaleFactor defined at the instrument level will  be used in the absence of quote scaleFactor when resolving quotes. | [optional] [default to Boolean]
**scaleInstrumentAccruedOverrideByContractSize** | **Boolean** | When enabled, an SRS InstrumentAccrued override is multiplied by the instrument contractSize (legacy behaviour).  By default this is disabled, and the override is treated as the accrued for a single unit, keeping the  holding-level identity PV &#x3D; CleanPv + Accrued consistent. | [optional] [default to Boolean]
**riskBumpOptions** | [**RiskBumpOptions**](RiskBumpOptions.md) |  | [optional] [default to RiskBumpOptions]
**fundingCurveByCurrency** | **Map&lt;String, String&gt;** | Names the funding curve each currency discounts on, keyed by ISO 4217 currency code  (e.g. \&quot;GBP\&quot; -&gt; \&quot;GBPOIS-USDCOLL\&quot;). Keys are case-insensitive. A currency absent from  the map keeps the default funding curve, {CCY}OIS, so an absent or empty map leaves  every valuation unchanged. | [optional] [default to Map<String, String>]
**defaultPoolFactorsToUnity** | **Boolean** | When true, an asset-backed instrument with no pool-factor history defaults the pool  factor to 1.0 (the full original face) instead of 0. When false (default), the factor  defaults to 0 as before, preserving current behaviour. | [optional] [default to Boolean]
**findOrCalculateWriteThrough** | **Boolean** | When true, and FindOrCalculate is Enabled, results that had to be calculated because no  verified stored value existed are written back into the structured result store, so a  later identical request can serve them without recomputing. The write targets the  document selected by the same result data key rules the lookup reads. When false  (default), calculated results are never persisted.  Results are stored at unit level (per unit of holding), so a value served from the store  is rescaled by the holding&#39;s units and may differ from a freshly calculated value in the  least significant digits. | [optional] [default to Boolean]
**inflationConvexity** | [**InflationConvexityOptions**](InflationConvexityOptions.md) |  | [optional] [default to InflationConvexityOptions]
**allowFallbackOnModelDecline** | **Boolean** | When true, a model that refuses an instrument outright - because the instrument is outside  what that model can represent, not because data was missing - hands the instrument to the  next model this recipe&#39;s rules offer for it, and to the default model for its type after  those. The row is then priced by the first model that accepts it, and carries a diagnostic  naming the model that stood down, its objection, and the model that served it. The caller  must be entitled to the model that serves the row; where none of the alternatives is both  licensed and willing, the row keeps the original refusal.  When false (default), a refusal ends the row however many other models the recipe offers.  A failure that is not a refusal - a missing curve, an unresolved fixing, a malformed model  option - always ends the row, whatever this is set to, because another model&#39;s number would  hide the gap rather than close it. | [optional] [default to Boolean]
**namedPrices** | [**List&lt;NamedPrice&gt;**](NamedPrice.md) | Names a valuation request can use to ask for a pricing side and a notional dealing cost  treatment in one column, as Valuation/PV(NamedPrice&#x3D;name) (and likewise PvInReportCcy and  PvInPortfolioCcy). For example a fund might define \&quot;creation\&quot; as the offer side plus the  buy-side dealing cost, \&quot;cancellation\&quot; as the bid side less the sell-side cost, and  \&quot;perfRef\&quot; as the plain mid. Each name must start with a letter, contain only letters and  digits, and be unique within the recipe ignoring case; a request must spell the name exactly as  defined. Absent or empty defines no names. | [optional] [default to List<NamedPrice>]
**suppressAutomaticLoanPrincipalRepayment** | **Boolean** | If true, FlexibleLoans held as contracts on a LoanFacility do not automatically generate a  LoanPrincipalRepaymentEvent at the end of their schedule. Users must then book rollovers or explicit  LoanPrincipalRepaymentEvents themselves, otherwise the contract stays open and may fail to value once matured.  Stand-alone and WholeLoanFacility FlexibleLoans, interest repayments and upserted repayment events are unaffected. Only takes  effect on the recipe used to generate instrument events. Defaults to false. | [optional] [default to Boolean]
**useLoanFacilityRolloverTemplate** | **Boolean** | If true, a LoanFacilityContractRolloverEvent is booked by its own transaction template, which moves the funded  balance between the contracts it names and, when the rollover is with interest, pays the accrued interest of the  contracts rolled out of. If false, the rollover is expanded into DrawdownEvents and LoanInterestRepaymentEvents  that book through the drawdown and interest repayment templates, as before. Only takes effect on the recipe used  to generate instrument events. Defaults to false. | [optional] [default to Boolean]
**maturedInstrumentValuation** | **String** | How a position in an instrument that has matured is valued. One of \&quot;Fail\&quot; (default: the request fails  with a maturity error, as it always has), \&quot;ZeroPv\&quot; (the position is valued at zero with the maturity  error attached as a diagnostic) or \&quot;ValueAsHeld\&quot; (a Bond, ComplexBond or InflationLinked position  that is still held is valued at its recorded quantity times the supplied price, with zero accrued  interest, at and after maturity, under SimpleStatic, BondLookupPricer or OverrideOnlyPricer, and a  FlexibleLoan position likewise at its balance times the price under FlexibleLoanPricer with  usePriceQuoteForCleanPV; a missing price fails as it would before maturity, and other instrument types  and models behave as under \&quot;ZeroPv\&quot;). Supersedes returnZeroPv.instrumentMatured: when this is  absent, that flag set to true behaves as \&quot;ZeroPv\&quot; and false as \&quot;Fail\&quot;. Available values: Fail, ZeroPv, ValueAsHeld. | [optional] [default to String]
**inflationLinkedBondIndexationEvents** | **Boolean** | Generate a daily InflationIndexationEvent for each inflation-linked bond on every day its index ratio changes.  The event books a memo transaction whose units carry the day&#39;s indexed-face change (the principal uplift) and  whose total consideration is zero; its movement is record-only, so nothing moves. Defaults to false.  The memo uses the InflationIndexation transaction type, which ships only in LUSID&#39;s default transaction type  source: a customised default source must add it, with its record-only movement, or every holding gets a  \&quot;not configured\&quot; transaction diagnostic for each day. | [optional] [default to Boolean]
**swapNotionalStepTransactions** | **Boolean** | Book a SwapNotionalStep memo transaction for each notional step of a swap leg that carries an amortisation  schedule and exchanges no notional. The memo&#39;s units carry the leg&#39;s notional change for the units held and its  total consideration is zero; the type has no movements, so nothing moves. A leg that exchanges notional is  left out: its notional changes are the business of its principal cash flows, not of this memo. A leg that  amortises through a cash-flow override alone has no step schedule and books nothing. Defaults to false.  The memo uses the SwapNotionalStep transaction type, which ships only in LUSID&#39;s default transaction type  source: a customised default source must add it, with no movements, or every holding gets a \&quot;not configured\&quot;  transaction diagnostic for each step. | [optional] [default to Boolean]
**priceZeroUnitHoldingsForPerUnitMeasures** | **Boolean** | Price a holding with zero units (a closed position) when the valuation request asks for a per-unit measure  of its instrument: a key that is not scaled by units (such as Valuation/CleanPriceKey, Valuation/InstrumentPV  or Valuation/InstrumentAccrued), a model analytic (such as Analytic/YieldToMaturity or  Analytic/ModifiedDuration) or a Quotes key. The row&#39;s per-unit measures are then those of its instrument, as  on any other holding of it, and its holding-level measures (Valuation/PV, Valuation/Accrued, exposure) stay  zero. A row of a matured instrument is not priced, and a request that names no per-unit measure is  unchanged. When the row&#39;s pricing fails, for example on missing market data, the row reports the failure  in its measures and Aggregation/Errors, as an unpriced row with units does, and the request does not fail. Defaults to false: a zero-unit row is not  priced, its unscaled valuation keys read zero and its analytics and quotes are empty. | [optional] [default to Boolean]
**capitalInterestPacingForecast** | **Boolean** | [EXPERIMENTAL] Project the future capital calls and distributions of each capital interest holding with the  Takahashi-Alexander pacing model, using the factors of the dataset default/PacingFactors and of the scenario&#39;s  factorSeries, and show them on the cash ladder with source type PacingModel. A holding with its own loaded cash  flows keeps those. Defaults to false: the ladder is unchanged. | [optional] [default to Boolean]

```java
import com.finbourne.lusid.model.PricingOptions;
import java.util.*;
import java.lang.System;
import java.net.URI;

ModelSelection ModelSelection = new ModelSelection();
Boolean UseInstrumentTypeToDeterminePricer = true;
Boolean AllowAnyInstrumentsWithSecUidToPriceOffLookup = true;
Boolean AllowPartiallySuccessfulEvaluation = true;
@jakarta.annotation.Nullable String RiskEngine = "example RiskEngine";
@jakarta.annotation.Nullable String FindOrCalculate = "example FindOrCalculate";
Boolean ProduceSeparateResultForLinearOtcLegs = true;
Boolean FxForwardContractsAsUnitsInBothLegs = true;
Boolean EnableUseOfCachedUnitResults = true;
Boolean WindowValuationOnInstrumentStartEnd = true;
Boolean RemoveContingentCashflowsInPaymentDiary = true;
Boolean UseChildSubHoldingKeysForPortfolioExpansion = true;
Boolean ValidateDomesticAndQuoteCurrenciesAreConsistent = true;
Boolean MbsValuationUsingHoldingCurrentFace = true;
Boolean FixedIncomeValuationsUsingCurrentFace = true;
Boolean ConvertSrsCashFlowsToPortfolioCurrency = true;
@jakarta.annotation.Nullable String ConservedQuantityForLookthroughExpansion = "example ConservedQuantityForLookthroughExpansion";
ReturnZeroPvOptions ReturnZeroPv = new ReturnZeroPvOptions();
Boolean EnableLegLevelInferenceForCustomSrsColumns = true;
Boolean UseInstrumentScaleFactorAsDefault = true;
Boolean ScaleInstrumentAccruedOverrideByContractSize = true;
RiskBumpOptions RiskBumpOptions = new RiskBumpOptions();
@jakarta.annotation.Nullable Map<String, String> FundingCurveByCurrency = new Map<String, String>();
Boolean DefaultPoolFactorsToUnity = true;
Boolean FindOrCalculateWriteThrough = true;
InflationConvexityOptions InflationConvexity = new InflationConvexityOptions();
Boolean AllowFallbackOnModelDecline = true;
@jakarta.annotation.Nullable List<NamedPrice> NamedPrices = new List<NamedPrice>();
Boolean SuppressAutomaticLoanPrincipalRepayment = true;
Boolean UseLoanFacilityRolloverTemplate = true;
@jakarta.annotation.Nullable String MaturedInstrumentValuation = "example MaturedInstrumentValuation";
Boolean InflationLinkedBondIndexationEvents = true;
Boolean SwapNotionalStepTransactions = true;
Boolean PriceZeroUnitHoldingsForPerUnitMeasures = true;
Boolean CapitalInterestPacingForecast = true;


PricingOptions pricingOptionsInstance = new PricingOptions()
    .ModelSelection(ModelSelection)
    .UseInstrumentTypeToDeterminePricer(UseInstrumentTypeToDeterminePricer)
    .AllowAnyInstrumentsWithSecUidToPriceOffLookup(AllowAnyInstrumentsWithSecUidToPriceOffLookup)
    .AllowPartiallySuccessfulEvaluation(AllowPartiallySuccessfulEvaluation)
    .RiskEngine(RiskEngine)
    .FindOrCalculate(FindOrCalculate)
    .ProduceSeparateResultForLinearOtcLegs(ProduceSeparateResultForLinearOtcLegs)
    .FxForwardContractsAsUnitsInBothLegs(FxForwardContractsAsUnitsInBothLegs)
    .EnableUseOfCachedUnitResults(EnableUseOfCachedUnitResults)
    .WindowValuationOnInstrumentStartEnd(WindowValuationOnInstrumentStartEnd)
    .RemoveContingentCashflowsInPaymentDiary(RemoveContingentCashflowsInPaymentDiary)
    .UseChildSubHoldingKeysForPortfolioExpansion(UseChildSubHoldingKeysForPortfolioExpansion)
    .ValidateDomesticAndQuoteCurrenciesAreConsistent(ValidateDomesticAndQuoteCurrenciesAreConsistent)
    .MbsValuationUsingHoldingCurrentFace(MbsValuationUsingHoldingCurrentFace)
    .FixedIncomeValuationsUsingCurrentFace(FixedIncomeValuationsUsingCurrentFace)
    .ConvertSrsCashFlowsToPortfolioCurrency(ConvertSrsCashFlowsToPortfolioCurrency)
    .ConservedQuantityForLookthroughExpansion(ConservedQuantityForLookthroughExpansion)
    .ReturnZeroPv(ReturnZeroPv)
    .EnableLegLevelInferenceForCustomSrsColumns(EnableLegLevelInferenceForCustomSrsColumns)
    .UseInstrumentScaleFactorAsDefault(UseInstrumentScaleFactorAsDefault)
    .ScaleInstrumentAccruedOverrideByContractSize(ScaleInstrumentAccruedOverrideByContractSize)
    .RiskBumpOptions(RiskBumpOptions)
    .FundingCurveByCurrency(FundingCurveByCurrency)
    .DefaultPoolFactorsToUnity(DefaultPoolFactorsToUnity)
    .FindOrCalculateWriteThrough(FindOrCalculateWriteThrough)
    .InflationConvexity(InflationConvexity)
    .AllowFallbackOnModelDecline(AllowFallbackOnModelDecline)
    .NamedPrices(NamedPrices)
    .SuppressAutomaticLoanPrincipalRepayment(SuppressAutomaticLoanPrincipalRepayment)
    .UseLoanFacilityRolloverTemplate(UseLoanFacilityRolloverTemplate)
    .MaturedInstrumentValuation(MaturedInstrumentValuation)
    .InflationLinkedBondIndexationEvents(InflationLinkedBondIndexationEvents)
    .SwapNotionalStepTransactions(SwapNotionalStepTransactions)
    .PriceZeroUnitHoldingsForPerUnitMeasures(PriceZeroUnitHoldingsForPerUnitMeasures)
    .CapitalInterestPacingForecast(CapitalInterestPacingForecast);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
