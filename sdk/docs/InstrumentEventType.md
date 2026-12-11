# com.finbourne.lusid.model.InstrumentEventType
The individual event types.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstrumentEventType** | [**String**](.md) | **The individual event types.** | [default to String]

```java
import com.finbourne.lusid.model.InstrumentEventType;
import java.util.*;
import java.lang.System;
import java.net.URI;

// Example usage of InstrumentEventType:
InstrumentEventType method = InstrumentEventType.TRANSITIONEVENT;
InstrumentEventType method = InstrumentEventType.INFORMATIONALEVENT;
InstrumentEventType method = InstrumentEventType.OPENEVENT;
InstrumentEventType method = InstrumentEventType.CLOSEEVENT;
InstrumentEventType method = InstrumentEventType.STOCKSPLITEVENT;
InstrumentEventType method = InstrumentEventType.BONDDEFAULTEVENT;
InstrumentEventType method = InstrumentEventType.CASHDIVIDENDEVENT;
InstrumentEventType method = InstrumentEventType.AMORTISATIONEVENT;
InstrumentEventType method = InstrumentEventType.CASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.EXERCISEEVENT;
InstrumentEventType method = InstrumentEventType.RESETEVENT;
InstrumentEventType method = InstrumentEventType.TRIGGEREVENT;
InstrumentEventType method = InstrumentEventType.RAWVENDOREVENT;
InstrumentEventType method = InstrumentEventType.INFORMATIONALERROREVENT;
InstrumentEventType method = InstrumentEventType.BONDCOUPONEVENT;
InstrumentEventType method = InstrumentEventType.DIVIDENDREINVESTMENTEVENT;
InstrumentEventType method = InstrumentEventType.ACCUMULATIONEVENT;
InstrumentEventType method = InstrumentEventType.BONDPRINCIPALEVENT;
InstrumentEventType method = InstrumentEventType.DIVIDENDOPTIONEVENT;
InstrumentEventType method = InstrumentEventType.MATURITYEVENT;
InstrumentEventType method = InstrumentEventType.FXFORWARDSETTLEMENTEVENT;
InstrumentEventType method = InstrumentEventType.EXPIRYEVENT;
InstrumentEventType method = InstrumentEventType.SCRIPDIVIDENDEVENT;
InstrumentEventType method = InstrumentEventType.STOCKDIVIDENDEVENT;
InstrumentEventType method = InstrumentEventType.REVERSESTOCKSPLITEVENT;
InstrumentEventType method = InstrumentEventType.CAPITALDISTRIBUTIONEVENT;
InstrumentEventType method = InstrumentEventType.SPINOFFEVENT;
InstrumentEventType method = InstrumentEventType.MERGEREVENT;
InstrumentEventType method = InstrumentEventType.FUTUREEXPIRYEVENT;
InstrumentEventType method = InstrumentEventType.SWAPCASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.SWAPPRINCIPALEVENT;
InstrumentEventType method = InstrumentEventType.CREDITPREMIUMCASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.CDSCREDITEVENT;
InstrumentEventType method = InstrumentEventType.CDXCREDITEVENT;
InstrumentEventType method = InstrumentEventType.MBSCOUPONEVENT;
InstrumentEventType method = InstrumentEventType.MBSPRINCIPALEVENT;
InstrumentEventType method = InstrumentEventType.BONUSISSUEEVENT;
InstrumentEventType method = InstrumentEventType.MBSPRINCIPALWRITEOFFEVENT;
InstrumentEventType method = InstrumentEventType.MBSINTERESTDEFERRALEVENT;
InstrumentEventType method = InstrumentEventType.MBSINTERESTSHORTFALLEVENT;
InstrumentEventType method = InstrumentEventType.TENDEREVENT;
InstrumentEventType method = InstrumentEventType.CALLONINTERMEDIATESECURITIESEVENT;
InstrumentEventType method = InstrumentEventType.INTERMEDIATESECURITIESDISTRIBUTIONEVENT;
InstrumentEventType method = InstrumentEventType.OPTIONEXERCISEPHYSICALEVENT;
InstrumentEventType method = InstrumentEventType.OPTIONEXERCISECASHEVENT;
InstrumentEventType method = InstrumentEventType.PROTECTIONPAYOUTCASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.TERMDEPOSITINTERESTEVENT;
InstrumentEventType method = InstrumentEventType.TERMDEPOSITPRINCIPALEVENT;
InstrumentEventType method = InstrumentEventType.EARLYREDEMPTIONEVENT;
InstrumentEventType method = InstrumentEventType.FUTUREMARKTOMARKETEVENT;
InstrumentEventType method = InstrumentEventType.ADJUSTGLOBALCOMMITMENTEVENT;
InstrumentEventType method = InstrumentEventType.CONTRACTINITIALISATIONEVENT;
InstrumentEventType method = InstrumentEventType.DRAWDOWNEVENT;
InstrumentEventType method = InstrumentEventType.LOANINTERESTREPAYMENTEVENT;
InstrumentEventType method = InstrumentEventType.UPDATEDEPOSITAMOUNTEVENT;
InstrumentEventType method = InstrumentEventType.LOANPRINCIPALREPAYMENTEVENT;
InstrumentEventType method = InstrumentEventType.DEPOSITINTERESTPAYMENTEVENT;
InstrumentEventType method = InstrumentEventType.DEPOSITCLOSEEVENT;
InstrumentEventType method = InstrumentEventType.LOANFACILITYCONTRACTROLLOVEREVENT;
InstrumentEventType method = InstrumentEventType.REPURCHASEOFFEREVENT;
InstrumentEventType method = InstrumentEventType.REPOPARTIALCLOSUREEVENT;
InstrumentEventType method = InstrumentEventType.REPOCASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.FLEXIBLEREPOINTERESTPAYMENTEVENT;
InstrumentEventType method = InstrumentEventType.FLEXIBLEREPOCASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.FLEXIBLEREPOCOLLATERALEVENT;
InstrumentEventType method = InstrumentEventType.CONVERSIONEVENT;
InstrumentEventType method = InstrumentEventType.FLEXIBLEREPOPARTIALCLOSUREEVENT;
InstrumentEventType method = InstrumentEventType.FLEXIBLEREPOFULLCLOSUREEVENT;
InstrumentEventType method = InstrumentEventType.CAPLETFLOORLETCASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.EARLYCLOSEOUTEVENT;
InstrumentEventType method = InstrumentEventType.DEPOSITROLLEVENT;
InstrumentEventType method = InstrumentEventType.CONSENTEVENT;
InstrumentEventType method = InstrumentEventType.DRAWINGEVENT;
InstrumentEventType method = InstrumentEventType.CAPITALGAINSDISTRIBUTIONEVENT;
InstrumentEventType method = InstrumentEventType.EXCHANGEOFFEREVENT;
InstrumentEventType method = InstrumentEventType.DUTCHAUCTIONEVENT;
InstrumentEventType method = InstrumentEventType.WORTHLESSEVENT;
InstrumentEventType method = InstrumentEventType.PUTREDEMPTIONEVENT;
InstrumentEventType method = InstrumentEventType.LOANFACILITYDELAYEDCOMPENSATIONPAYMENTEVENT;
InstrumentEventType method = InstrumentEventType.INTERESTPAYMENTEVENT;
InstrumentEventType method = InstrumentEventType.PRIORITYISSUEEVENT;
InstrumentEventType method = InstrumentEventType.CLASSACTIONEVENT;
InstrumentEventType method = InstrumentEventType.BANKRUPTCYEVENT;
InstrumentEventType method = InstrumentEventType.LIQUIDATIONPAYMENTEVENT;
InstrumentEventType method = InstrumentEventType.PARTIALDEFEASANCEEVENT;
InstrumentEventType method = InstrumentEventType.SECURITYWRITEOFFEVENT;
InstrumentEventType method = InstrumentEventType.WARRANTSEXERCISEEVENT;
InstrumentEventType method = InstrumentEventType.PARIPASSUEVENT;
InstrumentEventType method = InstrumentEventType.CHANGEEVENT;
InstrumentEventType method = InstrumentEventType.PIKBONDCOUPONEVENT;
InstrumentEventType method = InstrumentEventType.PIKBONDCASHCOUPONEVENT;
InstrumentEventType method = InstrumentEventType.PIKBONDINTERESTCAPITALISATIONEVENT;
InstrumentEventType method = InstrumentEventType.PIKBONDPRINCIPALEVENT;
InstrumentEventType method = InstrumentEventType.DELISTINGEVENT;
InstrumentEventType method = InstrumentEventType.PIKBONDINTERESTEVENT;
InstrumentEventType method = InstrumentEventType.COMMODITYFORWARDCASHSETTLEMENTEVENT;
InstrumentEventType method = InstrumentEventType.PAYMENTINKINDEVENT;
InstrumentEventType method = InstrumentEventType.COMMODITYFORWARDPHYSICALSETTLEMENTEVENT;
InstrumentEventType method = InstrumentEventType.CANCELSWAPEVENT;
InstrumentEventType method = InstrumentEventType.BONDOPTIONTERMINATIONEVENT;
InstrumentEventType method = InstrumentEventType.TERMINATIONEVENT;
InstrumentEventType method = InstrumentEventType.COMMODITYCALENDARSWAPCASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.DEPOSITSWEEPEVENT;
InstrumentEventType method = InstrumentEventType.BONDFORWARDCASHSETTLEMENTEVENT;
InstrumentEventType method = InstrumentEventType.BONDFORWARDTERMINATIONEVENT;
InstrumentEventType method = InstrumentEventType.AMENDCOMMITMENTEVENT;
InstrumentEventType method = InstrumentEventType.CAPITALCALLEVENT;
InstrumentEventType method = InstrumentEventType.FUNDDISTRIBUTIONEVENT;
InstrumentEventType method = InstrumentEventType.NAVREPORTEVENT;
InstrumentEventType method = InstrumentEventType.DIVIDENDSUSPENSIONEVENT;
InstrumentEventType method = InstrumentEventType.LOANINTERESTCAPITALISATIONEVENT;
InstrumentEventType method = InstrumentEventType.TOTALRETURNSWAPCASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.GLOBALLOANFACILITYREINITIALISATIONEVENT;
InstrumentEventType method = InstrumentEventType.INVESTORLOANFACILITYREINITIALISATIONEVENT;
InstrumentEventType method = InstrumentEventType.CAPITALCALLRECEIPTEVENT;
InstrumentEventType method = InstrumentEventType.RECALLABLECAPITALEXPIRYEVENT;
InstrumentEventType method = InstrumentEventType.CAPITALINTERESTTRANSFEREVENT;
InstrumentEventType method = InstrumentEventType.FACILITYDRAWEVENT;
InstrumentEventType method = InstrumentEventType.FACILITYREPAYMENTEVENT;
InstrumentEventType method = InstrumentEventType.FACILITYINTERESTEVENT;
InstrumentEventType method = InstrumentEventType.FACILITYCOMMITMENTFEEEVENT;
InstrumentEventType method = InstrumentEventType.INSTALMENTCALLEVENT;
InstrumentEventType method = InstrumentEventType.DEPOSITINTERESTCAPITALISATIONEVENT;
InstrumentEventType method = InstrumentEventType.PARTIALREDEMPTIONWITHOUTREDUCTIONOFNOMINALVALUEEVENT;
InstrumentEventType method = InstrumentEventType.STRIPBONDCASHFLOWEVENT;
InstrumentEventType method = InstrumentEventType.CAPITALISATIONEVENT;
InstrumentEventType method = InstrumentEventType.SHARESPREMIUMDIVIDENDEVENT;
InstrumentEventType method = InstrumentEventType.CASHDISTRIBUTIONFROMNONELIGIBLESECURITIESSALESEVENT;
InstrumentEventType method = InstrumentEventType.INFLATIONINDEXATIONEVENT;
InstrumentEventType method = InstrumentEventType.INTERESTPAYMENTWITHPRINCIPALEVENT;
InstrumentEventType method = InstrumentEventType.INCREASEINVALUEEVENT;
InstrumentEventType method = InstrumentEventType.FLEXIBLEREPOCOLLATERALSUBSTITUTIONEVENT;
InstrumentEventType method = InstrumentEventType.DECREASEINVALUEEVENT;
InstrumentEventType method = InstrumentEventType.ODDLOTSALEPURCHASEEVENT;
InstrumentEventType method = InstrumentEventType.FULLCALLEVENT;
InstrumentEventType method = InstrumentEventType.PARTIALCALLEVENT;
InstrumentEventType method = InstrumentEventType.CASHONACCOUNTEVENT;
InstrumentEventType method = InstrumentEventType.INFORMATIONNOTICEEVENT;
InstrumentEventType method = InstrumentEventType.MBSMATURITYEVENT;
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
