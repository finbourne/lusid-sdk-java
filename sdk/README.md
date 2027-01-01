<a id="documentation-for-api-endpoints"></a>
## Documentation for API Endpoints

All URIs are relative to *https://fbn-prd.lusid.com/api*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AborApi* | [**addDiaryEntry**](docs/AborApi.md#adddiaryentry) | **POST** /api/abor/{scope}/{code}/accountingdiary | [EARLY ACCESS] AddDiaryEntry: Add a diary entry to the specified Abor. This would be type 'Other'.
*AborApi* | [**closePeriod**](docs/AborApi.md#closeperiod) | **POST** /api/abor/{scope}/{code}/accountingdiary/$closeperiod | [EARLY ACCESS] ClosePeriod: Closes or locks the current period for the given Abor.
*AborApi* | [**createAbor**](docs/AborApi.md#createabor) | **POST** /api/abor/{scope} | [EARLY ACCESS] CreateAbor: Create an Abor.
*AborApi* | [**deleteAbor**](docs/AborApi.md#deleteabor) | **DELETE** /api/abor/{scope}/{code} | [EARLY ACCESS] DeleteAbor: Delete an Abor.
*AborApi* | [**deleteDiaryEntry**](docs/AborApi.md#deletediaryentry) | **DELETE** /api/abor/{scope}/{code}/accountingdiary/{diaryEntryCode} | [EARLY ACCESS] DeleteDiaryEntry: Delete a diary entry type 'Other' from the specified Abor.
*AborApi* | [**getAbor**](docs/AborApi.md#getabor) | **GET** /api/abor/{scope}/{code} | [EARLY ACCESS] GetAbor: Get Abor.
*AborApi* | [**getAborProperties**](docs/AborApi.md#getaborproperties) | **GET** /api/abor/{scope}/{code}/properties | [EARLY ACCESS] GetAborProperties: Get Abor properties
*AborApi* | [**getJournalEntryLines**](docs/AborApi.md#getjournalentrylines) | **POST** /api/abor/{scope}/{code}/journalentrylines/$query | [EARLY ACCESS] GetJournalEntryLines: Get the Journal Entry lines for the given Abor.
*AborApi* | [**getTrialBalance**](docs/AborApi.md#gettrialbalance) | **POST** /api/abor/{scope}/{code}/trialbalance/$query | [EARLY ACCESS] GetTrialBalance: Get the Trial Balance for the given Abor.
*AborApi* | [**listAbors**](docs/AborApi.md#listabors) | **GET** /api/abor | [EARLY ACCESS] ListAbors: List Abors.
*AborApi* | [**listDiaryEntries**](docs/AborApi.md#listdiaryentries) | **GET** /api/abor/{scope}/{code}/accountingdiary | [EARLY ACCESS] ListDiaryEntries: List diary entries.
*AborApi* | [**lockPeriod**](docs/AborApi.md#lockperiod) | **POST** /api/abor/{scope}/{code}/accountingdiary/$lockperiod | [EARLY ACCESS] LockPeriod: Locks the last Closed or given Closed Period.
*AborApi* | [**patchAbor**](docs/AborApi.md#patchabor) | **PATCH** /api/abor/{scope}/{code} | [EARLY ACCESS] PatchAbor: Patch Abor.
*AborApi* | [**reOpenPeriods**](docs/AborApi.md#reopenperiods) | **POST** /api/abor/{scope}/{code}/accountingdiary/$reopenperiods | [EARLY ACCESS] ReOpenPeriods: Reopen periods from a seed Diary Entry Code or when not specified, the last Closed Period for the given Abor.
*AborApi* | [**upsertAborProperties**](docs/AborApi.md#upsertaborproperties) | **POST** /api/abor/{scope}/{code}/properties/$upsert | [EARLY ACCESS] UpsertAborProperties: Upsert Abor properties
*AborConfigurationApi* | [**createAborConfiguration**](docs/AborConfigurationApi.md#createaborconfiguration) | **POST** /api/aborconfiguration/{scope} | [EARLY ACCESS] CreateAborConfiguration: Create an AborConfiguration.
*AborConfigurationApi* | [**deleteAborConfiguration**](docs/AborConfigurationApi.md#deleteaborconfiguration) | **DELETE** /api/aborconfiguration/{scope}/{code} | [EARLY ACCESS] DeleteAborConfiguration: Delete an AborConfiguration.
*AborConfigurationApi* | [**getAborConfiguration**](docs/AborConfigurationApi.md#getaborconfiguration) | **GET** /api/aborconfiguration/{scope}/{code} | [EARLY ACCESS] GetAborConfiguration: Get AborConfiguration.
*AborConfigurationApi* | [**getAborConfigurationProperties**](docs/AborConfigurationApi.md#getaborconfigurationproperties) | **GET** /api/aborconfiguration/{scope}/{code}/properties | [EARLY ACCESS] GetAborConfigurationProperties: Get Abor Configuration properties
*AborConfigurationApi* | [**listAborConfigurations**](docs/AborConfigurationApi.md#listaborconfigurations) | **GET** /api/aborconfiguration | [EARLY ACCESS] ListAborConfigurations: List AborConfiguration.
*AborConfigurationApi* | [**patchAborConfiguration**](docs/AborConfigurationApi.md#patchaborconfiguration) | **PATCH** /api/aborconfiguration/{scope}/{code} | [EARLY ACCESS] PatchAborConfiguration: Patch Abor Configuration.
*AborConfigurationApi* | [**upsertAborConfigurationProperties**](docs/AborConfigurationApi.md#upsertaborconfigurationproperties) | **POST** /api/aborconfiguration/{scope}/{code}/properties/$upsert | [EARLY ACCESS] UpsertAborConfigurationProperties: Upsert AborConfiguration properties
*AddressKeyAliasApi* | [**deleteAddressKeyAlias**](docs/AddressKeyAliasApi.md#deleteaddresskeyalias) | **DELETE** /api/addresskeyaliases/{scope}/{code} | [EXPERIMENTAL] DeleteAddressKeyAlias: Delete an Address Key Alias, assuming that it is present.
*AddressKeyAliasApi* | [**getAddressKeyAlias**](docs/AddressKeyAliasApi.md#getaddresskeyalias) | **GET** /api/addresskeyaliases/{scope}/{code} | [EXPERIMENTAL] GetAddressKeyAlias: Get Address Key Alias
*AddressKeyAliasApi* | [**listAddressKeyAliases**](docs/AddressKeyAliasApi.md#listaddresskeyaliases) | **GET** /api/addresskeyaliases/{scope} | [EXPERIMENTAL] ListAddressKeyAliases: List the set of Address Key Aliases
*AddressKeyAliasApi* | [**upsertAddressKeyAlias**](docs/AddressKeyAliasApi.md#upsertaddresskeyalias) | **POST** /api/addresskeyaliases | [EXPERIMENTAL] UpsertAddressKeyAlias: Upsert an Address Key Alias. This creates or updates the alias in LUSID.
*AddressKeyDefinitionApi* | [**createAddressKeyDefinition**](docs/AddressKeyDefinitionApi.md#createaddresskeydefinition) | **POST** /api/addresskeydefinitions | [EARLY ACCESS] CreateAddressKeyDefinition: Create an AddressKeyDefinition.
*AddressKeyDefinitionApi* | [**getAddressKeyDefinition**](docs/AddressKeyDefinitionApi.md#getaddresskeydefinition) | **GET** /api/addresskeydefinitions/{key} | [EARLY ACCESS] GetAddressKeyDefinition: Get an AddressKeyDefinition.
*AddressKeyDefinitionApi* | [**listAddressKeyDefinitions**](docs/AddressKeyDefinitionApi.md#listaddresskeydefinitions) | **GET** /api/addresskeydefinitions | [EARLY ACCESS] ListAddressKeyDefinitions: List AddressKeyDefinitions.
*AggregatedReturnsApi* | [**deleteReturns**](docs/AggregatedReturnsApi.md#deletereturns) | **DELETE** /api/returns/{scope}/{code}/{entityType}/{entityScope}/{entityCode}/$delete | [EXPERIMENTAL] DeleteReturns: Delete Returns
*AggregatedReturnsApi* | [**deleteReturnsEntity**](docs/AggregatedReturnsApi.md#deletereturnsentity) | **DELETE** /api/returns/{scope}/{code} | [EXPERIMENTAL] DeleteReturnsEntity: Delete returns entity.
*AggregatedReturnsApi* | [**getAggregatedReturns**](docs/AggregatedReturnsApi.md#getaggregatedreturns) | **POST** /api/returns/$aggregated | [EXPERIMENTAL] GetAggregatedReturns: Calculate aggregated returns for an entity.
*AggregatedReturnsApi* | [**getReturns**](docs/AggregatedReturnsApi.md#getreturns) | **GET** /api/returns/{scope}/{code}/{entityType}/{entityScope}/{entityCode} | [EXPERIMENTAL] GetReturns: Get Returns
*AggregatedReturnsApi* | [**getReturnsEntity**](docs/AggregatedReturnsApi.md#getreturnsentity) | **GET** /api/returns/{scope}/{code} | [EXPERIMENTAL] GetReturnsEntity: Get returns entity.
*AggregatedReturnsApi* | [**listReturnsEntities**](docs/AggregatedReturnsApi.md#listreturnsentities) | **GET** /api/returns | [EXPERIMENTAL] ListReturnsEntities: List returns entities.
*AggregatedReturnsApi* | [**upsertReturns**](docs/AggregatedReturnsApi.md#upsertreturns) | **POST** /api/returns/{scope}/{code}/{entityType}/{entityScope}/{entityCode} | [EXPERIMENTAL] UpsertReturns: Upsert Returns
*AggregatedReturnsApi* | [**upsertReturnsEntity**](docs/AggregatedReturnsApi.md#upsertreturnsentity) | **POST** /api/returns | [EXPERIMENTAL] UpsertReturnsEntity: Upsert returns entity.
*AggregationApi* | [**generateConfigurationRecipe**](docs/AggregationApi.md#generateconfigurationrecipe) | **POST** /api/aggregation/{scope}/{code}/$generateconfigurationrecipe | [EXPERIMENTAL] GenerateConfigurationRecipe: Generates a recipe sufficient to perform valuations for the given portfolio.
*AggregationApi* | [**getQueryableKeys**](docs/AggregationApi.md#getqueryablekeys) | **GET** /api/results/queryable/keys | GetQueryableKeys: Query the set of supported \"addresses\" that can be queried from the aggregation endpoint.
*AggregationApi* | [**getQueryableKeysForMetrics**](docs/AggregationApi.md#getqueryablekeysformetrics) | **POST** /api/aggregation/$queryablekeys | [EARLY ACCESS] GetQueryableKeysForMetrics: Query the queryable keys behind a given set of valuation metrics.
*AggregationApi* | [**getValuation**](docs/AggregationApi.md#getvaluation) | **POST** /api/aggregation/$valuation | GetValuation: Perform valuation for a list of portfolios and/or portfolio groups
*AggregationApi* | [**getValuationOfWeightedInstruments**](docs/AggregationApi.md#getvaluationofweightedinstruments) | **POST** /api/aggregation/$valuationinlined | GetValuationOfWeightedInstruments: Perform valuation for an inlined portfolio
*AllocationEventsApi* | [**batchReceiveAllocationEvent**](docs/AllocationEventsApi.md#batchreceiveallocationevent) | **POST** /api/allocationevents/{scope}/{code}/receipts/$batch | [EARLY ACCESS] BatchReceiveAllocationEvent: Record several receipts against an Allocation Event.
*AllocationEventsApi* | [**bookAllocationEvent**](docs/AllocationEventsApi.md#bookallocationevent) | **POST** /api/allocationevents/{scope}/{code}/book | [EARLY ACCESS] BookAllocationEvent: Book an Allocation Event.
*AllocationEventsApi* | [**createAllocationEvent**](docs/AllocationEventsApi.md#createallocationevent) | **POST** /api/allocationevents/{scope} | [EARLY ACCESS] CreateAllocationEvent: Create an Allocation Event.
*AllocationEventsApi* | [**deleteAllocationEvent**](docs/AllocationEventsApi.md#deleteallocationevent) | **DELETE** /api/allocationevents/{scope}/{code} | [EARLY ACCESS] DeleteAllocationEvent: Delete an Allocation Event.
*AllocationEventsApi* | [**getAllocationEvent**](docs/AllocationEventsApi.md#getallocationevent) | **GET** /api/allocationevents/{scope}/{code} | [EARLY ACCESS] GetAllocationEvent: Get an Allocation Event.
*AllocationEventsApi* | [**getAllocationEventNotices**](docs/AllocationEventsApi.md#getallocationeventnotices) | **GET** /api/allocationevents/{scope}/{code}/notices | [EARLY ACCESS] GetAllocationEventNotices: [EARLY ACCESS] GetAllocationEventNotices: Get the notices an allocation event issues to its partners.
*AllocationEventsApi* | [**getAllocationEventReceivables**](docs/AllocationEventsApi.md#getallocationeventreceivables) | **GET** /api/allocationevents/{scope}/{code}/receivables | [EARLY ACCESS] GetAllocationEventReceivables: Get the receivables of an Allocation Event.
*AllocationEventsApi* | [**listAllocationEvents**](docs/AllocationEventsApi.md#listallocationevents) | **GET** /api/allocationevents | [EARLY ACCESS] ListAllocationEvents: List Allocation Events.
*AllocationEventsApi* | [**listAllocationPaymentHolds**](docs/AllocationEventsApi.md#listallocationpaymentholds) | **GET** /api/allocationevents/{scope}/{code}/allocations/{investorRecordId}/holds | [EARLY ACCESS] ListAllocationPaymentHolds: [EARLY ACCESS] ListAllocationPaymentHolds: List the holds placed on a partner's payment.
*AllocationEventsApi* | [**payAllocationEventRefund**](docs/AllocationEventsApi.md#payallocationeventrefund) | **POST** /api/allocationevents/{scope}/{code}/refunds | [EARLY ACCESS] PayAllocationEventRefund: Pay out a refund owed on an Allocation Event.
*AllocationEventsApi* | [**planAllocationEventBooking**](docs/AllocationEventsApi.md#planallocationeventbooking) | **POST** /api/allocationevents/{scope}/{code}/plan | [EARLY ACCESS] PlanAllocationEventBooking: Plan the booking of an Allocation Event.
*AllocationEventsApi* | [**putAllocationPaymentHold**](docs/AllocationEventsApi.md#putallocationpaymenthold) | **PUT** /api/allocationevents/{scope}/{code}/allocations/{investorRecordId}/hold | [EARLY ACCESS] PutAllocationPaymentHold: [EARLY ACCESS] PutAllocationPaymentHold: Place, move or release a hold on a partner's payment.
*AllocationEventsApi* | [**reallocateAllocationEvent**](docs/AllocationEventsApi.md#reallocateallocationevent) | **POST** /api/allocationevents/{scope}/{code}/reallocate | [EARLY ACCESS] ReallocateAllocationEvent: Reallocate an Allocation Event.
*AllocationEventsApi* | [**receiveAllocationEvent**](docs/AllocationEventsApi.md#receiveallocationevent) | **POST** /api/allocationevents/{scope}/{code}/receipts | [EARLY ACCESS] ReceiveAllocationEvent: Record a receipt against an Allocation Event.
*AllocationEventsApi* | [**reverseAllocationEvent**](docs/AllocationEventsApi.md#reverseallocationevent) | **POST** /api/allocationevents/{scope}/{code}/reverse | [EARLY ACCESS] ReverseAllocationEvent: Reverse an Allocation Event.
*AllocationEventsApi* | [**unbookAllocationEvent**](docs/AllocationEventsApi.md#unbookallocationevent) | **POST** /api/allocationevents/{scope}/{code}/unbook | [EARLY ACCESS] UnbookAllocationEvent: Unbook an Allocation Event.
*AllocationEventsApi* | [**upsertAllocationEvent**](docs/AllocationEventsApi.md#upsertallocationevent) | **PUT** /api/allocationevents/{scope}/{code} | [EARLY ACCESS] UpsertAllocationEvent: Upsert an Allocation Event.
*AllocationMapsApi* | [**addAllocationMapException**](docs/AllocationMapsApi.md#addallocationmapexception) | **POST** /api/allocationmaps/{scope}/{code}/exceptions | [EARLY ACCESS] AddAllocationMapException: Add an exception to an Allocation Map.
*AllocationMapsApi* | [**createAllocationMap**](docs/AllocationMapsApi.md#createallocationmap) | **POST** /api/allocationmaps/{scope} | [EARLY ACCESS] CreateAllocationMap: Create an Allocation Map.
*AllocationMapsApi* | [**deleteAllocationMap**](docs/AllocationMapsApi.md#deleteallocationmap) | **DELETE** /api/allocationmaps/{scope}/{code} | [EARLY ACCESS] DeleteAllocationMap: Delete an Allocation Map.
*AllocationMapsApi* | [**getAllocationMap**](docs/AllocationMapsApi.md#getallocationmap) | **GET** /api/allocationmaps/{scope}/{code} | [EARLY ACCESS] GetAllocationMap: Get an Allocation Map.
*AllocationMapsApi* | [**listAllocationMaps**](docs/AllocationMapsApi.md#listallocationmaps) | **GET** /api/allocationmaps | [EARLY ACCESS] ListAllocationMaps: List Allocation Maps.
*AllocationMapsApi* | [**removeAllocationMapException**](docs/AllocationMapsApi.md#removeallocationmapexception) | **DELETE** /api/allocationmaps/{scope}/{code}/exceptions/{investorRecordId} | [EARLY ACCESS] RemoveAllocationMapException: Remove an exception from an Allocation Map.
*AllocationMapsApi* | [**resolveAllocationMap**](docs/AllocationMapsApi.md#resolveallocationmap) | **POST** /api/allocationmaps/{scope}/{code}/resolve | [EARLY ACCESS] ResolveAllocationMap: Resolve an Allocation Map.
*AllocationMapsApi* | [**upsertAllocationMap**](docs/AllocationMapsApi.md#upsertallocationmap) | **PUT** /api/allocationmaps/{scope}/{code} | [EARLY ACCESS] UpsertAllocationMap: Upsert an Allocation Map.
*AllocationsApi* | [**deleteAllocation**](docs/AllocationsApi.md#deleteallocation) | **DELETE** /api/allocations/{scope}/{code} | DeleteAllocation: Delete allocation
*AllocationsApi* | [**getAllocation**](docs/AllocationsApi.md#getallocation) | **GET** /api/allocations/{scope}/{code} | GetAllocation: Get Allocation
*AllocationsApi* | [**listAllocations**](docs/AllocationsApi.md#listallocations) | **GET** /api/allocations | ListAllocations: List Allocations
*AllocationsApi* | [**upsertAllocations**](docs/AllocationsApi.md#upsertallocations) | **POST** /api/allocations | UpsertAllocations: Upsert Allocations
*AmortisationRuleSetsApi* | [**createAmortisationRuleSet**](docs/AmortisationRuleSetsApi.md#createamortisationruleset) | **POST** /api/amortisation/rulesets/{scope} | [EXPERIMENTAL] CreateAmortisationRuleSet: Create an amortisation rule set.
*AmortisationRuleSetsApi* | [**deleteAmortisationRulesInterval**](docs/AmortisationRuleSetsApi.md#deleteamortisationrulesinterval) | **DELETE** /api/amortisation/rulesets/{scope}/{code}/rulesIntervals | DeleteAmortisationRulesInterval: Delete a rules interval of an amortisation rule set.
*AmortisationRuleSetsApi* | [**deleteAmortisationRuleset**](docs/AmortisationRuleSetsApi.md#deleteamortisationruleset) | **DELETE** /api/amortisation/rulesets/{scope}/{code} | [EXPERIMENTAL] DeleteAmortisationRuleset: Delete an amortisation rule set.
*AmortisationRuleSetsApi* | [**getAmortisationRuleSet**](docs/AmortisationRuleSetsApi.md#getamortisationruleset) | **GET** /api/amortisation/rulesets/{scope}/{code} | [EXPERIMENTAL] GetAmortisationRuleSet: Retrieve the definition of a single amortisation rule set
*AmortisationRuleSetsApi* | [**listAmortisationRuleSets**](docs/AmortisationRuleSetsApi.md#listamortisationrulesets) | **GET** /api/amortisation/rulesets | [EXPERIMENTAL] ListAmortisationRuleSets: List amortisation rule sets.
*AmortisationRuleSetsApi* | [**listAmortisationRulesIntervals**](docs/AmortisationRuleSetsApi.md#listamortisationrulesintervals) | **GET** /api/amortisation/rulesets/{scope}/{code}/rulesIntervals | ListAmortisationRulesIntervals: List the rules intervals of an amortisation rule set.
*AmortisationRuleSetsApi* | [**setAmortisationRules**](docs/AmortisationRuleSetsApi.md#setamortisationrules) | **PUT** /api/amortisation/rulesets/{scope}/{code}/rules | [EXPERIMENTAL] SetAmortisationRules: Set Amortisation Rules on an existing Amortisation Rule Set.
*AmortisationRuleSetsApi* | [**updateAmortisationRuleSetDetails**](docs/AmortisationRuleSetsApi.md#updateamortisationrulesetdetails) | **PUT** /api/amortisation/rulesets/{scope}/{code}/details | [EXPERIMENTAL] UpdateAmortisationRuleSetDetails: Update an amortisation rule set.
*ApplicationMetadataApi* | [**getExcelAddin**](docs/ApplicationMetadataApi.md#getexceladdin) | **GET** /api/metadata/downloads/exceladdin | GetExcelAddin: Download Excel Addin
*ApplicationMetadataApi* | [**getLatestAsAt**](docs/ApplicationMetadataApi.md#getlatestasat) | **GET** /api/metadata/asat | [EXPERIMENTAL] GetLatestAsAt: Get latest AsAt
*ApplicationMetadataApi* | [**getLusidVersions**](docs/ApplicationMetadataApi.md#getlusidversions) | **GET** /api/metadata/versions | GetLusidVersions: Get LUSID versions
*ApplicationMetadataApi* | [**listAccessControlledResources**](docs/ApplicationMetadataApi.md#listaccesscontrolledresources) | **GET** /api/metadata/access/resources | ListAccessControlledResources: Get resources available for access control
*ApplicationMetadataApi* | [**listApiEndpoints**](docs/ApplicationMetadataApi.md#listapiendpoints) | **GET** /api/metadata/endpoints | ListApiEndpoints: Get the API endpoints available
*BlocksApi* | [**deleteBlock**](docs/BlocksApi.md#deleteblock) | **DELETE** /api/blocks/{scope}/{code} | DeleteBlock: Delete block
*BlocksApi* | [**getBlock**](docs/BlocksApi.md#getblock) | **GET** /api/blocks/{scope}/{code} | GetBlock: Get Block
*BlocksApi* | [**listBlocks**](docs/BlocksApi.md#listblocks) | **GET** /api/blocks | ListBlocks: List Blocks
*BlocksApi* | [**upsertBlocks**](docs/BlocksApi.md#upsertblocks) | **POST** /api/blocks | UpsertBlocks: Upsert Block
*CalendarsApi* | [**addBusinessDaysToDate**](docs/CalendarsApi.md#addbusinessdaystodate) | **POST** /api/calendars/businessday/{scope}/add | [EARLY ACCESS] AddBusinessDaysToDate: Adds the requested number of Business Days to the provided date.
*CalendarsApi* | [**addDateToCalendar**](docs/CalendarsApi.md#adddatetocalendar) | **PUT** /api/calendars/generic/{scope}/{code}/dates | AddDateToCalendar: Add a date to a calendar
*CalendarsApi* | [**batchUpsertDatesForCalendar**](docs/CalendarsApi.md#batchupsertdatesforcalendar) | **POST** /api/calendars/generic/{scope}/{code}/dates/$batchUpsert | BatchUpsertDatesForCalendar: Batch upsert dates to a calendar
*CalendarsApi* | [**createCalendar**](docs/CalendarsApi.md#createcalendar) | **POST** /api/calendars/generic | [EARLY ACCESS] CreateCalendar: Create a calendar in its generic form
*CalendarsApi* | [**deleteCalendar**](docs/CalendarsApi.md#deletecalendar) | **DELETE** /api/calendars/generic/{scope}/{code} | [EARLY ACCESS] DeleteCalendar: Delete a calendar
*CalendarsApi* | [**deleteDateFromCalendar**](docs/CalendarsApi.md#deletedatefromcalendar) | **DELETE** /api/calendars/generic/{scope}/{code}/dates/{dateId} | DeleteDateFromCalendar: Remove a date from a calendar
*CalendarsApi* | [**deleteDatesFromCalendar**](docs/CalendarsApi.md#deletedatesfromcalendar) | **POST** /api/calendars/generic/{scope}/{code}/dates/$delete | DeleteDatesFromCalendar: Delete dates from a calendar
*CalendarsApi* | [**generateSchedule**](docs/CalendarsApi.md#generateschedule) | **POST** /api/calendars/schedule/{scope} | [EARLY ACCESS] GenerateSchedule: Generate an ordered schedule of dates.
*CalendarsApi* | [**getCalendar**](docs/CalendarsApi.md#getcalendar) | **GET** /api/calendars/generic/{scope}/{code} | GetCalendar: Get a calendar in its generic form
*CalendarsApi* | [**getDates**](docs/CalendarsApi.md#getdates) | **GET** /api/calendars/generic/{scope}/{code}/dates | [EARLY ACCESS] GetDates: Get dates for a specific calendar
*CalendarsApi* | [**isBusinessDateTime**](docs/CalendarsApi.md#isbusinessdatetime) | **GET** /api/calendars/businessday/{scope}/{code} | [EARLY ACCESS] IsBusinessDateTime: Check whether a DateTime is a \"Business DateTime\"
*CalendarsApi* | [**listCalendars**](docs/CalendarsApi.md#listcalendars) | **GET** /api/calendars/generic | [EARLY ACCESS] ListCalendars: List Calendars
*CalendarsApi* | [**listCalendarsInScope**](docs/CalendarsApi.md#listcalendarsinscope) | **GET** /api/calendars/generic/{scope} | ListCalendarsInScope: List all calenders in a specified scope
*CalendarsApi* | [**resolveTenors**](docs/CalendarsApi.md#resolvetenors) | **POST** /api/calendars/tenors/resolve | [EARLY ACCESS] ResolveTenors: Resolve tenor strings to settlement dates.
*CalendarsApi* | [**updateCalendar**](docs/CalendarsApi.md#updatecalendar) | **POST** /api/calendars/generic/{scope}/{code} | [EARLY ACCESS] UpdateCalendar: Update a calendar
*ChartOfAccountsApi* | [**correctPostingModuleRuleVersion**](docs/ChartOfAccountsApi.md#correctpostingmoduleruleversion) | **PUT** /api/chartofaccounts/{scope}/{code}/postingmodules/{postingModuleCode}/postingrules/{ruleId}/versions/{version} | [EARLY ACCESS] CorrectPostingModuleRuleVersion: Correct a version of a rule of a Posting Module
*ChartOfAccountsApi* | [**createChartOfAccounts**](docs/ChartOfAccountsApi.md#createchartofaccounts) | **POST** /api/chartofaccounts/{scope} | [EARLY ACCESS] CreateChartOfAccounts: Create a Chart of Accounts
*ChartOfAccountsApi* | [**createCleardownModule**](docs/ChartOfAccountsApi.md#createcleardownmodule) | **POST** /api/chartofaccounts/{scope}/{code}/cleardownmodules | [EARLY ACCESS] CreateCleardownModule: Create a Cleardown Module
*ChartOfAccountsApi* | [**createGeneralLedgerProfile**](docs/ChartOfAccountsApi.md#creategeneralledgerprofile) | **POST** /api/chartofaccounts/{scope}/{code}/generalledgerprofile | [EARLY ACCESS] CreateGeneralLedgerProfile: Create a General Ledger Profile.
*ChartOfAccountsApi* | [**createPostingModule**](docs/ChartOfAccountsApi.md#createpostingmodule) | **POST** /api/chartofaccounts/{scope}/{code}/postingmodules | [EARLY ACCESS] CreatePostingModule: Create a Posting Module
*ChartOfAccountsApi* | [**deleteAccounts**](docs/ChartOfAccountsApi.md#deleteaccounts) | **POST** /api/chartofaccounts/{scope}/{code}/accounts/$delete | [EARLY ACCESS] DeleteAccounts: Soft or hard delete multiple accounts
*ChartOfAccountsApi* | [**deleteChartOfAccounts**](docs/ChartOfAccountsApi.md#deletechartofaccounts) | **DELETE** /api/chartofaccounts/{scope}/{code} | [EARLY ACCESS] DeleteChartOfAccounts: Delete a Chart of Accounts
*ChartOfAccountsApi* | [**deleteCleardownModule**](docs/ChartOfAccountsApi.md#deletecleardownmodule) | **DELETE** /api/chartofaccounts/{scope}/{code}/cleardownmodules/{cleardownModuleCode} | [EARLY ACCESS] DeleteCleardownModule: Delete a Cleardown Module.
*ChartOfAccountsApi* | [**deleteGeneralLedgerProfile**](docs/ChartOfAccountsApi.md#deletegeneralledgerprofile) | **DELETE** /api/chartofaccounts/{scope}/{code}/generalledgerprofile/{generalLedgerProfileCode} | [EARLY ACCESS] DeleteGeneralLedgerProfile: Delete a General Ledger Profile.
*ChartOfAccountsApi* | [**deletePostingModule**](docs/ChartOfAccountsApi.md#deletepostingmodule) | **DELETE** /api/chartofaccounts/{scope}/{code}/postingmodules/{postingModuleCode} | [EARLY ACCESS] DeletePostingModule: Delete a Posting Module.
*ChartOfAccountsApi* | [**deletePostingModuleRuleVersion**](docs/ChartOfAccountsApi.md#deletepostingmoduleruleversion) | **DELETE** /api/chartofaccounts/{scope}/{code}/postingmodules/{postingModuleCode}/postingrules/{ruleId}/versions/{version} | [EARLY ACCESS] DeletePostingModuleRuleVersion: Delete a version of a rule of a Posting Module
*ChartOfAccountsApi* | [**getAccount**](docs/ChartOfAccountsApi.md#getaccount) | **GET** /api/chartofaccounts/{scope}/{code}/accounts/{accountCode} | [EARLY ACCESS] GetAccount: Get Account
*ChartOfAccountsApi* | [**getAccountProperties**](docs/ChartOfAccountsApi.md#getaccountproperties) | **GET** /api/chartofaccounts/{scope}/{code}/accounts/{accountCode}/properties | [EARLY ACCESS] GetAccountProperties: Get Account properties
*ChartOfAccountsApi* | [**getChartOfAccounts**](docs/ChartOfAccountsApi.md#getchartofaccounts) | **GET** /api/chartofaccounts/{scope}/{code} | [EARLY ACCESS] GetChartOfAccounts: Get ChartOfAccounts
*ChartOfAccountsApi* | [**getChartOfAccountsProperties**](docs/ChartOfAccountsApi.md#getchartofaccountsproperties) | **GET** /api/chartofaccounts/{scope}/{code}/properties | [EARLY ACCESS] GetChartOfAccountsProperties: Get chart of accounts properties
*ChartOfAccountsApi* | [**getCleardownModule**](docs/ChartOfAccountsApi.md#getcleardownmodule) | **GET** /api/chartofaccounts/{scope}/{code}/cleardownmodules/{cleardownModuleCode} | [EARLY ACCESS] GetCleardownModule: Get a Cleardown Module
*ChartOfAccountsApi* | [**getGeneralLedgerProfile**](docs/ChartOfAccountsApi.md#getgeneralledgerprofile) | **GET** /api/chartofaccounts/{scope}/{code}/generalledgerprofile/{generalLedgerProfileCode} | [EARLY ACCESS] GetGeneralLedgerProfile: Get a General Ledger Profile.
*ChartOfAccountsApi* | [**getPostingModule**](docs/ChartOfAccountsApi.md#getpostingmodule) | **GET** /api/chartofaccounts/{scope}/{code}/postingmodules/{postingModuleCode} | [EARLY ACCESS] GetPostingModule: Get a Posting Module
*ChartOfAccountsApi* | [**listAccounts**](docs/ChartOfAccountsApi.md#listaccounts) | **GET** /api/chartofaccounts/{scope}/{code}/accounts | [EARLY ACCESS] ListAccounts: List Accounts
*ChartOfAccountsApi* | [**listChartsOfAccounts**](docs/ChartOfAccountsApi.md#listchartsofaccounts) | **GET** /api/chartofaccounts | [EARLY ACCESS] ListChartsOfAccounts: List Charts of Accounts
*ChartOfAccountsApi* | [**listCleardownModuleRules**](docs/ChartOfAccountsApi.md#listcleardownmodulerules) | **GET** /api/chartofaccounts/{scope}/{code}/cleardownmodules/{cleardownModuleCode}/cleardownrules | [EARLY ACCESS] ListCleardownModuleRules: List Cleardown Module Rules
*ChartOfAccountsApi* | [**listCleardownModules**](docs/ChartOfAccountsApi.md#listcleardownmodules) | **GET** /api/chartofaccounts/{scope}/{code}/cleardownmodules | [EARLY ACCESS] ListCleardownModules: List Cleardown Modules
*ChartOfAccountsApi* | [**listGeneralLedgerProfiles**](docs/ChartOfAccountsApi.md#listgeneralledgerprofiles) | **GET** /api/chartofaccounts/{scope}/{code}/generalledgerprofile | [EARLY ACCESS] ListGeneralLedgerProfiles: List General Ledger Profiles.
*ChartOfAccountsApi* | [**listPostingModuleRules**](docs/ChartOfAccountsApi.md#listpostingmodulerules) | **GET** /api/chartofaccounts/{scope}/{code}/postingmodules/{postingModuleCode}/postingrules | [EARLY ACCESS] ListPostingModuleRules: List Posting Module Rules
*ChartOfAccountsApi* | [**listPostingModules**](docs/ChartOfAccountsApi.md#listpostingmodules) | **GET** /api/chartofaccounts/{scope}/{code}/postingmodules | [EARLY ACCESS] ListPostingModules: List Posting Modules
*ChartOfAccountsApi* | [**patchChartOfAccounts**](docs/ChartOfAccountsApi.md#patchchartofaccounts) | **PATCH** /api/chartofaccounts/{scope}/{code} | [EARLY ACCESS] PatchChartOfAccounts: Patch a Chart of Accounts.
*ChartOfAccountsApi* | [**patchCleardownModule**](docs/ChartOfAccountsApi.md#patchcleardownmodule) | **PATCH** /api/chartofaccounts/{scope}/{code}/cleardownmodules/{cleardownModuleCode} | [EARLY ACCESS] PatchCleardownModule: Patch a Cleardown Module
*ChartOfAccountsApi* | [**patchPostingModule**](docs/ChartOfAccountsApi.md#patchpostingmodule) | **PATCH** /api/chartofaccounts/{scope}/{code}/postingmodules/{postingModuleCode} | [EARLY ACCESS] PatchPostingModule: Patch a Posting Module
*ChartOfAccountsApi* | [**setCleardownModuleDetails**](docs/ChartOfAccountsApi.md#setcleardownmoduledetails) | **PUT** /api/chartofaccounts/{scope}/{code}/cleardownmodules/{cleardownModuleCode} | [EARLY ACCESS] SetCleardownModuleDetails: Set the details of a Cleardown Module
*ChartOfAccountsApi* | [**setCleardownModuleRules**](docs/ChartOfAccountsApi.md#setcleardownmodulerules) | **PUT** /api/chartofaccounts/{scope}/{code}/cleardownmodules/{cleardownModuleCode}/cleardownrules | [EARLY ACCESS] SetCleardownModuleRules: Set the rules of a Cleardown Module
*ChartOfAccountsApi* | [**setGeneralLedgerProfileMappings**](docs/ChartOfAccountsApi.md#setgeneralledgerprofilemappings) | **PUT** /api/chartofaccounts/{scope}/{code}/generalledgerprofile/{generalLedgerProfileCode}/mappings | [EARLY ACCESS] SetGeneralLedgerProfileMappings: Sets the General Ledger Profile Mappings.
*ChartOfAccountsApi* | [**setPostingModuleDetails**](docs/ChartOfAccountsApi.md#setpostingmoduledetails) | **PUT** /api/chartofaccounts/{scope}/{code}/postingmodules/{postingModuleCode} | [EARLY ACCESS] SetPostingModuleDetails: Set the details of a Posting Module
*ChartOfAccountsApi* | [**setPostingModuleRules**](docs/ChartOfAccountsApi.md#setpostingmodulerules) | **PUT** /api/chartofaccounts/{scope}/{code}/postingmodules/{postingModuleCode}/postingrules | [EARLY ACCESS] SetPostingModuleRules: Set the rules of a Posting Module
*ChartOfAccountsApi* | [**supersedePostingModuleRule**](docs/ChartOfAccountsApi.md#supersedepostingmodulerule) | **POST** /api/chartofaccounts/{scope}/{code}/postingmodules/{postingModuleCode}/postingrules/{ruleId}/$supersede | [EARLY ACCESS] SupersedePostingModuleRule: Supersede a rule of a Posting Module
*ChartOfAccountsApi* | [**upsertAccountProperties**](docs/ChartOfAccountsApi.md#upsertaccountproperties) | **POST** /api/chartofaccounts/{scope}/{code}/accounts/{accountCode}/properties/$upsert | [EARLY ACCESS] UpsertAccountProperties: Upsert account properties
*ChartOfAccountsApi* | [**upsertAccounts**](docs/ChartOfAccountsApi.md#upsertaccounts) | **POST** /api/chartofaccounts/{scope}/{code}/accounts | [EARLY ACCESS] UpsertAccounts: Upsert Accounts
*ChartOfAccountsApi* | [**upsertChartOfAccountsProperties**](docs/ChartOfAccountsApi.md#upsertchartofaccountsproperties) | **POST** /api/chartofaccounts/{scope}/{code}/properties/$upsert | [EARLY ACCESS] UpsertChartOfAccountsProperties: Upsert Chart of Accounts properties
*CheckDefinitionsApi* | [**createCheckDefinition**](docs/CheckDefinitionsApi.md#createcheckdefinition) | **POST** /api/dataquality/checkdefinitions | [EXPERIMENTAL] CreateCheckDefinition: Create a Check Definition
*CheckDefinitionsApi* | [**deleteCheckDefinition**](docs/CheckDefinitionsApi.md#deletecheckdefinition) | **DELETE** /api/dataquality/checkdefinitions/{scope}/{code} | [EXPERIMENTAL] DeleteCheckDefinition: Deletes a particular Check Definition
*CheckDefinitionsApi* | [**deleteRules**](docs/CheckDefinitionsApi.md#deleterules) | **POST** /api/dataquality/checkdefinitions/{scope}/{code}/$deleteRules | [EXPERIMENTAL] DeleteRules: Delete rules on a particular Check Definition
*CheckDefinitionsApi* | [**getCheckDefinition**](docs/CheckDefinitionsApi.md#getcheckdefinition) | **GET** /api/dataquality/checkdefinitions/{scope}/{code} | [EXPERIMENTAL] GetCheckDefinition: Get a single Check Definition by scope and code.
*CheckDefinitionsApi* | [**listCheckDefinitions**](docs/CheckDefinitionsApi.md#listcheckdefinitions) | **GET** /api/dataquality/checkdefinitions | [EXPERIMENTAL] ListCheckDefinitions: List Check Definitions
*CheckDefinitionsApi* | [**runCheckDefinition**](docs/CheckDefinitionsApi.md#runcheckdefinition) | **POST** /api/dataquality/checkdefinitions/{scope}/{code}/$run | [EXPERIMENTAL] RunCheckDefinition: Runs a Check Definition against given dataset.
*CheckDefinitionsApi* | [**updateCheckDefinition**](docs/CheckDefinitionsApi.md#updatecheckdefinition) | **PUT** /api/dataquality/checkdefinitions/{scope}/{code} | [EXPERIMENTAL] UpdateCheckDefinition: Update Check Definition defined by scope and code
*CheckDefinitionsApi* | [**upsertRules**](docs/CheckDefinitionsApi.md#upsertrules) | **POST** /api/dataquality/checkdefinitions/{scope}/{code}/$upsertRules | [EXPERIMENTAL] UpsertRules: Upsert rules to a particular Check Definition
*CollateralApi* | [**acceptMarginCall**](docs/CollateralApi.md#acceptmargincall) | **POST** /api/collateral/margincalls/{runId}/{agreementScope}/{agreementCode}/{item}/{marginType}/{direction}/$accept | [EXPERIMENTAL] AcceptMarginCall: Accept a margin call.
*CollateralApi* | [**batchAcceptMarginCalls**](docs/CollateralApi.md#batchacceptmargincalls) | **POST** /api/collateral/margincalls/$batchAccept | [EXPERIMENTAL] BatchAcceptMarginCalls: Accept several margin calls.
*CollateralApi* | [**disputeMarginCall**](docs/CollateralApi.md#disputemargincall) | **POST** /api/collateral/margincalls/{runId}/{agreementScope}/{agreementCode}/{item}/{marginType}/{direction}/$dispute | [EXPERIMENTAL] DisputeMarginCall: Dispute a margin call.
*CollateralApi* | [**getMarginCall**](docs/CollateralApi.md#getmargincall) | **GET** /api/collateral/margincalls/{runId}/{agreementScope}/{agreementCode}/{item}/{marginType}/{direction} | [EXPERIMENTAL] GetMarginCall: Get a margin call.
*CollateralApi* | [**getMarginCallAllocation**](docs/CollateralApi.md#getmargincallallocation) | **GET** /api/collateral/margincalls/{runId}/{agreementScope}/{agreementCode}/{item}/{marginType}/{direction}/$allocation | [EXPERIMENTAL] GetMarginCallAllocation: [EXPERIMENTAL] GetMarginCallAllocation: Get the collateral proposed for a margin call.
*CollateralApi* | [**getMarginCallExplanation**](docs/CollateralApi.md#getmargincallexplanation) | **GET** /api/collateral/margincalls/{runId}/{agreementScope}/{agreementCode}/{item}/{marginType}/{direction}/$explain | [EXPERIMENTAL] GetMarginCallExplanation: Explain a margin call.
*CollateralApi* | [**getMarginLineExplanation**](docs/CollateralApi.md#getmarginlineexplanation) | **GET** /api/collateral/runs/{runId}/lines/{lineKey}/$explain | [EXPERIMENTAL] GetMarginLineExplanation: Explain a margin line.
*CollateralApi* | [**getMarginRun**](docs/CollateralApi.md#getmarginrun) | **GET** /api/collateral/runs/{runId} | [EXPERIMENTAL] GetMarginRun: Get a margin run.
*CollateralApi* | [**listCollateralSubstitutions**](docs/CollateralApi.md#listcollateralsubstitutions) | **GET** /api/collateral/substitutions | [EXPERIMENTAL] ListCollateralSubstitutions: List the current collateral substitutions.
*CollateralApi* | [**listMarginCallLines**](docs/CollateralApi.md#listmargincalllines) | **GET** /api/collateral/margincalls/{runId}/{agreementScope}/{agreementCode}/{item}/{marginType}/{direction}/lines | [EXPERIMENTAL] ListMarginCallLines: List the margin lines of a call.
*CollateralApi* | [**listMarginCalls**](docs/CollateralApi.md#listmargincalls) | **GET** /api/collateral/margincalls | [EXPERIMENTAL] ListMarginCalls: List margin calls.
*CollateralApi* | [**listMarginLines**](docs/CollateralApi.md#listmarginlines) | **GET** /api/collateral/runs/{runId}/lines | [EXPERIMENTAL] ListMarginLines: List the margin lines of a run.
*CollateralApi* | [**listMarginRunRecommendations**](docs/CollateralApi.md#listmarginrunrecommendations) | **GET** /api/collateral/runs/{runId}/recommendations | [EXPERIMENTAL] ListMarginRunRecommendations: List a margin run's netting recommendations.
*CollateralApi* | [**listMarginRunSubstitutions**](docs/CollateralApi.md#listmarginrunsubstitutions) | **GET** /api/collateral/runs/{runId}/substitutions | [EXPERIMENTAL] ListMarginRunSubstitutions: List a margin run's collateral substitutions.
*CollateralApi* | [**listMarginRuns**](docs/CollateralApi.md#listmarginruns) | **GET** /api/collateral/runs | [EXPERIMENTAL] ListMarginRuns: List margin runs.
*CollateralApi* | [**listNettingRecommendations**](docs/CollateralApi.md#listnettingrecommendations) | **GET** /api/collateral/recommendations | [EXPERIMENTAL] ListNettingRecommendations: List the current netting recommendations.
*CollateralApi* | [**rankMarginCall**](docs/CollateralApi.md#rankmargincall) | **POST** /api/collateral/margincalls/{runId}/{agreementScope}/{agreementCode}/{item}/{marginType}/{direction}/$rank | [EXPERIMENTAL] RankMarginCall: [EXPERIMENTAL] RankMarginCall: Rank the collateral for a margin call again, with the caller's choices.
*CollateralApi* | [**recordCounterpartyDemand**](docs/CollateralApi.md#recordcounterpartydemand) | **POST** /api/collateral/margincalls/{runId}/{agreementScope}/{agreementCode}/{item}/{marginType}/{direction}/$recordCounterpartyDemand | [EXPERIMENTAL] RecordCounterpartyDemand: Record the counterparty's demand against a margin call.
*CollateralApi* | [**retryMarginRun**](docs/CollateralApi.md#retrymarginrun) | **POST** /api/collateral/runs/{runId}/$retry | [EXPERIMENTAL] RetryMarginRun: Retry a margin run.
*CollateralApi* | [**runMarginCalculation**](docs/CollateralApi.md#runmargincalculation) | **POST** /api/collateral/$run | [EXPERIMENTAL] RunMarginCalculation: Run the margin calculation.
*CollateralAgreementsApi* | [**createCollateralAgreement**](docs/CollateralAgreementsApi.md#createcollateralagreement) | **POST** /api/collateralagreements/{scope} | [EXPERIMENTAL] CreateCollateralAgreement: Create a Collateral Agreement.
*CollateralAgreementsApi* | [**deleteCollateralAgreement**](docs/CollateralAgreementsApi.md#deletecollateralagreement) | **DELETE** /api/collateralagreements/{scope}/{code} | [EXPERIMENTAL] DeleteCollateralAgreement: Delete a Collateral Agreement.
*CollateralAgreementsApi* | [**getCollateralAgreement**](docs/CollateralAgreementsApi.md#getcollateralagreement) | **GET** /api/collateralagreements/{scope}/{code} | [EXPERIMENTAL] GetCollateralAgreement: Get a Collateral Agreement.
*CollateralAgreementsApi* | [**getCollateralAgreementApplicability**](docs/CollateralAgreementsApi.md#getcollateralagreementapplicability) | **GET** /api/collateralagreements/{scope}/{code}/$applicability | [EXPERIMENTAL] GetCollateralAgreementApplicability: Preview the portfolios a Collateral Agreement covers.
*CollateralAgreementsApi* | [**listCollateralAgreements**](docs/CollateralAgreementsApi.md#listcollateralagreements) | **GET** /api/collateralagreements | [EXPERIMENTAL] ListCollateralAgreements: List Collateral Agreements.
*CollateralAgreementsApi* | [**upsertCollateralAgreement**](docs/CollateralAgreementsApi.md#upsertcollateralagreement) | **PUT** /api/collateralagreements/{scope}/{code} | [EXPERIMENTAL] UpsertCollateralAgreement: Upsert a Collateral Agreement.
*ComplexMarketDataApi* | [**buildComplexMarketData**](docs/ComplexMarketDataApi.md#buildcomplexmarketdata) | **POST** /api/complexmarketdata/{scope}/$build | [EARLY ACCESS] BuildComplexMarketData: Build a curve and read its values.
*ComplexMarketDataApi* | [**deleteComplexMarketData**](docs/ComplexMarketDataApi.md#deletecomplexmarketdata) | **POST** /api/complexmarketdata/{scope}/$delete | DeleteComplexMarketData: Delete one or more items of complex market data, assuming they are present.
*ComplexMarketDataApi* | [**getComplexMarketData**](docs/ComplexMarketDataApi.md#getcomplexmarketdata) | **POST** /api/complexmarketdata/{scope}/$get | GetComplexMarketData: Get complex market data
*ComplexMarketDataApi* | [**listComplexMarketData**](docs/ComplexMarketDataApi.md#listcomplexmarketdata) | **GET** /api/complexmarketdata | ListComplexMarketData: List the set of ComplexMarketData
*ComplexMarketDataApi* | [**upsertAppendComplexMarketData**](docs/ComplexMarketDataApi.md#upsertappendcomplexmarketdata) | **POST** /api/complexmarketdata/{scope}/$append | [EARLY ACCESS] UpsertAppendComplexMarketData: Appends a new point to the end of a ComplexMarketData definition.
*ComplexMarketDataApi* | [**upsertComplexMarketData**](docs/ComplexMarketDataApi.md#upsertcomplexmarketdata) | **POST** /api/complexmarketdata/{scope} | UpsertComplexMarketData: Upsert a set of complex market data items. This creates or updates the data in Lusid.
*ComplianceApi* | [**closeComplianceBreachesV3**](docs/ComplianceApi.md#closecompliancebreachesv3) | **POST** /api/compliance/v3/breaches/$close | [EXPERIMENTAL] CloseComplianceBreachesV3: [EXPERIMENTAL] Close V3 compliance breaches.
*ComplianceApi* | [**createComplianceTemplate**](docs/ComplianceApi.md#createcompliancetemplate) | **POST** /api/compliance/templates/{scope} | [EARLY ACCESS] CreateComplianceTemplate: Create a Compliance Rule Template
*ComplianceApi* | [**deleteComplianceRule**](docs/ComplianceApi.md#deletecompliancerule) | **DELETE** /api/compliance/rules/{scope}/{code} | [EARLY ACCESS] DeleteComplianceRule: Delete compliance rule.
*ComplianceApi* | [**deleteComplianceRuleGroupV3**](docs/ComplianceApi.md#deletecompliancerulegroupv3) | **DELETE** /api/compliance/v3/rulegroups/{scope}/{code} | [EXPERIMENTAL] DeleteComplianceRuleGroupV3: [EXPERIMENTAL] Delete a V3 compliance rule group.
*ComplianceApi* | [**deleteComplianceRuleV3**](docs/ComplianceApi.md#deletecompliancerulev3) | **DELETE** /api/compliance/v3/rules/{scope}/{code} | [EXPERIMENTAL] DeleteComplianceRuleV3: [EXPERIMENTAL] Delete a V3 compliance rule.
*ComplianceApi* | [**deleteComplianceTemplate**](docs/ComplianceApi.md#deletecompliancetemplate) | **DELETE** /api/compliance/templates/{scope}/{code} | [EARLY ACCESS] DeleteComplianceTemplate: Delete a ComplianceRuleTemplate
*ComplianceApi* | [**describeComplianceRuleV3**](docs/ComplianceApi.md#describecompliancerulev3) | **GET** /api/compliance/v3/rules/{scope}/{code}/$describe | [EXPERIMENTAL] DescribeComplianceRuleV3: [EXPERIMENTAL] Describe a V3 compliance rule in plain English.
*ComplianceApi* | [**getComplianceBreachV3**](docs/ComplianceApi.md#getcompliancebreachv3) | **GET** /api/compliance/v3/breaches/{scope}/{code} | [EXPERIMENTAL] GetComplianceBreachV3: [EXPERIMENTAL] Get a V3 compliance breach.
*ComplianceApi* | [**getComplianceRule**](docs/ComplianceApi.md#getcompliancerule) | **GET** /api/compliance/rules/{scope}/{code} | [EARLY ACCESS] GetComplianceRule: Get compliance rule.
*ComplianceApi* | [**getComplianceRuleBreakdown**](docs/ComplianceApi.md#getcompliancerulebreakdown) | **GET** /api/compliance/runs/breakdown/{runScope}/{runCode}/{ruleScope}/{ruleCode} | [EARLY ACCESS] GetComplianceRuleBreakdown: Get the position-level breakdown for a single rule of a compliance run.
*ComplianceApi* | [**getComplianceRuleGroupV3**](docs/ComplianceApi.md#getcompliancerulegroupv3) | **GET** /api/compliance/v3/rulegroups/{scope}/{code} | [EXPERIMENTAL] GetComplianceRuleGroupV3: [EXPERIMENTAL] Get a V3 compliance rule group.
*ComplianceApi* | [**getComplianceRuleResult**](docs/ComplianceApi.md#getcomplianceruleresult) | **GET** /api/compliance/runs/summary/{runScope}/{runCode}/{ruleScope}/{ruleCode} | [EARLY ACCESS] GetComplianceRuleResult: Get detailed results for a specific rule within a compliance run.
*ComplianceApi* | [**getComplianceRuleV3**](docs/ComplianceApi.md#getcompliancerulev3) | **GET** /api/compliance/v3/rules/{scope}/{code} | [EXPERIMENTAL] GetComplianceRuleV3: [EXPERIMENTAL] Get a V3 compliance rule.
*ComplianceApi* | [**getComplianceRunV3**](docs/ComplianceApi.md#getcompliancerunv3) | **GET** /api/compliance/v3/runs/{scope}/{code} | [EXPERIMENTAL] GetComplianceRunV3: [EXPERIMENTAL] Get a saved V3 compliance run.
*ComplianceApi* | [**getComplianceRunV3RuleBreakdown**](docs/ComplianceApi.md#getcompliancerunv3rulebreakdown) | **GET** /api/compliance/v3/runs/{runScope}/{runCode}/portfolioresults/{portfolioScope}/{portfolioCode}/rules/{ruleScope}/{ruleCode}/breakdown | [EXPERIMENTAL] GetComplianceRunV3RuleBreakdown: [EXPERIMENTAL] Get the breakdown of a V3 compliance rule for a portfolio in a run.
*ComplianceApi* | [**getComplianceTemplate**](docs/ComplianceApi.md#getcompliancetemplate) | **GET** /api/compliance/templates/{scope}/{code} | [EARLY ACCESS] GetComplianceTemplate: Get the requested compliance template.
*ComplianceApi* | [**getComplianceV3PortfolioAssignment**](docs/ComplianceApi.md#getcompliancev3portfolioassignment) | **GET** /api/compliance/v3/portfolioassignments/{portfolioScope}/{portfolioCode} | [EXPERIMENTAL] GetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Get the V3 compliance rules attached to a portfolio.
*ComplianceApi* | [**getDecoratedComplianceRunSummary**](docs/ComplianceApi.md#getdecoratedcompliancerunsummary) | **GET** /api/compliance/runs/summary/{scope}/{code}/$decorate | [EARLY ACCESS] GetDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run.
*ComplianceApi* | [**getFilteredDecoratedComplianceRunSummary**](docs/ComplianceApi.md#getfiltereddecoratedcompliancerunsummary) | **POST** /api/compliance/runs/summary/$decorate | [EARLY ACCESS] GetFilteredDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run, optionally restricted to a set of portfolios or portfolio groups.
*ComplianceApi* | [**getLatestComplianceRunV3PortfolioResult**](docs/ComplianceApi.md#getlatestcompliancerunv3portfolioresult) | **GET** /api/compliance/v3/runs/portfolioresults/{portfolioScope}/{portfolioCode}/$latest | [EXPERIMENTAL] GetLatestComplianceRunV3PortfolioResult: [EXPERIMENTAL] Get the latest Standard pre-trade V3 compliance result for a portfolio.
*ComplianceApi* | [**listComplianceBreachesV3**](docs/ComplianceApi.md#listcompliancebreachesv3) | **GET** /api/compliance/v3/breaches | [EXPERIMENTAL] ListComplianceBreachesV3: [EXPERIMENTAL] List V3 compliance breaches.
*ComplianceApi* | [**listComplianceRules**](docs/ComplianceApi.md#listcompliancerules) | **GET** /api/compliance/rules | [EARLY ACCESS] ListComplianceRules: List compliance rules.
*ComplianceApi* | [**listComplianceRulesV3**](docs/ComplianceApi.md#listcompliancerulesv3) | **GET** /api/compliance/v3/rules | [EXPERIMENTAL] ListComplianceRulesV3: [EXPERIMENTAL] List V3 compliance rules.
*ComplianceApi* | [**listComplianceRunV3PortfolioResults**](docs/ComplianceApi.md#listcompliancerunv3portfolioresults) | **GET** /api/compliance/v3/runs/portfolioresults | [EXPERIMENTAL] ListComplianceRunV3PortfolioResults: [EXPERIMENTAL] List saved V3 compliance run portfolio results.
*ComplianceApi* | [**listComplianceRuns**](docs/ComplianceApi.md#listcomplianceruns) | **GET** /api/compliance/runs | [EARLY ACCESS] ListComplianceRuns: List historical compliance run identifiers.
*ComplianceApi* | [**listComplianceRunsV3**](docs/ComplianceApi.md#listcompliancerunsv3) | **GET** /api/compliance/v3/runs | [EXPERIMENTAL] ListComplianceRunsV3: [EXPERIMENTAL] List saved V3 compliance runs.
*ComplianceApi* | [**listComplianceTemplates**](docs/ComplianceApi.md#listcompliancetemplates) | **GET** /api/compliance/templates | [EARLY ACCESS] ListComplianceTemplates: List compliance templates.
*ComplianceApi* | [**listOrderBreachHistory**](docs/ComplianceApi.md#listorderbreachhistory) | **GET** /api/compliance/runs/breaches | [EARLY ACCESS] ListOrderBreachHistory: List Historical Order Breaches.
*ComplianceApi* | [**markComplianceRunV3Incomplete**](docs/ComplianceApi.md#markcompliancerunv3incomplete) | **POST** /api/compliance/v3/runs/{scope}/{code}/$markincomplete | [EXPERIMENTAL] MarkComplianceRunV3Incomplete: [EXPERIMENTAL] Mark a stalled V3 compliance run Incomplete.
*ComplianceApi* | [**resolveComplianceV3PortfolioRules**](docs/ComplianceApi.md#resolvecompliancev3portfoliorules) | **GET** /api/compliance/v3/portfolioassignments/{portfolioScope}/{portfolioCode}/$resolve | [EXPERIMENTAL] ResolveComplianceV3PortfolioRules: [EXPERIMENTAL] Resolve the V3 compliance rules that apply to a portfolio.
*ComplianceApi* | [**runCompliance**](docs/ComplianceApi.md#runcompliance) | **POST** /api/compliance/runs | [EARLY ACCESS] RunCompliance: Run a compliance check.
*ComplianceApi* | [**runCompliancePreview**](docs/ComplianceApi.md#runcompliancepreview) | **POST** /api/compliance/preview/runs | [EARLY ACCESS] RunCompliancePreview: Run a compliance check.
*ComplianceApi* | [**runComplianceV3Standard**](docs/ComplianceApi.md#runcompliancev3standard) | **POST** /api/compliance/v3/runs/$standard | [EXPERIMENTAL] RunComplianceV3Standard: [EXPERIMENTAL] Start a Standard run of one or more individual portfolios against the V3 compliance rules  attached to each.
*ComplianceApi* | [**runComplianceV3Test**](docs/ComplianceApi.md#runcompliancev3test) | **POST** /api/compliance/v3/runs/$test | [EXPERIMENTAL] RunComplianceV3Test: [EXPERIMENTAL] Start a Test run of V3 compliance rules against one or more individual portfolios.
*ComplianceApi* | [**setComplianceV3PortfolioAssignment**](docs/ComplianceApi.md#setcompliancev3portfolioassignment) | **PUT** /api/compliance/v3/portfolioassignments/{portfolioScope}/{portfolioCode} | [EXPERIMENTAL] SetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Set the V3 compliance rules attached to a portfolio.
*ComplianceApi* | [**updateComplianceTemplate**](docs/ComplianceApi.md#updatecompliancetemplate) | **PUT** /api/compliance/templates/{scope}/{code} | [EARLY ACCESS] UpdateComplianceTemplate: Update a ComplianceRuleTemplate
*ComplianceApi* | [**upsertComplianceRule**](docs/ComplianceApi.md#upsertcompliancerule) | **POST** /api/compliance/rules | [EARLY ACCESS] UpsertComplianceRule: Upsert a compliance rule.
*ComplianceApi* | [**upsertComplianceRuleGroupV3**](docs/ComplianceApi.md#upsertcompliancerulegroupv3) | **POST** /api/compliance/v3/rulegroups | [EXPERIMENTAL] UpsertComplianceRuleGroupV3: [EXPERIMENTAL] Upsert a V3 compliance rule group.
*ComplianceApi* | [**upsertComplianceRuleV3**](docs/ComplianceApi.md#upsertcompliancerulev3) | **POST** /api/compliance/v3/rules | [EXPERIMENTAL] UpsertComplianceRuleV3: [EXPERIMENTAL] Upsert a V3 compliance rule.
*ComplianceApi* | [**upsertComplianceRunSummary**](docs/ComplianceApi.md#upsertcompliancerunsummary) | **POST** /api/compliance/runs/summary | [EARLY ACCESS] UpsertComplianceRunSummary: Upsert a compliance run summary.
*ComplianceApi* | [**validateComplianceRuleV3**](docs/ComplianceApi.md#validatecompliancerulev3) | **POST** /api/compliance/v3/rules/$validate | [EXPERIMENTAL] ValidateComplianceRuleV3: [EXPERIMENTAL] Validate a V3 compliance rule definition.
*CompositePortfoliosApi* | [**changeCompositePortfolioMembership**](docs/CompositePortfoliosApi.md#changecompositeportfoliomembership) | **POST** /api/compositeportfolios/{scope}/{code}/constituents | [EXPERIMENTAL] ChangeCompositePortfolioMembership: Change composite portfolio membership
*CompositePortfoliosApi* | [**createCompositePortfolio**](docs/CompositePortfoliosApi.md#createcompositeportfolio) | **POST** /api/compositeportfolios/{scope} | [EXPERIMENTAL] CreateCompositePortfolio: Create composite portfolio
*ConfigurationRecipeApi* | [**deleteConfigurationRecipe**](docs/ConfigurationRecipeApi.md#deleteconfigurationrecipe) | **DELETE** /api/recipes/{scope}/{code} | DeleteConfigurationRecipe: Delete a Configuration Recipe, assuming that it is present.
*ConfigurationRecipeApi* | [**deleteRecipeComposer**](docs/ConfigurationRecipeApi.md#deleterecipecomposer) | **DELETE** /api/recipes/composer/{scope}/{code} | DeleteRecipeComposer: Delete a Recipe Composer, assuming that it is present.
*ConfigurationRecipeApi* | [**getConfigurationRecipe**](docs/ConfigurationRecipeApi.md#getconfigurationrecipe) | **GET** /api/recipes/{scope}/{code} | GetConfigurationRecipe: Get Configuration Recipe
*ConfigurationRecipeApi* | [**getDerivedRecipe**](docs/ConfigurationRecipeApi.md#getderivedrecipe) | **GET** /api/recipes/derived/{scope}/{code} | GetDerivedRecipe: Get Configuration Recipe either from the store or expanded from a Recipe Composer.
*ConfigurationRecipeApi* | [**getRecipeComposer**](docs/ConfigurationRecipeApi.md#getrecipecomposer) | **GET** /api/recipes/composer/{scope}/{code} | GetRecipeComposer: Get Recipe Composer
*ConfigurationRecipeApi* | [**getRecipeComposerResolvedInline**](docs/ConfigurationRecipeApi.md#getrecipecomposerresolvedinline) | **POST** /api/recipes/composer/resolvedinline$ | GetRecipeComposerResolvedInline: Given a Recipe Composer, this endpoint expands into a Configuration Recipe without persistence. Primarily used for testing purposes.
*ConfigurationRecipeApi* | [**listConfigurationRecipes**](docs/ConfigurationRecipeApi.md#listconfigurationrecipes) | **GET** /api/recipes | ListConfigurationRecipes: List the set of Configuration Recipes
*ConfigurationRecipeApi* | [**listDerivedRecipes**](docs/ConfigurationRecipeApi.md#listderivedrecipes) | **GET** /api/recipes/derived | ListDerivedRecipes: List the complete set of all Configuration Recipes, both from the configuration recipe store and also from expanded recipe composers.
*ConfigurationRecipeApi* | [**listRecipeComposers**](docs/ConfigurationRecipeApi.md#listrecipecomposers) | **GET** /api/recipes/composer | ListRecipeComposers: List the set of Recipe Composers
*ConfigurationRecipeApi* | [**upsertConfigurationRecipe**](docs/ConfigurationRecipeApi.md#upsertconfigurationrecipe) | **POST** /api/recipes | UpsertConfigurationRecipe: Upsert a Configuration Recipe. This creates or updates the data in Lusid.
*ConfigurationRecipeApi* | [**upsertRecipeComposer**](docs/ConfigurationRecipeApi.md#upsertrecipecomposer) | **POST** /api/recipes/composer | UpsertRecipeComposer: Upsert a Recipe Composer. This creates or updates the data in Lusid.
*ConventionsApi* | [**deleteCdsFlowConventions**](docs/ConventionsApi.md#deletecdsflowconventions) | **DELETE** /api/conventions/credit/conventions/{scope}/{code} | [BETA] DeleteCdsFlowConventions: Delete the CDS Flow Conventions of given scope and code, assuming that it is present.
*ConventionsApi* | [**deleteFlowConventions**](docs/ConventionsApi.md#deleteflowconventions) | **DELETE** /api/conventions/rates/flowconventions/{scope}/{code} | [BETA] DeleteFlowConventions: Delete the Flow Conventions of given scope and code, assuming that it is present.
*ConventionsApi* | [**deleteIndexConvention**](docs/ConventionsApi.md#deleteindexconvention) | **DELETE** /api/conventions/rates/indexconventions/{scope}/{code} | [BETA] DeleteIndexConvention: Delete the Index Convention of given scope and code, assuming that it is present.
*ConventionsApi* | [**getCdsFlowConventions**](docs/ConventionsApi.md#getcdsflowconventions) | **GET** /api/conventions/credit/conventions/{scope}/{code} | [BETA] GetCdsFlowConventions: Get CDS Flow Conventions
*ConventionsApi* | [**getFlowConventions**](docs/ConventionsApi.md#getflowconventions) | **GET** /api/conventions/rates/flowconventions/{scope}/{code} | [BETA] GetFlowConventions: Get Flow Conventions
*ConventionsApi* | [**getIndexConvention**](docs/ConventionsApi.md#getindexconvention) | **GET** /api/conventions/rates/indexconventions/{scope}/{code} | [BETA] GetIndexConvention: Get Index Convention
*ConventionsApi* | [**listCdsFlowConventions**](docs/ConventionsApi.md#listcdsflowconventions) | **GET** /api/conventions/credit/conventions | [BETA] ListCdsFlowConventions: List the set of CDS Flow Conventions
*ConventionsApi* | [**listFlowConventions**](docs/ConventionsApi.md#listflowconventions) | **GET** /api/conventions/rates/flowconventions | [BETA] ListFlowConventions: List the set of Flow Conventions
*ConventionsApi* | [**listIndexConvention**](docs/ConventionsApi.md#listindexconvention) | **GET** /api/conventions/rates/indexconventions | [BETA] ListIndexConvention: List the set of Index Conventions
*ConventionsApi* | [**upsertCdsFlowConventions**](docs/ConventionsApi.md#upsertcdsflowconventions) | **POST** /api/conventions/credit/conventions | [BETA] UpsertCdsFlowConventions: Upsert a set of CDS Flow Conventions. This creates or updates the data in Lusid.
*ConventionsApi* | [**upsertFlowConventions**](docs/ConventionsApi.md#upsertflowconventions) | **POST** /api/conventions/rates/flowconventions | [BETA] UpsertFlowConventions: Upsert Flow Conventions. This creates or updates the data in Lusid.
*ConventionsApi* | [**upsertIndexConvention**](docs/ConventionsApi.md#upsertindexconvention) | **POST** /api/conventions/rates/indexconventions | [BETA] UpsertIndexConvention: Upsert a set of Index Convention. This creates or updates the data in Lusid.
*CorporateActionSourcesApi* | [**batchUpsertCorporateActions**](docs/CorporateActionSourcesApi.md#batchupsertcorporateactions) | **POST** /api/corporateactionsources/{scope}/{code}/corporateactions | [EARLY ACCESS] BatchUpsertCorporateActions: Batch upsert corporate actions (instrument transition events) to corporate action source.
*CorporateActionSourcesApi* | [**createCorporateActionSource**](docs/CorporateActionSourcesApi.md#createcorporateactionsource) | **POST** /api/corporateactionsources | [EARLY ACCESS] CreateCorporateActionSource: Create corporate action source
*CorporateActionSourcesApi* | [**deleteCorporateActionSource**](docs/CorporateActionSourcesApi.md#deletecorporateactionsource) | **DELETE** /api/corporateactionsources/{scope}/{code} | [EARLY ACCESS] DeleteCorporateActionSource: Delete a corporate action source
*CorporateActionSourcesApi* | [**deleteCorporateActions**](docs/CorporateActionSourcesApi.md#deletecorporateactions) | **DELETE** /api/corporateactionsources/{scope}/{code}/corporateactions | [EARLY ACCESS] DeleteCorporateActions: Delete corporate actions (instrument transition events) from a corporate action source
*CorporateActionSourcesApi* | [**deleteInstrumentEvents**](docs/CorporateActionSourcesApi.md#deleteinstrumentevents) | **DELETE** /api/corporateactionsources/{scope}/{code}/instrumentevents | [EARLY ACCESS] DeleteInstrumentEvents: Delete instrument events from a corporate action source
*CorporateActionSourcesApi* | [**getCorporateActions**](docs/CorporateActionSourcesApi.md#getcorporateactions) | **GET** /api/corporateactionsources/{scope}/{code}/corporateactions | [EARLY ACCESS] GetCorporateActions: List corporate actions (instrument transition events) from the corporate action source.
*CorporateActionSourcesApi* | [**getInstrumentEvents**](docs/CorporateActionSourcesApi.md#getinstrumentevents) | **GET** /api/corporateactionsources/{scope}/{code}/instrumentevents | [EARLY ACCESS] GetInstrumentEvents: Get extrinsic instrument events out of a given corporate actions source.
*CorporateActionSourcesApi* | [**listCorporateActionSources**](docs/CorporateActionSourcesApi.md#listcorporateactionsources) | **GET** /api/corporateactionsources | [EARLY ACCESS] ListCorporateActionSources: List corporate action sources
*CorporateActionSourcesApi* | [**upsertInstrumentEvents**](docs/CorporateActionSourcesApi.md#upsertinstrumentevents) | **POST** /api/corporateactionsources/{scope}/{code}/instrumentevents | [EARLY ACCESS] UpsertInstrumentEvents: Upsert instrument events to the provided corporate actions source.
*CounterpartiesApi* | [**deleteCounterpartyAgreement**](docs/CounterpartiesApi.md#deletecounterpartyagreement) | **DELETE** /api/counterparties/counterpartyagreements/{scope}/{code} | [EARLY ACCESS] DeleteCounterpartyAgreement: Delete the Counterparty Agreement of given scope and code
*CounterpartiesApi* | [**deleteCreditSupportAnnex**](docs/CounterpartiesApi.md#deletecreditsupportannex) | **DELETE** /api/counterparties/creditsupportannexes/{scope}/{code} | [EARLY ACCESS] DeleteCreditSupportAnnex: Delete the Credit Support Annex of given scope and code
*CounterpartiesApi* | [**getCounterpartyAgreement**](docs/CounterpartiesApi.md#getcounterpartyagreement) | **GET** /api/counterparties/counterpartyagreements/{scope}/{code} | [EARLY ACCESS] GetCounterpartyAgreement: Get Counterparty Agreement
*CounterpartiesApi* | [**getCreditSupportAnnex**](docs/CounterpartiesApi.md#getcreditsupportannex) | **GET** /api/counterparties/creditsupportannexes/{scope}/{code} | [EARLY ACCESS] GetCreditSupportAnnex: Get Credit Support Annex
*CounterpartiesApi* | [**listCounterpartyAgreements**](docs/CounterpartiesApi.md#listcounterpartyagreements) | **GET** /api/counterparties/counterpartyagreements | [EARLY ACCESS] ListCounterpartyAgreements: List the set of Counterparty Agreements
*CounterpartiesApi* | [**listCreditSupportAnnexes**](docs/CounterpartiesApi.md#listcreditsupportannexes) | **GET** /api/counterparties/creditsupportannexes | [EARLY ACCESS] ListCreditSupportAnnexes: List the set of Credit Support Annexes
*CounterpartiesApi* | [**upsertCounterpartyAgreement**](docs/CounterpartiesApi.md#upsertcounterpartyagreement) | **POST** /api/counterparties/counterpartyagreements | [EARLY ACCESS] UpsertCounterpartyAgreement: Upsert Counterparty Agreement
*CounterpartiesApi* | [**upsertCreditSupportAnnex**](docs/CounterpartiesApi.md#upsertcreditsupportannex) | **POST** /api/counterparties/creditsupportannexes | [EARLY ACCESS] UpsertCreditSupportAnnex: Upsert Credit Support Annex
*CurrencyGroupsApi* | [**deleteCurrencyGroup**](docs/CurrencyGroupsApi.md#deletecurrencygroup) | **DELETE** /api/currencies/groups/{code} | [EXPERIMENTAL] DeleteCurrencyGroup: Delete a currency group.
*CurrencyGroupsApi* | [**getCurrencyGroup**](docs/CurrencyGroupsApi.md#getcurrencygroup) | **GET** /api/currencies/groups/{code} | [EXPERIMENTAL] GetCurrencyGroup: Get a currency group.
*CurrencyGroupsApi* | [**listCurrencyGroups**](docs/CurrencyGroupsApi.md#listcurrencygroups) | **GET** /api/currencies/groups | [EXPERIMENTAL] ListCurrencyGroups: List currency groups.
*CurrencyGroupsApi* | [**upsertCurrencyGroup**](docs/CurrencyGroupsApi.md#upsertcurrencygroup) | **POST** /api/currencies/groups | [EXPERIMENTAL] UpsertCurrencyGroup: Upsert a currency group.
*CustomDataModelsApi* | [**batchAmend**](docs/CustomDataModelsApi.md#batchamend) | **POST** /api/datamodel/$batchamend | [EXPERIMENTAL] BatchAmend: Batch amend entities Custom Data Model membership.
*CustomDataModelsApi* | [**createCustomDataModel**](docs/CustomDataModelsApi.md#createcustomdatamodel) | **POST** /api/datamodel/{entityType} | [EXPERIMENTAL] CreateCustomDataModel: Create a Custom Data Model
*CustomDataModelsApi* | [**deleteCustomDataModel**](docs/CustomDataModelsApi.md#deletecustomdatamodel) | **DELETE** /api/datamodel/{entityType}/{scope}/{code} | [EXPERIMENTAL] DeleteCustomDataModel: Delete a Custom Data Model
*CustomDataModelsApi* | [**getCustomDataModel**](docs/CustomDataModelsApi.md#getcustomdatamodel) | **GET** /api/datamodel/{entityType}/{scope}/{code} | [EXPERIMENTAL] GetCustomDataModel: Get a Custom Data Model
*CustomDataModelsApi* | [**listDataModelHierarchies**](docs/CustomDataModelsApi.md#listdatamodelhierarchies) | **GET** /api/datamodel/hierarchies | [EXPERIMENTAL] ListDataModelHierarchies: List Custom Data Model hierarchies.
*CustomDataModelsApi* | [**listSupportedEntityTypes**](docs/CustomDataModelsApi.md#listsupportedentitytypes) | **GET** /api/datamodel/entitytype | [EXPERIMENTAL] ListSupportedEntityTypes: List the currently supported entity types for use in Custom Data Models.
*CustomDataModelsApi* | [**updateCustomDataModel**](docs/CustomDataModelsApi.md#updatecustomdatamodel) | **PUT** /api/datamodel/{entityType}/{scope}/{code} | [EXPERIMENTAL] UpdateCustomDataModel: Update a Custom Data Model
*CustomEntitiesApi* | [**deleteCustomEntity**](docs/CustomEntitiesApi.md#deletecustomentity) | **DELETE** /api/customentities/{entityType}/{identifierType}/{identifierValue} | DeleteCustomEntity: Delete a Custom Entity instance.
*CustomEntitiesApi* | [**deleteCustomEntityAccessMetadata**](docs/CustomEntitiesApi.md#deletecustomentityaccessmetadata) | **DELETE** /api/customentities/{entityType}/{identifierType}/{identifierValue}/metadata/{metadataKey} | [EARLY ACCESS] DeleteCustomEntityAccessMetadata: Delete a Custom Entity Access Metadata entry
*CustomEntitiesApi* | [**getAllCustomEntityAccessMetadata**](docs/CustomEntitiesApi.md#getallcustomentityaccessmetadata) | **GET** /api/customentities/{entityType}/{identifierType}/{identifierValue}/metadata | [EARLY ACCESS] GetAllCustomEntityAccessMetadata: Get all the Access Metadata rules for a Custom Entity
*CustomEntitiesApi* | [**getAllCustomEntityProperties**](docs/CustomEntitiesApi.md#getallcustomentityproperties) | **GET** /api/customentities/{entityType}/{identifierType}/{identifierValue}/properties | [EARLY ACCESS] GetAllCustomEntityProperties: Get all properties related to a Custom Entity instance.
*CustomEntitiesApi* | [**getCustomEntity**](docs/CustomEntitiesApi.md#getcustomentity) | **GET** /api/customentities/{entityType}/{identifierType}/{identifierValue} | GetCustomEntity: Get a Custom Entity instance.
*CustomEntitiesApi* | [**getCustomEntityAccessMetadataByKey**](docs/CustomEntitiesApi.md#getcustomentityaccessmetadatabykey) | **GET** /api/customentities/{entityType}/{identifierType}/{identifierValue}/metadata/{metadataKey} | [EARLY ACCESS] GetCustomEntityAccessMetadataByKey: Get an entry identified by a metadataKey in the Access Metadata of a Custom Entity
*CustomEntitiesApi* | [**getCustomEntityRelationships**](docs/CustomEntitiesApi.md#getcustomentityrelationships) | **GET** /api/customentities/{entityType}/{identifierType}/{identifierValue}/relationships | [EARLY ACCESS] GetCustomEntityRelationships: Get Relationships for Custom Entity
*CustomEntitiesApi* | [**listCustomEntities**](docs/CustomEntitiesApi.md#listcustomentities) | **GET** /api/customentities/{entityType} | ListCustomEntities: List Custom Entities of the specified entityType.
*CustomEntitiesApi* | [**patchCustomEntityAccessMetadata**](docs/CustomEntitiesApi.md#patchcustomentityaccessmetadata) | **PATCH** /api/customentities/{entityType}/{identifierType}/{identifierValue}/metadata | [EARLY ACCESS] PatchCustomEntityAccessMetadata: Patch Access Metadata rules for a Custom Entity.
*CustomEntitiesApi* | [**upsertCustomEntities**](docs/CustomEntitiesApi.md#upsertcustomentities) | **POST** /api/customentities/{entityType}/$batchUpsert | [EARLY ACCESS] UpsertCustomEntities: Batch upsert instances of Custom Entities
*CustomEntitiesApi* | [**upsertCustomEntity**](docs/CustomEntitiesApi.md#upsertcustomentity) | **POST** /api/customentities/{entityType} | UpsertCustomEntity: Upsert a Custom Entity instance
*CustomEntitiesApi* | [**upsertCustomEntityAccessMetadata**](docs/CustomEntitiesApi.md#upsertcustomentityaccessmetadata) | **PUT** /api/customentities/{entityType}/{identifierType}/{identifierValue}/metadata/{metadataKey} | [EARLY ACCESS] UpsertCustomEntityAccessMetadata: Upsert a Custom Entity Access Metadata entry associated with a specific metadataKey. This creates or updates the data in LUSID.
*CustomEntityDefinitionsApi* | [**createCustomEntityDefinition**](docs/CustomEntityDefinitionsApi.md#createcustomentitydefinition) | **POST** /api/customentities/entitytypes | [EARLY ACCESS] CreateCustomEntityDefinition: Define a new Custom Entity type.
*CustomEntityDefinitionsApi* | [**deleteDefinition**](docs/CustomEntityDefinitionsApi.md#deletedefinition) | **DELETE** /api/customentities/entitytypes/{entityType} | [EARLY ACCESS] DeleteDefinition: Delete a Custom Entity type definition.
*CustomEntityDefinitionsApi* | [**getDefinition**](docs/CustomEntityDefinitionsApi.md#getdefinition) | **GET** /api/customentities/entitytypes/{entityType} | [EARLY ACCESS] GetDefinition: Get a Custom Entity type definition.
*CustomEntityDefinitionsApi* | [**listCustomEntityDefinitions**](docs/CustomEntityDefinitionsApi.md#listcustomentitydefinitions) | **GET** /api/customentities/entitytypes | [EARLY ACCESS] ListCustomEntityDefinitions: List the Custom Entity type definitions
*CustomEntityDefinitionsApi* | [**updateCustomEntityDefinition**](docs/CustomEntityDefinitionsApi.md#updatecustomentitydefinition) | **PUT** /api/customentities/entitytypes/{entityType} | [EARLY ACCESS] UpdateCustomEntityDefinition: Modify an existing Custom Entity type.
*CustomEntityTypesApi* | [**createCustomEntityType**](docs/CustomEntityTypesApi.md#createcustomentitytype) | **POST** /api/customentitytypes | [EARLY ACCESS] CreateCustomEntityType: Define a new Custom Entity Type.
*CustomEntityTypesApi* | [**deleteCustomEntityType**](docs/CustomEntityTypesApi.md#deletecustomentitytype) | **DELETE** /api/customentitytypes/{entityType} | [EARLY ACCESS] DeleteCustomEntityType: Delete a Custom Entity type.
*CustomEntityTypesApi* | [**getCustomEntityType**](docs/CustomEntityTypesApi.md#getcustomentitytype) | **GET** /api/customentitytypes/{entityType} | [EARLY ACCESS] GetCustomEntityType: Get a Custom Entity Type.
*CustomEntityTypesApi* | [**listCustomEntityTypes**](docs/CustomEntityTypesApi.md#listcustomentitytypes) | **GET** /api/customentitytypes | [EARLY ACCESS] ListCustomEntityTypes: List Custom Entity Types.
*CustomEntityTypesApi* | [**updateCustomEntityType**](docs/CustomEntityTypesApi.md#updatecustomentitytype) | **PUT** /api/customentitytypes/{entityType} | [EARLY ACCESS] UpdateCustomEntityType: Modify an existing Custom Entity Type.
*CutLabelDefinitionsApi* | [**createCutLabelDefinition**](docs/CutLabelDefinitionsApi.md#createcutlabeldefinition) | **POST** /api/systemconfiguration/cutlabels | CreateCutLabelDefinition: Create a Cut Label
*CutLabelDefinitionsApi* | [**deleteCutLabelDefinition**](docs/CutLabelDefinitionsApi.md#deletecutlabeldefinition) | **DELETE** /api/systemconfiguration/cutlabels/{code} | DeleteCutLabelDefinition: Delete a Cut Label
*CutLabelDefinitionsApi* | [**getCutLabelDefinition**](docs/CutLabelDefinitionsApi.md#getcutlabeldefinition) | **GET** /api/systemconfiguration/cutlabels/{code} | GetCutLabelDefinition: Get a Cut Label
*CutLabelDefinitionsApi* | [**listCutLabelDefinitions**](docs/CutLabelDefinitionsApi.md#listcutlabeldefinitions) | **GET** /api/systemconfiguration/cutlabels | ListCutLabelDefinitions: List Existing Cut Labels
*CutLabelDefinitionsApi* | [**updateCutLabelDefinition**](docs/CutLabelDefinitionsApi.md#updatecutlabeldefinition) | **PUT** /api/systemconfiguration/cutlabels/{code} | UpdateCutLabelDefinition: Update a Cut Label
*DataTypesApi* | [**createDataType**](docs/DataTypesApi.md#createdatatype) | **POST** /api/datatypes | [EARLY ACCESS] CreateDataType: Create data type definition
*DataTypesApi* | [**deleteDataType**](docs/DataTypesApi.md#deletedatatype) | **DELETE** /api/datatypes/{scope}/{code} | DeleteDataType: Delete a data type definition.
*DataTypesApi* | [**getDataType**](docs/DataTypesApi.md#getdatatype) | **GET** /api/datatypes/{scope}/{code} | GetDataType: Get data type definition
*DataTypesApi* | [**getUnitsFromDataType**](docs/DataTypesApi.md#getunitsfromdatatype) | **GET** /api/datatypes/{scope}/{code}/units | [EARLY ACCESS] GetUnitsFromDataType: Get units from data type
*DataTypesApi* | [**listDataTypeSummaries**](docs/DataTypesApi.md#listdatatypesummaries) | **GET** /api/datatypes | [EARLY ACCESS] ListDataTypeSummaries: List all data type summaries, without the reference data
*DataTypesApi* | [**listDataTypes**](docs/DataTypesApi.md#listdatatypes) | **GET** /api/datatypes/{scope} | ListDataTypes: List data types
*DataTypesApi* | [**updateDataType**](docs/DataTypesApi.md#updatedatatype) | **PUT** /api/datatypes/{scope}/{code} | [EARLY ACCESS] UpdateDataType: Update data type definition
*DataTypesApi* | [**updateReferenceData**](docs/DataTypesApi.md#updatereferencedata) | **PUT** /api/datatypes/{scope}/{code}/referencedata | [EARLY ACCESS] UpdateReferenceData: Update all reference data on a data type, includes the reference values, the field definitions, field values
*DataTypesApi* | [**updateReferenceValues**](docs/DataTypesApi.md#updatereferencevalues) | **PUT** /api/datatypes/{scope}/{code}/referencedatavalues | [EARLY ACCESS] UpdateReferenceValues: Update reference data on a data type
*DeemedDisposalDefinitionsApi* | [**createDeemedDisposalDefinition**](docs/DeemedDisposalDefinitionsApi.md#createdeemeddisposaldefinition) | **POST** /api/deemeddisposaldefinitions/{scope} | [EXPERIMENTAL] CreateDeemedDisposalDefinition: Create a Deemed Disposal Definition.
*DeemedDisposalDefinitionsApi* | [**deleteDeemedDisposalDefinition**](docs/DeemedDisposalDefinitionsApi.md#deletedeemeddisposaldefinition) | **DELETE** /api/deemeddisposaldefinitions/{scope}/{code} | [EXPERIMENTAL] DeleteDeemedDisposalDefinition: Delete a Deemed Disposal Definition.
*DeemedDisposalDefinitionsApi* | [**getDeemedDisposalDefinition**](docs/DeemedDisposalDefinitionsApi.md#getdeemeddisposaldefinition) | **GET** /api/deemeddisposaldefinitions/{scope}/{code} | [EXPERIMENTAL] GetDeemedDisposalDefinition: Get a Deemed Disposal Definition.
*DeemedDisposalDefinitionsApi* | [**listDeemedDisposalDefinitions**](docs/DeemedDisposalDefinitionsApi.md#listdeemeddisposaldefinitions) | **GET** /api/deemeddisposaldefinitions | [EXPERIMENTAL] ListDeemedDisposalDefinitions: List Deemed Disposal Definitions.
*DeemedDisposalDefinitionsApi* | [**updateDeemedDisposalDefinition**](docs/DeemedDisposalDefinitionsApi.md#updatedeemeddisposaldefinition) | **PUT** /api/deemeddisposaldefinitions/{scope}/{code} | [EXPERIMENTAL] UpdateDeemedDisposalDefinition: Update a Deemed Disposal Definition.
*DerivedTransactionPortfoliosApi* | [**createDerivedPortfolio**](docs/DerivedTransactionPortfoliosApi.md#createderivedportfolio) | **POST** /api/derivedtransactionportfolios/{scope} | CreateDerivedPortfolio: Create derived portfolio
*DerivedTransactionPortfoliosApi* | [**deleteDerivedPortfolioDetails**](docs/DerivedTransactionPortfoliosApi.md#deletederivedportfoliodetails) | **DELETE** /api/derivedtransactionportfolios/{scope}/{code}/details | [EARLY ACCESS] DeleteDerivedPortfolioDetails: Delete derived portfolio details
*EligibleCollateralSchedulesApi* | [**createEligibleCollateralSchedule**](docs/EligibleCollateralSchedulesApi.md#createeligiblecollateralschedule) | **POST** /api/eligiblecollateralschedules/{scope} | [EXPERIMENTAL] CreateEligibleCollateralSchedule: Create an Eligible Collateral Schedule.
*EligibleCollateralSchedulesApi* | [**deleteEligibleCollateralSchedule**](docs/EligibleCollateralSchedulesApi.md#deleteeligiblecollateralschedule) | **DELETE** /api/eligiblecollateralschedules/{scope}/{code} | [EXPERIMENTAL] DeleteEligibleCollateralSchedule: Delete an Eligible Collateral Schedule.
*EligibleCollateralSchedulesApi* | [**getEligibleCollateralSchedule**](docs/EligibleCollateralSchedulesApi.md#geteligiblecollateralschedule) | **GET** /api/eligiblecollateralschedules/{scope}/{code} | [EXPERIMENTAL] GetEligibleCollateralSchedule: Get an Eligible Collateral Schedule.
*EligibleCollateralSchedulesApi* | [**listEligibleCollateralSchedules**](docs/EligibleCollateralSchedulesApi.md#listeligiblecollateralschedules) | **GET** /api/eligiblecollateralschedules | [EXPERIMENTAL] ListEligibleCollateralSchedules: List Eligible Collateral Schedules.
*EligibleCollateralSchedulesApi* | [**upsertEligibleCollateralSchedule**](docs/EligibleCollateralSchedulesApi.md#upserteligiblecollateralschedule) | **PUT** /api/eligiblecollateralschedules/{scope}/{code} | [EXPERIMENTAL] UpsertEligibleCollateralSchedule: Upsert an Eligible Collateral Schedule.
*EntitiesApi* | [**getBookmarkByEntityUniqueId**](docs/EntitiesApi.md#getbookmarkbyentityuniqueid) | **GET** /api/entities/bookmarks/{entityUniqueId} | GetBookmarkByEntityUniqueId: Get bookmark by EntityUniqueId
*EntitiesApi* | [**getComplianceRuleByEntityUniqueId**](docs/EntitiesApi.md#getcompliancerulebyentityuniqueid) | **GET** /api/entities/compliancerules/{entityUniqueId} | [EARLY ACCESS] GetComplianceRuleByEntityUniqueId: Get compliance rule by EntityUniqueId
*EntitiesApi* | [**getComplianceRuleTemplateByEntityUniqueId**](docs/EntitiesApi.md#getcomplianceruletemplatebyentityuniqueid) | **GET** /api/entities/complianceruletemplates/{entityUniqueId} | [EARLY ACCESS] GetComplianceRuleTemplateByEntityUniqueId: Get compliance rule template by EntityUniqueId
*EntitiesApi* | [**getCorporateActionSourceByEntityUniqueId**](docs/EntitiesApi.md#getcorporateactionsourcebyentityuniqueid) | **GET** /api/entities/corporateactionsources/{entityUniqueId} | [EARLY ACCESS] GetCorporateActionSourceByEntityUniqueId: Get corporate action source by EntityUniqueId
*EntitiesApi* | [**getCustomEntityByEntityUniqueId**](docs/EntitiesApi.md#getcustomentitybyentityuniqueid) | **GET** /api/entities/customentities/{entityUniqueId} | GetCustomEntityByEntityUniqueId: Get a Custom Entity instance by its EntityUniqueId
*EntitiesApi* | [**getDataTypeByEntityUniqueId**](docs/EntitiesApi.md#getdatatypebyentityuniqueid) | **GET** /api/entities/datatypes/{entityUniqueId} | GetDataTypeByEntityUniqueId: Get DataType by EntityUniqueId
*EntitiesApi* | [**getEntityHistory**](docs/EntitiesApi.md#getentityhistory) | **GET** /api/entities/{entityType}/{entityUniqueId}/history | GetEntityHistory: List an entity's history information
*EntitiesApi* | [**getHoldingEntitlementByEntityUniqueId**](docs/EntitiesApi.md#getholdingentitlementbyentityuniqueid) | **GET** /api/entities/holdingentitlements/{entityUniqueId} | [EARLY ACCESS] GetHoldingEntitlementByEntityUniqueId: [EARLY ACCESS] Get holding entitlement by unique id
*EntitiesApi* | [**getInstrumentByEntityUniqueId**](docs/EntitiesApi.md#getinstrumentbyentityuniqueid) | **GET** /api/entities/instruments/{entityUniqueId} | GetInstrumentByEntityUniqueId: Get instrument by EntityUniqueId
*EntitiesApi* | [**getInstrumentEventByEntityUniqueId**](docs/EntitiesApi.md#getinstrumenteventbyentityuniqueid) | **GET** /api/entities/instrumentevents/{entityUniqueId} | [EARLY ACCESS] GetInstrumentEventByEntityUniqueId: Get instrument event by EntityUniqueId
*EntitiesApi* | [**getInstrumentEventInstructionByEntityUniqueId**](docs/EntitiesApi.md#getinstrumenteventinstructionbyentityuniqueid) | **GET** /api/entities/instrumenteventinstructions/{entityUniqueId} | GetInstrumentEventInstructionByEntityUniqueId: Get instrument event instruction by EntityUniqueId
*EntitiesApi* | [**getPortfolioByEntityUniqueId**](docs/EntitiesApi.md#getportfoliobyentityuniqueid) | **GET** /api/entities/portfolios/{entityUniqueId} | GetPortfolioByEntityUniqueId: Get portfolio by EntityUniqueId
*EntitiesApi* | [**getPortfolioChanges**](docs/EntitiesApi.md#getportfoliochanges) | **GET** /api/entities/changes/portfolios | GetPortfolioChanges: Get the next change to each portfolio in a scope.
*EntitiesApi* | [**getPropertyDefinitionByEntityUniqueId**](docs/EntitiesApi.md#getpropertydefinitionbyentityuniqueid) | **GET** /api/entities/propertydefinitions/{entityUniqueId} | GetPropertyDefinitionByEntityUniqueId: Get property definition by EntityUniqueId
*EntitiesApi* | [**getTransactionByEntityUniqueId**](docs/EntitiesApi.md#gettransactionbyentityuniqueid) | **GET** /api/entities/transactions/{entityUniqueId} | GetTransactionByEntityUniqueId: Get transaction by EntityUniqueId
*EntitiesApi* | [**getValuationPointByEntityUniqueId**](docs/EntitiesApi.md#getvaluationpointbyentityuniqueid) | **GET** /api/entities/valuationpoints/{entityUniqueId} | GetValuationPointByEntityUniqueId: Get valuation point by EntityUniqueId
*EntityResolversApi* | [**createEntityResolver**](docs/EntityResolversApi.md#createentityresolver) | **POST** /api/entityresolvers | [EXPERIMENTAL] CreateEntityResolver: Create an Entity Resolver
*EntityResolversApi* | [**deleteEntityResolver**](docs/EntityResolversApi.md#deleteentityresolver) | **DELETE** /api/entityresolvers/{scope}/{code} | [EXPERIMENTAL] DeleteEntityResolver: Delete an Entity Resolver
*EntityResolversApi* | [**getEntityResolver**](docs/EntityResolversApi.md#getentityresolver) | **GET** /api/entityresolvers/{scope}/{code} | [EXPERIMENTAL] GetEntityResolver: Get a single Entity Resolver
*EntityResolversApi* | [**updateEntityResolver**](docs/EntityResolversApi.md#updateentityresolver) | **PUT** /api/entityresolvers/{scope}/{code} | [EXPERIMENTAL] UpdateEntityResolver: Update an Entity Resolver
*ExecutionsApi* | [**deleteExecution**](docs/ExecutionsApi.md#deleteexecution) | **DELETE** /api/executions/{scope}/{code} | DeleteExecution: Delete execution
*ExecutionsApi* | [**getExecution**](docs/ExecutionsApi.md#getexecution) | **GET** /api/executions/{scope}/{code} | GetExecution: Get Execution
*ExecutionsApi* | [**listExecutions**](docs/ExecutionsApi.md#listexecutions) | **GET** /api/executions | ListExecutions: List Executions
*ExecutionsApi* | [**upsertExecutions**](docs/ExecutionsApi.md#upsertexecutions) | **POST** /api/executions | UpsertExecutions: Upsert Execution
*ExpressionsApi* | [**validateExpression**](docs/ExpressionsApi.md#validateexpression) | **POST** /api/expressions/$validate | [EXPERIMENTAL] ValidateExpression: ValidateExpression
*FeeTypesApi* | [**createFeeType**](docs/FeeTypesApi.md#createfeetype) | **POST** /api/feetypes/{scope} | [EARLY ACCESS] CreateFeeType: Create a FeeType.
*FeeTypesApi* | [**deleteFeeType**](docs/FeeTypesApi.md#deletefeetype) | **DELETE** /api/feetypes/{scope}/{code} | [EARLY ACCESS] DeleteFeeType: Delete a FeeType.
*FeeTypesApi* | [**getFeeTemplateSpecifications**](docs/FeeTypesApi.md#getfeetemplatespecifications) | **GET** /api/feetypes/feetransactiontemplatespecification | [EARLY ACCESS] GetFeeTemplateSpecifications: Get FeeTemplateSpecifications used in the FeeType.
*FeeTypesApi* | [**getFeeType**](docs/FeeTypesApi.md#getfeetype) | **GET** /api/feetypes/{scope}/{code} | [EARLY ACCESS] GetFeeType: Get a FeeType
*FeeTypesApi* | [**listFeeTypes**](docs/FeeTypesApi.md#listfeetypes) | **GET** /api/feetypes | [EARLY ACCESS] ListFeeTypes: List FeeTypes
*FeeTypesApi* | [**updateFeeType**](docs/FeeTypesApi.md#updatefeetype) | **PUT** /api/feetypes/{scope}/{code} | [EARLY ACCESS] UpdateFeeType: Update a FeeType.
*FundConfigurationApi* | [**createFundConfiguration**](docs/FundConfigurationApi.md#createfundconfiguration) | **POST** /api/fundconfigurations/{scope} | [EARLY ACCESS] CreateFundConfiguration: Create a FundConfiguration.
*FundConfigurationApi* | [**deleteFundConfiguration**](docs/FundConfigurationApi.md#deletefundconfiguration) | **DELETE** /api/fundconfigurations/{scope}/{code} | [EARLY ACCESS] DeleteFundConfiguration: Delete a FundConfiguration.
*FundConfigurationApi* | [**getFundConfiguration**](docs/FundConfigurationApi.md#getfundconfiguration) | **GET** /api/fundconfigurations/{scope}/{code} | [EARLY ACCESS] GetFundConfiguration: Get FundConfiguration.
*FundConfigurationApi* | [**listFundConfigurations**](docs/FundConfigurationApi.md#listfundconfigurations) | **GET** /api/fundconfigurations | [EARLY ACCESS] ListFundConfigurations: List FundConfiguration.
*FundConfigurationApi* | [**patchFundConfiguration**](docs/FundConfigurationApi.md#patchfundconfiguration) | **PATCH** /api/fundconfigurations/{scope}/{code} | [EARLY ACCESS] PatchFundConfiguration: Patch Fund Configuration.
*FundConfigurationApi* | [**upsertFundConfigurationProperties**](docs/FundConfigurationApi.md#upsertfundconfigurationproperties) | **POST** /api/fundconfigurations/{scope}/{code}/properties/$upsert | [EARLY ACCESS] UpsertFundConfigurationProperties: Upsert FundConfiguration properties
*FundStructuresApi* | [**addFundStructureMember**](docs/FundStructuresApi.md#addfundstructuremember) | **POST** /api/fundstructures/{scope}/{code}/members | [EARLY ACCESS] AddFundStructureMember: Add a member to a Fund Structure.
*FundStructuresApi* | [**closeFundStructure**](docs/FundStructuresApi.md#closefundstructure) | **POST** /api/fundstructures/{scope}/{code}/$close | [EARLY ACCESS] CloseFundStructure: [EXPERIMENTAL] CloseFundStructure: Finalise a valuation point across a Fund Structure.
*FundStructuresApi* | [**createFundStructure**](docs/FundStructuresApi.md#createfundstructure) | **POST** /api/fundstructures/{scope} | [EARLY ACCESS] CreateFundStructure: Create a Fund Structure.
*FundStructuresApi* | [**deleteFundStructure**](docs/FundStructuresApi.md#deletefundstructure) | **DELETE** /api/fundstructures/{scope}/{code} | [EARLY ACCESS] DeleteFundStructure: Delete a Fund Structure.
*FundStructuresApi* | [**getFundStructure**](docs/FundStructuresApi.md#getfundstructure) | **GET** /api/fundstructures/{scope}/{code} | [EARLY ACCESS] GetFundStructure: Get a Fund Structure.
*FundStructuresApi* | [**listFundStructures**](docs/FundStructuresApi.md#listfundstructures) | **GET** /api/fundstructures | [EARLY ACCESS] ListFundStructures: List Fund Structures.
*FundStructuresApi* | [**removeFundStructureMember**](docs/FundStructuresApi.md#removefundstructuremember) | **DELETE** /api/fundstructures/{scope}/{code}/members/{nodeCode} | [EARLY ACCESS] RemoveFundStructureMember: Remove a member from a Fund Structure.
*FundStructuresApi* | [**upsertFundStructure**](docs/FundStructuresApi.md#upsertfundstructure) | **PUT** /api/fundstructures/{scope}/{code} | [EARLY ACCESS] UpsertFundStructure: Upsert a Fund Structure.
*FundValuationTemplatesApi* | [**deleteValuationAddressKeyTemplate**](docs/FundValuationTemplatesApi.md#deletevaluationaddresskeytemplate) | **DELETE** /api/fundvaluationtemplates/{scope}/{code} | [EXPERIMENTAL] DeleteValuationAddressKeyTemplate: Delete a Valuation Template.
*FundValuationTemplatesApi* | [**getValuationAddressKeyTemplate**](docs/FundValuationTemplatesApi.md#getvaluationaddresskeytemplate) | **GET** /api/fundvaluationtemplates/{scope}/{code} | [EXPERIMENTAL] GetValuationAddressKeyTemplate: Get a Valuation Template.
*FundValuationTemplatesApi* | [**listValuationAddressKeyTemplates**](docs/FundValuationTemplatesApi.md#listvaluationaddresskeytemplates) | **GET** /api/fundvaluationtemplates | [EXPERIMENTAL] ListValuationAddressKeyTemplates: List Valuation Templates.
*FundValuationTemplatesApi* | [**upsertValuationAddressKeyTemplate**](docs/FundValuationTemplatesApi.md#upsertvaluationaddresskeytemplate) | **PUT** /api/fundvaluationtemplates/{scope}/{code} | [EXPERIMENTAL] UpsertValuationAddressKeyTemplate: Upsert a Valuation Template.
*FundsApi* | [**acceptEstimateValuationPoint**](docs/FundsApi.md#acceptestimatevaluationpoint) | **POST** /api/funds/{scope}/{code}/valuationpoints/$acceptestimate | [EARLY ACCESS] AcceptEstimateValuationPoint: Accepts an Estimate Valuation Point.
*FundsApi* | [**accrueCarry**](docs/FundsApi.md#accruecarry) | **POST** /api/funds/{scope}/{code}/carry/$accrue | [EARLY ACCESS] AccrueCarry: [EXPERIMENTAL] AccrueCarry: Accrue carried interest to the Fund's partners.
*FundsApi* | [**acknowledgeTaxLateChanges**](docs/FundsApi.md#acknowledgetaxlatechanges) | **POST** /api/funds/{scope}/{code}/tax/late-changes/$acknowledge | [EARLY ACCESS] AcknowledgeTaxLateChanges: [EARLY ACCESS] AcknowledgeTaxLateChanges: Acknowledge the changes made to a tax period after its tax return went Final.
*FundsApi* | [**addAllocationGroups**](docs/FundsApi.md#addallocationgroups) | **POST** /api/funds/{scope}/{code}/allocationgroups | [EARLY ACCESS] AddAllocationGroups: Add Allocation Groups to a Fund.
*FundsApi* | [**addSeries**](docs/FundsApi.md#addseries) | **POST** /api/funds/{scope}/{code}/series | [EARLY ACCESS] AddSeries: Add Series to a Fund.
*FundsApi* | [**addShareClasses**](docs/FundsApi.md#addshareclasses) | **POST** /api/funds/{scope}/{code}/shareclasses | [EXPERIMENTAL] AddShareClasses: Add ShareClasses to a Fund.
*FundsApi* | [**advanceTaxReturn**](docs/FundsApi.md#advancetaxreturn) | **POST** /api/funds/{scope}/{code}/tax/return/$advance | [EARLY ACCESS] AdvanceTaxReturn: [EARLY ACCESS] AdvanceTaxReturn: Advance the tax return one workflow step.
*FundsApi* | [**approveTaxProvision**](docs/FundsApi.md#approvetaxprovision) | **POST** /api/funds/{scope}/{code}/valuationpoints/{diaryEntryCode}/tax/provision/$approve | [EARLY ACCESS] ApproveTaxProvision: [EARLY ACCESS] ApproveTaxProvision: Approve the deferred-tax provision of a Valuation Point.
*FundsApi* | [**calculateManagementFees**](docs/FundsApi.md#calculatemanagementfees) | **POST** /api/funds/{scope}/{code}/fees/$calculate | [EARLY ACCESS] CalculateManagementFees: [EXPERIMENTAL] CalculateManagementFees: Calculate the management fee per partner for a period.
*FundsApi* | [**cancelAdjustHoldingsForFund**](docs/FundsApi.md#canceladjustholdingsforfund) | **DELETE** /api/funds/{scope}/{code}/holdings | [EXPERIMENTAL] CancelAdjustHoldingsForFund: Cancel adjust holdings for Fund
*FundsApi* | [**checkPartnershipTransactionTypes**](docs/FundsApi.md#checkpartnershiptransactiontypes) | **GET** /api/funds/{scope}/{code}/partnershipaccounting/typecheck | [EARLY ACCESS] CheckPartnershipTransactionTypes: [EXPERIMENTAL] CheckPartnershipTransactionTypes: Check the Fund's transaction types against its partnership configuration pack.
*FundsApi* | [**createFacility**](docs/FundsApi.md#createfacility) | **POST** /api/funds/{scope}/{code}/facilities | [EARLY ACCESS] CreateFacility: [EARLY ACCESS] CreateFacility: Create a Facility.
*FundsApi* | [**createFee**](docs/FundsApi.md#createfee) | **POST** /api/funds/{scope}/{code}/fees | [EARLY ACCESS] CreateFee: Create a Fee.
*FundsApi* | [**createFund**](docs/FundsApi.md#createfund) | **POST** /api/funds/{scope} | [EARLY ACCESS] CreateFund: Create a Fund.
*FundsApi* | [**createFundV2**](docs/FundsApi.md#createfundv2) | **POST** /api/funds/v2/{scope} | [EARLY ACCESS] CreateFundV2: Create a Fund V2 (Preview).
*FundsApi* | [**createPartnerAllocationTable**](docs/FundsApi.md#createpartnerallocationtable) | **POST** /api/funds/{scope}/{code}/partnerallocationtables | [EARLY ACCESS] CreatePartnerAllocationTable: [EXPERIMENTAL] CreatePartnerAllocationTable: Supply a partner allocation table for a period of the Fund.
*FundsApi* | [**createValuationPoint**](docs/FundsApi.md#createvaluationpoint) | **POST** /api/funds/{scope}/{code}/valuationpoints/$create | [EARLY ACCESS] CreateValuationPoint: Create a Valuation Point.
*FundsApi* | [**deactivateNavTypes**](docs/FundsApi.md#deactivatenavtypes) | **POST** /api/funds/{scope}/{code}/deactivateNavTypes | [EARLY ACCESS] DeactivateNavTypes: Deactivate NAV types on a Fund.
*FundsApi* | [**deleteBookmark**](docs/FundsApi.md#deletebookmark) | **DELETE** /api/funds/{scope}/{code}/bookmarks/{bookmarkCode} | [EARLY ACCESS] DeleteBookmark: Delete a Bookmark.
*FundsApi* | [**deleteFacility**](docs/FundsApi.md#deletefacility) | **DELETE** /api/funds/{scope}/{code}/facilities/{facilityCode} | [EARLY ACCESS] DeleteFacility: [EARLY ACCESS] DeleteFacility: Delete a Facility.
*FundsApi* | [**deleteFee**](docs/FundsApi.md#deletefee) | **DELETE** /api/funds/{scope}/{code}/fees/{feeCode} | [EARLY ACCESS] DeleteFee: Delete a Fee.
*FundsApi* | [**deleteFund**](docs/FundsApi.md#deletefund) | **DELETE** /api/funds/{scope}/{code} | [EARLY ACCESS] DeleteFund: Delete a Fund.
*FundsApi* | [**deleteNavActivityAdjustments**](docs/FundsApi.md#deletenavactivityadjustments) | **POST** /api/funds/{scope}/{code}/navAdjustment/$delete | [EARLY ACCESS] DeleteNavActivityAdjustments: Delete Nav activity adjustments.
*FundsApi* | [**deletePartnerAllocationTable**](docs/FundsApi.md#deletepartnerallocationtable) | **DELETE** /api/funds/{scope}/{code}/partnerallocationtables/{tableCode} | [EARLY ACCESS] DeletePartnerAllocationTable: [EXPERIMENTAL] DeletePartnerAllocationTable: Delete a partner allocation table.
*FundsApi* | [**deleteSeries**](docs/FundsApi.md#deleteseries) | **DELETE** /api/funds/{scope}/{code}/shareclasses/{shareClassCode}/series/{seriesIdentifier} | [EARLY ACCESS] DeleteSeries: [EARLY ACCESS] DeleteSeries: Remove a Series from a Share Class of a Fund.
*FundsApi* | [**deleteTaxCostRecord**](docs/FundsApi.md#deletetaxcostrecord) | **DELETE** /api/funds/{scope}/{code}/taxcostrecords/{taxCostRecordCode} | [EXPERIMENTAL] DeleteTaxCostRecord: [EXPERIMENTAL] DeleteTaxCostRecord: Delete a Tax Cost Record.
*FundsApi* | [**deleteValuationPoint**](docs/FundsApi.md#deletevaluationpoint) | **DELETE** /api/funds/{scope}/{code}/valuationpoints/{diaryEntryCode} | [EARLY ACCESS] DeleteValuationPoint: Delete a Valuation Point.
*FundsApi* | [**diffPartnerStatement**](docs/FundsApi.md#diffpartnerstatement) | **GET** /api/funds/{scope}/{code}/partners/{investorRecordId}/statements/{statementId}/$diff | [EARLY ACCESS] DiffPartnerStatement: [EXPERIMENTAL] DiffPartnerStatement: Compare two of a partner's statements.
*FundsApi* | [**dryRunPartnerAllocationTable**](docs/FundsApi.md#dryrunpartnerallocationtable) | **POST** /api/funds/{scope}/{code}/partnerallocationtables/{tableCode}/$dryrun | [EARLY ACCESS] DryRunPartnerAllocationTable: [EXPERIMENTAL] DryRunPartnerAllocationTable: Dry-run a partner allocation table.
*FundsApi* | [**finaliseCandidateValuationPoint**](docs/FundsApi.md#finalisecandidatevaluationpoint) | **POST** /api/funds/{scope}/{code}/valuationpoints/$finalisecandidate | [EARLY ACCESS] FinaliseCandidateValuationPoint: Finalise a Candidate Valuation Point.
*FundsApi* | [**getA2BDataForFund**](docs/FundsApi.md#geta2bdataforfund) | **POST** /api/funds/{scope}/{code}/valuationpoints/a2b/$query | [EARLY ACCESS] GetA2BDataForFund: Get A2B data for a Fund.
*FundsApi* | [**getA2BMovementsForFund**](docs/FundsApi.md#geta2bmovementsforfund) | **POST** /api/funds/{scope}/{code}/valuationpoints/a2bmovements/$query | [EARLY ACCESS] GetA2BMovementsForFund: Get A2B movements for transaction portfolios in a Fund.
*FundsApi* | [**getFacility**](docs/FundsApi.md#getfacility) | **GET** /api/funds/{scope}/{code}/facilities/{facilityCode} | [EARLY ACCESS] GetFacility: [EARLY ACCESS] GetFacility: Get a Facility for a specified Fund.
*FundsApi* | [**getFee**](docs/FundsApi.md#getfee) | **GET** /api/funds/{scope}/{code}/fees/{feeCode} | [EARLY ACCESS] GetFee: Get a Fee for a specified Fund.
*FundsApi* | [**getFeeProperties**](docs/FundsApi.md#getfeeproperties) | **GET** /api/funds/{scope}/{code}/fees/{feeCode}/properties | [EARLY ACCESS] GetFeeProperties: Get Fee properties.
*FundsApi* | [**getFund**](docs/FundsApi.md#getfund) | **GET** /api/funds/{scope}/{code} | [EARLY ACCESS] GetFund: Get a Fund.
*FundsApi* | [**getFundPerformance**](docs/FundsApi.md#getfundperformance) | **GET** /api/funds/{scope}/{code}/performance | [EARLY ACCESS] GetFundPerformance: [EARLY ACCESS] GetFundPerformance: Get a fund's performance measures over all its partners.
*FundsApi* | [**getFundProperties**](docs/FundsApi.md#getfundproperties) | **GET** /api/funds/{scope}/{code}/properties | [EARLY ACCESS] GetFundProperties: Get Fund properties.
*FundsApi* | [**getFundTaxScope**](docs/FundsApi.md#getfundtaxscope) | **GET** /api/funds/{scope}/{code}/tax/scope | [EARLY ACCESS] GetFundTaxScope: [EARLY ACCESS] GetFundTaxScope: Get the UK chargeable-gains tax scope of a fund.
*FundsApi* | [**getHoldingContributorsForFund**](docs/FundsApi.md#getholdingcontributorsforfund) | **POST** /api/funds/{scope}/{code}/holdings/{holdingId}/contributors | [EARLY ACCESS] GetHoldingContributorsForFund: Get holdings contributors for transaction portfolios in a Fund.
*FundsApi* | [**getHoldingsForFund**](docs/FundsApi.md#getholdingsforfund) | **POST** /api/funds/{scope}/{code}/$holdings | [EARLY ACCESS] GetHoldingsForFund: Get holdings for transaction portfolios in a Fund.
*FundsApi* | [**getOpenCloseMovementReportForFund**](docs/FundsApi.md#getopenclosemovementreportforfund) | **POST** /api/funds/{scope}/{code}/valuationpoints/openclose/$query | [EARLY ACCESS] GetOpenCloseMovementReportForFund: Get the open, close and movement report for a Fund.
*FundsApi* | [**getPartnerAllocationTable**](docs/FundsApi.md#getpartnerallocationtable) | **GET** /api/funds/{scope}/{code}/partnerallocationtables/{tableCode} | [EARLY ACCESS] GetPartnerAllocationTable: [EXPERIMENTAL] GetPartnerAllocationTable: Get a partner allocation table of the Fund.
*FundsApi* | [**getPartnerCapitalAccount**](docs/FundsApi.md#getpartnercapitalaccount) | **GET** /api/funds/{scope}/{code}/partners/{irScope}/{irCode}/capitalaccount | [EARLY ACCESS] GetPartnerCapitalAccount: [EARLY ACCESS] GetPartnerCapitalAccount: Get a partner's capital account statement.
*FundsApi* | [**getPartnerPerformance**](docs/FundsApi.md#getpartnerperformance) | **GET** /api/funds/{scope}/{code}/partners/{irScope}/{irCode}/performance | [EARLY ACCESS] GetPartnerPerformance: [EARLY ACCESS] GetPartnerPerformance: Get a partner's performance measures.
*FundsApi* | [**getPartnerUnfundedReconciliation**](docs/FundsApi.md#getpartnerunfundedreconciliation) | **GET** /api/funds/{scope}/{code}/partners/{investorRecordId}/unfundedreconciliation | [EARLY ACCESS] GetPartnerUnfundedReconciliation: [EARLY ACCESS] GetPartnerUnfundedReconciliation: Get a partner's unfunded commitment statement.
*FundsApi* | [**getPartners**](docs/FundsApi.md#getpartners) | **GET** /api/funds/{scope}/{code}/partners | [EARLY ACCESS] GetPartners: [EARLY ACCESS] GetPartners: Get the partners of a partnership fund.
*FundsApi* | [**getPartnershipConfigPack**](docs/FundsApi.md#getpartnershipconfigpack) | **GET** /api/funds/{scope}/{code}/partnershipaccounting/configpack | [EARLY ACCESS] GetPartnershipConfigPack: [EXPERIMENTAL] GetPartnershipConfigPack: Get the partnership configuration pack of a Fund.
*FundsApi* | [**getRegistryForFund**](docs/FundsApi.md#getregistryforfund) | **GET** /api/funds/{scope}/{code}/registry | [EARLY ACCESS] GetRegistryForFund: [EARLY ACCESS] GetRegistryForFund: Get the registry of a Fund.
*FundsApi* | [**getSeries**](docs/FundsApi.md#getseries) | **GET** /api/funds/{scope}/{code}/series | [EARLY ACCESS] GetSeries: [EARLY ACCESS] GetSeries: List the Series of a Fund.
*FundsApi* | [**getTaxDeemedDisposal**](docs/FundsApi.md#gettaxdeemeddisposal) | **GET** /api/funds/{scope}/{code}/tax/deemed-disposals/{holdingId}/{date} | [EARLY ACCESS] GetTaxDeemedDisposal: [EARLY ACCESS] GetTaxDeemedDisposal: Get one deemed disposal.
*FundsApi* | [**getTaxDeemedDisposals**](docs/FundsApi.md#gettaxdeemeddisposals) | **GET** /api/funds/{scope}/{code}/tax/deemed-disposals | [EARLY ACCESS] GetTaxDeemedDisposals: [EARLY ACCESS] GetTaxDeemedDisposals: List the deemed disposals of a Fund or company.
*FundsApi* | [**getTaxFundReconciliation**](docs/FundsApi.md#gettaxfundreconciliation) | **GET** /api/funds/{scope}/{code}/tax/fund-reconciliation | [EARLY ACCESS] GetTaxFundReconciliation: [EARLY ACCESS] GetTaxFundReconciliation: Reconcile a company's tax figures to its member funds.
*FundsApi* | [**getTaxFundReconciliationHolding**](docs/FundsApi.md#gettaxfundreconciliationholding) | **GET** /api/funds/{scope}/{code}/tax/fund-reconciliation/holdings/{holdingId} | [EARLY ACCESS] GetTaxFundReconciliationHolding: [EARLY ACCESS] GetTaxFundReconciliationHolding: Drill into one holding of the company-to-funds reconciliation.
*FundsApi* | [**getTaxLateChangeImpact**](docs/FundsApi.md#gettaxlatechangeimpact) | **GET** /api/funds/{scope}/{code}/tax/late-changes/impact | [EARLY ACCESS] GetTaxLateChangeImpact: [EARLY ACCESS] GetTaxLateChangeImpact: Get the impact of the changes made to a tax period after its tax return went Final.
*FundsApi* | [**getTaxLedgerReconciliation**](docs/FundsApi.md#gettaxledgerreconciliation) | **GET** /api/funds/{scope}/{code}/tax/ledger-reconciliation | [EARLY ACCESS] GetTaxLedgerReconciliation: [EARLY ACCESS] GetTaxLedgerReconciliation: Reconcile the tax figures of a Fund or company to its ledger.
*FundsApi* | [**getTaxLedgerReconciliationHolding**](docs/FundsApi.md#gettaxledgerreconciliationholding) | **GET** /api/funds/{scope}/{code}/tax/ledger-reconciliation/holdings/{holdingId} | [EARLY ACCESS] GetTaxLedgerReconciliationHolding: [EARLY ACCESS] GetTaxLedgerReconciliationHolding: Drill into one holding of the tax-to-ledger reconciliation.
*FundsApi* | [**getTaxProvision**](docs/FundsApi.md#gettaxprovision) | **GET** /api/funds/{scope}/{code}/tax/provision | [EARLY ACCESS] GetTaxProvision: [EARLY ACCESS] GetTaxProvision: Get the deferred-tax provision of a Valuation Point.
*FundsApi* | [**getTaxReturn**](docs/FundsApi.md#gettaxreturn) | **GET** /api/funds/{scope}/{code}/tax/return | [EARLY ACCESS] GetTaxReturn: [EARLY ACCESS] GetTaxReturn: Get the year-end tax return of a Fund or company.
*FundsApi* | [**getTaxSyncStatus**](docs/FundsApi.md#gettaxsyncstatus) | **GET** /api/funds/{scope}/{code}/tax/sync | [EARLY ACCESS] GetTaxSyncStatus: [EARLY ACCESS] GetTaxSyncStatus: Get the tax sync position of each portfolio in a Fund.
*FundsApi* | [**getTaxTakeOnReconciliation**](docs/FundsApi.md#gettaxtakeonreconciliation) | **GET** /api/funds/{scope}/{code}/tax/take-on/reconciliation | [EARLY ACCESS] GetTaxTakeOnReconciliation: [EARLY ACCESS] GetTaxTakeOnReconciliation: Reconcile the chargeable gains take-on of a Fund or company.
*FundsApi* | [**getTaxTakeOnReconciliationCheck**](docs/FundsApi.md#gettaxtakeonreconciliationcheck) | **GET** /api/funds/{scope}/{code}/tax/take-on/reconciliation/checks/{checkId} | [EARLY ACCESS] GetTaxTakeOnReconciliationCheck: [EARLY ACCESS] GetTaxTakeOnReconciliationCheck: Drill into one check of the take-on reconciliation.
*FundsApi* | [**getTaxTakeOnStatus**](docs/FundsApi.md#gettaxtakeonstatus) | **GET** /api/funds/{scope}/{code}/tax/take-on/status | [EARLY ACCESS] GetTaxTakeOnStatus: [EARLY ACCESS] GetTaxTakeOnStatus: Get how far the chargeable gains take-on of a Fund or company has got.
*FundsApi* | [**getValuationForFund**](docs/FundsApi.md#getvaluationforfund) | **POST** /api/funds/{scope}/{code}/$valuation | [EARLY ACCESS] GetValuationForFund: Perform valuation for a Fund.
*FundsApi* | [**getValuationPointData**](docs/FundsApi.md#getvaluationpointdata) | **POST** /api/funds/{scope}/{code}/valuationpoints/$query | [EARLY ACCESS] GetValuationPointData: Get Valuation Point Data for a Fund.
*FundsApi* | [**getValuationPointJournalEntryLines**](docs/FundsApi.md#getvaluationpointjournalentrylines) | **POST** /api/funds/{scope}/{code}/valuationpoints/journalentrylines/$query | [EARLY ACCESS] GetValuationPointJournalEntryLines: Get the Journal Entry Lines for the given Fund.
*FundsApi* | [**getValuationPointPnlSummary**](docs/FundsApi.md#getvaluationpointpnlsummary) | **POST** /api/funds/{scope}/{code}/valuationpoints/pnlsummary/$query | [EARLY ACCESS] GetValuationPointPnlSummary: Get a PnL summary for the given Valuation Point in the Fund.
*FundsApi* | [**getValuationPointQuotes**](docs/FundsApi.md#getvaluationpointquotes) | **POST** /api/funds/{scope}/{code}/valuationpoints/quotes/$query | [EARLY ACCESS] GetValuationPointQuotes: Get the Quotes for the given Fund and Valuation Point.
*FundsApi* | [**getValuationPointSettlementActivity**](docs/FundsApi.md#getvaluationpointsettlementactivity) | **POST** /api/funds/{scope}/{code}/valuationpoints/settlementactivity/$query | [EARLY ACCESS] GetValuationPointSettlementActivity: Get the Settlement Activity for the given Fund.
*FundsApi* | [**getValuationPointTransactions**](docs/FundsApi.md#getvaluationpointtransactions) | **POST** /api/funds/{scope}/{code}/valuationpoints/transactions/$query | [EARLY ACCESS] GetValuationPointTransactions: Get the Transactions for the given Fund.
*FundsApi* | [**getValuationPointTrialBalance**](docs/FundsApi.md#getvaluationpointtrialbalance) | **POST** /api/funds/{scope}/{code}/valuationpoints/trialbalance/$query | [EARLY ACCESS] GetValuationPointTrialBalance: Get Trial Balance for the given Fund.
*FundsApi* | [**getValuationPointUnsettledTransactions**](docs/FundsApi.md#getvaluationpointunsettledtransactions) | **POST** /api/funds/{scope}/{code}/valuationpoints/unsettledtransactions/$query | [EARLY ACCESS] GetValuationPointUnsettledTransactions: Get Unsettled Transactions for the given Fund.
*FundsApi* | [**listFacilities**](docs/FundsApi.md#listfacilities) | **GET** /api/funds/{scope}/{code}/facilities | [EARLY ACCESS] ListFacilities: [EARLY ACCESS] ListFacilities: List Facilities for a specified Fund.
*FundsApi* | [**listFeeCalculationBaseKeys**](docs/FundsApi.md#listfeecalculationbasekeys) | **GET** /api/funds/{scope}/{code}/fees/$calculationbasekeys | [EARLY ACCESS] ListFeeCalculationBaseKeys: List the keys the calculation base of a Fee can use.
*FundsApi* | [**listFees**](docs/FundsApi.md#listfees) | **GET** /api/funds/{scope}/{code}/fees | [EARLY ACCESS] ListFees: List Fees for a specified Fund.
*FundsApi* | [**listFundCalendar**](docs/FundsApi.md#listfundcalendar) | **GET** /api/funds/{scope}/{code}/calendar | [EARLY ACCESS] ListFundCalendar: List Fund Calendar.
*FundsApi* | [**listFundCalendarEntries**](docs/FundsApi.md#listfundcalendarentries) | **GET** /api/funds/{scope}/{code}/calendars | [EARLY ACCESS] ListFundCalendarEntries: List Fund Calendar Entries.
*FundsApi* | [**listFunds**](docs/FundsApi.md#listfunds) | **GET** /api/funds | [EARLY ACCESS] ListFunds: List Funds.
*FundsApi* | [**listNavActivityAdjustments**](docs/FundsApi.md#listnavactivityadjustments) | **GET** /api/funds/{scope}/{code}/navAdjustment | [EARLY ACCESS] ListNavActivityAdjustments: List NAV adjustment activities applied to a valuation point
*FundsApi* | [**listPartnerAllocationTables**](docs/FundsApi.md#listpartnerallocationtables) | **GET** /api/funds/{scope}/{code}/partnerallocationtables | [EARLY ACCESS] ListPartnerAllocationTables: [EXPERIMENTAL] ListPartnerAllocationTables: List the partner allocation tables of the Fund.
*FundsApi* | [**listPartnerCapitalAccounts**](docs/FundsApi.md#listpartnercapitalaccounts) | **GET** /api/funds/{scope}/{code}/capitalaccounts | [EARLY ACCESS] ListPartnerCapitalAccounts: [EARLY ACCESS] ListPartnerCapitalAccounts: List the capital account statements of a fund's partners.
*FundsApi* | [**listPartnerStatements**](docs/FundsApi.md#listpartnerstatements) | **GET** /api/funds/{scope}/{code}/partners/{investorRecordId}/statements | [EARLY ACCESS] ListPartnerStatements: [EXPERIMENTAL] ListPartnerStatements: List the statements produced for a partner.
*FundsApi* | [**listTaxChanges**](docs/FundsApi.md#listtaxchanges) | **GET** /api/funds/{scope}/{code}/tax/changes | [EARLY ACCESS] ListTaxChanges: [EARLY ACCESS] ListTaxChanges: List what changed in the tax records of a Fund between two asAt times.
*FundsApi* | [**listTaxClients**](docs/FundsApi.md#listtaxclients) | **GET** /api/tax/clients | [EARLY ACCESS] ListTaxClients: [EARLY ACCESS] ListTaxClients: List the clients of the tax area.
*FundsApi* | [**listTaxCostRecords**](docs/FundsApi.md#listtaxcostrecords) | **GET** /api/funds/{scope}/{code}/taxcostrecords | [EXPERIMENTAL] ListTaxCostRecords: [EXPERIMENTAL] ListTaxCostRecords: List Tax Cost Records for a specified Fund.
*FundsApi* | [**listTaxExceptions**](docs/FundsApi.md#listtaxexceptions) | **GET** /api/funds/{scope}/{code}/tax/exceptions | [EARLY ACCESS] ListTaxExceptions: [EARLY ACCESS] ListTaxExceptions: List the open tax exceptions of a Fund.
*FundsApi* | [**listTaxExceptionsAcrossFunds**](docs/FundsApi.md#listtaxexceptionsacrossfunds) | **GET** /api/tax/exceptions | [EARLY ACCESS] ListTaxExceptionsAcrossFunds: [EARLY ACCESS] ListTaxExceptionsAcrossFunds: List the open tax exceptions across every Fund.
*FundsApi* | [**listTaxLateChanges**](docs/FundsApi.md#listtaxlatechanges) | **GET** /api/funds/{scope}/{code}/tax/late-changes | [EARLY ACCESS] ListTaxLateChanges: [EARLY ACCESS] ListTaxLateChanges: List the items of a tax period that changed after its tax return went Final.
*FundsApi* | [**listTaxProvisions**](docs/FundsApi.md#listtaxprovisions) | **GET** /api/funds/{scope}/{code}/tax/provisions | [EARLY ACCESS] ListTaxProvisions: [EARLY ACCESS] ListTaxProvisions: List the deferred-tax provisions of a Fund.
*FundsApi* | [**listTaxTakeOnRecords**](docs/FundsApi.md#listtaxtakeonrecords) | **GET** /api/funds/{scope}/{code}/tax/take-on/records | [EARLY ACCESS] ListTaxTakeOnRecords: [EARLY ACCESS] ListTaxTakeOnRecords: List the chargeable gains take-on of a Fund or company as it was loaded.
*FundsApi* | [**listValuationPointComplexMarketData**](docs/FundsApi.md#listvaluationpointcomplexmarketdata) | **POST** /api/funds/{scope}/{code}/valuationpoints/complexmarketdata/$query | [EARLY ACCESS] ListValuationPointComplexMarketData: List the Complex Market Data for the given Fund and Valuation Point.
*FundsApi* | [**listValuationPointInstrumentEvents**](docs/FundsApi.md#listvaluationpointinstrumentevents) | **GET** /api/funds/{scope}/{code}/valuationpoints/instrumentevents/$query | [EARLY ACCESS] ListValuationPointInstrumentEvents: List the instrument events of a valuation point
*FundsApi* | [**listValuationPointInstruments**](docs/FundsApi.md#listvaluationpointinstruments) | **GET** /api/funds/{scope}/{code}/valuationpoints/instruments/$query | [EARLY ACCESS] ListValuationPointInstruments: List Instruments inside a valuation point
*FundsApi* | [**listValuationPointOverview**](docs/FundsApi.md#listvaluationpointoverview) | **GET** /api/funds/{scope}/{code}/valuationPointOverview | [EARLY ACCESS] ListValuationPointOverview: List Valuation Points Overview for a given Fund.
*FundsApi* | [**patchFee**](docs/FundsApi.md#patchfee) | **PATCH** /api/funds/{scope}/{code}/fees/{feeCode} | [EARLY ACCESS] PatchFee: Patch Fee.
*FundsApi* | [**patchFund**](docs/FundsApi.md#patchfund) | **PATCH** /api/funds/{scope}/{code} | [EARLY ACCESS] PatchFund: Patch a Fund.
*FundsApi* | [**patchNavType**](docs/FundsApi.md#patchnavtype) | **PATCH** /api/funds/{scope}/{code}/navtypes/{navTypeCode} | [EXPERIMENTAL] PatchNavType: Patch a NAV type of a Fund.
*FundsApi* | [**producePartnerStatement**](docs/FundsApi.md#producepartnerstatement) | **POST** /api/funds/{scope}/{code}/partners/{investorRecordId}/statements | [EARLY ACCESS] ProducePartnerStatement: [EXPERIMENTAL] ProducePartnerStatement: Produce a partner's capital statement for a period.
*FundsApi* | [**queryCashStatement**](docs/FundsApi.md#querycashstatement) | **POST** /api/funds/{scope}/{code}/valuationpoints/cashstatement/$query | [DEPRECATED] QueryCashStatement: [DEPRECATED] QueryCashStatement: Query cash statement for a Fund valuation point.
*FundsApi* | [**queryCashStatementLocalCurrency**](docs/FundsApi.md#querycashstatementlocalcurrency) | **POST** /api/funds/{scope}/{code}/valuationpoints/cashstatementlocalcurrency/$query | [EARLY ACCESS] QueryCashStatementLocalCurrency: [EXPERIMENTAL] QueryCashStatementLocalCurrency: Query the local-currency cash statement for a Fund valuation point.
*FundsApi* | [**reactivateNavTypes**](docs/FundsApi.md#reactivatenavtypes) | **POST** /api/funds/{scope}/{code}/reactivateNavTypes | [EXPERIMENTAL] ReactivateNavTypes: [EXPERIMENTAL] ReactivateNavTypes: Reactivate previously deactivated NAV types on a Fund.
*FundsApi* | [**recalculateApportionmentFactors**](docs/FundsApi.md#recalculateapportionmentfactors) | **POST** /api/funds/{scope}/{code}/valuationpoints/{valuationPointCode}/$recalculateapportionmentfactors | [EXPERIMENTAL] RecalculateApportionmentFactors: Recalculates the apportionment factors for the period after the Fund's last Final Valuation Point.
*FundsApi* | [**reopenTaxTakeOn**](docs/FundsApi.md#reopentaxtakeon) | **POST** /api/funds/{scope}/{code}/tax/take-on/reopen | [EARLY ACCESS] ReopenTaxTakeOn: [EARLY ACCESS] ReopenTaxTakeOn: Reopen a signed-off chargeable gains take-on.
*FundsApi* | [**replacePartnerAllocationTable**](docs/FundsApi.md#replacepartnerallocationtable) | **PUT** /api/funds/{scope}/{code}/partnerallocationtables/{tableCode} | [EARLY ACCESS] ReplacePartnerAllocationTable: [EXPERIMENTAL] ReplacePartnerAllocationTable: Replace the content of a partner allocation table.
*FundsApi* | [**reseedFacilityBalance**](docs/FundsApi.md#reseedfacilitybalance) | **POST** /api/funds/{scope}/{code}/facilities/{facilityCode}/$reseed | [EARLY ACCESS] ReseedFacilityBalance: [EARLY ACCESS] ReseedFacilityBalance: Re-seed a Facility's balance from its booked draws and repayments.
*FundsApi* | [**resplitPrepaidManagementFees**](docs/FundsApi.md#resplitprepaidmanagementfees) | **POST** /api/funds/{scope}/{code}/fees/$resplit | [EARLY ACCESS] ResplitPrepaidManagementFees: [EXPERIMENTAL] ResplitPrepaidManagementFees: Re-split the Fund's prepaid management fee periods.
*FundsApi* | [**revertValuationPointToEstimate**](docs/FundsApi.md#revertvaluationpointtoestimate) | **POST** /api/funds/{scope}/{code}/valuationpoints/$reverttoestimate | [EARLY ACCESS] RevertValuationPointToEstimate: Reverts a Final Valuation Point to Estimate.
*FundsApi* | [**runPartnerAllocations**](docs/FundsApi.md#runpartnerallocations) | **POST** /api/funds/{scope}/{code}/partnerallocations/$run | [EARLY ACCESS] RunPartnerAllocations: [EXPERIMENTAL] RunPartnerAllocations: Allocate a period's income to the Fund's partners.
*FundsApi* | [**sendBackTaxReturn**](docs/FundsApi.md#sendbacktaxreturn) | **POST** /api/funds/{scope}/{code}/tax/return/$sendback | [EARLY ACCESS] SendBackTaxReturn: [EARLY ACCESS] SendBackTaxReturn: Send the tax return back one workflow step.
*FundsApi* | [**setExternalDealingEstimatesCompleteness**](docs/FundsApi.md#setexternaldealingestimatescompleteness) | **POST** /api/funds/{scope}/{code}/dealingestimates/$external/completeness | [EARLY ACCESS] SetExternalDealingEstimatesCompleteness: [EARLY ACCESS] SetExternalDealingEstimatesCompleteness: Declare a dealing point's external dealing estimates complete or not
*FundsApi* | [**setHoldingsForFund**](docs/FundsApi.md#setholdingsforfund) | **PUT** /api/funds/{scope}/{code}/holdings | [EXPERIMENTAL] SetHoldingsForFund: Set holdings for a Fund.
*FundsApi* | [**setHoldingsForNavTypesForFund**](docs/FundsApi.md#setholdingsfornavtypesforfund) | **PUT** /api/funds/{scope}/{code}/navtypes/holdings | [EXPERIMENTAL] SetHoldingsForNavTypesForFund: [EXPERIMENTAL] SetHoldingsForNavTypesForFund: Set holdings for multiple NAV types of a Fund.
*FundsApi* | [**setShareClassInstruments**](docs/FundsApi.md#setshareclassinstruments) | **PUT** /api/funds/{scope}/{code}/shareclasses | [EARLY ACCESS] SetShareClassInstruments: Set the ShareClass Instruments on a Fund.
*FundsApi* | [**signOffTaxTakeOn**](docs/FundsApi.md#signofftaxtakeon) | **POST** /api/funds/{scope}/{code}/tax/take-on/sign-off | [EARLY ACCESS] SignOffTaxTakeOn: [EARLY ACCESS] SignOffTaxTakeOn: Sign off the chargeable gains take-on of a Fund or company.
*FundsApi* | [**updateFacility**](docs/FundsApi.md#updatefacility) | **PUT** /api/funds/{scope}/{code}/facilities/{facilityCode} | [EARLY ACCESS] UpdateFacility: [EARLY ACCESS] UpdateFacility: Update a Facility.
*FundsApi* | [**updateValuationPoint**](docs/FundsApi.md#updatevaluationpoint) | **PUT** /api/funds/{scope}/{code}/valuationpoints | [EARLY ACCESS] UpdateValuationPoint: Update a Valuation Point.
*FundsApi* | [**upsertBookmark**](docs/FundsApi.md#upsertbookmark) | **POST** /api/funds/{scope}/{code}/bookmarks | [EARLY ACCESS] UpsertBookmark: Upsert a bookmark.
*FundsApi* | [**upsertDiaryEntryTypeValuationPoint**](docs/FundsApi.md#upsertdiaryentrytypevaluationpoint) | **POST** /api/funds/{scope}/{code}/valuationpoints | [EARLY ACCESS] UpsertDiaryEntryTypeValuationPoint: Upsert a Valuation Point.
*FundsApi* | [**upsertExternalDealingEstimates**](docs/FundsApi.md#upsertexternaldealingestimates) | **POST** /api/funds/{scope}/{code}/dealingestimates/$external | [EARLY ACCESS] UpsertExternalDealingEstimates: Load dealing estimates sent by an external transfer agent
*FundsApi* | [**upsertFeeProperties**](docs/FundsApi.md#upsertfeeproperties) | **POST** /api/funds/{scope}/{code}/fees/{feeCode}/properties/$upsert | [EARLY ACCESS] UpsertFeeProperties: Upsert Fee properties.
*FundsApi* | [**upsertFundProperties**](docs/FundsApi.md#upsertfundproperties) | **POST** /api/funds/{scope}/{code}/properties/$upsert | [EARLY ACCESS] UpsertFundProperties: Upsert Fund properties.
*FundsApi* | [**upsertNavActivityAdjustments**](docs/FundsApi.md#upsertnavactivityadjustments) | **POST** /api/funds/{scope}/{code}/navAdjustment | [EARLY ACCESS] UpsertNavActivityAdjustments: Upsert NAV adjustment activities to a valuation point
*FundsApi* | [**upsertShareClassProperties**](docs/FundsApi.md#upsertshareclassproperties) | **POST** /api/funds/{scope}/{code}/shareclasses/{shareClassShortCode}/properties/$upsert | [EARLY ACCESS] UpsertShareClassProperties: Upsert Share Class properties.
*FundsApi* | [**upsertTaxCostRecords**](docs/FundsApi.md#upserttaxcostrecords) | **POST** /api/funds/{scope}/{code}/taxcostrecords | [EXPERIMENTAL] UpsertTaxCostRecords: [EXPERIMENTAL] UpsertTaxCostRecords: Upsert Tax Cost Records for a specified Fund.
*GroupReconciliationsApi* | [**batchUpdateComparisonResults**](docs/GroupReconciliationsApi.md#batchupdatecomparisonresults) | **POST** /api/reconciliations/groupreconciliationdefinitions/{scope}/{code}/comparisonresults/$batchReview | [EXPERIMENTAL] BatchUpdateComparisonResults: Add User Review entries for a range of comparison results related to a specific GroupReconciliationDefinition.
*GroupReconciliationsApi* | [**createComparisonRuleset**](docs/GroupReconciliationsApi.md#createcomparisonruleset) | **POST** /api/reconciliations/comparisonrulesets | [EXPERIMENTAL] CreateComparisonRuleset: Create a Group Reconciliation Comparison Ruleset
*GroupReconciliationsApi* | [**createGroupReconciliationDefinition**](docs/GroupReconciliationsApi.md#creategroupreconciliationdefinition) | **POST** /api/reconciliations/groupreconciliationdefinitions | [EXPERIMENTAL] CreateGroupReconciliationDefinition: Create Group Reconciliation Definition
*GroupReconciliationsApi* | [**deleteComparisonRuleset**](docs/GroupReconciliationsApi.md#deletecomparisonruleset) | **DELETE** /api/reconciliations/comparisonrulesets/{scope}/{code} | [EXPERIMENTAL] DeleteComparisonRuleset: Deletes a particular Group Reconciliation Comparison Ruleset
*GroupReconciliationsApi* | [**deleteGroupReconciliationDefinition**](docs/GroupReconciliationsApi.md#deletegroupreconciliationdefinition) | **DELETE** /api/reconciliations/groupreconciliationdefinitions/{scope}/{code} | [EXPERIMENTAL] DeleteGroupReconciliationDefinition: Delete Group Reconciliation Definition
*GroupReconciliationsApi* | [**getComparisonResult**](docs/GroupReconciliationsApi.md#getcomparisonresult) | **GET** /api/reconciliations/groupreconciliationdefinitions/{scope}/{code}/{resultId} | [EXPERIMENTAL] GetComparisonResult: Get a single Group Reconciliation Comparison Result by scope and code.
*GroupReconciliationsApi* | [**getComparisonRuleset**](docs/GroupReconciliationsApi.md#getcomparisonruleset) | **GET** /api/reconciliations/comparisonrulesets/{scope}/{code} | [EXPERIMENTAL] GetComparisonRuleset: Get a single Group Reconciliation Comparison Ruleset by scope and code.
*GroupReconciliationsApi* | [**getGroupReconciliationDefinition**](docs/GroupReconciliationsApi.md#getgroupreconciliationdefinition) | **GET** /api/reconciliations/groupreconciliationdefinitions/{scope}/{code} | [EXPERIMENTAL] GetGroupReconciliationDefinition: Get group reconciliation definition
*GroupReconciliationsApi* | [**listComparisonResults**](docs/GroupReconciliationsApi.md#listcomparisonresults) | **GET** /api/reconciliations/comparisonresults | [EXPERIMENTAL] ListComparisonResults: Get a set of Group Reconciliation Comparison Results.
*GroupReconciliationsApi* | [**listComparisonRulesets**](docs/GroupReconciliationsApi.md#listcomparisonrulesets) | **GET** /api/reconciliations/comparisonrulesets | [EXPERIMENTAL] ListComparisonRulesets: Get a set of Group Reconciliation Comparison Rulesets
*GroupReconciliationsApi* | [**listGroupReconciliationDefinitions**](docs/GroupReconciliationsApi.md#listgroupreconciliationdefinitions) | **GET** /api/reconciliations/groupreconciliationdefinitions | [EXPERIMENTAL] ListGroupReconciliationDefinitions: List group reconciliation definitions
*GroupReconciliationsApi* | [**runReconciliation**](docs/GroupReconciliationsApi.md#runreconciliation) | **POST** /api/reconciliations/groupreconciliationdefinitions/{scope}/{code}/$run | [EXPERIMENTAL] RunReconciliation: Runs a Group Reconciliation
*GroupReconciliationsApi* | [**updateComparisonRuleset**](docs/GroupReconciliationsApi.md#updatecomparisonruleset) | **PUT** /api/reconciliations/comparisonrulesets/{scope}/{code} | [EXPERIMENTAL] UpdateComparisonRuleset: Update Group Reconciliation Comparison Ruleset defined by scope and code
*GroupReconciliationsApi* | [**updateGroupReconciliationDefinition**](docs/GroupReconciliationsApi.md#updategroupreconciliationdefinition) | **PUT** /api/reconciliations/groupreconciliationdefinitions/{scope}/{code} | [EXPERIMENTAL] UpdateGroupReconciliationDefinition: Update group reconciliation definition
*IdentifierDefinitionsApi* | [**createIdentifierDefinition**](docs/IdentifierDefinitionsApi.md#createidentifierdefinition) | **POST** /api/identifierdefinitions | [EXPERIMENTAL] CreateIdentifierDefinition: Create an Identifier Definition
*IdentifierDefinitionsApi* | [**deleteIdentifierDefinition**](docs/IdentifierDefinitionsApi.md#deleteidentifierdefinition) | **DELETE** /api/identifierdefinitions/{domain}/{identifierScope}/{identifierType} | [EXPERIMENTAL] DeleteIdentifierDefinition: Delete a particular Identifier Definition
*IdentifierDefinitionsApi* | [**getIdentifierDefinition**](docs/IdentifierDefinitionsApi.md#getidentifierdefinition) | **GET** /api/identifierdefinitions/{domain}/{identifierScope}/{identifierType} | [EXPERIMENTAL] GetIdentifierDefinition: Get a single Identifier Definition
*IdentifierDefinitionsApi* | [**listIdentifierDefinitions**](docs/IdentifierDefinitionsApi.md#listidentifierdefinitions) | **GET** /api/identifierdefinitions | [EXPERIMENTAL] ListIdentifierDefinitions: List Identifier Definitions
*IdentifierDefinitionsApi* | [**updateIdentifierDefinition**](docs/IdentifierDefinitionsApi.md#updateidentifierdefinition) | **PUT** /api/identifierdefinitions/{domain}/{identifierScope}/{identifierType} | [EXPERIMENTAL] UpdateIdentifierDefinition: Update Identifier Definition defined by domain, identifierScope, and identifierType
*InstrumentEventTypesApi* | [**createTransactionTemplate**](docs/InstrumentEventTypesApi.md#createtransactiontemplate) | **POST** /api/instrumenteventtypes/{instrumentEventType}/transactiontemplates/{instrumentType}/{scope} | CreateTransactionTemplate: Create Transaction Template
*InstrumentEventTypesApi* | [**deleteTransactionTemplate**](docs/InstrumentEventTypesApi.md#deletetransactiontemplate) | **DELETE** /api/instrumenteventtypes/{instrumentEventType}/transactiontemplates/{instrumentType}/{scope} | DeleteTransactionTemplate: Delete Transaction Template
*InstrumentEventTypesApi* | [**getTransactionTemplate**](docs/InstrumentEventTypesApi.md#gettransactiontemplate) | **GET** /api/instrumenteventtypes/{instrumentEventType}/transactiontemplates/{instrumentType}/{scope} | GetTransactionTemplate: Get Transaction Template
*InstrumentEventTypesApi* | [**getTransactionTemplateSpecification**](docs/InstrumentEventTypesApi.md#gettransactiontemplatespecification) | **GET** /api/instrumenteventtypes/{instrumentEventType}/transactiontemplatespecification | GetTransactionTemplateSpecification: Get Transaction Template Specification.
*InstrumentEventTypesApi* | [**listTransactionTemplateSpecifications**](docs/InstrumentEventTypesApi.md#listtransactiontemplatespecifications) | **GET** /api/instrumenteventtypes/transactiontemplatespecifications | ListTransactionTemplateSpecifications: List Transaction Template Specifications.
*InstrumentEventTypesApi* | [**listTransactionTemplates**](docs/InstrumentEventTypesApi.md#listtransactiontemplates) | **GET** /api/instrumenteventtypes/transactiontemplates | ListTransactionTemplates: List Transaction Templates
*InstrumentEventTypesApi* | [**updateTransactionTemplate**](docs/InstrumentEventTypesApi.md#updatetransactiontemplate) | **PUT** /api/instrumenteventtypes/{instrumentEventType}/transactiontemplates/{instrumentType}/{scope} | UpdateTransactionTemplate: Update Transaction Template
*InstrumentEventsApi* | [**queryApplicableInstrumentEvents**](docs/InstrumentEventsApi.md#queryapplicableinstrumentevents) | **POST** /api/instrumentevents/$queryApplicableInstrumentEvents | QueryApplicableInstrumentEvents: Returns a list of applicable instrument events based on the holdings of the portfolios and date range specified in the query.
*InstrumentEventsApi* | [**queryBucketCashFlowDrillDown**](docs/InstrumentEventsApi.md#querybucketcashflowdrilldown) | **POST** /api/instrumentevents/$queryBucketCashFlowDrillDown | [EARLY ACCESS] QueryBucketCashFlowDrillDown: Returns the cashflow buckets of a range of dates, each with its balances and the individual cashflows that make it up, with their source lineage.
*InstrumentEventsApi* | [**queryBucketedCashFlows**](docs/InstrumentEventsApi.md#querybucketedcashflows) | **POST** /api/instrumentevents/$queryBucketedCashFlows | QueryBucketedCashFlows: Returns bucketed cashflows based on the holdings of the portfolios and date range specified in the query.
*InstrumentEventsApi* | [**queryCashFlows**](docs/InstrumentEventsApi.md#querycashflows) | **POST** /api/instrumentevents/$queryCashFlows | QueryCashFlows: Returns a list of cashflows based on the holdings of the portfolios and date range specified in the query.
*InstrumentEventsApi* | [**queryInstrumentEvents**](docs/InstrumentEventsApi.md#queryinstrumentevents) | **POST** /api/instrumentevents/$query | QueryInstrumentEvents: Returns a list of instrument events based on the holdings of the portfolios and date range specified in the query.
*InstrumentEventsApi* | [**queryTradeTickets**](docs/InstrumentEventsApi.md#querytradetickets) | **POST** /api/instrumentevents/$queryTradeTickets | QueryTradeTickets: Returns a list of trade tickets based on the holdings of the portfolios and date range specified in the query.
*InstrumentsApi* | [**batchUpsertInstrumentProperties**](docs/InstrumentsApi.md#batchupsertinstrumentproperties) | **POST** /api/instruments/$batchupsertproperties | BatchUpsertInstrumentProperties: Batch upsert instruments properties
*InstrumentsApi* | [**calculateSettlementDate**](docs/InstrumentsApi.md#calculatesettlementdate) | **GET** /api/instruments/{identifierType}/{identifier}/settlementdate | CalculateSettlementDate: Get the settlement date for an instrument.
*InstrumentsApi* | [**deleteInstrument**](docs/InstrumentsApi.md#deleteinstrument) | **DELETE** /api/instruments/{identifierType}/{identifier} | DeleteInstrument: Soft delete a single instrument
*InstrumentsApi* | [**deleteInstrumentProperties**](docs/InstrumentsApi.md#deleteinstrumentproperties) | **POST** /api/instruments/{identifierType}/{identifier}/properties/$delete | DeleteInstrumentProperties: Delete instrument properties
*InstrumentsApi* | [**deleteInstruments**](docs/InstrumentsApi.md#deleteinstruments) | **POST** /api/instruments/$delete | DeleteInstruments: Soft or hard delete multiple instruments
*InstrumentsApi* | [**getAllPossibleFeatures**](docs/InstrumentsApi.md#getallpossiblefeatures) | **GET** /api/instruments/{instrumentType}/allfeatures | GetAllPossibleFeatures: Provides list of all possible features for instrument type.
*InstrumentsApi* | [**getExistingInstrumentCapabilities**](docs/InstrumentsApi.md#getexistinginstrumentcapabilities) | **GET** /api/instruments/{identifier}/capabilities | GetExistingInstrumentCapabilities: Retrieve capabilities of an existing instrument identified by LUID. These include instrument features, and if model is provided it also includes supported address keys and economic dependencies.  Given an lusid instrument id provides instrument capabilities, outlining features, and, given the model, the capabilities also include supported addresses as well as economic dependencies.
*InstrumentsApi* | [**getExistingInstrumentModels**](docs/InstrumentsApi.md#getexistinginstrumentmodels) | **GET** /api/instruments/{identifier}/models | GetExistingInstrumentModels: Retrieve supported pricing models for an existing instrument identified by LUID.
*InstrumentsApi* | [**getInstrument**](docs/InstrumentsApi.md#getinstrument) | **GET** /api/instruments/{identifierType}/{identifier} | GetInstrument: Get instrument
*InstrumentsApi* | [**getInstrumentIdentifierTypes**](docs/InstrumentsApi.md#getinstrumentidentifiertypes) | **GET** /api/instruments/identifierTypes | GetInstrumentIdentifierTypes: Get instrument identifier types
*InstrumentsApi* | [**getInstrumentPaymentDiary**](docs/InstrumentsApi.md#getinstrumentpaymentdiary) | **GET** /api/instruments/{identifierType}/{identifier}/paymentdiary | GetInstrumentPaymentDiary: Get instrument payment diary
*InstrumentsApi* | [**getInstrumentProperties**](docs/InstrumentsApi.md#getinstrumentproperties) | **GET** /api/instruments/{identifierType}/{identifier}/properties | GetInstrumentProperties: Get instrument properties
*InstrumentsApi* | [**getInstrumentPropertyTimeSeries**](docs/InstrumentsApi.md#getinstrumentpropertytimeseries) | **GET** /api/instruments/{identifierType}/{identifier}/properties/time-series | GetInstrumentPropertyTimeSeries: Get instrument property time series
*InstrumentsApi* | [**getInstrumentRelationships**](docs/InstrumentsApi.md#getinstrumentrelationships) | **GET** /api/instruments/{identifierType}/{identifier}/relationships | GetInstrumentRelationships: Get Instrument relationships
*InstrumentsApi* | [**getInstruments**](docs/InstrumentsApi.md#getinstruments) | **POST** /api/instruments/$get | GetInstruments: Get instruments
*InstrumentsApi* | [**listInstrumentProperties**](docs/InstrumentsApi.md#listinstrumentproperties) | **GET** /api/instruments/{identifierType}/{identifier}/properties/list | ListInstrumentProperties: Get instrument properties (with Pagination)
*InstrumentsApi* | [**listInstruments**](docs/InstrumentsApi.md#listinstruments) | **GET** /api/instruments | ListInstruments: List instruments
*InstrumentsApi* | [**queryInstrumentCapabilities**](docs/InstrumentsApi.md#queryinstrumentcapabilities) | **POST** /api/instruments/capabilities | QueryInstrumentCapabilities: Query capabilities of a particular instrument in advance of creating it. These include instrument features, and if model is provided it also includes supported address keys and economic dependencies.
*InstrumentsApi* | [**updateInstrumentIdentifier**](docs/InstrumentsApi.md#updateinstrumentidentifier) | **POST** /api/instruments/{identifierType}/{identifier} | UpdateInstrumentIdentifier: Update instrument identifier
*InstrumentsApi* | [**upsertInstruments**](docs/InstrumentsApi.md#upsertinstruments) | **POST** /api/instruments | UpsertInstruments: Upsert instruments
*InstrumentsApi* | [**upsertInstrumentsProperties**](docs/InstrumentsApi.md#upsertinstrumentsproperties) | **POST** /api/instruments/$upsertproperties | UpsertInstrumentsProperties: Upsert instruments properties
*InvestmentAccountsApi* | [**deleteInvestmentAccount**](docs/InvestmentAccountsApi.md#deleteinvestmentaccount) | **DELETE** /api/investmentaccounts/{identifierType}/{identifierValue} | [EXPERIMENTAL] DeleteInvestmentAccount: Delete Investment Account
*InvestmentAccountsApi* | [**deleteInvestmentAccountAccessMetadata**](docs/InvestmentAccountsApi.md#deleteinvestmentaccountaccessmetadata) | **DELETE** /api/investmentaccounts/{identifierType}/{identifierValue}/metadata/{metadataKey} | [EXPERIMENTAL] DeleteInvestmentAccountAccessMetadata: Delete an Investment Account Access Metadata entry.
*InvestmentAccountsApi* | [**getAllInvestmentAccountAccessMetadata**](docs/InvestmentAccountsApi.md#getallinvestmentaccountaccessmetadata) | **GET** /api/investmentaccounts/{identifierType}/{identifierValue}/metadata | [EXPERIMENTAL] GetAllInvestmentAccountAccessMetadata: Get Access Metadata rules for an Investment Account.
*InvestmentAccountsApi* | [**getInvestmentAccount**](docs/InvestmentAccountsApi.md#getinvestmentaccount) | **GET** /api/investmentaccounts/{identifierType}/{identifierValue} | [EXPERIMENTAL] GetInvestmentAccount: Get Investment Account
*InvestmentAccountsApi* | [**getInvestmentAccountRelationships**](docs/InvestmentAccountsApi.md#getinvestmentaccountrelationships) | **GET** /api/investmentaccounts/{identifierType}/{identifierValue}/relationships | [EARLY ACCESS] GetInvestmentAccountRelationships: Get Investment Account relationships
*InvestmentAccountsApi* | [**listAllInvestmentAccounts**](docs/InvestmentAccountsApi.md#listallinvestmentaccounts) | **GET** /api/investmentaccounts | [EXPERIMENTAL] ListAllInvestmentAccounts: List Investment Accounts
*InvestmentAccountsApi* | [**patchInvestmentAccountAccessMetadata**](docs/InvestmentAccountsApi.md#patchinvestmentaccountaccessmetadata) | **PATCH** /api/investmentaccounts/{identifierType}/{identifierValue}/metadata | [EXPERIMENTAL] PatchInvestmentAccountAccessMetadata: Patch Access Metadata rules for an Investment Account.
*InvestmentAccountsApi* | [**upsertInvestmentAccounts**](docs/InvestmentAccountsApi.md#upsertinvestmentaccounts) | **POST** /api/investmentaccounts/$batchUpsert | [EXPERIMENTAL] UpsertInvestmentAccounts: Upsert Investment Accounts
*InvestorRecordsApi* | [**deleteInvestorRecord**](docs/InvestorRecordsApi.md#deleteinvestorrecord) | **DELETE** /api/investorrecords/{identifierType}/{identifierValue} | [EARLY ACCESS] DeleteInvestorRecord: Delete Investor Record
*InvestorRecordsApi* | [**deleteInvestorRecordAccessMetadata**](docs/InvestorRecordsApi.md#deleteinvestorrecordaccessmetadata) | **DELETE** /api/investorrecords/{identifierType}/{identifierValue}/metadata/{metadataKey} | [EARLY ACCESS] DeleteInvestorRecordAccessMetadata: Delete an Investor Record Access Metadata entry.
*InvestorRecordsApi* | [**getAllInvestorRecordAccessMetadata**](docs/InvestorRecordsApi.md#getallinvestorrecordaccessmetadata) | **GET** /api/investorrecords/{identifierType}/{identifierValue}/metadata | [EARLY ACCESS] GetAllInvestorRecordAccessMetadata: Get Access Metadata rules for an Investor Record.
*InvestorRecordsApi* | [**getInvestorRecord**](docs/InvestorRecordsApi.md#getinvestorrecord) | **GET** /api/investorrecords/{identifierType}/{identifierValue} | [EARLY ACCESS] GetInvestorRecord: Get Investor Record
*InvestorRecordsApi* | [**getInvestorRecordRelationships**](docs/InvestorRecordsApi.md#getinvestorrecordrelationships) | **GET** /api/investorrecords/{identifierType}/{identifierValue}/relationships | [EARLY ACCESS] GetInvestorRecordRelationships: Get Investor Record relationships
*InvestorRecordsApi* | [**listAllInvestorRecords**](docs/InvestorRecordsApi.md#listallinvestorrecords) | **GET** /api/investorrecords | [EARLY ACCESS] ListAllInvestorRecords: List Investor Records
*InvestorRecordsApi* | [**patchInvestorRecordAccessMetadata**](docs/InvestorRecordsApi.md#patchinvestorrecordaccessmetadata) | **PATCH** /api/investorrecords/{identifierType}/{identifierValue}/metadata | [EARLY ACCESS] PatchInvestorRecordAccessMetadata: Patch Access Metadata rules for an Investor Record.
*InvestorRecordsApi* | [**upsertInvestorRecords**](docs/InvestorRecordsApi.md#upsertinvestorrecords) | **POST** /api/investorrecords/$batchUpsert | [EARLY ACCESS] UpsertInvestorRecords: Upsert investor records
*LegacyComplianceApi* | [**deleteLegacyComplianceRule**](docs/LegacyComplianceApi.md#deletelegacycompliancerule) | **DELETE** /api/legacy/compliance/rules/{scope}/{code} | [EXPERIMENTAL] DeleteLegacyComplianceRule: Deletes a compliance rule.
*LegacyComplianceApi* | [**getLegacyBreachedOrdersInfo**](docs/LegacyComplianceApi.md#getlegacybreachedordersinfo) | **GET** /api/legacy/compliance/runs/breached/{runId} | [EXPERIMENTAL] GetLegacyBreachedOrdersInfo: Get the Ids of Breached orders in a given compliance run and the corresponding list of rules that could have caused it.
*LegacyComplianceApi* | [**getLegacyComplianceRule**](docs/LegacyComplianceApi.md#getlegacycompliancerule) | **GET** /api/legacy/compliance/rules/{scope}/{code} | [EXPERIMENTAL] GetLegacyComplianceRule: Retrieve the definition of single compliance rule.
*LegacyComplianceApi* | [**getLegacyComplianceRunResults**](docs/LegacyComplianceApi.md#getlegacycompliancerunresults) | **GET** /api/legacy/compliance/runs/{runId} | [EXPERIMENTAL] GetLegacyComplianceRunResults: Get the details of a single compliance run.
*LegacyComplianceApi* | [**listLegacyComplianceRules**](docs/LegacyComplianceApi.md#listlegacycompliancerules) | **GET** /api/legacy/compliance/rules | [EXPERIMENTAL] ListLegacyComplianceRules: List compliance rules, with optional filtering.
*LegacyComplianceApi* | [**listLegacyComplianceRunInfo**](docs/LegacyComplianceApi.md#listlegacycomplianceruninfo) | **GET** /api/legacy/compliance/runs | [EXPERIMENTAL] ListLegacyComplianceRunInfo: List historical compliance run ids.
*LegacyComplianceApi* | [**runLegacyCompliance**](docs/LegacyComplianceApi.md#runlegacycompliance) | **POST** /api/legacy/compliance/runs | [EXPERIMENTAL] RunLegacyCompliance: Kick off the compliance check process
*LegacyComplianceApi* | [**upsertLegacyComplianceRules**](docs/LegacyComplianceApi.md#upsertlegacycompliancerules) | **POST** /api/legacy/compliance/rules | [EXPERIMENTAL] UpsertLegacyComplianceRules: Upsert compliance rules.
*LegalEntitiesApi* | [**deleteLegalEntity**](docs/LegalEntitiesApi.md#deletelegalentity) | **DELETE** /api/legalentities/{idTypeScope}/{idTypeCode}/{code} | DeleteLegalEntity: Delete Legal Entity
*LegalEntitiesApi* | [**deleteLegalEntityAccessMetadata**](docs/LegalEntitiesApi.md#deletelegalentityaccessmetadata) | **DELETE** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/metadata/{metadataKey} | DeleteLegalEntityAccessMetadata: Delete a Legal Entity Access Metadata entry
*LegalEntitiesApi* | [**deleteLegalEntityIdentifiers**](docs/LegalEntitiesApi.md#deletelegalentityidentifiers) | **DELETE** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/identifiers | [EARLY ACCESS] DeleteLegalEntityIdentifiers: Delete Legal Entity Identifiers
*LegalEntitiesApi* | [**deleteLegalEntityProperties**](docs/LegalEntitiesApi.md#deletelegalentityproperties) | **DELETE** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/properties | [EARLY ACCESS] DeleteLegalEntityProperties: Delete Legal Entity Properties
*LegalEntitiesApi* | [**getAllLegalEntityAccessMetadata**](docs/LegalEntitiesApi.md#getalllegalentityaccessmetadata) | **GET** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/metadata | GetAllLegalEntityAccessMetadata: Get Access Metadata rules for a Legal Entity
*LegalEntitiesApi* | [**getLegalEntity**](docs/LegalEntitiesApi.md#getlegalentity) | **GET** /api/legalentities/{idTypeScope}/{idTypeCode}/{code} | GetLegalEntity: Get Legal Entity
*LegalEntitiesApi* | [**getLegalEntityAccessMetadataByKey**](docs/LegalEntitiesApi.md#getlegalentityaccessmetadatabykey) | **GET** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/metadata/{metadataKey} | [EARLY ACCESS] GetLegalEntityAccessMetadataByKey: Get an entry identified by a metadataKey in the Access Metadata of a Legal Entity
*LegalEntitiesApi* | [**getLegalEntityPropertyTimeSeries**](docs/LegalEntitiesApi.md#getlegalentitypropertytimeseries) | **GET** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/properties/time-series | GetLegalEntityPropertyTimeSeries: Get Legal Entity Property Time Series
*LegalEntitiesApi* | [**getLegalEntityRelations**](docs/LegalEntitiesApi.md#getlegalentityrelations) | **GET** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/relations | GetLegalEntityRelations: Get Relations for Legal Entity
*LegalEntitiesApi* | [**getLegalEntityRelationships**](docs/LegalEntitiesApi.md#getlegalentityrelationships) | **GET** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/relationships | GetLegalEntityRelationships: Get Relationships for Legal Entity
*LegalEntitiesApi* | [**listAllLegalEntities**](docs/LegalEntitiesApi.md#listalllegalentities) | **GET** /api/legalentities | ListAllLegalEntities: List Legal Entities
*LegalEntitiesApi* | [**listLegalEntities**](docs/LegalEntitiesApi.md#listlegalentities) | **GET** /api/legalentities/{idTypeScope}/{idTypeCode} | ListLegalEntities: List Legal Entities
*LegalEntitiesApi* | [**patchLegalEntityAccessMetadata**](docs/LegalEntitiesApi.md#patchlegalentityaccessmetadata) | **PATCH** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/metadata | [EARLY ACCESS] PatchLegalEntityAccessMetadata: Patch Access Metadata rules for a Legal Entity.
*LegalEntitiesApi* | [**setLegalEntityIdentifiers**](docs/LegalEntitiesApi.md#setlegalentityidentifiers) | **POST** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/identifiers | [EARLY ACCESS] SetLegalEntityIdentifiers: Set Legal Entity Identifiers
*LegalEntitiesApi* | [**setLegalEntityProperties**](docs/LegalEntitiesApi.md#setlegalentityproperties) | **POST** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/properties | SetLegalEntityProperties: Set Legal Entity Properties
*LegalEntitiesApi* | [**upsertLegalEntities**](docs/LegalEntitiesApi.md#upsertlegalentities) | **POST** /api/legalentities/$batchUpsert | [EARLY ACCESS] UpsertLegalEntities: Batch upsert Legal Entities
*LegalEntitiesApi* | [**upsertLegalEntity**](docs/LegalEntitiesApi.md#upsertlegalentity) | **POST** /api/legalentities | UpsertLegalEntity: Upsert Legal Entity
*LegalEntitiesApi* | [**upsertLegalEntityAccessMetadata**](docs/LegalEntitiesApi.md#upsertlegalentityaccessmetadata) | **PUT** /api/legalentities/{idTypeScope}/{idTypeCode}/{code}/metadata/{metadataKey} | UpsertLegalEntityAccessMetadata: Upsert a Legal Entity Access Metadata entry associated with a specific metadataKey. This creates or updates the data in LUSID.
*MarketDataFieldConfigurationApi* | [**getMarketDataFieldConfiguration**](docs/MarketDataFieldConfigurationApi.md#getmarketdatafieldconfiguration) | **GET** /api/marketdata/fieldconfiguration/{marketDataCategory} | [EARLY ACCESS] GetMarketDataFieldConfiguration: Get a Market Data Field Configuration
*MarketDataFieldConfigurationApi* | [**updateMarketDataFieldConfiguration**](docs/MarketDataFieldConfigurationApi.md#updatemarketdatafieldconfiguration) | **POST** /api/marketdata/fieldconfiguration/{marketDataCategory}/$update | [EARLY ACCESS] UpdateMarketDataFieldConfiguration: Update a Market Data Field Configuration
*OrderGraphApi* | [**listOrderGraphBlocks**](docs/OrderGraphApi.md#listordergraphblocks) | **GET** /api/ordergraph/blocks | ListOrderGraphBlocks: Lists blocks that pass the filter provided, and builds a summary picture of the state of their associated order entities.
*OrderGraphApi* | [**listOrderGraphPlacementChildren**](docs/OrderGraphApi.md#listordergraphplacementchildren) | **GET** /api/ordergraph/placementchildren/{scope}/{code} | ListOrderGraphPlacementChildren: Lists all placements for the parent placement specified by the scope and code, and builds a summary picture of the state of their associated order entities.
*OrderGraphApi* | [**listOrderGraphPlacements**](docs/OrderGraphApi.md#listordergraphplacements) | **GET** /api/ordergraph/placements | ListOrderGraphPlacements: Lists placements that pass the filter provided, and builds a summary picture of the state of their associated order entities.
*OrderInstructionsApi* | [**deleteOrderInstruction**](docs/OrderInstructionsApi.md#deleteorderinstruction) | **DELETE** /api/orderinstructions/{scope}/{code} | DeleteOrderInstruction: Delete orderInstruction
*OrderInstructionsApi* | [**getOrderInstruction**](docs/OrderInstructionsApi.md#getorderinstruction) | **GET** /api/orderinstructions/{scope}/{code} | GetOrderInstruction: Get OrderInstruction
*OrderInstructionsApi* | [**listOrderInstructions**](docs/OrderInstructionsApi.md#listorderinstructions) | **GET** /api/orderinstructions | ListOrderInstructions: List OrderInstructions
*OrderInstructionsApi* | [**upsertOrderInstructions**](docs/OrderInstructionsApi.md#upsertorderinstructions) | **POST** /api/orderinstructions | UpsertOrderInstructions: Upsert OrderInstruction
*OrderManagementApi* | [**bookTransactions**](docs/OrderManagementApi.md#booktransactions) | **POST** /api/ordermanagement/booktransactions | BookTransactions: Books transactions using specific allocations as a source.
*OrderManagementApi* | [**cancelOrders**](docs/OrderManagementApi.md#cancelorders) | **POST** /api/ordermanagement/cancelorders | CancelOrders: Cancel existing orders
*OrderManagementApi* | [**cancelOrdersAndMoveRemaining**](docs/OrderManagementApi.md#cancelordersandmoveremaining) | **POST** /api/ordermanagement/cancelordersandmoveremaining | CancelOrdersAndMoveRemaining: Cancel existing orders and move any unplaced quantities to new orders in new blocks
*OrderManagementApi* | [**cancelPlacements**](docs/OrderManagementApi.md#cancelplacements) | **POST** /api/ordermanagement/$cancelplacements | CancelPlacements: Cancel existing placements
*OrderManagementApi* | [**createOrders**](docs/OrderManagementApi.md#createorders) | **POST** /api/ordermanagement/createorders | CreateOrders: Create Orders and create/update Block
*OrderManagementApi* | [**getOrderHistory**](docs/OrderManagementApi.md#getorderhistory) | **GET** /api/ordermanagement/order/{scope}/{code}/$history | GetOrderHistory: Get the history of an order and related entity changes
*OrderManagementApi* | [**moveOrders**](docs/OrderManagementApi.md#moveorders) | **POST** /api/ordermanagement/moveorders | MoveOrders: Move orders to new or existing block
*OrderManagementApi* | [**placeBlocks**](docs/OrderManagementApi.md#placeblocks) | **POST** /api/ordermanagement/placeblocks | PlaceBlocks: Places blocks for a given list of placement requests.
*OrderManagementApi* | [**previewAllocations**](docs/OrderManagementApi.md#previewallocations) | **POST** /api/ordermanagement/allocate/$preview | [EARLY ACCESS] PreviewAllocations: Previews how a quantity that has not been placed yet would be allocated
*OrderManagementApi* | [**previewBlocks**](docs/OrderManagementApi.md#previewblocks) | **POST** /api/ordermanagement/$previewblocks | PreviewBlocks: Preview the blocks a set of orders would form
*OrderManagementApi* | [**runAllocationService**](docs/OrderManagementApi.md#runallocationservice) | **POST** /api/ordermanagement/allocate | RunAllocationService: Runs the Allocation Service
*OrderManagementApi* | [**runAllocationServiceWithWeights**](docs/OrderManagementApi.md#runallocationservicewithweights) | **POST** /api/ordermanagement/allocate/weighted | RunAllocationServiceWithWeights: Runs the Allocation Service with portfolio weights
*OrderManagementApi* | [**saveAllocations**](docs/OrderManagementApi.md#saveallocations) | **POST** /api/ordermanagement/allocate/$save | SaveAllocations: Saves allocations as given, without running the allocation algorithm
*OrderManagementApi* | [**sweepBlocks**](docs/OrderManagementApi.md#sweepblocks) | **POST** /api/ordermanagement/sweepblocks | [EXPERIMENTAL] SweepBlocks: Sweeps the specified blocks, or all unswept blocks when sweepAll is true. The request may be partially successful.
*OrderManagementApi* | [**updateOrders**](docs/OrderManagementApi.md#updateorders) | **POST** /api/ordermanagement/updateorders | UpdateOrders: Update existing orders
*OrderManagementApi* | [**updatePlacements**](docs/OrderManagementApi.md#updateplacements) | **POST** /api/ordermanagement/$updateplacements | UpdatePlacements: Update existing placements
*OrdersApi* | [**deleteOrder**](docs/OrdersApi.md#deleteorder) | **DELETE** /api/orders/{scope}/{code} | DeleteOrder: Delete order
*OrdersApi* | [**getOrder**](docs/OrdersApi.md#getorder) | **GET** /api/orders/{scope}/{code} | GetOrder: Get Order
*OrdersApi* | [**listOrders**](docs/OrdersApi.md#listorders) | **GET** /api/orders | ListOrders: List Orders
*OrdersApi* | [**upsertOrders**](docs/OrdersApi.md#upsertorders) | **POST** /api/orders | UpsertOrders: Upsert Order
*PackagesApi* | [**deletePackage**](docs/PackagesApi.md#deletepackage) | **DELETE** /api/packages/{scope}/{code} | [EXPERIMENTAL] DeletePackage: Delete package
*PackagesApi* | [**getPackage**](docs/PackagesApi.md#getpackage) | **GET** /api/packages/{scope}/{code} | [EXPERIMENTAL] GetPackage: Get Package
*PackagesApi* | [**listPackages**](docs/PackagesApi.md#listpackages) | **GET** /api/packages | [EXPERIMENTAL] ListPackages: List Packages
*PackagesApi* | [**upsertPackages**](docs/PackagesApi.md#upsertpackages) | **POST** /api/packages | [EXPERIMENTAL] UpsertPackages: Upsert Package
*ParticipationsApi* | [**deleteParticipation**](docs/ParticipationsApi.md#deleteparticipation) | **DELETE** /api/participations/{scope}/{code} | [EARLY ACCESS] DeleteParticipation: Delete participation
*ParticipationsApi* | [**getParticipation**](docs/ParticipationsApi.md#getparticipation) | **GET** /api/participations/{scope}/{code} | [EARLY ACCESS] GetParticipation: Get Participation
*ParticipationsApi* | [**listParticipations**](docs/ParticipationsApi.md#listparticipations) | **GET** /api/participations | [EARLY ACCESS] ListParticipations: List Participations
*ParticipationsApi* | [**upsertParticipations**](docs/ParticipationsApi.md#upsertparticipations) | **POST** /api/participations | [EARLY ACCESS] UpsertParticipations: Upsert Participation
*PaymentInstructionsApi* | [**deletePaymentInstruction**](docs/PaymentInstructionsApi.md#deletepaymentinstruction) | **DELETE** /api/paymentinstructions/{scope}/{code} | [EXPERIMENTAL] DeletePaymentInstruction: Delete Payment Instruction
*PaymentInstructionsApi* | [**getPaymentInstruction**](docs/PaymentInstructionsApi.md#getpaymentinstruction) | **GET** /api/paymentinstructions/{scope}/{code} | [EXPERIMENTAL] GetPaymentInstruction: Get Payment Instruction
*PaymentInstructionsApi* | [**getPaymentInstructionsByPaymentRecordIds**](docs/PaymentInstructionsApi.md#getpaymentinstructionsbypaymentrecordids) | **POST** /api/paymentinstructions/$getByPaymentRecordIds | [EXPERIMENTAL] GetPaymentInstructionsByPaymentRecordIds: Get Payment Instructions by Payment Record Ids
*PaymentInstructionsApi* | [**listPaymentInstructions**](docs/PaymentInstructionsApi.md#listpaymentinstructions) | **GET** /api/paymentinstructions | [EXPERIMENTAL] ListPaymentInstructions: List Payment Instructions
*PaymentInstructionsApi* | [**transitionPaymentInstructionStatuses**](docs/PaymentInstructionsApi.md#transitionpaymentinstructionstatuses) | **POST** /api/paymentinstructions/$transitionStatuses | [EXPERIMENTAL] TransitionPaymentInstructionStatuses: Transition Payment Instruction Statuses
*PaymentInstructionsApi* | [**upsertPaymentInstructions**](docs/PaymentInstructionsApi.md#upsertpaymentinstructions) | **POST** /api/paymentinstructions | [EXPERIMENTAL] UpsertPaymentInstructions: Upsert Payment Instructions
*PersonsApi* | [**deletePerson**](docs/PersonsApi.md#deleteperson) | **DELETE** /api/persons/{idTypeScope}/{idTypeCode}/{code} | DeletePerson: Delete person
*PersonsApi* | [**deletePersonAccessMetadata**](docs/PersonsApi.md#deletepersonaccessmetadata) | **DELETE** /api/persons/{idTypeScope}/{idTypeCode}/{code}/metadata/{metadataKey} | [EARLY ACCESS] DeletePersonAccessMetadata: Delete a Person Access Metadata entry
*PersonsApi* | [**deletePersonIdentifiers**](docs/PersonsApi.md#deletepersonidentifiers) | **DELETE** /api/persons/{idTypeScope}/{idTypeCode}/{code}/identifiers | [EARLY ACCESS] DeletePersonIdentifiers: Delete Person Identifiers
*PersonsApi* | [**deletePersonProperties**](docs/PersonsApi.md#deletepersonproperties) | **DELETE** /api/persons/{idTypeScope}/{idTypeCode}/{code}/properties | [EARLY ACCESS] DeletePersonProperties: Delete Person Properties
*PersonsApi* | [**getAllPersonAccessMetadata**](docs/PersonsApi.md#getallpersonaccessmetadata) | **GET** /api/persons/{idTypeScope}/{idTypeCode}/{code}/metadata | [EARLY ACCESS] GetAllPersonAccessMetadata: Get Access Metadata rules for a Person
*PersonsApi* | [**getPerson**](docs/PersonsApi.md#getperson) | **GET** /api/persons/{idTypeScope}/{idTypeCode}/{code} | [EARLY ACCESS] GetPerson: Get Person
*PersonsApi* | [**getPersonAccessMetadataByKey**](docs/PersonsApi.md#getpersonaccessmetadatabykey) | **GET** /api/persons/{idTypeScope}/{idTypeCode}/{code}/metadata/{metadataKey} | [EARLY ACCESS] GetPersonAccessMetadataByKey: Get an entry identified by a metadataKey in the Access Metadata of a Person
*PersonsApi* | [**getPersonPropertyTimeSeries**](docs/PersonsApi.md#getpersonpropertytimeseries) | **GET** /api/persons/{idTypeScope}/{idTypeCode}/{code}/properties/time-series | [EARLY ACCESS] GetPersonPropertyTimeSeries: Get Person Property Time Series
*PersonsApi* | [**getPersonRelations**](docs/PersonsApi.md#getpersonrelations) | **GET** /api/persons/{idTypeScope}/{idTypeCode}/{code}/relations | [EARLY ACCESS] GetPersonRelations: Get Relations for Person
*PersonsApi* | [**getPersonRelationships**](docs/PersonsApi.md#getpersonrelationships) | **GET** /api/persons/{idTypeScope}/{idTypeCode}/{code}/relationships | [EARLY ACCESS] GetPersonRelationships: Get Relationships for Person
*PersonsApi* | [**listAllPersons**](docs/PersonsApi.md#listallpersons) | **GET** /api/persons | [EARLY ACCESS] ListAllPersons: List All Persons
*PersonsApi* | [**listPersons**](docs/PersonsApi.md#listpersons) | **GET** /api/persons/{idTypeScope}/{idTypeCode} | [EARLY ACCESS] ListPersons: List Persons
*PersonsApi* | [**patchPersonAccessMetadata**](docs/PersonsApi.md#patchpersonaccessmetadata) | **PATCH** /api/persons/{idTypeScope}/{idTypeCode}/{code}/metadata | [EARLY ACCESS] PatchPersonAccessMetadata: Patch Access Metadata rules for a Person.
*PersonsApi* | [**setPersonIdentifiers**](docs/PersonsApi.md#setpersonidentifiers) | **POST** /api/persons/{idTypeScope}/{idTypeCode}/{code}/identifiers | [EARLY ACCESS] SetPersonIdentifiers: Set Person Identifiers
*PersonsApi* | [**setPersonProperties**](docs/PersonsApi.md#setpersonproperties) | **POST** /api/persons/{idTypeScope}/{idTypeCode}/{code}/properties | [EARLY ACCESS] SetPersonProperties: Set Person Properties
*PersonsApi* | [**upsertPerson**](docs/PersonsApi.md#upsertperson) | **POST** /api/persons | UpsertPerson: Upsert Person
*PersonsApi* | [**upsertPersonAccessMetadata**](docs/PersonsApi.md#upsertpersonaccessmetadata) | **PUT** /api/persons/{idTypeScope}/{idTypeCode}/{code}/metadata/{metadataKey} | [EARLY ACCESS] UpsertPersonAccessMetadata: Upsert a Person Access Metadata entry associated with a specific metadataKey. This creates or updates the data in LUSID.
*PersonsApi* | [**upsertPersons**](docs/PersonsApi.md#upsertpersons) | **POST** /api/persons/$batchUpsert | [EARLY ACCESS] UpsertPersons: Batch upsert Persons
*PlacementsApi* | [**deletePlacement**](docs/PlacementsApi.md#deleteplacement) | **DELETE** /api/placements/{scope}/{code} | DeletePlacement: Delete placement
*PlacementsApi* | [**getPlacement**](docs/PlacementsApi.md#getplacement) | **GET** /api/placements/{scope}/{code} | GetPlacement: Get Placement
*PlacementsApi* | [**listPlacements**](docs/PlacementsApi.md#listplacements) | **GET** /api/placements | ListPlacements: List Placements
*PlacementsApi* | [**upsertPlacements**](docs/PlacementsApi.md#upsertplacements) | **POST** /api/placements | UpsertPlacements: Upsert Placement
*PortfolioGroupsApi* | [**addPortfolioToGroup**](docs/PortfolioGroupsApi.md#addportfoliotogroup) | **POST** /api/portfoliogroups/{scope}/{code}/portfolios | [EARLY ACCESS] AddPortfolioToGroup: Add portfolio to group
*PortfolioGroupsApi* | [**addSubGroupToGroup**](docs/PortfolioGroupsApi.md#addsubgrouptogroup) | **POST** /api/portfoliogroups/{scope}/{code}/subgroups | [EARLY ACCESS] AddSubGroupToGroup: Add sub group to group
*PortfolioGroupsApi* | [**buildTransactionsForPortfolioGroup**](docs/PortfolioGroupsApi.md#buildtransactionsforportfoliogroup) | **POST** /api/portfoliogroups/{scope}/{code}/transactions/$build | BuildTransactionsForPortfolioGroup: Build transactions for transaction portfolios in a portfolio group
*PortfolioGroupsApi* | [**createPortfolioGroup**](docs/PortfolioGroupsApi.md#createportfoliogroup) | **POST** /api/portfoliogroups/{scope} | CreatePortfolioGroup: Create portfolio group
*PortfolioGroupsApi* | [**deleteGroupProperties**](docs/PortfolioGroupsApi.md#deletegroupproperties) | **POST** /api/portfoliogroups/{scope}/{code}/properties/$delete | [EARLY ACCESS] DeleteGroupProperties: Delete group properties
*PortfolioGroupsApi* | [**deleteKeyFromPortfolioGroupAccessMetadata**](docs/PortfolioGroupsApi.md#deletekeyfromportfoliogroupaccessmetadata) | **DELETE** /api/portfoliogroups/{scope}/{code}/metadata/{metadataKey} | [EARLY ACCESS] DeleteKeyFromPortfolioGroupAccessMetadata: Delete a Portfolio Group Access Metadata entry
*PortfolioGroupsApi* | [**deletePortfolioFromGroup**](docs/PortfolioGroupsApi.md#deleteportfoliofromgroup) | **DELETE** /api/portfoliogroups/{scope}/{code}/portfolios/{portfolioScope}/{portfolioCode} | [EARLY ACCESS] DeletePortfolioFromGroup: Delete portfolio from group
*PortfolioGroupsApi* | [**deletePortfolioGroup**](docs/PortfolioGroupsApi.md#deleteportfoliogroup) | **DELETE** /api/portfoliogroups/{scope}/{code} | [EARLY ACCESS] DeletePortfolioGroup: Delete portfolio group
*PortfolioGroupsApi* | [**deleteSubGroupFromGroup**](docs/PortfolioGroupsApi.md#deletesubgroupfromgroup) | **DELETE** /api/portfoliogroups/{scope}/{code}/subgroups/{subgroupScope}/{subgroupCode} | [EARLY ACCESS] DeleteSubGroupFromGroup: Delete sub group from group
*PortfolioGroupsApi* | [**getA2BDataForPortfolioGroup**](docs/PortfolioGroupsApi.md#geta2bdataforportfoliogroup) | **GET** /api/portfoliogroups/{scope}/{code}/a2b | [EARLY ACCESS] GetA2BDataForPortfolioGroup: Get A2B data for a Portfolio Group
*PortfolioGroupsApi* | [**getGroupProperties**](docs/PortfolioGroupsApi.md#getgroupproperties) | **GET** /api/portfoliogroups/{scope}/{code}/properties | [EARLY ACCESS] GetGroupProperties: Get group properties
*PortfolioGroupsApi* | [**getHoldingsForPortfolioGroup**](docs/PortfolioGroupsApi.md#getholdingsforportfoliogroup) | **GET** /api/portfoliogroups/{scope}/{code}/holdings | GetHoldingsForPortfolioGroup: Get holdings for transaction portfolios in portfolio group
*PortfolioGroupsApi* | [**getPortfolioGroup**](docs/PortfolioGroupsApi.md#getportfoliogroup) | **GET** /api/portfoliogroups/{scope}/{code} | GetPortfolioGroup: Get portfolio group
*PortfolioGroupsApi* | [**getPortfolioGroupAccessMetadataByKey**](docs/PortfolioGroupsApi.md#getportfoliogroupaccessmetadatabykey) | **GET** /api/portfoliogroups/{scope}/{code}/metadata/{metadataKey} | [EARLY ACCESS] GetPortfolioGroupAccessMetadataByKey: Get an entry identified by a metadataKey in the Access Metadata of a Portfolio Group
*PortfolioGroupsApi* | [**getPortfolioGroupCommands**](docs/PortfolioGroupsApi.md#getportfoliogroupcommands) | **GET** /api/portfoliogroups/{scope}/{code}/commands | GetPortfolioGroupCommands: Get portfolio group commands
*PortfolioGroupsApi* | [**getPortfolioGroupExpansion**](docs/PortfolioGroupsApi.md#getportfoliogroupexpansion) | **GET** /api/portfoliogroups/{scope}/{code}/expansion | [EARLY ACCESS] GetPortfolioGroupExpansion: Get portfolio group expansion
*PortfolioGroupsApi* | [**getPortfolioGroupMetadata**](docs/PortfolioGroupsApi.md#getportfoliogroupmetadata) | **GET** /api/portfoliogroups/{scope}/{code}/metadata | [EARLY ACCESS] GetPortfolioGroupMetadata: Get Access Metadata rules for Portfolio Group
*PortfolioGroupsApi* | [**getPortfolioGroupPropertyTimeSeries**](docs/PortfolioGroupsApi.md#getportfoliogrouppropertytimeseries) | **GET** /api/portfoliogroups/{scope}/{code}/properties/time-series | [EARLY ACCESS] GetPortfolioGroupPropertyTimeSeries: Get the time series of a portfolio group property
*PortfolioGroupsApi* | [**getPortfolioGroupRelations**](docs/PortfolioGroupsApi.md#getportfoliogrouprelations) | **GET** /api/portfoliogroups/{scope}/{code}/relations | [EXPERIMENTAL] GetPortfolioGroupRelations: Get Relations for Portfolio Group
*PortfolioGroupsApi* | [**getPortfolioGroupRelationships**](docs/PortfolioGroupsApi.md#getportfoliogrouprelationships) | **GET** /api/portfoliogroups/{scope}/{code}/relationships | [EARLY ACCESS] GetPortfolioGroupRelationships: Get Relationships for Portfolio Group
*PortfolioGroupsApi* | [**getTransactionsForPortfolioGroup**](docs/PortfolioGroupsApi.md#gettransactionsforportfoliogroup) | **GET** /api/portfoliogroups/{scope}/{code}/transactions | GetTransactionsForPortfolioGroup: Get transactions for transaction portfolios in a portfolio group
*PortfolioGroupsApi* | [**listAllPortfolioGroups**](docs/PortfolioGroupsApi.md#listallportfoliogroups) | **GET** /api/portfoliogroups | ListAllPortfolioGroups: List all portfolio groups
*PortfolioGroupsApi* | [**listPortfolioGroups**](docs/PortfolioGroupsApi.md#listportfoliogroups) | **GET** /api/portfoliogroups/{scope} | ListPortfolioGroups: List portfolio groups
*PortfolioGroupsApi* | [**patchPortfolioGroupAccessMetadata**](docs/PortfolioGroupsApi.md#patchportfoliogroupaccessmetadata) | **PATCH** /api/portfoliogroups/{scope}/{code}/metadata | [EARLY ACCESS] PatchPortfolioGroupAccessMetadata: Patch Access Metadata rules for a Portfolio Group.
*PortfolioGroupsApi* | [**updatePortfolioGroup**](docs/PortfolioGroupsApi.md#updateportfoliogroup) | **PUT** /api/portfoliogroups/{scope}/{code} | [EARLY ACCESS] UpdatePortfolioGroup: Update portfolio group
*PortfolioGroupsApi* | [**upsertGroupProperties**](docs/PortfolioGroupsApi.md#upsertgroupproperties) | **POST** /api/portfoliogroups/{scope}/{code}/properties/$upsert | [EARLY ACCESS] UpsertGroupProperties: Upsert group properties
*PortfolioGroupsApi* | [**upsertPortfolioGroupAccessMetadata**](docs/PortfolioGroupsApi.md#upsertportfoliogroupaccessmetadata) | **PUT** /api/portfoliogroups/{scope}/{code}/metadata/{metadataKey} | UpsertPortfolioGroupAccessMetadata: Upsert a Portfolio Group Access Metadata entry associated with a specific metadataKey. This creates or updates the data in LUSID.
*PortfoliosApi* | [**batchUpsertHoldingEntitlements**](docs/PortfoliosApi.md#batchupsertholdingentitlements) | **POST** /api/portfolios/holdingentitlements/$batchUpsert | [EARLY ACCESS] BatchUpsertHoldingEntitlements: [EARLY ACCESS] Batch Upsert Holding Entitlements
*PortfoliosApi* | [**batchUpsertPortfolioAccessMetadata**](docs/PortfoliosApi.md#batchupsertportfolioaccessmetadata) | **PUT** /api/portfolios/metadata | [EARLY ACCESS] BatchUpsertPortfolioAccessMetadata: Upsert multiple Portfolio Access Metadata Rules to multiple Portfolios
*PortfoliosApi* | [**deleteHoldingEntitlement**](docs/PortfoliosApi.md#deleteholdingentitlement) | **DELETE** /api/portfolios/{scope}/{code}/holdingentitlements/{holdingEntitlementId} | [EARLY ACCESS] DeleteHoldingEntitlement: [EARLY ACCESS] Delete Holding Entitlement
*PortfoliosApi* | [**deleteInstrumentEventInstruction**](docs/PortfoliosApi.md#deleteinstrumenteventinstruction) | **DELETE** /api/portfolios/{scope}/{code}/instrumenteventinstructions/{instrumentEventInstructionId} | [EARLY ACCESS] DeleteInstrumentEventInstruction: Delete Instrument Event Instruction
*PortfoliosApi* | [**deleteKeyFromPortfolioAccessMetadata**](docs/PortfoliosApi.md#deletekeyfromportfolioaccessmetadata) | **DELETE** /api/portfolios/{scope}/{code}/metadata/{metadataKey} | DeleteKeyFromPortfolioAccessMetadata: Delete a Portfolio Access Metadata Rule
*PortfoliosApi* | [**deletePortfolio**](docs/PortfoliosApi.md#deleteportfolio) | **DELETE** /api/portfolios/{scope}/{code} | DeletePortfolio: Delete portfolio
*PortfoliosApi* | [**deletePortfolioProperties**](docs/PortfoliosApi.md#deleteportfolioproperties) | **DELETE** /api/portfolios/{scope}/{code}/properties | DeletePortfolioProperties: Delete portfolio properties
*PortfoliosApi* | [**deletePortfolioReturns**](docs/PortfoliosApi.md#deleteportfolioreturns) | **DELETE** /api/portfolios/{scope}/{code}/returns/{returnScope}/{returnCode}/$delete | [EARLY ACCESS] DeletePortfolioReturns: Delete Returns
*PortfoliosApi* | [**getAggregatedReturnsDispersionMetrics**](docs/PortfoliosApi.md#getaggregatedreturnsdispersionmetrics) | **POST** /api/portfolios/{scope}/{code}/returns/dispersion/$aggregated | [EARLY ACCESS] GetAggregatedReturnsDispersionMetrics: Get the Aggregated Returns Dispersion metric
*PortfoliosApi* | [**getCompositeBreakdown**](docs/PortfoliosApi.md#getcompositebreakdown) | **POST** /api/portfolios/{scope}/{code}/returns/breakdown | [EARLY ACCESS] GetCompositeBreakdown: Get the Composite Breakdown on how the composite Returns are calculated
*PortfoliosApi* | [**getHoldingEntitlement**](docs/PortfoliosApi.md#getholdingentitlement) | **GET** /api/portfolios/{scope}/{code}/holdingentitlements/{holdingEntitlementId} | [EARLY ACCESS] GetHoldingEntitlement: [EARLY ACCESS] Get Holding Entitlement
*PortfoliosApi* | [**getInstrumentEventInstruction**](docs/PortfoliosApi.md#getinstrumenteventinstruction) | **GET** /api/portfolios/{scope}/{code}/instrumenteventinstructions/{instrumentEventInstructionId} | [EARLY ACCESS] GetInstrumentEventInstruction: Get Instrument Event Instruction
*PortfoliosApi* | [**getPortfolio**](docs/PortfoliosApi.md#getportfolio) | **GET** /api/portfolios/{scope}/{code} | GetPortfolio: Get portfolio
*PortfoliosApi* | [**getPortfolioAggregateReturns**](docs/PortfoliosApi.md#getportfolioaggregatereturns) | **GET** /api/portfolios/{scope}/{code}/returns/{returnScope}/{returnCode}/aggregated | [DEPRECATED] GetPortfolioAggregateReturns: Aggregate Returns (This is a deprecated endpoint).
*PortfoliosApi* | [**getPortfolioAggregatedReturns**](docs/PortfoliosApi.md#getportfolioaggregatedreturns) | **POST** /api/portfolios/{scope}/{code}/returns/$aggregated | GetPortfolioAggregatedReturns: Aggregated Returns
*PortfoliosApi* | [**getPortfolioCommands**](docs/PortfoliosApi.md#getportfoliocommands) | **GET** /api/portfolios/{scope}/{code}/commands | GetPortfolioCommands: Get portfolio commands
*PortfoliosApi* | [**getPortfolioMetadata**](docs/PortfoliosApi.md#getportfoliometadata) | **GET** /api/portfolios/{scope}/{code}/metadata | GetPortfolioMetadata: Get access metadata rules for a portfolio
*PortfoliosApi* | [**getPortfolioProperties**](docs/PortfoliosApi.md#getportfolioproperties) | **GET** /api/portfolios/{scope}/{code}/properties | GetPortfolioProperties: Get portfolio properties
*PortfoliosApi* | [**getPortfolioPropertiesTimeSeries**](docs/PortfoliosApi.md#getportfoliopropertiestimeseries) | **GET** /api/portfolios/{scope}/{code}/properties/time-series/batch | GetPortfolioPropertiesTimeSeries: Get portfolio properties time series
*PortfoliosApi* | [**getPortfolioPropertyTimeSeries**](docs/PortfoliosApi.md#getportfoliopropertytimeseries) | **GET** /api/portfolios/{scope}/{code}/properties/time-series | GetPortfolioPropertyTimeSeries: Get portfolio property time series
*PortfoliosApi* | [**getPortfolioRelations**](docs/PortfoliosApi.md#getportfoliorelations) | **GET** /api/portfolios/{scope}/{code}/relations | [EXPERIMENTAL] GetPortfolioRelations: Get portfolio relations
*PortfoliosApi* | [**getPortfolioRelationships**](docs/PortfoliosApi.md#getportfoliorelationships) | **GET** /api/portfolios/{scope}/{code}/relationships | GetPortfolioRelationships: Get portfolio relationships
*PortfoliosApi* | [**getPortfolioReturns**](docs/PortfoliosApi.md#getportfolioreturns) | **GET** /api/portfolios/{scope}/{code}/returns/{returnScope}/{returnCode} | GetPortfolioReturns: Get Returns
*PortfoliosApi* | [**getPortfoliosAccessMetadataByKey**](docs/PortfoliosApi.md#getportfoliosaccessmetadatabykey) | **GET** /api/portfolios/{scope}/{code}/metadata/{metadataKey} | [EARLY ACCESS] GetPortfoliosAccessMetadataByKey: Get an entry identified by a metadataKey in the access metadata object
*PortfoliosApi* | [**listHoldingEntitlements**](docs/PortfoliosApi.md#listholdingentitlements) | **GET** /api/portfolios/{scope}/{code}/holdingentitlements | [EARLY ACCESS] ListHoldingEntitlements: [EARLY ACCESS] List Holding Entitlements
*PortfoliosApi* | [**listInstrumentEventInstructions**](docs/PortfoliosApi.md#listinstrumenteventinstructions) | **GET** /api/portfolios/{scope}/{code}/instrumenteventinstructions | [EARLY ACCESS] ListInstrumentEventInstructions: List Instrument Event Instructions
*PortfoliosApi* | [**listPortfolioProperties**](docs/PortfoliosApi.md#listportfolioproperties) | **GET** /api/portfolios/{scope}/{code}/properties/list | [EARLY ACCESS] ListPortfolioProperties: Get portfolio properties
*PortfoliosApi* | [**listPortfolios**](docs/PortfoliosApi.md#listportfolios) | **GET** /api/portfolios | ListPortfolios: List portfolios
*PortfoliosApi* | [**listPortfoliosForScope**](docs/PortfoliosApi.md#listportfoliosforscope) | **GET** /api/portfolios/{scope} | ListPortfoliosForScope: List portfolios for scope
*PortfoliosApi* | [**patchPortfolio**](docs/PortfoliosApi.md#patchportfolio) | **PATCH** /api/portfolios/{scope}/{code} | PatchPortfolio: Patch portfolio.
*PortfoliosApi* | [**patchPortfolioAccessMetadata**](docs/PortfoliosApi.md#patchportfolioaccessmetadata) | **PATCH** /api/portfolios/{scope}/{code}/metadata | [EARLY ACCESS] PatchPortfolioAccessMetadata: Patch Access Metadata rules for a Portfolio.
*PortfoliosApi* | [**queryApplicableHoldingEntitlements**](docs/PortfoliosApi.md#queryapplicableholdingentitlements) | **POST** /api/portfolios/{scope}/{code}/holdingentitlements/$queryApplicable | [EARLY ACCESS] QueryApplicableHoldingEntitlements: [EARLY ACCESS] Query Applicable Holding Entitlements
*PortfoliosApi* | [**updatePortfolio**](docs/PortfoliosApi.md#updateportfolio) | **PUT** /api/portfolios/{scope}/{code} | UpdatePortfolio: Update portfolio
*PortfoliosApi* | [**upsertHoldingEntitlements**](docs/PortfoliosApi.md#upsertholdingentitlements) | **POST** /api/portfolios/{scope}/{code}/holdingentitlements | [EARLY ACCESS] UpsertHoldingEntitlements: [EARLY ACCESS] Upsert Holding Entitlements
*PortfoliosApi* | [**upsertInstrumentEventInstructions**](docs/PortfoliosApi.md#upsertinstrumenteventinstructions) | **POST** /api/portfolios/{scope}/{code}/instrumenteventinstructions | [EARLY ACCESS] UpsertInstrumentEventInstructions: Upsert Instrument Event Instructions
*PortfoliosApi* | [**upsertPortfolioAccessMetadata**](docs/PortfoliosApi.md#upsertportfolioaccessmetadata) | **PUT** /api/portfolios/{scope}/{code}/metadata/{metadataKey} | UpsertPortfolioAccessMetadata: Upsert a Portfolio Access Metadata Rule associated with specific metadataKey. This creates or updates the data in LUSID.
*PortfoliosApi* | [**upsertPortfolioProperties**](docs/PortfoliosApi.md#upsertportfolioproperties) | **POST** /api/portfolios/{scope}/{code}/properties | UpsertPortfolioProperties: Upsert portfolio properties
*PortfoliosApi* | [**upsertPortfolioReturns**](docs/PortfoliosApi.md#upsertportfolioreturns) | **POST** /api/portfolios/{scope}/{code}/returns/{returnScope}/{returnCode} | UpsertPortfolioReturns: Upsert Returns
*ProcessingGroupApi* | [**createProcessingGroup**](docs/ProcessingGroupApi.md#createprocessinggroup) | **POST** /api/processinggroups/{scope} | [EXPERIMENTAL] CreateProcessingGroup: Create a Processing Group.
*ProcessingGroupApi* | [**deleteProcessingGroup**](docs/ProcessingGroupApi.md#deleteprocessinggroup) | **DELETE** /api/processinggroups/{scope}/{code} | [EXPERIMENTAL] DeleteProcessingGroup: Delete a Processing Group.
*ProcessingGroupApi* | [**getProcessingGroup**](docs/ProcessingGroupApi.md#getprocessinggroup) | **GET** /api/processinggroups/{scope}/{code} | [EXPERIMENTAL] GetProcessingGroup: Get a Processing Group.
*ProcessingGroupApi* | [**getProcessingGroupNavPoints**](docs/ProcessingGroupApi.md#getprocessinggroupnavpoints) | **GET** /api/processinggroups/{scope}/{code}/$navpoints | [EXPERIMENTAL] GetProcessingGroupNavPoints: Get the NAV points of a Processing Group with the members due at each.
*ProcessingGroupApi* | [**getProcessingGroupNextScheduledDetails**](docs/ProcessingGroupApi.md#getprocessinggroupnextscheduleddetails) | **GET** /api/processinggroups/{scope}/{code}/schedule/$next | [EXPERIMENTAL] GetProcessingGroupNextScheduledDetails: Get the next scheduled date of a Processing Group.
*ProcessingGroupApi* | [**getProcessingGroupWorkflowLink**](docs/ProcessingGroupApi.md#getprocessinggroupworkflowlink) | **GET** /api/processinggroups/{scope}/{code}/$workflowlink | [EXPERIMENTAL] GetProcessingGroupWorkflowLink: Get the state of the launcher that starts a Processing Group's workflow.
*ProcessingGroupApi* | [**getResolvedProcessingGroupSchedule**](docs/ProcessingGroupApi.md#getresolvedprocessinggroupschedule) | **GET** /api/processinggroups/{scope}/{code}/schedule/$dates | [EXPERIMENTAL] GetResolvedProcessingGroupSchedule: Get the resolved schedule of a Processing Group.
*ProcessingGroupApi* | [**listProcessingGroups**](docs/ProcessingGroupApi.md#listprocessinggroups) | **GET** /api/processinggroups | [EXPERIMENTAL] ListProcessingGroups: List Processing Groups.
*ProcessingGroupApi* | [**patchProcessingGroup**](docs/ProcessingGroupApi.md#patchprocessinggroup) | **PATCH** /api/processinggroups/{scope}/{code} | [EXPERIMENTAL] PatchProcessingGroup: Patch a Processing Group.
*ProcessingGroupApi* | [**repairProcessingGroupWorkflowLink**](docs/ProcessingGroupApi.md#repairprocessinggroupworkflowlink) | **POST** /api/processinggroups/{scope}/{code}/$workflowlink/$repair | [EXPERIMENTAL] RepairProcessingGroupWorkflowLink: Bring the launcher that starts a Processing Group's workflow back in step with the group.
*PropertyDefinitionsApi* | [**createDerivedPropertyDefinition**](docs/PropertyDefinitionsApi.md#createderivedpropertydefinition) | **POST** /api/propertydefinitions/derived | [EARLY ACCESS] CreateDerivedPropertyDefinition: Create derived property definition
*PropertyDefinitionsApi* | [**createPropertyDefinition**](docs/PropertyDefinitionsApi.md#createpropertydefinition) | **POST** /api/propertydefinitions | CreatePropertyDefinition: Create property definition
*PropertyDefinitionsApi* | [**deletePropertyDefinition**](docs/PropertyDefinitionsApi.md#deletepropertydefinition) | **DELETE** /api/propertydefinitions/{domain}/{scope}/{code} | DeletePropertyDefinition: Delete property definition
*PropertyDefinitionsApi* | [**deletePropertyDefinitionProperties**](docs/PropertyDefinitionsApi.md#deletepropertydefinitionproperties) | **POST** /api/propertydefinitions/{domain}/{scope}/{code}/properties/$delete | [EARLY ACCESS] DeletePropertyDefinitionProperties: Delete property definition properties
*PropertyDefinitionsApi* | [**getDerivedFormulaExplanation**](docs/PropertyDefinitionsApi.md#getderivedformulaexplanation) | **POST** /api/propertydefinitions/derived/$formulaExplanation | GetDerivedFormulaExplanation: Get explanation of a derived property formula
*PropertyDefinitionsApi* | [**getMultiplePropertyDefinitions**](docs/PropertyDefinitionsApi.md#getmultiplepropertydefinitions) | **GET** /api/propertydefinitions | GetMultiplePropertyDefinitions: Get multiple property definitions
*PropertyDefinitionsApi* | [**getPropertyDefinition**](docs/PropertyDefinitionsApi.md#getpropertydefinition) | **GET** /api/propertydefinitions/{domain}/{scope}/{code} | GetPropertyDefinition: Get property definition
*PropertyDefinitionsApi* | [**getPropertyDefinitionPropertyTimeSeries**](docs/PropertyDefinitionsApi.md#getpropertydefinitionpropertytimeseries) | **GET** /api/propertydefinitions/{domain}/{scope}/{code}/properties/time-series | [EARLY ACCESS] GetPropertyDefinitionPropertyTimeSeries: Get Property Definition Property Time Series
*PropertyDefinitionsApi* | [**listPropertyDefinitions**](docs/PropertyDefinitionsApi.md#listpropertydefinitions) | **GET** /api/propertydefinitions/$list | ListPropertyDefinitions: List property definitions
*PropertyDefinitionsApi* | [**updateDerivedPropertyDefinition**](docs/PropertyDefinitionsApi.md#updatederivedpropertydefinition) | **PUT** /api/propertydefinitions/derived/{domain}/{scope}/{code} | [EARLY ACCESS] UpdateDerivedPropertyDefinition: Update a pre-existing derived property definition
*PropertyDefinitionsApi* | [**updatePropertyDefinition**](docs/PropertyDefinitionsApi.md#updatepropertydefinition) | **PUT** /api/propertydefinitions/{domain}/{scope}/{code} | UpdatePropertyDefinition: Update property definition
*PropertyDefinitionsApi* | [**upsertPropertyDefinitionProperties**](docs/PropertyDefinitionsApi.md#upsertpropertydefinitionproperties) | **POST** /api/propertydefinitions/{domain}/{scope}/{code}/properties | UpsertPropertyDefinitionProperties: Upsert properties to a property definition
*QueryableKeysApi* | [**getAllQueryableKeys**](docs/QueryableKeysApi.md#getallqueryablekeys) | **GET** /api/queryablekeys | [EARLY ACCESS] GetAllQueryableKeys: Query the set of supported \"addresses\" that can be queried from all endpoints.
*QuotesApi* | [**deleteQuoteAccessMetadataRule**](docs/QuotesApi.md#deletequoteaccessmetadatarule) | **DELETE** /api/metadata/quotes/rules/{scope} | DeleteQuoteAccessMetadataRule: Delete a Quote Access Metadata Rule
*QuotesApi* | [**deleteQuotes**](docs/QuotesApi.md#deletequotes) | **POST** /api/quotes/{scope}/$delete | DeleteQuotes: Delete quotes
*QuotesApi* | [**getQuotes**](docs/QuotesApi.md#getquotes) | **POST** /api/quotes/{scope}/$get | GetQuotes: Get quotes
*QuotesApi* | [**getQuotesAccessMetadataRule**](docs/QuotesApi.md#getquotesaccessmetadatarule) | **GET** /api/metadata/quotes/rules | GetQuotesAccessMetadataRule: Get a quote access metadata rule
*QuotesApi* | [**listQuotes**](docs/QuotesApi.md#listquotes) | **GET** /api/quotes/{scope}/$deprecated | [DEPRECATED] ListQuotes: List quotes
*QuotesApi* | [**listQuotesAccessMetadataRules**](docs/QuotesApi.md#listquotesaccessmetadatarules) | **GET** /api/metadata/quotes/rules/{scope} | ListQuotesAccessMetadataRules: List all quote access metadata rules in a scope
*QuotesApi* | [**listQuotesForScope**](docs/QuotesApi.md#listquotesforscope) | **GET** /api/quotes/{scope} | ListQuotesForScope: List quotes for scope
*QuotesApi* | [**upsertQuoteAccessMetadataRule**](docs/QuotesApi.md#upsertquoteaccessmetadatarule) | **POST** /api/metadata/quotes/rules/{scope} | UpsertQuoteAccessMetadataRule: Upsert a Quote Access Metadata Rule. This creates or updates the data in LUSID.
*QuotesApi* | [**upsertQuotes**](docs/QuotesApi.md#upsertquotes) | **POST** /api/quotes/{scope} | UpsertQuotes: Upsert quotes
*ReconciliationsApi* | [**createScheduledReconciliation**](docs/ReconciliationsApi.md#createscheduledreconciliation) | **POST** /api/portfolios/$scheduledReconciliations/{scope} | [EXPERIMENTAL] CreateScheduledReconciliation: Create a scheduled reconciliation
*ReconciliationsApi* | [**deleteReconciliation**](docs/ReconciliationsApi.md#deletereconciliation) | **DELETE** /api/portfolios/$scheduledReconciliations/{scope}/{code} | [EXPERIMENTAL] DeleteReconciliation: Delete scheduled reconciliation
*ReconciliationsApi* | [**deleteReconciliationMapping**](docs/ReconciliationsApi.md#deletereconciliationmapping) | **DELETE** /api/portfolios/mapping/{scope}/{code} | [EARLY ACCESS] DeleteReconciliationMapping: Delete a mapping
*ReconciliationsApi* | [**getReconciliation**](docs/ReconciliationsApi.md#getreconciliation) | **GET** /api/portfolios/$scheduledReconciliations/{scope}/{code} | [EXPERIMENTAL] GetReconciliation: Get scheduled reconciliation
*ReconciliationsApi* | [**getReconciliationMapping**](docs/ReconciliationsApi.md#getreconciliationmapping) | **GET** /api/portfolios/mapping/{scope}/{code} | [EARLY ACCESS] GetReconciliationMapping: Get a mapping
*ReconciliationsApi* | [**listReconciliationMappings**](docs/ReconciliationsApi.md#listreconciliationmappings) | **GET** /api/portfolios/mapping | [EARLY ACCESS] ListReconciliationMappings: List the reconciliation mappings
*ReconciliationsApi* | [**listReconciliations**](docs/ReconciliationsApi.md#listreconciliations) | **GET** /api/portfolios/$scheduledReconciliations | [EXPERIMENTAL] ListReconciliations: List scheduled reconciliations
*ReconciliationsApi* | [**reconcileGeneric**](docs/ReconciliationsApi.md#reconcilegeneric) | **POST** /api/portfolios/$reconcileGeneric | ReconcileGeneric: Reconcile either holdings or valuations performed on one or two sets of holdings using one or two configuration recipes.     The output is configurable for various types of comparisons, to allow tolerances on numerical and date-time data or case-insensitivity on strings,  and elision of resulting differences where they are 'empty' or null or zero.
*ReconciliationsApi* | [**reconcileHoldings**](docs/ReconciliationsApi.md#reconcileholdings) | **POST** /api/portfolios/$reconcileholdings | [EARLY ACCESS] ReconcileHoldings: Reconcile portfolio holdings
*ReconciliationsApi* | [**reconcileInline**](docs/ReconciliationsApi.md#reconcileinline) | **POST** /api/portfolios/$reconcileInline | ReconcileInline: Reconcile valuations performed on one or two sets of inline instruments using one or two configuration recipes.
*ReconciliationsApi* | [**reconcileTransactions**](docs/ReconciliationsApi.md#reconciletransactions) | **POST** /api/portfolios/$reconcileTransactions | [EARLY ACCESS] ReconcileTransactions: Perform a Transactions Reconciliation.
*ReconciliationsApi* | [**reconcileTransactionsV2**](docs/ReconciliationsApi.md#reconciletransactionsv2) | **POST** /api/portfolios/$reconcileTransactionsV2 | [EXPERIMENTAL] ReconcileTransactionsV2: Perform a Transactions Reconciliation.
*ReconciliationsApi* | [**reconcileValuation**](docs/ReconciliationsApi.md#reconcilevaluation) | **POST** /api/portfolios/$reconcileValuation | ReconcileValuation: Reconcile valuations performed on one or two sets of holdings using one or two configuration recipes.
*ReconciliationsApi* | [**updateReconciliation**](docs/ReconciliationsApi.md#updatereconciliation) | **POST** /api/portfolios/$scheduledReconciliations/{scope}/{code} | [EXPERIMENTAL] UpdateReconciliation: Update scheduled reconciliation
*ReconciliationsApi* | [**upsertReconciliationMapping**](docs/ReconciliationsApi.md#upsertreconciliationmapping) | **POST** /api/portfolios/mapping | [EARLY ACCESS] UpsertReconciliationMapping: Create or update a mapping
*RecsApi* | [**addRecResultSetApprovalDecision**](docs/RecsApi.md#addrecresultsetapprovaldecision) | **POST** /api/recs/resultsets/{entityUniqueId}/$decide | [EXPERIMENTAL] AddRecResultSetApprovalDecision: AddRecResultSetApprovalDecision
*RecsApi* | [**batchManageRecResultComments**](docs/RecsApi.md#batchmanagerecresultcomments) | **POST** /api/recs/results/$batchManageComments | [EXPERIMENTAL] BatchManageRecResultComments: BatchManageRecResultComments
*RecsApi* | [**batchReviewRecResults**](docs/RecsApi.md#batchreviewrecresults) | **POST** /api/recs/results/$batchReview | [EXPERIMENTAL] BatchReviewRecResults: BatchReviewRecResults
*RecsApi* | [**createMatchingRuleset**](docs/RecsApi.md#creatematchingruleset) | **POST** /api/recs/matchingrulesets | [EXPERIMENTAL] CreateMatchingRuleset: CreateMatchingRuleset
*RecsApi* | [**createRecDefinition**](docs/RecsApi.md#createrecdefinition) | **POST** /api/recs/definitions | [EXPERIMENTAL] CreateRecDefinition: CreateRecDefinition
*RecsApi* | [**deleteMatchingRuleset**](docs/RecsApi.md#deletematchingruleset) | **DELETE** /api/recs/matchingrulesets/{scope}/{code} | [EXPERIMENTAL] DeleteMatchingRuleset: DeleteMatchingRuleset
*RecsApi* | [**deleteRecDefinition**](docs/RecsApi.md#deleterecdefinition) | **DELETE** /api/recs/definitions/{scope}/{code} | [EXPERIMENTAL] DeleteRecDefinition: DeleteRecDefinition
*RecsApi* | [**getMatchingRuleset**](docs/RecsApi.md#getmatchingruleset) | **GET** /api/recs/matchingrulesets/{scope}/{code} | [EXPERIMENTAL] GetMatchingRuleset: GetMatchingRuleset
*RecsApi* | [**getRecDefinition**](docs/RecsApi.md#getrecdefinition) | **GET** /api/recs/definitions/{scope}/{code} | [EXPERIMENTAL] GetRecDefinition: GetRecDefinition
*RecsApi* | [**getRecInstance**](docs/RecsApi.md#getrecinstance) | **GET** /api/recs/instances/{instanceIdType}/{instanceIdValue} | [EXPERIMENTAL] GetRecInstance: GetRecInstance
*RecsApi* | [**getRecResult**](docs/RecsApi.md#getrecresult) | **GET** /api/recs/results/{instanceIdType}/{instanceIdValue}/{id} | [EXPERIMENTAL] GetRecResult: GetRecResult
*RecsApi* | [**getRecResultSet**](docs/RecsApi.md#getrecresultset) | **GET** /api/recs/resultsets/{entityUniqueId} | [EXPERIMENTAL] GetRecResultSet: GetRecResultSet
*RecsApi* | [**getRecResultStreak**](docs/RecsApi.md#getrecresultstreak) | **GET** /api/recs/results/{instanceIdType}/{instanceIdValue}/{id}/streak | [EXPERIMENTAL] GetRecResultStreak: GetRecResultStreak
*RecsApi* | [**instantiateRec**](docs/RecsApi.md#instantiaterec) | **POST** /api/recs/instances | [EXPERIMENTAL] InstantiateRec: InstantiateRec
*RecsApi* | [**listMatchingRulesets**](docs/RecsApi.md#listmatchingrulesets) | **GET** /api/recs/matchingrulesets | [EXPERIMENTAL] ListMatchingRulesets: ListMatchingRulesets
*RecsApi* | [**listRecDefinitions**](docs/RecsApi.md#listrecdefinitions) | **GET** /api/recs/definitions | [EXPERIMENTAL] ListRecDefinitions: ListRecDefinitions
*RecsApi* | [**listRecInstances**](docs/RecsApi.md#listrecinstances) | **GET** /api/recs/instances | [EXPERIMENTAL] ListRecInstances: ListRecInstances
*RecsApi* | [**listRecResultSets**](docs/RecsApi.md#listrecresultsets) | **GET** /api/recs/resultsets | [EXPERIMENTAL] ListRecResultSets: ListRecResultSets
*RecsApi* | [**listRecResults**](docs/RecsApi.md#listrecresults) | **GET** /api/recs/results | [EXPERIMENTAL] ListRecResults: ListRecResults
*RecsApi* | [**submitRecResultSetReview**](docs/RecsApi.md#submitrecresultsetreview) | **POST** /api/recs/resultsets/{entityUniqueId}/$submit | [EXPERIMENTAL] SubmitRecResultSetReview: Submit a rec result set review for approval, or resubmit after addressing requested revisions.
*RecsApi* | [**transitionRecInstance**](docs/RecsApi.md#transitionrecinstance) | **POST** /api/recs/instances/{instanceIdType}/{instanceIdValue}/$transition | [EXPERIMENTAL] TransitionRecInstance: TransitionRecInstance
*RecsApi* | [**updateMatchingRuleset**](docs/RecsApi.md#updatematchingruleset) | **PUT** /api/recs/matchingrulesets/{scope}/{code} | [EXPERIMENTAL] UpdateMatchingRuleset: UpdateMatchingRuleset
*RecsApi* | [**updateRecDefinition**](docs/RecsApi.md#updaterecdefinition) | **PUT** /api/recs/definitions/{scope}/{code} | [EXPERIMENTAL] UpdateRecDefinition: UpdateRecDefinition
*RecsApi* | [**upsertRecDefinitionProperties**](docs/RecsApi.md#upsertrecdefinitionproperties) | **POST** /api/recs/definitions/{scope}/{code}/properties/$upsert | [EXPERIMENTAL] UpsertRecDefinitionProperties: UpsertRecDefinitionProperties
*ReferenceListsApi* | [**deleteReferenceList**](docs/ReferenceListsApi.md#deletereferencelist) | **DELETE** /api/referencelists/{scope}/{code} | [EARLY ACCESS] DeleteReferenceList: Delete Reference List
*ReferenceListsApi* | [**getReferenceList**](docs/ReferenceListsApi.md#getreferencelist) | **GET** /api/referencelists/{scope}/{code} | GetReferenceList: Get Reference List
*ReferenceListsApi* | [**listReferenceLists**](docs/ReferenceListsApi.md#listreferencelists) | **GET** /api/referencelists | [EARLY ACCESS] ListReferenceLists: List Reference Lists
*ReferenceListsApi* | [**upsertReferenceList**](docs/ReferenceListsApi.md#upsertreferencelist) | **POST** /api/referencelists | [EARLY ACCESS] UpsertReferenceList: Upsert Reference List
*ReferencePortfolioApi* | [**createReferencePortfolio**](docs/ReferencePortfolioApi.md#createreferenceportfolio) | **POST** /api/referenceportfolios/{scope} | CreateReferencePortfolio: Create reference portfolio
*ReferencePortfolioApi* | [**deleteReferencePortfolioConstituentAdjustment**](docs/ReferencePortfolioApi.md#deletereferenceportfolioconstituentadjustment) | **DELETE** /api/referenceportfolios/{scope}/{code}/constituentsadjustment | DeleteReferencePortfolioConstituentAdjustment: Delete constituents adjustment
*ReferencePortfolioApi* | [**getReferencePortfolioConstituents**](docs/ReferencePortfolioApi.md#getreferenceportfolioconstituents) | **GET** /api/referenceportfolios/{scope}/{code}/constituents | GetReferencePortfolioConstituents: Get reference portfolio constituents
*ReferencePortfolioApi* | [**listConstituentsAdjustments**](docs/ReferencePortfolioApi.md#listconstituentsadjustments) | **GET** /api/referenceportfolios/{scope}/{code}/constituentsadjustments | ListConstituentsAdjustments: List constituents adjustments
*ReferencePortfolioApi* | [**upsertReferencePortfolioConstituentProperties**](docs/ReferencePortfolioApi.md#upsertreferenceportfolioconstituentproperties) | **POST** /api/referenceportfolios/{scope}/{code}/constituents/properties | [EARLY ACCESS] UpsertReferencePortfolioConstituentProperties: Upsert constituent properties
*ReferencePortfolioApi* | [**upsertReferencePortfolioConstituents**](docs/ReferencePortfolioApi.md#upsertreferenceportfolioconstituents) | **POST** /api/referenceportfolios/{scope}/{code}/constituents | UpsertReferencePortfolioConstituents: Upsert reference portfolio constituents
*RelationDefinitionsApi* | [**createRelationDefinition**](docs/RelationDefinitionsApi.md#createrelationdefinition) | **POST** /api/relationdefinitions | [EXPERIMENTAL] CreateRelationDefinition: Create a relation definition
*RelationDefinitionsApi* | [**deleteRelationDefinition**](docs/RelationDefinitionsApi.md#deleterelationdefinition) | **DELETE** /api/relationdefinitions/{scope}/{code} | [EXPERIMENTAL] DeleteRelationDefinition: Delete relation definition
*RelationDefinitionsApi* | [**getRelationDefinition**](docs/RelationDefinitionsApi.md#getrelationdefinition) | **GET** /api/relationdefinitions/{scope}/{code} | [EXPERIMENTAL] GetRelationDefinition: Get relation definition
*RelationalDatasetDefinitionApi* | [**createRelationalDatasetDefinition**](docs/RelationalDatasetDefinitionApi.md#createrelationaldatasetdefinition) | **POST** /api/relationaldatasetdefinitions | CreateRelationalDatasetDefinition: Create a Relational Dataset Definition
*RelationalDatasetDefinitionApi* | [**deleteRelationalDatasetDefinition**](docs/RelationalDatasetDefinitionApi.md#deleterelationaldatasetdefinition) | **DELETE** /api/relationaldatasetdefinitions/{scope}/{code} | DeleteRelationalDatasetDefinition: Delete a Relational Dataset Definition
*RelationalDatasetDefinitionApi* | [**getRelationalDatasetDefinition**](docs/RelationalDatasetDefinitionApi.md#getrelationaldatasetdefinition) | **GET** /api/relationaldatasetdefinitions/{scope}/{code} | GetRelationalDatasetDefinition: Get a Relational Dataset Definition
*RelationalDatasetDefinitionApi* | [**listRelationalDatasetDefinitions**](docs/RelationalDatasetDefinitionApi.md#listrelationaldatasetdefinitions) | **GET** /api/relationaldatasetdefinitions | ListRelationalDatasetDefinitions: List Relational Dataset Definitions
*RelationalDatasetDefinitionApi* | [**updateRelationalDatasetDefinition**](docs/RelationalDatasetDefinitionApi.md#updaterelationaldatasetdefinition) | **PUT** /api/relationaldatasetdefinitions/{scope}/{code} | UpdateRelationalDatasetDefinition: Update a Relational Dataset Definition
*RelationalDatasetDefinitionApi* | [**updateRelationalDatasetDetails**](docs/RelationalDatasetDefinitionApi.md#updaterelationaldatasetdetails) | **POST** /api/relationaldatasetdefinitions/{scope}/{code}/details/$update | UpdateRelationalDatasetDetails: Update Relational Dataset Details: DisplayName, Description and ApplicableEntityTypes
*RelationalDatasetDefinitionApi* | [**updateRelationalDatasetFieldSchema**](docs/RelationalDatasetDefinitionApi.md#updaterelationaldatasetfieldschema) | **POST** /api/relationaldatasetdefinitions/{scope}/{code}/fieldschema/$update | UpdateRelationalDatasetFieldSchema: Update Relational Dataset Field Schema
*RelationalDatasetsApi* | [**batchDeleteRelationalData**](docs/RelationalDatasetsApi.md#batchdeleterelationaldata) | **POST** /api/relationaldatasets/{relationalDatasetDefinitionScope}/{relationalDatasetDefinitionCode}/$batchDelete | BatchDeleteRelationalData: Batch Delete Relational Data Points for a given Relational Dataset Definition.
*RelationalDatasetsApi* | [**batchUpsertRelationalData**](docs/RelationalDatasetsApi.md#batchupsertrelationaldata) | **POST** /api/relationaldatasets/{relationalDatasetDefinitionScope}/{relationalDatasetDefinitionCode}/$batchUpsert | BatchUpsertRelationalData: Batch Upsert Relational Data Points for a given Relational Dataset Definition.
*RelationalDatasetsApi* | [**queryRelationalData**](docs/RelationalDatasetsApi.md#queryrelationaldata) | **POST** /api/relationaldatasets/{relationalDatasetDefinitionScope}/{relationalDatasetDefinitionCode}/$query | QueryRelationalData: Query Relational Data Points for a given Relational Dataset Definition.
*RelationsApi* | [**createRelation**](docs/RelationsApi.md#createrelation) | **POST** /api/relations/{scope}/{code} | [EXPERIMENTAL] CreateRelation: Create Relation
*RelationsApi* | [**deleteRelation**](docs/RelationsApi.md#deleterelation) | **POST** /api/relations/{scope}/{code}/$delete | [EXPERIMENTAL] DeleteRelation: Delete a relation
*RelationshipDefinitionsApi* | [**createRelationshipDefinition**](docs/RelationshipDefinitionsApi.md#createrelationshipdefinition) | **POST** /api/relationshipdefinitions | [EARLY ACCESS] CreateRelationshipDefinition: Create Relationship Definition
*RelationshipDefinitionsApi* | [**deleteRelationshipDefinition**](docs/RelationshipDefinitionsApi.md#deleterelationshipdefinition) | **DELETE** /api/relationshipdefinitions/{scope}/{code} | [EARLY ACCESS] DeleteRelationshipDefinition: Delete Relationship Definition
*RelationshipDefinitionsApi* | [**getRelationshipDefinition**](docs/RelationshipDefinitionsApi.md#getrelationshipdefinition) | **GET** /api/relationshipdefinitions/{scope}/{code} | [EARLY ACCESS] GetRelationshipDefinition: Get relationship definition
*RelationshipDefinitionsApi* | [**listRelationshipDefinitions**](docs/RelationshipDefinitionsApi.md#listrelationshipdefinitions) | **GET** /api/relationshipdefinitions | [EARLY ACCESS] ListRelationshipDefinitions: List relationship definitions
*RelationshipDefinitionsApi* | [**updateRelationshipDefinition**](docs/RelationshipDefinitionsApi.md#updaterelationshipdefinition) | **PUT** /api/relationshipdefinitions/{scope}/{code} | [EARLY ACCESS] UpdateRelationshipDefinition: Update Relationship Definition
*RelationshipsApi* | [**createRelationship**](docs/RelationshipsApi.md#createrelationship) | **POST** /api/relationshipdefinitions/{scope}/{code}/relationships | CreateRelationship: Create Relationship
*RelationshipsApi* | [**deleteRelationship**](docs/RelationshipsApi.md#deleterelationship) | **POST** /api/relationshipdefinitions/{scope}/{code}/relationships/$delete | [EARLY ACCESS] DeleteRelationship: Delete Relationship
*ResourceRecordApi* | [**deleteResourceRecord**](docs/ResourceRecordApi.md#deleteresourcerecord) | **DELETE** /api/resourcerecords/{scope}/{code}/{resourceId} | DeleteResourceRecord: Delete a Resource Record
*ResourceRecordApi* | [**getResourceRecord**](docs/ResourceRecordApi.md#getresourcerecord) | **GET** /api/resourcerecords/{scope}/{code}/{resourceId} | GetResourceRecord: Get a Resource Record
*ResourceRecordApi* | [**listResourceRecordCodes**](docs/ResourceRecordApi.md#listresourcerecordcodes) | **GET** /api/resourcerecords/{scope} | ListResourceRecordCodes: List Resource Records Codes for Scope
*ResourceRecordApi* | [**listResourceRecordScopes**](docs/ResourceRecordApi.md#listresourcerecordscopes) | **GET** /api/resourcerecords | ListResourceRecordScopes: List Resource Record Scopes
*ResourceRecordApi* | [**listResourceRecords**](docs/ResourceRecordApi.md#listresourcerecords) | **GET** /api/resourcerecords/{scope}/{code} | ListResourceRecords: List Resource Records
*ResourceRecordApi* | [**upsertResourceRecord**](docs/ResourceRecordApi.md#upsertresourcerecord) | **POST** /api/resourcerecords | UpsertResourceRecord: Upsert a Resource Record
*ScenariosApi* | [**createScenarioFromTemplate**](docs/ScenariosApi.md#createscenariofromtemplate) | **POST** /api/scenarios/{scope}/$fromTemplate | [EARLY ACCESS] CreateScenarioFromTemplate: [EARLY ACCESS] CreateScenarioFromTemplate: Create a Scenario from a pre-built template.
*ScenariosApi* | [**deleteScenario**](docs/ScenariosApi.md#deletescenario) | **DELETE** /api/scenarios/{scope}/{code} | [EARLY ACCESS] DeleteScenario: Delete a Scenario, assuming that it is present.
*ScenariosApi* | [**getScenario**](docs/ScenariosApi.md#getscenario) | **GET** /api/scenarios/{scope}/{code} | [EARLY ACCESS] GetScenario: Get Scenario
*ScenariosApi* | [**listScenarioTemplates**](docs/ScenariosApi.md#listscenariotemplates) | **GET** /api/scenarios/$templates | [EARLY ACCESS] ListScenarioTemplates: [EARLY ACCESS] ListScenarioTemplates: List the pre-built scenario templates.
*ScenariosApi* | [**listScenarioVersions**](docs/ScenariosApi.md#listscenarioversions) | **GET** /api/scenarios/{scope}/{code}/versions | [EARLY ACCESS] ListScenarioVersions: List the versions of a Scenario
*ScenariosApi* | [**listScenarios**](docs/ScenariosApi.md#listscenarios) | **GET** /api/scenarios | [EARLY ACCESS] ListScenarios: List Scenarios
*ScenariosApi* | [**listScenariosForScope**](docs/ScenariosApi.md#listscenariosforscope) | **GET** /api/scenarios/{scope} | [EARLY ACCESS] ListScenariosForScope: List Scenarios for a scope
*ScenariosApi* | [**previewScenario**](docs/ScenariosApi.md#previewscenario) | **POST** /api/scenarios/$preview | [EARLY ACCESS] PreviewScenario: Preview a Scenario
*ScenariosApi* | [**solveReverseStress**](docs/ScenariosApi.md#solvereversestress) | **POST** /api/scenarios/$reversestress | [EARLY ACCESS] SolveReverseStress: Solve a reverse stress test
*ScenariosApi* | [**upsertScenario**](docs/ScenariosApi.md#upsertscenario) | **POST** /api/scenarios | [EARLY ACCESS] UpsertScenario: Upsert a Scenario. This creates or updates the scenario definition in LUSID.
*SchemasApi* | [**getEntitySchema**](docs/SchemasApi.md#getentityschema) | **GET** /api/schemas/entities/{entity} | [EARLY ACCESS] GetEntitySchema: Get schema
*SchemasApi* | [**getPropertySchema**](docs/SchemasApi.md#getpropertyschema) | **GET** /api/schemas/properties | [EARLY ACCESS] GetPropertySchema: Get property schema
*SchemasApi* | [**getValueTypes**](docs/SchemasApi.md#getvaluetypes) | **GET** /api/schemas/types | [EARLY ACCESS] GetValueTypes: Get value types
*SchemasApi* | [**listEntities**](docs/SchemasApi.md#listentities) | **GET** /api/schemas/entities | [EARLY ACCESS] ListEntities: List entities
*ScopesApi* | [**listEntityScopes**](docs/ScopesApi.md#listentityscopes) | **GET** /api/scopes/{entityType} | ListEntityScopes: List Entity Scopes
*ScopesApi* | [**listScopes**](docs/ScopesApi.md#listscopes) | **GET** /api/scopes | ListScopes: List Scopes
*ScriptedTranslationApi* | [**getTranslationDialect**](docs/ScriptedTranslationApi.md#gettranslationdialect) | **GET** /api/scriptedtranslation/dialects/{scope}/{vendor}/{sourceSystem}/{entityType}/{serialisationFormat}/{version} | [EARLY ACCESS] GetTranslationDialect: Get a dialect.
*ScriptedTranslationApi* | [**getTranslationScript**](docs/ScriptedTranslationApi.md#gettranslationscript) | **GET** /api/scriptedtranslation/scripts/{scope}/{code}/{version} | [EARLY ACCESS] GetTranslationScript: Retrieve a translation script by its identifier.
*ScriptedTranslationApi* | [**listDialectIds**](docs/ScriptedTranslationApi.md#listdialectids) | **GET** /api/scriptedtranslation/dialects/ids | [EARLY ACCESS] ListDialectIds: List dialect identifiers matching an optional filter.
*ScriptedTranslationApi* | [**listTranslationScriptIds**](docs/ScriptedTranslationApi.md#listtranslationscriptids) | **GET** /api/scriptedtranslation/scripts/ids | [EARLY ACCESS] ListTranslationScriptIds: List translation script identifiers.
*ScriptedTranslationApi* | [**translateEntities**](docs/ScriptedTranslationApi.md#translateentities) | **POST** /api/scriptedtranslation/translateentities | [EARLY ACCESS] TranslateEntities: Translate a collection of entities with a specified translation script.
*ScriptedTranslationApi* | [**translateEntitiesInlined**](docs/ScriptedTranslationApi.md#translateentitiesinlined) | **POST** /api/scriptedtranslation/translateentitiesinlined | [EARLY ACCESS] TranslateEntitiesInlined: Translate a collection of entities, inlining the body of the translation script.
*ScriptedTranslationApi* | [**upsertTranslationDialect**](docs/ScriptedTranslationApi.md#upserttranslationdialect) | **POST** /api/scriptedtranslation/dialects | [EARLY ACCESS] UpsertTranslationDialect: Upsert a Dialect.
*ScriptedTranslationApi* | [**upsertTranslationScript**](docs/ScriptedTranslationApi.md#upserttranslationscript) | **POST** /api/scriptedtranslation/scripts | [EARLY ACCESS] UpsertTranslationScript: Upsert a translation script.
*SearchApi* | [**instrumentsSearch**](docs/SearchApi.md#instrumentssearch) | **POST** /api/search/instruments | [EARLY ACCESS] InstrumentsSearch: Instruments search
*SearchApi* | [**searchPortfolioGroups**](docs/SearchApi.md#searchportfoliogroups) | **GET** /api/search/portfoliogroups | SearchPortfolioGroups: Search Portfolio Groups
*SearchApi* | [**searchPortfolios**](docs/SearchApi.md#searchportfolios) | **GET** /api/search/portfolios | SearchPortfolios: Search Portfolios
*SearchApi* | [**searchProperties**](docs/SearchApi.md#searchproperties) | **GET** /api/search/propertydefinitions | SearchProperties: Search Property Definitions
*SequencesApi* | [**createSequence**](docs/SequencesApi.md#createsequence) | **POST** /api/sequences/{scope} | [EARLY ACCESS] CreateSequence: Create a new sequence
*SequencesApi* | [**deleteSequence**](docs/SequencesApi.md#deletesequence) | **DELETE** /api/sequences/{scope}/{code} | [EARLY ACCESS] DeleteSequence: Delete a sequence
*SequencesApi* | [**getSequence**](docs/SequencesApi.md#getsequence) | **GET** /api/sequences/{scope}/{code} | [EARLY ACCESS] GetSequence: Get a specified sequence
*SequencesApi* | [**listSequences**](docs/SequencesApi.md#listsequences) | **GET** /api/sequences | [EARLY ACCESS] ListSequences: List Sequences
*SequencesApi* | [**next**](docs/SequencesApi.md#next) | **GET** /api/sequences/{scope}/{code}/next | [EARLY ACCESS] Next: Get next values from sequence
*SequencesApi* | [**setSequencePurpose**](docs/SequencesApi.md#setsequencepurpose) | **PUT** /api/sequences/{scope}/{code}/purpose | [EARLY ACCESS] SetSequencePurpose: Set the purpose of a sequence
*SettlementActivityApi* | [**querySettlementActivity**](docs/SettlementActivityApi.md#querysettlementactivity) | **POST** /api/settlementactivities/$query | QuerySettlementActivity: Query Settlement Activity
*SimplePositionPortfoliosApi* | [**createSimplePositionPortfolio**](docs/SimplePositionPortfoliosApi.md#createsimplepositionportfolio) | **POST** /api/simpleposition/{scope} | [EARLY ACCESS] CreateSimplePositionPortfolio: Create simple position portfolio
*StagedModificationsApi* | [**addDecision**](docs/StagedModificationsApi.md#adddecision) | **POST** /api/stagedmodifications/{id}/decision | AddDecision: AddDecision
*StagedModificationsApi* | [**getStagedModification**](docs/StagedModificationsApi.md#getstagedmodification) | **GET** /api/stagedmodifications/{id} | GetStagedModification: GetStagedModification
*StagedModificationsApi* | [**listRequestedChanges**](docs/StagedModificationsApi.md#listrequestedchanges) | **GET** /api/stagedmodifications/{id}/requestedChanges | ListRequestedChanges: ListRequestedChanges
*StagedModificationsApi* | [**listStagedModifications**](docs/StagedModificationsApi.md#liststagedmodifications) | **GET** /api/stagedmodifications | ListStagedModifications: ListStagedModifications
*StagingRuleSetApi* | [**createStagingRuleSet**](docs/StagingRuleSetApi.md#createstagingruleset) | **POST** /api/stagingrulesets/{entityType} | CreateStagingRuleSet: Create a StagingRuleSet
*StagingRuleSetApi* | [**deleteStagingRuleSet**](docs/StagingRuleSetApi.md#deletestagingruleset) | **DELETE** /api/stagingrulesets/{entityType} | DeleteStagingRuleSet: Delete a StagingRuleSet
*StagingRuleSetApi* | [**getStagingRuleSet**](docs/StagingRuleSetApi.md#getstagingruleset) | **GET** /api/stagingrulesets/{entityType} | GetStagingRuleSet: Get a StagingRuleSet
*StagingRuleSetApi* | [**listStagingRuleSets**](docs/StagingRuleSetApi.md#liststagingrulesets) | **GET** /api/stagingrulesets | ListStagingRuleSets: List StagingRuleSets
*StagingRuleSetApi* | [**updateStagingRuleSet**](docs/StagingRuleSetApi.md#updatestagingruleset) | **PUT** /api/stagingrulesets/{entityType} | UpdateStagingRuleSet: Update a StagingRuleSet
*StructuredResultDataApi* | [**createDataMap**](docs/StructuredResultDataApi.md#createdatamap) | **POST** /api/unitresults/datamap/{scope} | CreateDataMap: Create data map
*StructuredResultDataApi* | [**deleteStructuredResultData**](docs/StructuredResultDataApi.md#deletestructuredresultdata) | **POST** /api/unitresults/{scope}/$delete | DeleteStructuredResultData: Delete structured result data
*StructuredResultDataApi* | [**getAddressKeyDefinitionsForDocument**](docs/StructuredResultDataApi.md#getaddresskeydefinitionsfordocument) | **GET** /api/unitresults/virtualdocument/{scope}/{code}/{source}/{resultType}/addresskeydefinitions | GetAddressKeyDefinitionsForDocument: Get AddressKeyDefinitions for a virtual document.
*StructuredResultDataApi* | [**getDataMap**](docs/StructuredResultDataApi.md#getdatamap) | **POST** /api/unitresults/datamap/{scope}/$get | GetDataMap: Get data map
*StructuredResultDataApi* | [**getStructuredResultData**](docs/StructuredResultDataApi.md#getstructuredresultdata) | **POST** /api/unitresults/{scope}/$get | GetStructuredResultData: Get structured result data
*StructuredResultDataApi* | [**getVirtualDocument**](docs/StructuredResultDataApi.md#getvirtualdocument) | **POST** /api/unitresults/virtualdocument/{scope}/$get | GetVirtualDocument: Get Virtual Documents
*StructuredResultDataApi* | [**getVirtualDocumentRows**](docs/StructuredResultDataApi.md#getvirtualdocumentrows) | **GET** /api/unitresults/virtualdocument/{scope}/{code}/{source}/{resultType} | GetVirtualDocumentRows: Get Virtual Document Rows
*StructuredResultDataApi* | [**upsertResultValue**](docs/StructuredResultDataApi.md#upsertresultvalue) | **POST** /api/unitresults/resultvalue/{scope} | UpsertResultValue: Upsert result value
*StructuredResultDataApi* | [**upsertStructuredResultData**](docs/StructuredResultDataApi.md#upsertstructuredresultdata) | **POST** /api/unitresults/{scope} | UpsertStructuredResultData: Upsert structured result data
*SubscriptionsApi* | [**deleteSubscription**](docs/SubscriptionsApi.md#deletesubscription) | **DELETE** /api/subscriptions/{scope}/{code} | [EARLY ACCESS] DeleteSubscription: Delete a Subscription, assuming that it is present.
*SubscriptionsApi* | [**getSubscription**](docs/SubscriptionsApi.md#getsubscription) | **GET** /api/subscriptions/{scope}/{code} | [EARLY ACCESS] GetSubscription: Get Subscription
*SubscriptionsApi* | [**listSubscriptions**](docs/SubscriptionsApi.md#listsubscriptions) | **GET** /api/subscriptions/{scope} | [EARLY ACCESS] ListSubscriptions: List the set of Subscription definitions
*SubscriptionsApi* | [**upsertSubscription**](docs/SubscriptionsApi.md#upsertsubscription) | **POST** /api/subscriptions | [EARLY ACCESS] UpsertSubscription: Upsert a Subscription. This creates or updates the subscription definition in LUSID.
*SystemConfigurationApi* | [**createConfigurationTransactionType**](docs/SystemConfigurationApi.md#createconfigurationtransactiontype) | **POST** /api/systemconfiguration/transactions/type | [EARLY ACCESS] CreateConfigurationTransactionType: Create transaction type
*SystemConfigurationApi* | [**createSideDefinition**](docs/SystemConfigurationApi.md#createsidedefinition) | **POST** /api/systemconfiguration/transactions/side | [EXPERIMENTAL] CreateSideDefinition: Create side definition
*SystemConfigurationApi* | [**deleteTransactionConfigurationSource**](docs/SystemConfigurationApi.md#deletetransactionconfigurationsource) | **DELETE** /api/systemconfiguration/transactions/type/{source} | [EXPERIMENTAL] DeleteTransactionConfigurationSource: Delete all transaction configurations for a source
*SystemConfigurationApi* | [**getTransactionConfigurationSource**](docs/SystemConfigurationApi.md#gettransactionconfigurationsource) | **GET** /api/systemconfiguration/transactions/type/{source} | [EXPERIMENTAL] GetTransactionConfigurationSource: Get all transaction configurations for a source
*SystemConfigurationApi* | [**listConfigurationTransactionTypes**](docs/SystemConfigurationApi.md#listconfigurationtransactiontypes) | **GET** /api/systemconfiguration/transactions | [EARLY ACCESS] ListConfigurationTransactionTypes: List transaction types
*SystemConfigurationApi* | [**setConfigurationTransactionTypes**](docs/SystemConfigurationApi.md#setconfigurationtransactiontypes) | **PUT** /api/systemconfiguration/transactions | [EXPERIMENTAL] SetConfigurationTransactionTypes: Set transaction types
*SystemConfigurationApi* | [**setTransactionConfigurationSource**](docs/SystemConfigurationApi.md#settransactionconfigurationsource) | **PUT** /api/systemconfiguration/transactions/type/{source} | [EXPERIMENTAL] SetTransactionConfigurationSource: Set transaction types for a source
*TaxClassificationsApi* | [**getTaxClassification**](docs/TaxClassificationsApi.md#gettaxclassification) | **GET** /api/tax/classifications/{scope}/{luid} | [EARLY ACCESS] GetTaxClassification: Get a tax classification.
*TaxClassificationsApi* | [**getTaxQualifyingInvestmentsHistory**](docs/TaxClassificationsApi.md#gettaxqualifyinginvestmentshistory) | **GET** /api/tax/classifications/{scope}/{luid}/qualifyinginvestments | [EARLY ACCESS] GetTaxQualifyingInvestmentsHistory: Get the qualifying investments history of an instrument.
*TaxClassificationsApi* | [**listTaxClassificationExceptions**](docs/TaxClassificationsApi.md#listtaxclassificationexceptions) | **GET** /api/tax/classifications/exceptions | [EARLY ACCESS] ListTaxClassificationExceptions: List tax classification exceptions.
*TaxClassificationsApi* | [**listTaxClassifications**](docs/TaxClassificationsApi.md#listtaxclassifications) | **GET** /api/tax/classifications | [EARLY ACCESS] ListTaxClassifications: List tax classifications.
*TaxClassificationsApi* | [**removeTaxTreatmentOverride**](docs/TaxClassificationsApi.md#removetaxtreatmentoverride) | **DELETE** /api/tax/classifications/{scope}/{luid}/override | [EARLY ACCESS] RemoveTaxTreatmentOverride: Remove a tax treatment override.
*TaxClassificationsApi* | [**upsertTaxTreatmentOverride**](docs/TaxClassificationsApi.md#upserttaxtreatmentoverride) | **POST** /api/tax/classifications/{scope}/{luid}/override | [EARLY ACCESS] UpsertTaxTreatmentOverride: Upsert a tax treatment override.
*TaxRuleSetsApi* | [**createTaxRuleSet**](docs/TaxRuleSetsApi.md#createtaxruleset) | **POST** /api/tax/rulesets | [EXPERIMENTAL] CreateTaxRuleSet: Create a tax rule set.
*TaxRuleSetsApi* | [**deleteTaxRuleSet**](docs/TaxRuleSetsApi.md#deletetaxruleset) | **DELETE** /api/tax/rulesets/{scope}/{code} | [EXPERIMENTAL] DeleteTaxRuleSet: Delete a tax rule set.
*TaxRuleSetsApi* | [**getTaxRuleSet**](docs/TaxRuleSetsApi.md#gettaxruleset) | **GET** /api/tax/rulesets/{scope}/{code} | [EXPERIMENTAL] GetTaxRuleSet: Retrieve the definition of single tax rule set.
*TaxRuleSetsApi* | [**listTaxRuleSets**](docs/TaxRuleSetsApi.md#listtaxrulesets) | **GET** /api/tax/rulesets | [EXPERIMENTAL] ListTaxRuleSets: List tax rule sets.
*TaxRuleSetsApi* | [**updateTaxRuleSet**](docs/TaxRuleSetsApi.md#updatetaxruleset) | **PUT** /api/tax/rulesets/{scope}/{code} | [EXPERIMENTAL] UpdateTaxRuleSet: Update a tax rule set.
*TaxpayerScopesApi* | [**deleteTaxpayerScope**](docs/TaxpayerScopesApi.md#deletetaxpayerscope) | **DELETE** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.
*TaxpayerScopesApi* | [**getTaxpayerScope**](docs/TaxpayerScopesApi.md#gettaxpayerscope) | **GET** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.
*TaxpayerScopesApi* | [**listTaxpayerScopes**](docs/TaxpayerScopesApi.md#listtaxpayerscopes) | **GET** /api/taxpayerscopes | [EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.
*TaxpayerScopesApi* | [**upsertTaxpayerScope**](docs/TaxpayerScopesApi.md#upserttaxpayerscope) | **PUT** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.
*TimelinesApi* | [**batchCreateClosedPeriodCandidates**](docs/TimelinesApi.md#batchcreateclosedperiodcandidates) | **POST** /api/timelines/{scope}/{code}/closedperiods/candidate/$batchCreate | [EXPERIMENTAL] BatchCreateClosedPeriodCandidates: Atomically create an ordered series of confirmed closed period candidates against a timeline entity
*TimelinesApi* | [**batchCreateClosedPeriods**](docs/TimelinesApi.md#batchcreateclosedperiods) | **POST** /api/timelines/{scope}/{code}/closedperiods/$batchCreate | [EXPERIMENTAL] BatchCreateClosedPeriods: Atomically create an ordered series of confirmed closed periods against a timeline entity
*TimelinesApi* | [**confirmClosedPeriod**](docs/TimelinesApi.md#confirmclosedperiod) | **POST** /api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/$confirm | [EXPERIMENTAL] ConfirmClosedPeriod: Confirm a Closed Period against a Timeline Entity
*TimelinesApi* | [**createClosedPeriod**](docs/TimelinesApi.md#createclosedperiod) | **POST** /api/timelines/{scope}/{code}/closedperiods | [EXPERIMENTAL] CreateClosedPeriod: Create a new closed period against a timeline entity
*TimelinesApi* | [**createClosedPeriodCandidate**](docs/TimelinesApi.md#createclosedperiodcandidate) | **POST** /api/timelines/{scope}/{code}/closedperiods/candidate | [EXPERIMENTAL] CreateClosedPeriodCandidate: Create a new closed period candidate against a timeline entity
*TimelinesApi* | [**createTimeline**](docs/TimelinesApi.md#createtimeline) | **POST** /api/timelines | [EXPERIMENTAL] CreateTimeline: Create a Timeline
*TimelinesApi* | [**deleteTimeline**](docs/TimelinesApi.md#deletetimeline) | **DELETE** /api/timelines/{scope}/{code} | [EXPERIMENTAL] DeleteTimeline: Deletes a particular Timeline
*TimelinesApi* | [**getClosedPeriod**](docs/TimelinesApi.md#getclosedperiod) | **GET** /api/timelines/{scope}/{code}/closedperiods/{closedPeriodId} | [EXPERIMENTAL] GetClosedPeriod: Gets a Closed Period entity.
*TimelinesApi* | [**getClosedPeriodHistory**](docs/TimelinesApi.md#getclosedperiodhistory) | **GET** /api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/$history | [EXPERIMENTAL] GetClosedPeriodHistory: [EXPERIMENTAL] List the versions of a Closed Period
*TimelinesApi* | [**getTimeline**](docs/TimelinesApi.md#gettimeline) | **GET** /api/timelines/{scope}/{code} | [EXPERIMENTAL] GetTimeline: Get a single Timeline by scope and code.
*TimelinesApi* | [**listClosedPeriods**](docs/TimelinesApi.md#listclosedperiods) | **GET** /api/timelines/{scope}/{code}/closedperiods | [EXPERIMENTAL] ListClosedPeriods: List ClosedPeriods for a specified Timeline.
*TimelinesApi* | [**listTimelines**](docs/TimelinesApi.md#listtimelines) | **GET** /api/timelines | [EXPERIMENTAL] ListTimelines: List Timelines
*TimelinesApi* | [**recloseClosedPeriod**](docs/TimelinesApi.md#recloseclosedperiod) | **POST** /api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/$reclose | [EXPERIMENTAL] RecloseClosedPeriod: [EXPERIMENTAL] Re-close a Closed Period at later cut-offs
*TimelinesApi* | [**setPostCloseActivity**](docs/TimelinesApi.md#setpostcloseactivity) | **POST** /api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/postcloseactivity | [EXPERIMENTAL] SetPostCloseActivity: Sets post-close activities to a Closed Period.
*TimelinesApi* | [**unconfirmClosedPeriod**](docs/TimelinesApi.md#unconfirmclosedperiod) | **POST** /api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/$unconfirm | [EXPERIMENTAL] UnconfirmClosedPeriod: Unconfirm a confirmed Closed Period against a Timeline Entity
*TimelinesApi* | [**updateTimeline**](docs/TimelinesApi.md#updatetimeline) | **PUT** /api/timelines/{scope}/{code} | [EXPERIMENTAL] UpdateTimeline: Update Timeline defined by scope and code
*TransactionConfigurationApi* | [**deleteSideDefinition**](docs/TransactionConfigurationApi.md#deletesidedefinition) | **DELETE** /api/transactionconfiguration/sides/{side}/$delete | DeleteSideDefinition: Delete the given side definition
*TransactionConfigurationApi* | [**deleteTransactionType**](docs/TransactionConfigurationApi.md#deletetransactiontype) | **DELETE** /api/transactionconfiguration/types/{source}/{type} | DeleteTransactionType: Delete a transaction type
*TransactionConfigurationApi* | [**deleteTransactionTypeSource**](docs/TransactionConfigurationApi.md#deletetransactiontypesource) | **DELETE** /api/transactionconfiguration/types/{source}/$delete | DeleteTransactionTypeSource: Delete all transaction types for the given source and scope
*TransactionConfigurationApi* | [**getSideDefinition**](docs/TransactionConfigurationApi.md#getsidedefinition) | **GET** /api/transactionconfiguration/sides/{side} | GetSideDefinition: Get the side definition for a given side name( or label)
*TransactionConfigurationApi* | [**getTransactionType**](docs/TransactionConfigurationApi.md#gettransactiontype) | **GET** /api/transactionconfiguration/types/{source}/{type} | GetTransactionType: Get a single transaction configuration type
*TransactionConfigurationApi* | [**listSideDefinitions**](docs/TransactionConfigurationApi.md#listsidedefinitions) | **GET** /api/transactionconfiguration/sides | ListSideDefinitions: List the side definitions
*TransactionConfigurationApi* | [**listTransactionTypes**](docs/TransactionConfigurationApi.md#listtransactiontypes) | **GET** /api/transactionconfiguration/types | ListTransactionTypes: List transaction types
*TransactionConfigurationApi* | [**setSideDefinition**](docs/TransactionConfigurationApi.md#setsidedefinition) | **PUT** /api/transactionconfiguration/sides/{side} | SetSideDefinition: Set a side definition
*TransactionConfigurationApi* | [**setSideDefinitions**](docs/TransactionConfigurationApi.md#setsidedefinitions) | **PUT** /api/transactionconfiguration/sides | SetSideDefinitions: Set the given side definitions
*TransactionConfigurationApi* | [**setTransactionType**](docs/TransactionConfigurationApi.md#settransactiontype) | **PUT** /api/transactionconfiguration/types/{source}/{type} | SetTransactionType: Set a specific transaction type
*TransactionConfigurationApi* | [**setTransactionTypeSource**](docs/TransactionConfigurationApi.md#settransactiontypesource) | **PUT** /api/transactionconfiguration/types/{source} | SetTransactionTypeSource: Set the transaction types for the given source and scope
*TransactionFeeTypesApi* | [**createTransactionFeeType**](docs/TransactionFeeTypesApi.md#createtransactionfeetype) | **POST** /api/transactions/transactionfeetypes/{scope}/{code} | [EARLY ACCESS] CreateTransactionFeeType: Create a transaction fee type
*TransactionFeeTypesApi* | [**deleteTransactionFeeType**](docs/TransactionFeeTypesApi.md#deletetransactionfeetype) | **DELETE** /api/transactions/transactionfeetypes/{scope}/{code} | [EARLY ACCESS] DeleteTransactionFeeType: Delete a transaction fee type
*TransactionFeeTypesApi* | [**getTransactionFeeType**](docs/TransactionFeeTypesApi.md#gettransactionfeetype) | **GET** /api/transactions/transactionfeetypes/{scope}/{code} | [EARLY ACCESS] GetTransactionFeeType: Get a transaction fee type
*TransactionFeeTypesApi* | [**listTransactionFeeTypes**](docs/TransactionFeeTypesApi.md#listtransactionfeetypes) | **GET** /api/transactions/transactionfeetypes | [EARLY ACCESS] ListTransactionFeeTypes: List transaction fee types
*TransactionFeeTypesApi* | [**updateTransactionFeeType**](docs/TransactionFeeTypesApi.md#updatetransactionfeetype) | **PUT** /api/transactions/transactionfeetypes/{scope}/{code} | [EARLY ACCESS] UpdateTransactionFeeType: Update a transaction fee type
*TransactionFeesApi* | [**deleteTransactionFeeRule**](docs/TransactionFeesApi.md#deletetransactionfeerule) | **DELETE** /api/transactions/fees/rules/{code} | DeleteTransactionFeeRule: Deletes a fee rule.
*TransactionFeesApi* | [**getApplicableTransactionFees**](docs/TransactionFeesApi.md#getapplicabletransactionfees) | **POST** /api/transactions/fees/$GetApplicableFees | GetApplicableTransactionFees: Get the Fees and Commissions that may be applicable to a transaction.
*TransactionFeesApi* | [**getTransactionFeeRule**](docs/TransactionFeesApi.md#gettransactionfeerule) | **GET** /api/transactions/fees/rules/{code} | GetTransactionFeeRule: Retrieve the definition of single fee rule.
*TransactionFeesApi* | [**listTransactionFeeRules**](docs/TransactionFeesApi.md#listtransactionfeerules) | **GET** /api/transactions/fees/rules | ListTransactionFeeRules: List fee rules, with optional filtering.
*TransactionFeesApi* | [**upsertTransactionFeeRules**](docs/TransactionFeesApi.md#upserttransactionfeerules) | **POST** /api/transactions/fees/rules | UpsertTransactionFeeRules: Upsert fee rules.
*TransactionPortfoliosApi* | [**adjustHoldings**](docs/TransactionPortfoliosApi.md#adjustholdings) | **POST** /api/transactionportfolios/{scope}/{code}/holdings | AdjustHoldings: Adjust holdings
*TransactionPortfoliosApi* | [**batchAdjustHoldings**](docs/TransactionPortfoliosApi.md#batchadjustholdings) | **POST** /api/transactionportfolios/{scope}/{code}/holdings/$batchAdjust | BatchAdjustHoldings: Batch adjust holdings
*TransactionPortfoliosApi* | [**batchAmendSettlementInstructions**](docs/TransactionPortfoliosApi.md#batchamendsettlementinstructions) | **POST** /api/transactionportfolios/{scope}/{code}/settlementinstructions/$batchAmend | [EARLY ACCESS] BatchAmendSettlementInstructions: Batch Amend Settlement Instructions.
*TransactionPortfoliosApi* | [**batchCreateTradeTickets**](docs/TransactionPortfoliosApi.md#batchcreatetradetickets) | **POST** /api/transactionportfolios/{scope}/{code}/$batchtradetickets | BatchCreateTradeTickets: Batch Create Trade Tickets
*TransactionPortfoliosApi* | [**batchSetHoldings**](docs/TransactionPortfoliosApi.md#batchsetholdings) | **POST** /api/transactionportfolios/{scope}/{code}/holdings/$batchSet | BatchSetHoldings: Batch set holdings
*TransactionPortfoliosApi* | [**batchUpsertSettlementInstructions**](docs/TransactionPortfoliosApi.md#batchupsertsettlementinstructions) | **POST** /api/transactionportfolios/{scope}/{code}/settlementinstructions/$batchUpsert | [EARLY ACCESS] BatchUpsertSettlementInstructions: Batch Upsert Settlement Instructions.
*TransactionPortfoliosApi* | [**batchUpsertTransactions**](docs/TransactionPortfoliosApi.md#batchupserttransactions) | **POST** /api/transactionportfolios/{scope}/{code}/transactions/$batchUpsert | BatchUpsertTransactions: Batch upsert transactions
*TransactionPortfoliosApi* | [**buildSettlementInstructions**](docs/TransactionPortfoliosApi.md#buildsettlementinstructions) | **POST** /api/transactionportfolios/{scope}/{code}/settlementinstructions/$build | [EARLY ACCESS] BuildSettlementInstructions: Build Settlement Instructions
*TransactionPortfoliosApi* | [**buildTransactions**](docs/TransactionPortfoliosApi.md#buildtransactions) | **POST** /api/transactionportfolios/{scope}/{code}/transactions/$build | BuildTransactions: Build transactions
*TransactionPortfoliosApi* | [**buildTransactionsForPortfolios**](docs/TransactionPortfoliosApi.md#buildtransactionsforportfolios) | **POST** /api/transactionportfolios/transactions/$build | [EXPERIMENTAL] BuildTransactionsForPortfolios: Build transactions for portfolios
*TransactionPortfoliosApi* | [**cancelAdjustHoldings**](docs/TransactionPortfoliosApi.md#canceladjustholdings) | **DELETE** /api/transactionportfolios/{scope}/{code}/holdings | CancelAdjustHoldings: Cancel adjust holdings
*TransactionPortfoliosApi* | [**cancelSingleAdjustHolding**](docs/TransactionPortfoliosApi.md#cancelsingleadjustholding) | **POST** /api/transactionportfolios/{scope}/{code}/holdings/$cancelAdjustment | CancelSingleAdjustHolding: Cancel single holding adjustment.
*TransactionPortfoliosApi* | [**cancelTransactions**](docs/TransactionPortfoliosApi.md#canceltransactions) | **DELETE** /api/transactionportfolios/{scope}/{code}/transactions | CancelTransactions: Cancel transactions
*TransactionPortfoliosApi* | [**createPortfolio**](docs/TransactionPortfoliosApi.md#createportfolio) | **POST** /api/transactionportfolios/{scope} | CreatePortfolio: Create portfolio
*TransactionPortfoliosApi* | [**createTradeTicket**](docs/TransactionPortfoliosApi.md#createtradeticket) | **POST** /api/transactionportfolios/{scope}/{code}/$tradeticket | CreateTradeTicket: Create Trade Ticket
*TransactionPortfoliosApi* | [**deleteCustodianAccounts**](docs/TransactionPortfoliosApi.md#deletecustodianaccounts) | **POST** /api/transactionportfolios/{scope}/{code}/custodianaccounts/$delete | DeleteCustodianAccounts: Soft or hard delete multiple custodian accounts
*TransactionPortfoliosApi* | [**deletePropertiesFromTransaction**](docs/TransactionPortfoliosApi.md#deletepropertiesfromtransaction) | **DELETE** /api/transactionportfolios/{scope}/{code}/transactions/{transactionId}/properties | DeletePropertiesFromTransaction: Delete properties from transaction
*TransactionPortfoliosApi* | [**deleteSettlementInstructions**](docs/TransactionPortfoliosApi.md#deletesettlementinstructions) | **DELETE** /api/transactionportfolios/{scope}/{code}/settlementinstructions | [EARLY ACCESS] DeleteSettlementInstructions: Delete Settlement Instructions.
*TransactionPortfoliosApi* | [**deleteVirtualTransactionOverride**](docs/TransactionPortfoliosApi.md#deletevirtualtransactionoverride) | **DELETE** /api/transactionportfolios/{scope}/{code}/overridevirtualtransactions | [EARLY ACCESS] DeleteVirtualTransactionOverride: [EARLY ACCESS] Delete a virtual transaction override
*TransactionPortfoliosApi* | [**getA2BData**](docs/TransactionPortfoliosApi.md#geta2bdata) | **GET** /api/transactionportfolios/{scope}/{code}/a2b | GetA2BData: Get A2B data
*TransactionPortfoliosApi* | [**getA2BMovements**](docs/TransactionPortfoliosApi.md#geta2bmovements) | **GET** /api/transactionportfolios/{scope}/{code}/a2bmovements | GetA2BMovements: Get an A2B report at the movement level for the given portfolio.
*TransactionPortfoliosApi* | [**getA2BMovementsTradingVsHolding**](docs/TransactionPortfoliosApi.md#geta2bmovementstradingvsholding) | **GET** /api/transactionportfolios/{scope}/{code}/a2bmovements/tradingvsholding | [EXPERIMENTAL] GetA2BMovementsTradingVsHolding: Get an A2B report at the movement level for the given portfolio, with P&L split between holding and trading returns.
*TransactionPortfoliosApi* | [**getBucketedCashFlows**](docs/TransactionPortfoliosApi.md#getbucketedcashflows) | **POST** /api/transactionportfolios/{scope}/{code}/bucketedCashFlows | GetBucketedCashFlows: Get bucketed cash flows from a list of portfolios
*TransactionPortfoliosApi* | [**getCustodianAccount**](docs/TransactionPortfoliosApi.md#getcustodianaccount) | **GET** /api/transactionportfolios/{scope}/{code}/custodianaccounts/{custodianAccountScope}/{custodianAccountCode} | GetCustodianAccount: Get Custodian Account
*TransactionPortfoliosApi* | [**getCustodianAccountsByPortfolioIds**](docs/TransactionPortfoliosApi.md#getcustodianaccountsbyportfolioids) | **POST** /api/transactionportfolios/$getCustodianAccountsByPortfolioIds | [EXPERIMENTAL] GetCustodianAccountsByPortfolioIds: Get Custodian Accounts by Portfolio Ids
*TransactionPortfoliosApi* | [**getDetails**](docs/TransactionPortfoliosApi.md#getdetails) | **GET** /api/transactionportfolios/{scope}/{code}/details | GetDetails: Get details
*TransactionPortfoliosApi* | [**getHoldingContributors**](docs/TransactionPortfoliosApi.md#getholdingcontributors) | **GET** /api/transactionportfolios/{scope}/{code}/holdings/{holdingId}/contributors | GetHoldingContributors: Get Holdings Contributors
*TransactionPortfoliosApi* | [**getHoldings**](docs/TransactionPortfoliosApi.md#getholdings) | **GET** /api/transactionportfolios/{scope}/{code}/holdings | GetHoldings: Get holdings
*TransactionPortfoliosApi* | [**getHoldingsAdjustment**](docs/TransactionPortfoliosApi.md#getholdingsadjustment) | **GET** /api/transactionportfolios/{scope}/{code}/holdingsadjustments/{effectiveAt} | GetHoldingsAdjustment: Get holdings adjustment
*TransactionPortfoliosApi* | [**getHoldingsWithOrders**](docs/TransactionPortfoliosApi.md#getholdingswithorders) | **GET** /api/transactionportfolios/{scope}/{code}/holdingsWithOrders | GetHoldingsWithOrders: Get holdings with orders
*TransactionPortfoliosApi* | [**getMultipleHoldingContributors**](docs/TransactionPortfoliosApi.md#getmultipleholdingcontributors) | **POST** /api/transactionportfolios/{scope}/{code}/holdings/contributors/$get | GetMultipleHoldingContributors: Get Multiple Holding Contributors
*TransactionPortfoliosApi* | [**getPortfolioCashFlows**](docs/TransactionPortfoliosApi.md#getportfoliocashflows) | **GET** /api/transactionportfolios/{scope}/{code}/cashflows | GetPortfolioCashFlows: Get portfolio cash flows
*TransactionPortfoliosApi* | [**getPortfolioCashLadder**](docs/TransactionPortfoliosApi.md#getportfoliocashladder) | **GET** /api/transactionportfolios/{scope}/{code}/cashladder | GetPortfolioCashLadder: Get portfolio cash ladder
*TransactionPortfoliosApi* | [**getPortfolioCashStatement**](docs/TransactionPortfoliosApi.md#getportfoliocashstatement) | **GET** /api/transactionportfolios/{scope}/{code}/cashstatement | GetPortfolioCashStatement: Get portfolio cash statement
*TransactionPortfoliosApi* | [**getRegistry**](docs/TransactionPortfoliosApi.md#getregistry) | **GET** /api/transactionportfolios/{scope}/{code}/registry | [EARLY ACCESS] GetRegistry: [EARLY ACCESS] GetRegistry: Get the registry of a transaction portfolio.
*TransactionPortfoliosApi* | [**getTransactionHistory**](docs/TransactionPortfoliosApi.md#gettransactionhistory) | **GET** /api/transactionportfolios/{scope}/{code}/transactions/{transactionId}/history | GetTransactionHistory: Get the history of a transaction
*TransactionPortfoliosApi* | [**getTransactionSettlementStatus**](docs/TransactionPortfoliosApi.md#gettransactionsettlementstatus) | **GET** /api/transactionportfolios/{scope}/{code}/transactions/{transactionId}/settlementstatus | [EARLY ACCESS] GetTransactionSettlementStatus: Get transaction settlement status
*TransactionPortfoliosApi* | [**getTransactions**](docs/TransactionPortfoliosApi.md#gettransactions) | **GET** /api/transactionportfolios/{scope}/{code}/transactions | GetTransactions: Get transactions
*TransactionPortfoliosApi* | [**getUpsertablePortfolioCashFlows**](docs/TransactionPortfoliosApi.md#getupsertableportfoliocashflows) | **GET** /api/transactionportfolios/{scope}/{code}/upsertablecashflows | GetUpsertablePortfolioCashFlows: Get upsertable portfolio cash flows.
*TransactionPortfoliosApi* | [**getVirtualTransactionOverride**](docs/TransactionPortfoliosApi.md#getvirtualtransactionoverride) | **GET** /api/transactionportfolios/{scope}/{code}/overridevirtualtransactions | [EARLY ACCESS] GetVirtualTransactionOverride: [EARLY ACCESS] Get virtual transaction overrides and suppressions for an instrument event
*TransactionPortfoliosApi* | [**listCustodianAccounts**](docs/TransactionPortfoliosApi.md#listcustodianaccounts) | **GET** /api/transactionportfolios/{scope}/{code}/custodianaccounts | ListCustodianAccounts: List Custodian Accounts
*TransactionPortfoliosApi* | [**listHoldingsAdjustments**](docs/TransactionPortfoliosApi.md#listholdingsadjustments) | **GET** /api/transactionportfolios/{scope}/{code}/holdingsadjustments | ListHoldingsAdjustments: List holdings adjustments
*TransactionPortfoliosApi* | [**listSettlementInstructions**](docs/TransactionPortfoliosApi.md#listsettlementinstructions) | **GET** /api/transactionportfolios/{scope}/{code}/settlementinstructions | [EARLY ACCESS] ListSettlementInstructions: List Settlement Instructions.
*TransactionPortfoliosApi* | [**listVirtualTransactionOverrides**](docs/TransactionPortfoliosApi.md#listvirtualtransactionoverrides) | **GET** /api/transactionportfolios/{scope}/{code}/overridevirtualtransactions/$list | [EARLY ACCESS] ListVirtualTransactionOverrides: [EARLY ACCESS] List virtual transaction overrides and suppressions
*TransactionPortfoliosApi* | [**patchPortfolioDetails**](docs/TransactionPortfoliosApi.md#patchportfoliodetails) | **PATCH** /api/transactionportfolios/{scope}/{code}/details | PatchPortfolioDetails: Patch portfolio details
*TransactionPortfoliosApi* | [**previewTransaction**](docs/TransactionPortfoliosApi.md#previewtransaction) | **POST** /api/transactionportfolios/{scope}/{code}/previewTransaction | PreviewTransaction: Preview a transaction
*TransactionPortfoliosApi* | [**resolveInstrument**](docs/TransactionPortfoliosApi.md#resolveinstrument) | **POST** /api/transactionportfolios/{scope}/{code}/$resolve | ResolveInstrument: Resolve instrument
*TransactionPortfoliosApi* | [**setHoldings**](docs/TransactionPortfoliosApi.md#setholdings) | **PUT** /api/transactionportfolios/{scope}/{code}/holdings | SetHoldings: Set holdings
*TransactionPortfoliosApi* | [**upsertCustodianAccounts**](docs/TransactionPortfoliosApi.md#upsertcustodianaccounts) | **POST** /api/transactionportfolios/{scope}/{code}/custodianaccounts | UpsertCustodianAccounts: Upsert Custodian Accounts
*TransactionPortfoliosApi* | [**upsertCustodianAccountsProperties**](docs/TransactionPortfoliosApi.md#upsertcustodianaccountsproperties) | **POST** /api/transactionportfolios/{scope}/{code}/custodianaccounts/{custodianAccountScope}/{custodianAccountCode}/properties/$upsert | UpsertCustodianAccountsProperties: Upsert custodian accounts properties
*TransactionPortfoliosApi* | [**upsertPortfolioDetails**](docs/TransactionPortfoliosApi.md#upsertportfoliodetails) | **POST** /api/transactionportfolios/{scope}/{code}/details | UpsertPortfolioDetails: Upsert portfolio details
*TransactionPortfoliosApi* | [**upsertSettlementInstructions**](docs/TransactionPortfoliosApi.md#upsertsettlementinstructions) | **POST** /api/transactionportfolios/{scope}/{code}/settlementinstructions | [EARLY ACCESS] UpsertSettlementInstructions: Upsert Settlement Instructions.
*TransactionPortfoliosApi* | [**upsertTransactionProperties**](docs/TransactionPortfoliosApi.md#upserttransactionproperties) | **POST** /api/transactionportfolios/{scope}/{code}/transactions/{transactionId}/properties | UpsertTransactionProperties: Upsert transaction properties
*TransactionPortfoliosApi* | [**upsertTransactions**](docs/TransactionPortfoliosApi.md#upserttransactions) | **POST** /api/transactionportfolios/{scope}/{code}/transactions | UpsertTransactions: Upsert transactions
*TransactionPortfoliosApi* | [**upsertVirtualTransactionOverride**](docs/TransactionPortfoliosApi.md#upsertvirtualtransactionoverride) | **POST** /api/transactionportfolios/{scope}/{code}/overridevirtualtransactions | [EARLY ACCESS] UpsertVirtualTransactionOverride: [EARLY ACCESS] Upsert virtual transaction overrides and suppressions
*TransferAgencyApi* | [**calculateOrderDates**](docs/TransferAgencyApi.md#calculateorderdates) | **POST** /api/transferagency/orderdates | [EXPERIMENTAL] CalculateOrderDates: Calculate the key dates associated with transfer agency orders
*TransferAgencyApi* | [**cancelTransferAgencyTransactions**](docs/TransferAgencyApi.md#canceltransferagencytransactions) | **POST** /api/transferagency/transactions/cancel | [EXPERIMENTAL] CancelTransferAgencyTransactions: Cancel transfer agency transactions, un-pricing their orders
*TransferAgencyApi* | [**deleteTransferAgencyOrders**](docs/TransferAgencyApi.md#deletetransferagencyorders) | **POST** /api/transferagency/orders/$delete | [EXPERIMENTAL] DeleteTransferAgencyOrders: Delete transfer agency orders
*TransferAgencyApi* | [**estimateTransferAgencyOrders**](docs/TransferAgencyApi.md#estimatetransferagencyorders) | **POST** /api/transferagency/orders/$estimate | [EXPERIMENTAL] EstimateTransferAgencyOrders: Estimate the values of transfer agency orders
*TransferAgencyApi* | [**upsertTransferAgencyOrders**](docs/TransferAgencyApi.md#upserttransferagencyorders) | **POST** /api/transferagency/orders | [EXPERIMENTAL] UpsertTransferAgencyOrders: Upsert transfer agency orders
*TransferAgencyApi* | [**upsertTransferAgencyTransactionsFromOrders**](docs/TransferAgencyApi.md#upserttransferagencytransactionsfromorders) | **POST** /api/transferagency/transactions/$fromOrders | [EXPERIMENTAL] UpsertTransferAgencyTransactionsFromOrders: Upsert transfer agency transactions from transfer agency orders
*TransfersApi* | [**createTransfer**](docs/TransfersApi.md#createtransfer) | **POST** /api/transfers | [EXPERIMENTAL] CreateTransfer: Create a transfer.
*TransfersApi* | [**deleteTransfer**](docs/TransfersApi.md#deletetransfer) | **DELETE** /api/transfers/{scope}/{code} | [EXPERIMENTAL] DeleteTransfer: Delete a transfer.
*TransfersApi* | [**editTransfer**](docs/TransfersApi.md#edittransfer) | **POST** /api/transfers/$edit | [EXPERIMENTAL] EditTransfer: Edit a transfer.
*TransfersApi* | [**getTransfer**](docs/TransfersApi.md#gettransfer) | **POST** /api/transfers/$get | [EXPERIMENTAL] GetTransfer: Get a transfer
*TransfersApi* | [**listTransfers**](docs/TransfersApi.md#listtransfers) | **GET** /api/transfers | [EXPERIMENTAL] ListTransfers: List transfers
*TranslationApi* | [**translateInstrumentDefinitions**](docs/TranslationApi.md#translateinstrumentdefinitions) | **POST** /api/translation/instrumentdefinitions | [EXPERIMENTAL] TranslateInstrumentDefinitions: Translate instruments
*TranslationApi* | [**translateTradeTickets**](docs/TranslationApi.md#translatetradetickets) | **POST** /api/translation/tradetickets | [EXPERIMENTAL] TranslateTradeTickets: Translate trade ticket
*WithholdingTaxApi* | [**batchDeleteWithholdingTaxClaimDeadlines**](docs/WithholdingTaxApi.md#batchdeletewithholdingtaxclaimdeadlines) | **POST** /api/withholdingtax/claimdeadlines/{scope}/{code}/$batchDelete | [EARLY ACCESS] BatchDeleteWithholdingTaxClaimDeadlines: Batch delete Withholding Tax claim deadlines from a claim deadline dataset.
*WithholdingTaxApi* | [**batchDeleteWithholdingTaxDeMinimisCutOffs**](docs/WithholdingTaxApi.md#batchdeletewithholdingtaxdeminimiscutoffs) | **POST** /api/withholdingtax/deminimiscutoffs/{scope}/{code}/$batchDelete | [EARLY ACCESS] BatchDeleteWithholdingTaxDeMinimisCutOffs: Batch delete Withholding Tax de minimis cut-offs from a cut-off dataset.
*WithholdingTaxApi* | [**batchDeleteWithholdingTaxRates**](docs/WithholdingTaxApi.md#batchdeletewithholdingtaxrates) | **POST** /api/withholdingtax/rates/{scope}/{code}/$batchDelete | [EARLY ACCESS] BatchDeleteWithholdingTaxRates: Batch delete Withholding Tax rate rows from a rate dataset.
*WithholdingTaxApi* | [**batchUpsertWithholdingTaxClaimDeadlines**](docs/WithholdingTaxApi.md#batchupsertwithholdingtaxclaimdeadlines) | **POST** /api/withholdingtax/claimdeadlines/{scope}/{code}/$batchUpsert | [EARLY ACCESS] BatchUpsertWithholdingTaxClaimDeadlines: Batch upsert Withholding Tax claim deadlines.
*WithholdingTaxApi* | [**batchUpsertWithholdingTaxDeMinimisCutOffs**](docs/WithholdingTaxApi.md#batchupsertwithholdingtaxdeminimiscutoffs) | **POST** /api/withholdingtax/deminimiscutoffs/{scope}/{code}/$batchUpsert | [EARLY ACCESS] BatchUpsertWithholdingTaxDeMinimisCutOffs: Batch upsert Withholding Tax de minimis cut-offs.
*WithholdingTaxApi* | [**batchUpsertWithholdingTaxRates**](docs/WithholdingTaxApi.md#batchupsertwithholdingtaxrates) | **POST** /api/withholdingtax/rates/{scope}/{code}/$batchUpsert | [EARLY ACCESS] BatchUpsertWithholdingTaxRates: Batch upsert Withholding Tax rate rows, applying the write-time gates before any row lands.
*WithholdingTaxApi* | [**createWithholdingTaxClaimDeadlineDatasetDefinition**](docs/WithholdingTaxApi.md#createwithholdingtaxclaimdeadlinedatasetdefinition) | **POST** /api/withholdingtax/datasetdefinitions/claimdeadline | [EARLY ACCESS] CreateWithholdingTaxClaimDeadlineDatasetDefinition: Create a Withholding Tax claim deadline dataset definition.
*WithholdingTaxApi* | [**createWithholdingTaxDatasetDefinitions**](docs/WithholdingTaxApi.md#createwithholdingtaxdatasetdefinitions) | **POST** /api/withholdingtax/datasetdefinitions | [EARLY ACCESS] CreateWithholdingTaxDatasetDefinitions: Create the Withholding Tax dataset definitions.
*WithholdingTaxApi* | [**createWithholdingTaxDeMinimisCutOffDatasetDefinition**](docs/WithholdingTaxApi.md#createwithholdingtaxdeminimiscutoffdatasetdefinition) | **POST** /api/withholdingtax/datasetdefinitions/deminimiscutoff | [EARLY ACCESS] CreateWithholdingTaxDeMinimisCutOffDatasetDefinition: Create a Withholding Tax de minimis cut-off dataset definition.
*WithholdingTaxApi* | [**deleteWithholdingTaxConfiguration**](docs/WithholdingTaxApi.md#deletewithholdingtaxconfiguration) | **DELETE** /api/withholdingtax/configurations/{scope}/{code} | [EARLY ACCESS] DeleteWithholdingTaxConfiguration: Delete a Withholding Tax Configuration.
*WithholdingTaxApi* | [**deleteWithholdingTaxDatasetDefinition**](docs/WithholdingTaxApi.md#deletewithholdingtaxdatasetdefinition) | **DELETE** /api/withholdingtax/datasetdefinitions/{scope}/{code} | [EARLY ACCESS] DeleteWithholdingTaxDatasetDefinition: Delete a Withholding Tax dataset definition.
*WithholdingTaxApi* | [**getWithholdingTaxConfiguration**](docs/WithholdingTaxApi.md#getwithholdingtaxconfiguration) | **GET** /api/withholdingtax/configurations/{scope}/{code} | [EARLY ACCESS] GetWithholdingTaxConfiguration: Get a Withholding Tax Configuration.
*WithholdingTaxApi* | [**getWithholdingTaxDatasetDefinition**](docs/WithholdingTaxApi.md#getwithholdingtaxdatasetdefinition) | **GET** /api/withholdingtax/datasetdefinitions/{scope}/{code} | [EARLY ACCESS] GetWithholdingTaxDatasetDefinition: Get a Withholding Tax dataset definition.
*WithholdingTaxApi* | [**listWithholdingTaxConfigurations**](docs/WithholdingTaxApi.md#listwithholdingtaxconfigurations) | **GET** /api/withholdingtax/configurations | [EARLY ACCESS] ListWithholdingTaxConfigurations: List Withholding Tax Configurations.
*WithholdingTaxApi* | [**listWithholdingTaxDatasetDefinitions**](docs/WithholdingTaxApi.md#listwithholdingtaxdatasetdefinitions) | **GET** /api/withholdingtax/datasetdefinitions | [EARLY ACCESS] ListWithholdingTaxDatasetDefinitions: List Withholding Tax dataset definitions.
*WithholdingTaxApi* | [**patchWithholdingTaxDatasetDefinition**](docs/WithholdingTaxApi.md#patchwithholdingtaxdatasetdefinition) | **PATCH** /api/withholdingtax/datasetdefinitions/{scope}/{code} | [EARLY ACCESS] PatchWithholdingTaxDatasetDefinition: Patch a Withholding Tax dataset definition.
*WithholdingTaxApi* | [**queryWithholdingTaxClaimCorrections**](docs/WithholdingTaxApi.md#querywithholdingtaxclaimcorrections) | **POST** /api/withholdingtax/claims/corrections/$query | [EARLY ACCESS] QueryWithholdingTaxClaimCorrections: Query the corrections of the instructions of a Withholding Tax reclaim claim.
*WithholdingTaxApi* | [**queryWithholdingTaxClaims**](docs/WithholdingTaxApi.md#querywithholdingtaxclaims) | **POST** /api/withholdingtax/claims/$query | [EARLY ACCESS] QueryWithholdingTaxClaims: Query the Withholding Tax reclaim claims of portfolios.
*WithholdingTaxApi* | [**resolveWithholdingTax**](docs/WithholdingTaxApi.md#resolvewithholdingtax) | **POST** /api/withholdingtax/$resolve | [EARLY ACCESS] ResolveWithholdingTax: Resolve the Withholding Tax rate that booking would apply.
*WithholdingTaxApi* | [**upsertWithholdingTaxConfiguration**](docs/WithholdingTaxApi.md#upsertwithholdingtaxconfiguration) | **POST** /api/withholdingtax/configurations/{scope}/{code} | [EARLY ACCESS] UpsertWithholdingTaxConfiguration: Upsert a Withholding Tax Configuration.
*WorkspaceApi* | [**createItem**](docs/WorkspaceApi.md#createitem) | **POST** /api/workspaces/{visibility}/{workspaceName}/items | CreateItem: Create a new item in a workspace.
*WorkspaceApi* | [**createWorkspace**](docs/WorkspaceApi.md#createworkspace) | **POST** /api/workspaces/{visibility} | CreateWorkspace: Create a new workspace.
*WorkspaceApi* | [**deleteItem**](docs/WorkspaceApi.md#deleteitem) | **DELETE** /api/workspaces/{visibility}/{workspaceName}/items/{groupName}/{itemName} | DeleteItem: Delete an item from a workspace.
*WorkspaceApi* | [**deleteWorkspace**](docs/WorkspaceApi.md#deleteworkspace) | **DELETE** /api/workspaces/{visibility}/{workspaceName} | DeleteWorkspace: Delete a workspace.
*WorkspaceApi* | [**getItem**](docs/WorkspaceApi.md#getitem) | **GET** /api/workspaces/{visibility}/{workspaceName}/items/{groupName}/{itemName} | GetItem: Get a single workspace item.
*WorkspaceApi* | [**getWorkspace**](docs/WorkspaceApi.md#getworkspace) | **GET** /api/workspaces/{visibility}/{workspaceName} | GetWorkspace: Get a workspace.
*WorkspaceApi* | [**listItems**](docs/WorkspaceApi.md#listitems) | **GET** /api/workspaces/{visibility}/{workspaceName}/items | ListItems: List the items in a workspace.
*WorkspaceApi* | [**listWorkspaces**](docs/WorkspaceApi.md#listworkspaces) | **GET** /api/workspaces/{visibility} | ListWorkspaces: List workspaces.
*WorkspaceApi* | [**searchItems**](docs/WorkspaceApi.md#searchitems) | **GET** /api/workspaces/{visibility}/items | SearchItems: List items across all workspaces.
*WorkspaceApi* | [**updateItem**](docs/WorkspaceApi.md#updateitem) | **PUT** /api/workspaces/{visibility}/{workspaceName}/items/{groupName}/{itemName} | UpdateItem: Update an item in a workspace.
*WorkspaceApi* | [**updateWorkspace**](docs/WorkspaceApi.md#updateworkspace) | **PUT** /api/workspaces/{visibility}/{workspaceName} | UpdateWorkspace: Update a workspace.


<a id="documentation-for-models"></a>
## Documentation for Models

 - [A2BBreakdown](docs/A2BBreakdown.md)
 - [A2BCategory](docs/A2BCategory.md)
 - [A2BCorrectionCause](docs/A2BCorrectionCause.md)
 - [A2BDataRecord](docs/A2BDataRecord.md)
 - [A2BMovementRecord](docs/A2BMovementRecord.md)
 - [Abor](docs/Abor.md)
 - [AborConfiguration](docs/AborConfiguration.md)
 - [AborConfigurationProperties](docs/AborConfigurationProperties.md)
 - [AborConfigurationRequest](docs/AborConfigurationRequest.md)
 - [AborProperties](docs/AborProperties.md)
 - [AborRequest](docs/AborRequest.md)
 - [AbstainElection](docs/AbstainElection.md)
 - [AcceptEstimateValuationPointResponse](docs/AcceptEstimateValuationPointResponse.md)
 - [AcceptMarginCallRequest](docs/AcceptMarginCallRequest.md)
 - [AccessControlledAction](docs/AccessControlledAction.md)
 - [AccessControlledResource](docs/AccessControlledResource.md)
 - [AccessMetadataOperation](docs/AccessMetadataOperation.md)
 - [AccessMetadataValue](docs/AccessMetadataValue.md)
 - [Account](docs/Account.md)
 - [AccountHolder](docs/AccountHolder.md)
 - [AccountHolderIdentifier](docs/AccountHolderIdentifier.md)
 - [AccountProperties](docs/AccountProperties.md)
 - [AccountedComplexMarketData](docs/AccountedComplexMarketData.md)
 - [AccountedQuote](docs/AccountedQuote.md)
 - [AccountedTransaction](docs/AccountedTransaction.md)
 - [AccountingMethod](docs/AccountingMethod.md)
 - [AccountsUpsertResponse](docs/AccountsUpsertResponse.md)
 - [AccruedFeeLine](docs/AccruedFeeLine.md)
 - [AccumulationEvent](docs/AccumulationEvent.md)
 - [ActionId](docs/ActionId.md)
 - [AddBusinessDaysToDateRequest](docs/AddBusinessDaysToDateRequest.md)
 - [AddBusinessDaysToDateResponse](docs/AddBusinessDaysToDateResponse.md)
 - [AdditionalPayment](docs/AdditionalPayment.md)
 - [AdditionalRecipeFailure](docs/AdditionalRecipeFailure.md)
 - [AdditionalRecipeReference](docs/AdditionalRecipeReference.md)
 - [AdditionalRecipeResultOfListAggregationBlock](docs/AdditionalRecipeResultOfListAggregationBlock.md)
 - [AddressDefinition](docs/AddressDefinition.md)
 - [AddressKeyAlias](docs/AddressKeyAlias.md)
 - [AddressKeyComplianceParameter](docs/AddressKeyComplianceParameter.md)
 - [AddressKeyDefinition](docs/AddressKeyDefinition.md)
 - [AddressKeyFilter](docs/AddressKeyFilter.md)
 - [AddressKeyList](docs/AddressKeyList.md)
 - [AddressKeyListComplianceParameter](docs/AddressKeyListComplianceParameter.md)
 - [AddressKeyOptionDefinition](docs/AddressKeyOptionDefinition.md)
 - [AdjustGlobalCommitmentEvent](docs/AdjustGlobalCommitmentEvent.md)
 - [AdjustHolding](docs/AdjustHolding.md)
 - [AdjustHoldingForDateRequest](docs/AdjustHoldingForDateRequest.md)
 - [AdjustHoldingRequest](docs/AdjustHoldingRequest.md)
 - [AdjustmentDefinitionRequest](docs/AdjustmentDefinitionRequest.md)
 - [AdjustmentDefinitionResponse](docs/AdjustmentDefinitionResponse.md)
 - [AdjustmentEntryResponse](docs/AdjustmentEntryResponse.md)
 - [AggregateMatchingRule](docs/AggregateMatchingRule.md)
 - [AggregateNumericTolerance](docs/AggregateNumericTolerance.md)
 - [AggregateRuleValues](docs/AggregateRuleValues.md)
 - [AggregateSpec](docs/AggregateSpec.md)
 - [AggregatedReturn](docs/AggregatedReturn.md)
 - [AggregatedReturnsDispersionRequest](docs/AggregatedReturnsDispersionRequest.md)
 - [AggregatedReturnsEntityId](docs/AggregatedReturnsEntityId.md)
 - [AggregatedReturnsEntityRequest](docs/AggregatedReturnsEntityRequest.md)
 - [AggregatedReturnsRequest](docs/AggregatedReturnsRequest.md)
 - [AggregatedReturnsResponse](docs/AggregatedReturnsResponse.md)
 - [AggregatedTransactionsRequest](docs/AggregatedTransactionsRequest.md)
 - [AggregationContext](docs/AggregationContext.md)
 - [AggregationMeasureFailureDetail](docs/AggregationMeasureFailureDetail.md)
 - [AggregationOp](docs/AggregationOp.md)
 - [AggregationOptions](docs/AggregationOptions.md)
 - [AggregationQuery](docs/AggregationQuery.md)
 - [AggregationType](docs/AggregationType.md)
 - [Alias](docs/Alias.md)
 - [Allocation](docs/Allocation.md)
 - [AllocationBasisRule](docs/AllocationBasisRule.md)
 - [AllocationEvent](docs/AllocationEvent.md)
 - [AllocationEventBasisDiagnostics](docs/AllocationEventBasisDiagnostics.md)
 - [AllocationEventBasisWarning](docs/AllocationEventBasisWarning.md)
 - [AllocationEventBatchReceiptRequest](docs/AllocationEventBatchReceiptRequest.md)
 - [AllocationEventBookRequest](docs/AllocationEventBookRequest.md)
 - [AllocationEventBookingError](docs/AllocationEventBookingError.md)
 - [AllocationEventBookingWarning](docs/AllocationEventBookingWarning.md)
 - [AllocationEventComponent](docs/AllocationEventComponent.md)
 - [AllocationEventDealFunding](docs/AllocationEventDealFunding.md)
 - [AllocationEventDealReset](docs/AllocationEventDealReset.md)
 - [AllocationEventDefaulter](docs/AllocationEventDefaulter.md)
 - [AllocationEventDefaulterRequest](docs/AllocationEventDefaulterRequest.md)
 - [AllocationEventEqualisation](docs/AllocationEventEqualisation.md)
 - [AllocationEventEqualisationFeeCatchUp](docs/AllocationEventEqualisationFeeCatchUp.md)
 - [AllocationEventEqualisationMark](docs/AllocationEventEqualisationMark.md)
 - [AllocationEventNotice](docs/AllocationEventNotice.md)
 - [AllocationEventNoticeCumulative](docs/AllocationEventNoticeCumulative.md)
 - [AllocationEventNoticeEvent](docs/AllocationEventNoticeEvent.md)
 - [AllocationEventNoticeLine](docs/AllocationEventNoticeLine.md)
 - [AllocationEventNoticePartner](docs/AllocationEventNoticePartner.md)
 - [AllocationEventNoticePartnerLine](docs/AllocationEventNoticePartnerLine.md)
 - [AllocationEventNoticeTransfer](docs/AllocationEventNoticeTransfer.md)
 - [AllocationEventNoticeUnfundedReconciliation](docs/AllocationEventNoticeUnfundedReconciliation.md)
 - [AllocationEventNoticeWire](docs/AllocationEventNoticeWire.md)
 - [AllocationEventReallocateRequest](docs/AllocationEventReallocateRequest.md)
 - [AllocationEventReceipt](docs/AllocationEventReceipt.md)
 - [AllocationEventReceiptRequest](docs/AllocationEventReceiptRequest.md)
 - [AllocationEventRefund](docs/AllocationEventRefund.md)
 - [AllocationEventRefundPayment](docs/AllocationEventRefundPayment.md)
 - [AllocationEventRefundPaymentRequest](docs/AllocationEventRefundPaymentRequest.md)
 - [AllocationEventRequest](docs/AllocationEventRequest.md)
 - [AllocationEventReversal](docs/AllocationEventReversal.md)
 - [AllocationEventReverseRequest](docs/AllocationEventReverseRequest.md)
 - [AllocationEventRoundingResidual](docs/AllocationEventRoundingResidual.md)
 - [AllocationEventTransfer](docs/AllocationEventTransfer.md)
 - [AllocationEventTransferConsideration](docs/AllocationEventTransferConsideration.md)
 - [AllocationEventTransferee](docs/AllocationEventTransferee.md)
 - [AllocationEventUnbookRequest](docs/AllocationEventUnbookRequest.md)
 - [AllocationEventUseOfProceeds](docs/AllocationEventUseOfProceeds.md)
 - [AllocationGroup](docs/AllocationGroup.md)
 - [AllocationGroupClass](docs/AllocationGroupClass.md)
 - [AllocationGroupClassDefinition](docs/AllocationGroupClassDefinition.md)
 - [AllocationGroupDefinition](docs/AllocationGroupDefinition.md)
 - [AllocationMap](docs/AllocationMap.md)
 - [AllocationMapAllocation](docs/AllocationMapAllocation.md)
 - [AllocationMapBasis](docs/AllocationMapBasis.md)
 - [AllocationMapBasisValue](docs/AllocationMapBasisValue.md)
 - [AllocationMapEventBasis](docs/AllocationMapEventBasis.md)
 - [AllocationMapException](docs/AllocationMapException.md)
 - [AllocationMapFixedFactor](docs/AllocationMapFixedFactor.md)
 - [AllocationMapIlpaTransactionType](docs/AllocationMapIlpaTransactionType.md)
 - [AllocationMapParticipants](docs/AllocationMapParticipants.md)
 - [AllocationMapRequest](docs/AllocationMapRequest.md)
 - [AllocationMapResolution](docs/AllocationMapResolution.md)
 - [AllocationMapResolveRequest](docs/AllocationMapResolveRequest.md)
 - [AllocationPaymentHold](docs/AllocationPaymentHold.md)
 - [AllocationPaymentHoldRequest](docs/AllocationPaymentHoldRequest.md)
 - [AllocationPostingCounts](docs/AllocationPostingCounts.md)
 - [AllocationPostingFundLine](docs/AllocationPostingFundLine.md)
 - [AllocationPostingLpLine](docs/AllocationPostingLpLine.md)
 - [AllocationPostingPlan](docs/AllocationPostingPlan.md)
 - [AllocationPostingRollUp](docs/AllocationPostingRollUp.md)
 - [AllocationReceivable](docs/AllocationReceivable.md)
 - [AllocationReceivablesAgeing](docs/AllocationReceivablesAgeing.md)
 - [AllocationRegisterReceivable](docs/AllocationRegisterReceivable.md)
 - [AllocationRequest](docs/AllocationRequest.md)
 - [AllocationRule](docs/AllocationRule.md)
 - [AllocationRuleEffective](docs/AllocationRuleEffective.md)
 - [AllocationServiceRunAllocation](docs/AllocationServiceRunAllocation.md)
 - [AllocationServiceRunResponse](docs/AllocationServiceRunResponse.md)
 - [AllocationServiceRunWarning](docs/AllocationServiceRunWarning.md)
 - [AllocationSetRequest](docs/AllocationSetRequest.md)
 - [AmendCommitmentEvent](docs/AmendCommitmentEvent.md)
 - [AmortisationComponents](docs/AmortisationComponents.md)
 - [AmortisationEvent](docs/AmortisationEvent.md)
 - [AmortisationHorizon](docs/AmortisationHorizon.md)
 - [AmortisationRecognition](docs/AmortisationRecognition.md)
 - [AmortisationRecognitionSchedule](docs/AmortisationRecognitionSchedule.md)
 - [AmortisationRule](docs/AmortisationRule.md)
 - [AmortisationRuleSet](docs/AmortisationRuleSet.md)
 - [AmortisationTakeOnTrueUp](docs/AmortisationTakeOnTrueUp.md)
 - [Amount](docs/Amount.md)
 - [AnnulQuotesResponse](docs/AnnulQuotesResponse.md)
 - [AnnulSingleStructuredDataResponse](docs/AnnulSingleStructuredDataResponse.md)
 - [AnnulStructuredDataResponse](docs/AnnulStructuredDataResponse.md)
 - [ApiEndpoint](docs/ApiEndpoint.md)
 - [AppendComplexMarketDataRequest](docs/AppendComplexMarketDataRequest.md)
 - [AppendFxForwardCurveByQuoteReference](docs/AppendFxForwardCurveByQuoteReference.md)
 - [AppendFxForwardCurveData](docs/AppendFxForwardCurveData.md)
 - [AppendFxForwardPipsCurveData](docs/AppendFxForwardPipsCurveData.md)
 - [AppendFxForwardTenorCurveData](docs/AppendFxForwardTenorCurveData.md)
 - [AppendFxForwardTenorPipsCurveData](docs/AppendFxForwardTenorPipsCurveData.md)
 - [AppendMarketData](docs/AppendMarketData.md)
 - [AppendMarketDataType](docs/AppendMarketDataType.md)
 - [ApplicableEntity](docs/ApplicableEntity.md)
 - [ApplicableEntityTypes](docs/ApplicableEntityTypes.md)
 - [ApplicableHoldingEntitlement](docs/ApplicableHoldingEntitlement.md)
 - [ApplicableInstrumentEvent](docs/ApplicableInstrumentEvent.md)
 - [AppliedScenarioShift](docs/AppliedScenarioShift.md)
 - [ApportionmentBreakdown](docs/ApportionmentBreakdown.md)
 - [ApportionmentInput](docs/ApportionmentInput.md)
 - [ApportionmentMemberFactor](docs/ApportionmentMemberFactor.md)
 - [ApportionmentMethodProperty](docs/ApportionmentMethodProperty.md)
 - [AssetClass](docs/AssetClass.md)
 - [AssetLeg](docs/AssetLeg.md)
 - [BankruptcyEvent](docs/BankruptcyEvent.md)
 - [Barrier](docs/Barrier.md)
 - [Basket](docs/Basket.md)
 - [BasketIdentifier](docs/BasketIdentifier.md)
 - [BatchAcceptMarginCallsRequest](docs/BatchAcceptMarginCallsRequest.md)
 - [BatchAcceptMarginCallsResponse](docs/BatchAcceptMarginCallsResponse.md)
 - [BatchAdjustHoldingsResponse](docs/BatchAdjustHoldingsResponse.md)
 - [BatchAmendCustomDataModelMembershipResponse](docs/BatchAmendCustomDataModelMembershipResponse.md)
 - [BatchAmendTransactionSettlementInstructionResponse](docs/BatchAmendTransactionSettlementInstructionResponse.md)
 - [BatchCreateClosedPeriodsRequest](docs/BatchCreateClosedPeriodsRequest.md)
 - [BatchDeleteRelationalDataResponse](docs/BatchDeleteRelationalDataResponse.md)
 - [BatchManageCommentRequest](docs/BatchManageCommentRequest.md)
 - [BatchManageCommentResponse](docs/BatchManageCommentResponse.md)
 - [BatchReviewAdoptedRecResult](docs/BatchReviewAdoptedRecResult.md)
 - [BatchReviewRecResultItemResult](docs/BatchReviewRecResultItemResult.md)
 - [BatchReviewRecResultRequest](docs/BatchReviewRecResultRequest.md)
 - [BatchReviewRecResultResponse](docs/BatchReviewRecResultResponse.md)
 - [BatchUpdateUserReviewForComparisonResultRequest](docs/BatchUpdateUserReviewForComparisonResultRequest.md)
 - [BatchUpdateUserReviewForComparisonResultResponse](docs/BatchUpdateUserReviewForComparisonResultResponse.md)
 - [BatchUpsertDatesForCalendarResponse](docs/BatchUpsertDatesForCalendarResponse.md)
 - [BatchUpsertInstrumentPropertiesResponse](docs/BatchUpsertInstrumentPropertiesResponse.md)
 - [BatchUpsertPortfolioAccessMetadataRequest](docs/BatchUpsertPortfolioAccessMetadataRequest.md)
 - [BatchUpsertPortfolioAccessMetadataResponse](docs/BatchUpsertPortfolioAccessMetadataResponse.md)
 - [BatchUpsertPortfolioAccessMetadataResponseItem](docs/BatchUpsertPortfolioAccessMetadataResponseItem.md)
 - [BatchUpsertPortfolioTransactionsResponse](docs/BatchUpsertPortfolioTransactionsResponse.md)
 - [BatchUpsertPropertyDefinitionPropertiesResponse](docs/BatchUpsertPropertyDefinitionPropertiesResponse.md)
 - [BatchUpsertRelationalDatasetsResponse](docs/BatchUpsertRelationalDatasetsResponse.md)
 - [BatchUpsertTransactionSettlementInstructionResponse](docs/BatchUpsertTransactionSettlementInstructionResponse.md)
 - [BatchUpsertWithholdingTaxClaimDeadlinesResponse](docs/BatchUpsertWithholdingTaxClaimDeadlinesResponse.md)
 - [BatchUpsertWithholdingTaxDeMinimisCutOffsResponse](docs/BatchUpsertWithholdingTaxDeMinimisCutOffsResponse.md)
 - [BatchUpsertWithholdingTaxRatesResponse](docs/BatchUpsertWithholdingTaxRatesResponse.md)
 - [Block](docs/Block.md)
 - [BlockAndOrderIdRequest](docs/BlockAndOrderIdRequest.md)
 - [BlockAndOrders](docs/BlockAndOrders.md)
 - [BlockAndOrdersCreateRequest](docs/BlockAndOrdersCreateRequest.md)
 - [BlockAndOrdersRequest](docs/BlockAndOrdersRequest.md)
 - [BlockRequest](docs/BlockRequest.md)
 - [BlockSetRequest](docs/BlockSetRequest.md)
 - [BlockedOrderRequest](docs/BlockedOrderRequest.md)
 - [Bond](docs/Bond.md)
 - [BondConversionEntry](docs/BondConversionEntry.md)
 - [BondConversionSchedule](docs/BondConversionSchedule.md)
 - [BondCouponEvent](docs/BondCouponEvent.md)
 - [BondCurveConstituent](docs/BondCurveConstituent.md)
 - [BondCurveData](docs/BondCurveData.md)
 - [BondCurveOptions](docs/BondCurveOptions.md)
 - [BondDefaultEvent](docs/BondDefaultEvent.md)
 - [BondDefaultSuppressionDetails](docs/BondDefaultSuppressionDetails.md)
 - [BondForward](docs/BondForward.md)
 - [BondForwardCashSettlementEvent](docs/BondForwardCashSettlementEvent.md)
 - [BondForwardModelOptions](docs/BondForwardModelOptions.md)
 - [BondForwardTerminationEvent](docs/BondForwardTerminationEvent.md)
 - [BondLookupModelOptions](docs/BondLookupModelOptions.md)
 - [BondOption](docs/BondOption.md)
 - [BondOptionTerminationEvent](docs/BondOptionTerminationEvent.md)
 - [BondPrincipalEvent](docs/BondPrincipalEvent.md)
 - [BonusIssueEvent](docs/BonusIssueEvent.md)
 - [BookTransactionsRequest](docs/BookTransactionsRequest.md)
 - [BookTransactionsResponse](docs/BookTransactionsResponse.md)
 - [BookmarkEntity](docs/BookmarkEntity.md)
 - [BoolComplianceParameter](docs/BoolComplianceParameter.md)
 - [BoolListComplianceParameter](docs/BoolListComplianceParameter.md)
 - [BranchStep](docs/BranchStep.md)
 - [BranchStepRequest](docs/BranchStepRequest.md)
 - [BreakCodeSource](docs/BreakCodeSource.md)
 - [Bucket](docs/Bucket.md)
 - [BucketAmounts](docs/BucketAmounts.md)
 - [BucketBorderConfiguration](docs/BucketBorderConfiguration.md)
 - [BucketCashFlowBucket](docs/BucketCashFlowBucket.md)
 - [BucketCashFlowDrillDownResponse](docs/BucketCashFlowDrillDownResponse.md)
 - [BucketCurrencySubtotal](docs/BucketCurrencySubtotal.md)
 - [BucketDefinition](docs/BucketDefinition.md)
 - [BucketMembership](docs/BucketMembership.md)
 - [BucketSeedValue](docs/BucketSeedValue.md)
 - [BucketSeedValueRequest](docs/BucketSeedValueRequest.md)
 - [BucketSetClassSeed](docs/BucketSetClassSeed.md)
 - [BucketSetClassSeedRequest](docs/BucketSetClassSeedRequest.md)
 - [BucketSetDefinition](docs/BucketSetDefinition.md)
 - [BucketSetNode](docs/BucketSetNode.md)
 - [BucketSetResult](docs/BucketSetResult.md)
 - [BucketSetResultBucket](docs/BucketSetResultBucket.md)
 - [BucketSetSeed](docs/BucketSetSeed.md)
 - [BucketSetSeedRequest](docs/BucketSetSeedRequest.md)
 - [BucketSetShareClassDetails](docs/BucketSetShareClassDetails.md)
 - [BucketedCashFlowRequest](docs/BucketedCashFlowRequest.md)
 - [BucketedCashFlowResponse](docs/BucketedCashFlowResponse.md)
 - [BucketingSchedule](docs/BucketingSchedule.md)
 - [BuildComplexMarketDataRequest](docs/BuildComplexMarketDataRequest.md)
 - [BuildComplexMarketDataResponse](docs/BuildComplexMarketDataResponse.md)
 - [BuildTransactionsForPortfoliosRequest](docs/BuildTransactionsForPortfoliosRequest.md)
 - [BuiltCurveBondFit](docs/BuiltCurveBondFit.md)
 - [BuiltCurveFitDiagnostics](docs/BuiltCurveFitDiagnostics.md)
 - [BuiltCurveInputDiagnostic](docs/BuiltCurveInputDiagnostic.md)
 - [BuiltCurvePoint](docs/BuiltCurvePoint.md)
 - [BuiltCurveReadOptions](docs/BuiltCurveReadOptions.md)
 - [CalculateOrderDatesRequest](docs/CalculateOrderDatesRequest.md)
 - [CalculateOrderDatesResponse](docs/CalculateOrderDatesResponse.md)
 - [CalculationInfo](docs/CalculationInfo.md)
 - [Calendar](docs/Calendar.md)
 - [CalendarDate](docs/CalendarDate.md)
 - [CalendarDependency](docs/CalendarDependency.md)
 - [CallOnIntermediateSecuritiesEvent](docs/CallOnIntermediateSecuritiesEvent.md)
 - [CancelOrderAndMoveRemainingResult](docs/CancelOrderAndMoveRemainingResult.md)
 - [CancelOrdersAndMoveRemainingRequest](docs/CancelOrdersAndMoveRemainingRequest.md)
 - [CancelOrdersAndMoveRemainingResponse](docs/CancelOrdersAndMoveRemainingResponse.md)
 - [CancelOrdersResponse](docs/CancelOrdersResponse.md)
 - [CancelPlacementsResponse](docs/CancelPlacementsResponse.md)
 - [CancelSchedule](docs/CancelSchedule.md)
 - [CancelSingleHoldingAdjustmentRequest](docs/CancelSingleHoldingAdjustmentRequest.md)
 - [CancelSwapEvent](docs/CancelSwapEvent.md)
 - [CancelTransferAgencyTransactionRequest](docs/CancelTransferAgencyTransactionRequest.md)
 - [CancelTransferAgencyTransactionsResponse](docs/CancelTransferAgencyTransactionsResponse.md)
 - [CancelledOrderResult](docs/CancelledOrderResult.md)
 - [CancelledPlacementResult](docs/CancelledPlacementResult.md)
 - [CapFloor](docs/CapFloor.md)
 - [CapabilityOverride](docs/CapabilityOverride.md)
 - [CapitalCallEvent](docs/CapitalCallEvent.md)
 - [CapitalCallReceiptEvent](docs/CapitalCallReceiptEvent.md)
 - [CapitalDistributionEvent](docs/CapitalDistributionEvent.md)
 - [CapitalGainsDistributionEvent](docs/CapitalGainsDistributionEvent.md)
 - [CapitalInterest](docs/CapitalInterest.md)
 - [CapitalInterestTransferEvent](docs/CapitalInterestTransferEvent.md)
 - [CapitalisationEvent](docs/CapitalisationEvent.md)
 - [CapletFloorletCashFlowEvent](docs/CapletFloorletCashFlowEvent.md)
 - [CarryAccrualAmount](docs/CarryAccrualAmount.md)
 - [CarryAccrualLine](docs/CarryAccrualLine.md)
 - [CarryAccrualRequest](docs/CarryAccrualRequest.md)
 - [CarryAccrualResult](docs/CarryAccrualResult.md)
 - [CarryParameters](docs/CarryParameters.md)
 - [CarryTierAmount](docs/CarryTierAmount.md)
 - [Cash](docs/Cash.md)
 - [CashAndSecurityOfferElection](docs/CashAndSecurityOfferElection.md)
 - [CashDependency](docs/CashDependency.md)
 - [CashDistributionFromNonEligibleSecuritiesSalesEvent](docs/CashDistributionFromNonEligibleSecuritiesSalesEvent.md)
 - [CashDividendEvent](docs/CashDividendEvent.md)
 - [CashDividendInstalment](docs/CashDividendInstalment.md)
 - [CashElection](docs/CashElection.md)
 - [CashFlowDetail](docs/CashFlowDetail.md)
 - [CashFlowEvent](docs/CashFlowEvent.md)
 - [CashFlowHaircutRule](docs/CashFlowHaircutRule.md)
 - [CashFlowHaircutTermPoint](docs/CashFlowHaircutTermPoint.md)
 - [CashFlowLineage](docs/CashFlowLineage.md)
 - [CashFlowValue](docs/CashFlowValue.md)
 - [CashFlowValueSet](docs/CashFlowValueSet.md)
 - [CashInterest](docs/CashInterest.md)
 - [CashLadderRecord](docs/CashLadderRecord.md)
 - [CashOfferConstituent](docs/CashOfferConstituent.md)
 - [CashOfferElection](docs/CashOfferElection.md)
 - [CashOnAccountEvent](docs/CashOnAccountEvent.md)
 - [CashPerpetual](docs/CashPerpetual.md)
 - [CategorySettlementStatus](docs/CategorySettlementStatus.md)
 - [CdsCreditEvent](docs/CdsCreditEvent.md)
 - [CdsFlowConventions](docs/CdsFlowConventions.md)
 - [CdsIndex](docs/CdsIndex.md)
 - [CdsModelOptions](docs/CdsModelOptions.md)
 - [CdsOption](docs/CdsOption.md)
 - [CdsProtectionDetailSpecification](docs/CdsProtectionDetailSpecification.md)
 - [CdxCreditEvent](docs/CdxCreditEvent.md)
 - [Change](docs/Change.md)
 - [ChangeCompositePortfolioMembershipRequest](docs/ChangeCompositePortfolioMembershipRequest.md)
 - [ChangeEvent](docs/ChangeEvent.md)
 - [ChangeHistory](docs/ChangeHistory.md)
 - [ChangeHistoryAction](docs/ChangeHistoryAction.md)
 - [ChangeInterval](docs/ChangeInterval.md)
 - [ChangeIntervalWithOrderManagementDetail](docs/ChangeIntervalWithOrderManagementDetail.md)
 - [ChangeItem](docs/ChangeItem.md)
 - [ChargeableGainsTakeOn](docs/ChargeableGainsTakeOn.md)
 - [ChargeableGainsTakeOnAddition](docs/ChargeableGainsTakeOnAddition.md)
 - [ChartOfAccounts](docs/ChartOfAccounts.md)
 - [ChartOfAccountsProperties](docs/ChartOfAccountsProperties.md)
 - [ChartOfAccountsRequest](docs/ChartOfAccountsRequest.md)
 - [CheckDefinition](docs/CheckDefinition.md)
 - [CheckDefinitionDatasetSchema](docs/CheckDefinitionDatasetSchema.md)
 - [CheckDefinitionRule](docs/CheckDefinitionRule.md)
 - [CheckDefinitionRuleSet](docs/CheckDefinitionRuleSet.md)
 - [CheckStep](docs/CheckStep.md)
 - [CheckStepRequest](docs/CheckStepRequest.md)
 - [ClassActionEvent](docs/ClassActionEvent.md)
 - [CleardownModuleDetails](docs/CleardownModuleDetails.md)
 - [CleardownModuleRequest](docs/CleardownModuleRequest.md)
 - [CleardownModuleResponse](docs/CleardownModuleResponse.md)
 - [CleardownModuleRule](docs/CleardownModuleRule.md)
 - [CleardownModuleRulesUpdatedResponse](docs/CleardownModuleRulesUpdatedResponse.md)
 - [Client](docs/Client.md)
 - [CloseComplianceBreachesV3Request](docs/CloseComplianceBreachesV3Request.md)
 - [CloseComplianceBreachesV3Response](docs/CloseComplianceBreachesV3Response.md)
 - [CloseEvent](docs/CloseEvent.md)
 - [ClosePeriodDiaryEntryRequest](docs/ClosePeriodDiaryEntryRequest.md)
 - [ClosedPeriod](docs/ClosedPeriod.md)
 - [ClosedPeriodCutOffs](docs/ClosedPeriodCutOffs.md)
 - [ClosedPeriodVersion](docs/ClosedPeriodVersion.md)
 - [Collateral](docs/Collateral.md)
 - [CollateralAgreement](docs/CollateralAgreement.md)
 - [CollateralAgreementApplicability](docs/CollateralAgreementApplicability.md)
 - [CollateralAgreementRequest](docs/CollateralAgreementRequest.md)
 - [CollateralAllocation](docs/CollateralAllocation.md)
 - [CollateralAllocationCandidate](docs/CollateralAllocationCandidate.md)
 - [CollateralAllocationLine](docs/CollateralAllocationLine.md)
 - [CollateralAllocationOverride](docs/CollateralAllocationOverride.md)
 - [CollateralFundingTerms](docs/CollateralFundingTerms.md)
 - [CollateralInstrument](docs/CollateralInstrument.md)
 - [CollateralOptimisationTerms](docs/CollateralOptimisationTerms.md)
 - [CollateralSubstitution](docs/CollateralSubstitution.md)
 - [CollateralSubstitutionConstituent](docs/CollateralSubstitutionConstituent.md)
 - [CommodityCalendarSchedule](docs/CommodityCalendarSchedule.md)
 - [CommodityCalendarSwap](docs/CommodityCalendarSwap.md)
 - [CommodityCalendarSwapCashFlowEvent](docs/CommodityCalendarSwapCashFlowEvent.md)
 - [CommodityForward](docs/CommodityForward.md)
 - [CommodityForwardCashSettlementEvent](docs/CommodityForwardCashSettlementEvent.md)
 - [CommodityForwardPhysicalSettlementEvent](docs/CommodityForwardPhysicalSettlementEvent.md)
 - [ComparisonAttributeValuePair](docs/ComparisonAttributeValuePair.md)
 - [CompletePortfolio](docs/CompletePortfolio.md)
 - [CompleteRelation](docs/CompleteRelation.md)
 - [CompleteRelationship](docs/CompleteRelationship.md)
 - [ComplexBond](docs/ComplexBond.md)
 - [ComplexMarketData](docs/ComplexMarketData.md)
 - [ComplexMarketDataActivity](docs/ComplexMarketDataActivity.md)
 - [ComplexMarketDataActivityAdjustment](docs/ComplexMarketDataActivityAdjustment.md)
 - [ComplexMarketDataId](docs/ComplexMarketDataId.md)
 - [ComplianceBreachV3Response](docs/ComplianceBreachV3Response.md)
 - [ComplianceBreachV3RunResponse](docs/ComplianceBreachV3RunResponse.md)
 - [ComplianceBreachedOrderInfo](docs/ComplianceBreachedOrderInfo.md)
 - [ComplianceBreakdownGroupCounts](docs/ComplianceBreakdownGroupCounts.md)
 - [ComplianceComparison](docs/ComplianceComparison.md)
 - [ComplianceComparisonOperand](docs/ComplianceComparisonOperand.md)
 - [ComplianceGroupKey](docs/ComplianceGroupKey.md)
 - [ComplianceKeyUsed](docs/ComplianceKeyUsed.md)
 - [ComplianceParameter](docs/ComplianceParameter.md)
 - [ComplianceParameterType](docs/ComplianceParameterType.md)
 - [ComplianceRule](docs/ComplianceRule.md)
 - [ComplianceRuleBreakdown](docs/ComplianceRuleBreakdown.md)
 - [ComplianceRuleBreakdownRequest](docs/ComplianceRuleBreakdownRequest.md)
 - [ComplianceRuleBreakdownWithContributions](docs/ComplianceRuleBreakdownWithContributions.md)
 - [ComplianceRuleContribution](docs/ComplianceRuleContribution.md)
 - [ComplianceRuleEntity](docs/ComplianceRuleEntity.md)
 - [ComplianceRuleGroupV3Response](docs/ComplianceRuleGroupV3Response.md)
 - [ComplianceRulePortfolioResult](docs/ComplianceRulePortfolioResult.md)
 - [ComplianceRuleResponse](docs/ComplianceRuleResponse.md)
 - [ComplianceRuleResult](docs/ComplianceRuleResult.md)
 - [ComplianceRuleResultDetail](docs/ComplianceRuleResultDetail.md)
 - [ComplianceRuleResultPortfolioDetail](docs/ComplianceRuleResultPortfolioDetail.md)
 - [ComplianceRuleResultV2](docs/ComplianceRuleResultV2.md)
 - [ComplianceRuleResultV2WithContributions](docs/ComplianceRuleResultV2WithContributions.md)
 - [ComplianceRuleTemplate](docs/ComplianceRuleTemplate.md)
 - [ComplianceRuleTemplateEntity](docs/ComplianceRuleTemplateEntity.md)
 - [ComplianceRuleUpsertRequest](docs/ComplianceRuleUpsertRequest.md)
 - [ComplianceRuleUpsertResponse](docs/ComplianceRuleUpsertResponse.md)
 - [ComplianceRuleV3Check](docs/ComplianceRuleV3Check.md)
 - [ComplianceRuleV3CheckBound](docs/ComplianceRuleV3CheckBound.md)
 - [ComplianceRuleV3CheckLimit](docs/ComplianceRuleV3CheckLimit.md)
 - [ComplianceRuleV3ComputedFilter](docs/ComplianceRuleV3ComputedFilter.md)
 - [ComplianceRuleV3ComputedFilterCheck](docs/ComplianceRuleV3ComputedFilterCheck.md)
 - [ComplianceRuleV3DescribeResponse](docs/ComplianceRuleV3DescribeResponse.md)
 - [ComplianceRuleV3FilterNode](docs/ComplianceRuleV3FilterNode.md)
 - [ComplianceRuleV3Measure](docs/ComplianceRuleV3Measure.md)
 - [ComplianceRuleV3Response](docs/ComplianceRuleV3Response.md)
 - [ComplianceRunConfiguration](docs/ComplianceRunConfiguration.md)
 - [ComplianceRunInfo](docs/ComplianceRunInfo.md)
 - [ComplianceRunInfoV2](docs/ComplianceRunInfoV2.md)
 - [ComplianceRunV3BreakdownAdvancedFilterGroup](docs/ComplianceRunV3BreakdownAdvancedFilterGroup.md)
 - [ComplianceRunV3BreakdownExcludedItem](docs/ComplianceRunV3BreakdownExcludedItem.md)
 - [ComplianceRunV3BreakdownGroup](docs/ComplianceRunV3BreakdownGroup.md)
 - [ComplianceRunV3BreakdownItem](docs/ComplianceRunV3BreakdownItem.md)
 - [ComplianceRunV3BreakdownLimit](docs/ComplianceRunV3BreakdownLimit.md)
 - [ComplianceRunV3Info](docs/ComplianceRunV3Info.md)
 - [ComplianceRunV3MissingDataItem](docs/ComplianceRunV3MissingDataItem.md)
 - [ComplianceRunV3PortfolioGroupResult](docs/ComplianceRunV3PortfolioGroupResult.md)
 - [ComplianceRunV3PortfolioOutcome](docs/ComplianceRunV3PortfolioOutcome.md)
 - [ComplianceRunV3PortfolioResultInfo](docs/ComplianceRunV3PortfolioResultInfo.md)
 - [ComplianceRunV3PortfolioRuleResult](docs/ComplianceRunV3PortfolioRuleResult.md)
 - [ComplianceRunV3RuleBreakdown](docs/ComplianceRunV3RuleBreakdown.md)
 - [ComplianceStep](docs/ComplianceStep.md)
 - [ComplianceStepRequest](docs/ComplianceStepRequest.md)
 - [ComplianceStepType](docs/ComplianceStepType.md)
 - [ComplianceStepTypeRequest](docs/ComplianceStepTypeRequest.md)
 - [ComplianceSummaryRuleResult](docs/ComplianceSummaryRuleResult.md)
 - [ComplianceSummaryRuleResultRequest](docs/ComplianceSummaryRuleResultRequest.md)
 - [ComplianceSummaryRuleResultWithContributions](docs/ComplianceSummaryRuleResultWithContributions.md)
 - [ComplianceTemplate](docs/ComplianceTemplate.md)
 - [ComplianceTemplateParameter](docs/ComplianceTemplateParameter.md)
 - [ComplianceTemplateVariation](docs/ComplianceTemplateVariation.md)
 - [ComplianceTemplateVariationDto](docs/ComplianceTemplateVariationDto.md)
 - [ComplianceTemplateVariationRequest](docs/ComplianceTemplateVariationRequest.md)
 - [ComplianceV3PortfolioAssignmentResponse](docs/ComplianceV3PortfolioAssignmentResponse.md)
 - [ComplianceV3ResolvedPortfolioRule](docs/ComplianceV3ResolvedPortfolioRule.md)
 - [ComplianceV3ResolvedPortfolioRulesResponse](docs/ComplianceV3ResolvedPortfolioRulesResponse.md)
 - [ComponentFilter](docs/ComponentFilter.md)
 - [ComponentTransaction](docs/ComponentTransaction.md)
 - [CompositeBreakdown](docs/CompositeBreakdown.md)
 - [CompositeBreakdownRequest](docs/CompositeBreakdownRequest.md)
 - [CompositeBreakdownResponse](docs/CompositeBreakdownResponse.md)
 - [CompositeDispersion](docs/CompositeDispersion.md)
 - [CompositeDispersionResponse](docs/CompositeDispersionResponse.md)
 - [CompositePortfolioConstituentRequest](docs/CompositePortfolioConstituentRequest.md)
 - [Compounding](docs/Compounding.md)
 - [ConfigurationRecipe](docs/ConfigurationRecipe.md)
 - [ConsentAndExchangeElection](docs/ConsentAndExchangeElection.md)
 - [ConsentAndTenderElection](docs/ConsentAndTenderElection.md)
 - [ConsentDeniedElection](docs/ConsentDeniedElection.md)
 - [ConsentEvent](docs/ConsentEvent.md)
 - [ConsentGrantedElection](docs/ConsentGrantedElection.md)
 - [ConstantVolatilitySurface](docs/ConstantVolatilitySurface.md)
 - [ConstituentsAdjustmentHeader](docs/ConstituentsAdjustmentHeader.md)
 - [ContiguousActivityWindow](docs/ContiguousActivityWindow.md)
 - [ContractDetails](docs/ContractDetails.md)
 - [ContractForDifference](docs/ContractForDifference.md)
 - [ContractInitialisationEvent](docs/ContractInitialisationEvent.md)
 - [ContributionToNonPassingRuleDetail](docs/ContributionToNonPassingRuleDetail.md)
 - [ConversionEvent](docs/ConversionEvent.md)
 - [CoreAttributeOptionalityTolerance](docs/CoreAttributeOptionalityTolerance.md)
 - [CoreDateTolerance](docs/CoreDateTolerance.md)
 - [CoreMatchingRule](docs/CoreMatchingRule.md)
 - [CoreMatchingSetTolerance](docs/CoreMatchingSetTolerance.md)
 - [CoreRuleValues](docs/CoreRuleValues.md)
 - [CoreStringCrossTolerance](docs/CoreStringCrossTolerance.md)
 - [CorporateAction](docs/CorporateAction.md)
 - [CorporateActionSource](docs/CorporateActionSource.md)
 - [CorporateActionSourceEntity](docs/CorporateActionSourceEntity.md)
 - [CorporateActionTransition](docs/CorporateActionTransition.md)
 - [CorporateActionTransitionComponent](docs/CorporateActionTransitionComponent.md)
 - [CorporateActionTransitionComponentRequest](docs/CorporateActionTransitionComponentRequest.md)
 - [CorporateActionTransitionRequest](docs/CorporateActionTransitionRequest.md)
 - [CorrectPostingModuleRuleVersionRequest](docs/CorrectPostingModuleRuleVersionRequest.md)
 - [CounterpartyAgreement](docs/CounterpartyAgreement.md)
 - [CounterpartyIdentifier](docs/CounterpartyIdentifier.md)
 - [CounterpartyRiskInformation](docs/CounterpartyRiskInformation.md)
 - [CounterpartySignatory](docs/CounterpartySignatory.md)
 - [CreateAddressKeyDefinitionRequest](docs/CreateAddressKeyDefinitionRequest.md)
 - [CreateAmortisationRuleSetRequest](docs/CreateAmortisationRuleSetRequest.md)
 - [CreateCalendarRequest](docs/CreateCalendarRequest.md)
 - [CreateCheckDefinitionRequest](docs/CreateCheckDefinitionRequest.md)
 - [CreateClosedPeriodRequest](docs/CreateClosedPeriodRequest.md)
 - [CreateComplianceTemplateRequest](docs/CreateComplianceTemplateRequest.md)
 - [CreateCompositePortfolioRequest](docs/CreateCompositePortfolioRequest.md)
 - [CreateCorporateActionSourceRequest](docs/CreateCorporateActionSourceRequest.md)
 - [CreateCustomDataModelRequest](docs/CreateCustomDataModelRequest.md)
 - [CreateCustomEntityTypeRequest](docs/CreateCustomEntityTypeRequest.md)
 - [CreateCutLabelDefinitionRequest](docs/CreateCutLabelDefinitionRequest.md)
 - [CreateDataMapRequest](docs/CreateDataMapRequest.md)
 - [CreateDataTypeRequest](docs/CreateDataTypeRequest.md)
 - [CreateDateRequest](docs/CreateDateRequest.md)
 - [CreateDerivedPropertyDefinitionRequest](docs/CreateDerivedPropertyDefinitionRequest.md)
 - [CreateDerivedTransactionPortfolioRequest](docs/CreateDerivedTransactionPortfolioRequest.md)
 - [CreateEntityResolverRequest](docs/CreateEntityResolverRequest.md)
 - [CreateGroupReconciliationComparisonRulesetRequest](docs/CreateGroupReconciliationComparisonRulesetRequest.md)
 - [CreateGroupReconciliationDefinitionRequest](docs/CreateGroupReconciliationDefinitionRequest.md)
 - [CreateIdentifierDefinitionRequest](docs/CreateIdentifierDefinitionRequest.md)
 - [CreateMatchingRulesetRequest](docs/CreateMatchingRulesetRequest.md)
 - [CreatePortfolioDetails](docs/CreatePortfolioDetails.md)
 - [CreatePortfolioGroupRequest](docs/CreatePortfolioGroupRequest.md)
 - [CreatePropertyDefinitionRequest](docs/CreatePropertyDefinitionRequest.md)
 - [CreateRecDefinitionRequest](docs/CreateRecDefinitionRequest.md)
 - [CreateRecipeRequest](docs/CreateRecipeRequest.md)
 - [CreateReconciliationRequest](docs/CreateReconciliationRequest.md)
 - [CreateReferencePortfolioRequest](docs/CreateReferencePortfolioRequest.md)
 - [CreateRelationDefinitionRequest](docs/CreateRelationDefinitionRequest.md)
 - [CreateRelationRequest](docs/CreateRelationRequest.md)
 - [CreateRelationalDatasetDefinitionRequest](docs/CreateRelationalDatasetDefinitionRequest.md)
 - [CreateRelationshipDefinitionRequest](docs/CreateRelationshipDefinitionRequest.md)
 - [CreateRelationshipRequest](docs/CreateRelationshipRequest.md)
 - [CreateScenarioFromTemplateRequest](docs/CreateScenarioFromTemplateRequest.md)
 - [CreateSequenceRequest](docs/CreateSequenceRequest.md)
 - [CreateSeriesIdentifierField](docs/CreateSeriesIdentifierField.md)
 - [CreateSimplePositionPortfolioRequest](docs/CreateSimplePositionPortfolioRequest.md)
 - [CreateStagingRuleSetRequest](docs/CreateStagingRuleSetRequest.md)
 - [CreateTaxRuleSetRequest](docs/CreateTaxRuleSetRequest.md)
 - [CreateTimelineRequest](docs/CreateTimelineRequest.md)
 - [CreateTradeTicketsResponse](docs/CreateTradeTicketsResponse.md)
 - [CreateTransactionFeeTypeRequest](docs/CreateTransactionFeeTypeRequest.md)
 - [CreateTransactionPortfolioRequest](docs/CreateTransactionPortfolioRequest.md)
 - [CreateTransferRequest](docs/CreateTransferRequest.md)
 - [CreateTransferResponse](docs/CreateTransferResponse.md)
 - [CreateUnitDefinition](docs/CreateUnitDefinition.md)
 - [CreateValuationPointRequest](docs/CreateValuationPointRequest.md)
 - [CreateWithholdingTaxClaimDeadlineDatasetRequest](docs/CreateWithholdingTaxClaimDeadlineDatasetRequest.md)
 - [CreateWithholdingTaxDataset](docs/CreateWithholdingTaxDataset.md)
 - [CreateWithholdingTaxDatasetDefinitionsRequest](docs/CreateWithholdingTaxDatasetDefinitionsRequest.md)
 - [CreateWithholdingTaxDeMinimisCutOffDatasetRequest](docs/CreateWithholdingTaxDeMinimisCutOffDatasetRequest.md)
 - [CreditDefaultSwap](docs/CreditDefaultSwap.md)
 - [CreditPremiumCashFlowEvent](docs/CreditPremiumCashFlowEvent.md)
 - [CreditRating](docs/CreditRating.md)
 - [CreditSpreadCurveData](docs/CreditSpreadCurveData.md)
 - [CreditSpreadShiftDefinition](docs/CreditSpreadShiftDefinition.md)
 - [CreditSupportAnnex](docs/CreditSupportAnnex.md)
 - [CriterionType](docs/CriterionType.md)
 - [CurrencyAndAmount](docs/CurrencyAndAmount.md)
 - [CurrencyGroupMinorUnit](docs/CurrencyGroupMinorUnit.md)
 - [CurrencyGroupResponse](docs/CurrencyGroupResponse.md)
 - [CurveOptions](docs/CurveOptions.md)
 - [CurveShiftWindowBounds](docs/CurveShiftWindowBounds.md)
 - [CustodianAccount](docs/CustodianAccount.md)
 - [CustodianAccountProperties](docs/CustodianAccountProperties.md)
 - [CustodianAccountRequest](docs/CustodianAccountRequest.md)
 - [CustodianAccountsUpsertResponse](docs/CustodianAccountsUpsertResponse.md)
 - [CustodianEntry](docs/CustodianEntry.md)
 - [CustomDataModel](docs/CustomDataModel.md)
 - [CustomDataModelCriteria](docs/CustomDataModelCriteria.md)
 - [CustomDataModelIdentifierTypeSpecification](docs/CustomDataModelIdentifierTypeSpecification.md)
 - [CustomDataModelIdentifierTypeSpecificationWithDisplayName](docs/CustomDataModelIdentifierTypeSpecificationWithDisplayName.md)
 - [CustomDataModelPropertySpecification](docs/CustomDataModelPropertySpecification.md)
 - [CustomDataModelPropertySpecificationWithDisplayName](docs/CustomDataModelPropertySpecificationWithDisplayName.md)
 - [CustomEntityDefinition](docs/CustomEntityDefinition.md)
 - [CustomEntityDefinitionRequest](docs/CustomEntityDefinitionRequest.md)
 - [CustomEntityEntity](docs/CustomEntityEntity.md)
 - [CustomEntityField](docs/CustomEntityField.md)
 - [CustomEntityFieldDefinition](docs/CustomEntityFieldDefinition.md)
 - [CustomEntityId](docs/CustomEntityId.md)
 - [CustomEntityProperties](docs/CustomEntityProperties.md)
 - [CustomEntityRequest](docs/CustomEntityRequest.md)
 - [CustomEntityResponse](docs/CustomEntityResponse.md)
 - [CustomEntityType](docs/CustomEntityType.md)
 - [CustomSortBy](docs/CustomSortBy.md)
 - [CutLabelDefinition](docs/CutLabelDefinition.md)
 - [CutLocalTime](docs/CutLocalTime.md)
 - [DataDefinition](docs/DataDefinition.md)
 - [DataMapKey](docs/DataMapKey.md)
 - [DataMapping](docs/DataMapping.md)
 - [DataModelMembership](docs/DataModelMembership.md)
 - [DataModelSummary](docs/DataModelSummary.md)
 - [DataPointVersion](docs/DataPointVersion.md)
 - [DataQualityCheckResult](docs/DataQualityCheckResult.md)
 - [DataScope](docs/DataScope.md)
 - [DataSeries](docs/DataSeries.md)
 - [DataType](docs/DataType.md)
 - [DataTypeEntity](docs/DataTypeEntity.md)
 - [DataTypeSummary](docs/DataTypeSummary.md)
 - [DataTypeValueRange](docs/DataTypeValueRange.md)
 - [DateAttributes](docs/DateAttributes.md)
 - [DateOrDiaryEntry](docs/DateOrDiaryEntry.md)
 - [DateRange](docs/DateRange.md)
 - [DateTimeComparisonType](docs/DateTimeComparisonType.md)
 - [DateTimeComplianceParameter](docs/DateTimeComplianceParameter.md)
 - [DateTimeListComplianceParameter](docs/DateTimeListComplianceParameter.md)
 - [DayMonth](docs/DayMonth.md)
 - [DayOfWeek](docs/DayOfWeek.md)
 - [DealingBookCompleteness](docs/DealingBookCompleteness.md)
 - [DealingEstimates](docs/DealingEstimates.md)
 - [DealingFlowSummary](docs/DealingFlowSummary.md)
 - [DealingFlowValuation](docs/DealingFlowValuation.md)
 - [DealingLineNotValued](docs/DealingLineNotValued.md)
 - [DecimalComplianceParameter](docs/DecimalComplianceParameter.md)
 - [DecimalList](docs/DecimalList.md)
 - [DecimalListComplianceParameter](docs/DecimalListComplianceParameter.md)
 - [DecoratedComplianceRunSummary](docs/DecoratedComplianceRunSummary.md)
 - [DecoratedComplianceRunSummaryRequest](docs/DecoratedComplianceRunSummaryRequest.md)
 - [DecreaseInValueEvent](docs/DecreaseInValueEvent.md)
 - [DeemedDisposalDefinition](docs/DeemedDisposalDefinition.md)
 - [DeemedDisposalDefinitionRequest](docs/DeemedDisposalDefinitionRequest.md)
 - [DeemedDisposalSelection](docs/DeemedDisposalSelection.md)
 - [DeleteAccountsResponse](docs/DeleteAccountsResponse.md)
 - [DeleteCustodianAccountsResponse](docs/DeleteCustodianAccountsResponse.md)
 - [DeleteDataQualityRule](docs/DeleteDataQualityRule.md)
 - [DeleteInstrumentPropertiesResponse](docs/DeleteInstrumentPropertiesResponse.md)
 - [DeleteInstrumentResponse](docs/DeleteInstrumentResponse.md)
 - [DeleteInstrumentsResponse](docs/DeleteInstrumentsResponse.md)
 - [DeleteModes](docs/DeleteModes.md)
 - [DeleteRelationRequest](docs/DeleteRelationRequest.md)
 - [DeleteRelationalDataPointRequest](docs/DeleteRelationalDataPointRequest.md)
 - [DeleteRelationshipRequest](docs/DeleteRelationshipRequest.md)
 - [DeleteTransferAgencyOrderRequest](docs/DeleteTransferAgencyOrderRequest.md)
 - [DeleteTransferAgencyOrderResult](docs/DeleteTransferAgencyOrderResult.md)
 - [DeleteTransferAgencyOrdersResponse](docs/DeleteTransferAgencyOrdersResponse.md)
 - [DeleteWithholdingTaxClaimDeadlineRequest](docs/DeleteWithholdingTaxClaimDeadlineRequest.md)
 - [DeleteWithholdingTaxDeMinimisCutOffRequest](docs/DeleteWithholdingTaxDeMinimisCutOffRequest.md)
 - [DeleteWithholdingTaxRateRequest](docs/DeleteWithholdingTaxRateRequest.md)
 - [DeletedEntityResponse](docs/DeletedEntityResponse.md)
 - [DelistingEvent](docs/DelistingEvent.md)
 - [DependencySourceFilter](docs/DependencySourceFilter.md)
 - [DepositCloseEvent](docs/DepositCloseEvent.md)
 - [DepositInterestCapitalisationEvent](docs/DepositInterestCapitalisationEvent.md)
 - [DepositInterestPaymentEvent](docs/DepositInterestPaymentEvent.md)
 - [DepositRollEvent](docs/DepositRollEvent.md)
 - [DepositSweepEvent](docs/DepositSweepEvent.md)
 - [DerivationFormulaExplainRequest](docs/DerivationFormulaExplainRequest.md)
 - [DerivedPropertyComponent](docs/DerivedPropertyComponent.md)
 - [DescribedAddressKey](docs/DescribedAddressKey.md)
 - [Dialect](docs/Dialect.md)
 - [DialectId](docs/DialectId.md)
 - [DialectSchema](docs/DialectSchema.md)
 - [DiaryEntry](docs/DiaryEntry.md)
 - [DiaryEntryRequest](docs/DiaryEntryRequest.md)
 - [DilutionOfNavMeasurement](docs/DilutionOfNavMeasurement.md)
 - [DirectionSpreads](docs/DirectionSpreads.md)
 - [DiscountFactorCurveData](docs/DiscountFactorCurveData.md)
 - [DiscountingDependency](docs/DiscountingDependency.md)
 - [DiscountingMethod](docs/DiscountingMethod.md)
 - [DisputeMarginCallRequest](docs/DisputeMarginCallRequest.md)
 - [DividendOptionEvent](docs/DividendOptionEvent.md)
 - [DividendReinvestmentEvent](docs/DividendReinvestmentEvent.md)
 - [DividendSuspensionEvent](docs/DividendSuspensionEvent.md)
 - [DrawdownEvent](docs/DrawdownEvent.md)
 - [DrawingEvent](docs/DrawingEvent.md)
 - [DualPriceDealing](docs/DualPriceDealing.md)
 - [DualPriceDerivation](docs/DualPriceDerivation.md)
 - [DutchAuctionEvent](docs/DutchAuctionEvent.md)
 - [EarlyCloseOutEvent](docs/EarlyCloseOutEvent.md)
 - [EarlyRedemptionElection](docs/EarlyRedemptionElection.md)
 - [EarlyRedemptionEvent](docs/EarlyRedemptionEvent.md)
 - [EconomicBucketAmount](docs/EconomicBucketAmount.md)
 - [EconomicDependency](docs/EconomicDependency.md)
 - [EconomicDependencyType](docs/EconomicDependencyType.md)
 - [EconomicDependencyWithComplexMarketData](docs/EconomicDependencyWithComplexMarketData.md)
 - [EconomicDependencyWithQuote](docs/EconomicDependencyWithQuote.md)
 - [Economics](docs/Economics.md)
 - [EditTransferRequest](docs/EditTransferRequest.md)
 - [EditTransferResponse](docs/EditTransferResponse.md)
 - [EffectiveRange](docs/EffectiveRange.md)
 - [ElectionProrationRate](docs/ElectionProrationRate.md)
 - [ElectionSpecification](docs/ElectionSpecification.md)
 - [EligibilityCalculation](docs/EligibilityCalculation.md)
 - [EligibleCollateralAssetSelector](docs/EligibleCollateralAssetSelector.md)
 - [EligibleCollateralAssetSelectorRequest](docs/EligibleCollateralAssetSelectorRequest.md)
 - [EligibleCollateralReferences](docs/EligibleCollateralReferences.md)
 - [EligibleCollateralRow](docs/EligibleCollateralRow.md)
 - [EligibleCollateralRowRequest](docs/EligibleCollateralRowRequest.md)
 - [EligibleCollateralSchedule](docs/EligibleCollateralSchedule.md)
 - [EligibleCollateralScheduleRequest](docs/EligibleCollateralScheduleRequest.md)
 - [EmptyModelOptions](docs/EmptyModelOptions.md)
 - [EntitlementLeg](docs/EntitlementLeg.md)
 - [EntitlementLegRequest](docs/EntitlementLegRequest.md)
 - [EntityIdentifier](docs/EntityIdentifier.md)
 - [EntityResolver](docs/EntityResolver.md)
 - [EqualisationTerms](docs/EqualisationTerms.md)
 - [Equity](docs/Equity.md)
 - [EquityAllOfIdentifiers](docs/EquityAllOfIdentifiers.md)
 - [EquityCurveByPricesData](docs/EquityCurveByPricesData.md)
 - [EquityCurveDependency](docs/EquityCurveDependency.md)
 - [EquityModelOptions](docs/EquityModelOptions.md)
 - [EquityOption](docs/EquityOption.md)
 - [EquitySwap](docs/EquitySwap.md)
 - [EquityVolDependency](docs/EquityVolDependency.md)
 - [EquityVolSurfaceData](docs/EquityVolSurfaceData.md)
 - [ErrorDetail](docs/ErrorDetail.md)
 - [EstimateTransferAgencyOrderRequest](docs/EstimateTransferAgencyOrderRequest.md)
 - [EstimateTransferAgencyOrdersResponse](docs/EstimateTransferAgencyOrdersResponse.md)
 - [EstimateValuation](docs/EstimateValuation.md)
 - [EstimateValuationDifference](docs/EstimateValuationDifference.md)
 - [EstimateValuationOutcome](docs/EstimateValuationOutcome.md)
 - [EstimateVariant](docs/EstimateVariant.md)
 - [EventDateRange](docs/EventDateRange.md)
 - [EventInheritance](docs/EventInheritance.md)
 - [ExDividendConfiguration](docs/ExDividendConfiguration.md)
 - [ExchangeOfferEvent](docs/ExchangeOfferEvent.md)
 - [ExchangeTradedOption](docs/ExchangeTradedOption.md)
 - [ExchangeTradedOptionContractDetails](docs/ExchangeTradedOptionContractDetails.md)
 - [Execution](docs/Execution.md)
 - [ExecutionRequest](docs/ExecutionRequest.md)
 - [ExecutionSetRequest](docs/ExecutionSetRequest.md)
 - [ExerciseEvent](docs/ExerciseEvent.md)
 - [ExoticInstrument](docs/ExoticInstrument.md)
 - [ExpandedGroup](docs/ExpandedGroup.md)
 - [ExpiryEvent](docs/ExpiryEvent.md)
 - [ExpressionError](docs/ExpressionError.md)
 - [ExternalDealingEstimateAmount](docs/ExternalDealingEstimateAmount.md)
 - [ExternalDealingEstimateLine](docs/ExternalDealingEstimateLine.md)
 - [ExternalDealingEstimateSource](docs/ExternalDealingEstimateSource.md)
 - [ExternalFeeComponentFilter](docs/ExternalFeeComponentFilter.md)
 - [ExternalRecDefinitionDetails](docs/ExternalRecDefinitionDetails.md)
 - [ExternalRecType](docs/ExternalRecType.md)
 - [Facility](docs/Facility.md)
 - [FacilityCommitmentFeeEvent](docs/FacilityCommitmentFeeEvent.md)
 - [FacilityDrawEvent](docs/FacilityDrawEvent.md)
 - [FacilityInterestEvent](docs/FacilityInterestEvent.md)
 - [FacilityLimitChange](docs/FacilityLimitChange.md)
 - [FacilityPayableCheck](docs/FacilityPayableCheck.md)
 - [FacilityPayableDifference](docs/FacilityPayableDifference.md)
 - [FacilityPayableLine](docs/FacilityPayableLine.md)
 - [FacilityRepaymentEvent](docs/FacilityRepaymentEvent.md)
 - [FacilityRequest](docs/FacilityRequest.md)
 - [FacilityReseedFlow](docs/FacilityReseedFlow.md)
 - [FacilityReseedResult](docs/FacilityReseedResult.md)
 - [Fee](docs/Fee.md)
 - [FeeAccrual](docs/FeeAccrual.md)
 - [FeeCalculationBaseKey](docs/FeeCalculationBaseKey.md)
 - [FeeCalculationDetails](docs/FeeCalculationDetails.md)
 - [FeeCalculationRequest](docs/FeeCalculationRequest.md)
 - [FeeDefinition](docs/FeeDefinition.md)
 - [FeeHoldingContribution](docs/FeeHoldingContribution.md)
 - [FeeProperties](docs/FeeProperties.md)
 - [FeeRateTier](docs/FeeRateTier.md)
 - [FeeRequest](docs/FeeRequest.md)
 - [FeeRule](docs/FeeRule.md)
 - [FeeRuleUpsertRequest](docs/FeeRuleUpsertRequest.md)
 - [FeeRuleUpsertResponse](docs/FeeRuleUpsertResponse.md)
 - [FeeSizeTier](docs/FeeSizeTier.md)
 - [FeeStepDown](docs/FeeStepDown.md)
 - [FeeTransactionTemplateSpecification](docs/FeeTransactionTemplateSpecification.md)
 - [FeeType](docs/FeeType.md)
 - [FeeTypeRequest](docs/FeeTypeRequest.md)
 - [FieldDefinition](docs/FieldDefinition.md)
 - [FieldSchema](docs/FieldSchema.md)
 - [FieldValue](docs/FieldValue.md)
 - [FileResponse](docs/FileResponse.md)
 - [FilterPredicateComplianceParameter](docs/FilterPredicateComplianceParameter.md)
 - [FilterStep](docs/FilterStep.md)
 - [FilterStepRequest](docs/FilterStepRequest.md)
 - [FilteredFundIdList](docs/FilteredFundIdList.md)
 - [FilteredPortfolioIdList](docs/FilteredPortfolioIdList.md)
 - [FinalisedValuationPoint](docs/FinalisedValuationPoint.md)
 - [FixedBusinessDayLookbackActivityWindow](docs/FixedBusinessDayLookbackActivityWindow.md)
 - [FixedLeg](docs/FixedLeg.md)
 - [FixedLegAllOfOverrides](docs/FixedLegAllOfOverrides.md)
 - [FixedPeriodLookbackActivityWindow](docs/FixedPeriodLookbackActivityWindow.md)
 - [FixedSchedule](docs/FixedSchedule.md)
 - [FlexibleDeposit](docs/FlexibleDeposit.md)
 - [FlexibleLoan](docs/FlexibleLoan.md)
 - [FlexibleLoanPricerOptions](docs/FlexibleLoanPricerOptions.md)
 - [FlexibleRepo](docs/FlexibleRepo.md)
 - [FlexibleRepoCashFlowEvent](docs/FlexibleRepoCashFlowEvent.md)
 - [FlexibleRepoCollateralEvent](docs/FlexibleRepoCollateralEvent.md)
 - [FlexibleRepoCollateralSubstitutionEvent](docs/FlexibleRepoCollateralSubstitutionEvent.md)
 - [FlexibleRepoFullClosureEvent](docs/FlexibleRepoFullClosureEvent.md)
 - [FlexibleRepoInterestPaymentEvent](docs/FlexibleRepoInterestPaymentEvent.md)
 - [FlexibleRepoPartialClosureEvent](docs/FlexibleRepoPartialClosureEvent.md)
 - [FloatSchedule](docs/FloatSchedule.md)
 - [FloatingLeg](docs/FloatingLeg.md)
 - [FlowConventionName](docs/FlowConventionName.md)
 - [FlowConventions](docs/FlowConventions.md)
 - [ForwardRateAgreement](docs/ForwardRateAgreement.md)
 - [FractionalUnitsTrueUpConfiguration](docs/FractionalUnitsTrueUpConfiguration.md)
 - [FromRecipe](docs/FromRecipe.md)
 - [FullCallEvent](docs/FullCallEvent.md)
 - [Fund](docs/Fund.md)
 - [FundA2BDataRecord](docs/FundA2BDataRecord.md)
 - [FundA2BMovementRecord](docs/FundA2BMovementRecord.md)
 - [FundAmount](docs/FundAmount.md)
 - [FundBookmark](docs/FundBookmark.md)
 - [FundCalendarEntries](docs/FundCalendarEntries.md)
 - [FundCalendarEntriesType](docs/FundCalendarEntriesType.md)
 - [FundCalendarEntry](docs/FundCalendarEntry.md)
 - [FundCalendarEntryType](docs/FundCalendarEntryType.md)
 - [FundCashStatementLocalCurrency](docs/FundCashStatementLocalCurrency.md)
 - [FundCashStatementRow](docs/FundCashStatementRow.md)
 - [FundClosing](docs/FundClosing.md)
 - [FundConfiguration](docs/FundConfiguration.md)
 - [FundConfigurationProperties](docs/FundConfigurationProperties.md)
 - [FundConfigurationRequest](docs/FundConfigurationRequest.md)
 - [FundDefinitionRequest](docs/FundDefinitionRequest.md)
 - [FundDetails](docs/FundDetails.md)
 - [FundDistributionEvent](docs/FundDistributionEvent.md)
 - [FundEstimateValuationPoint](docs/FundEstimateValuationPoint.md)
 - [FundIdList](docs/FundIdList.md)
 - [FundInstrument](docs/FundInstrument.md)
 - [FundJournalEntryLine](docs/FundJournalEntryLine.md)
 - [FundNavTypeCodes](docs/FundNavTypeCodes.md)
 - [FundPartner](docs/FundPartner.md)
 - [FundPartnerBalances](docs/FundPartnerBalances.md)
 - [FundPartnerUnfundedReconciliation](docs/FundPartnerUnfundedReconciliation.md)
 - [FundPartnerUnfundedReconciliationLine](docs/FundPartnerUnfundedReconciliationLine.md)
 - [FundPartnerUnfundedReconciliationWarning](docs/FundPartnerUnfundedReconciliationWarning.md)
 - [FundPartnersTotals](docs/FundPartnersTotals.md)
 - [FundPnlBreakdown](docs/FundPnlBreakdown.md)
 - [FundPreviousNAV](docs/FundPreviousNAV.md)
 - [FundProperties](docs/FundProperties.md)
 - [FundRequest](docs/FundRequest.md)
 - [FundShareClass](docs/FundShareClass.md)
 - [FundStructure](docs/FundStructure.md)
 - [FundStructureAllocationBasis](docs/FundStructureAllocationBasis.md)
 - [FundStructureCloseRequest](docs/FundStructureCloseRequest.md)
 - [FundStructureCloseResult](docs/FundStructureCloseResult.md)
 - [FundStructureCloseStep](docs/FundStructureCloseStep.md)
 - [FundStructureDriftMateriality](docs/FundStructureDriftMateriality.md)
 - [FundStructureEdge](docs/FundStructureEdge.md)
 - [FundStructureEdgeTarget](docs/FundStructureEdgeTarget.md)
 - [FundStructureMemberRequest](docs/FundStructureMemberRequest.md)
 - [FundStructureNode](docs/FundStructureNode.md)
 - [FundStructureRequest](docs/FundStructureRequest.md)
 - [FundTaxExceptionItem](docs/FundTaxExceptionItem.md)
 - [FundTaxScope](docs/FundTaxScope.md)
 - [FundTaxScopeExclusions](docs/FundTaxScopeExclusions.md)
 - [FundTerms](docs/FundTerms.md)
 - [FundTermsVersion](docs/FundTermsVersion.md)
 - [FundValuationPointData](docs/FundValuationPointData.md)
 - [FundValuationRequest](docs/FundValuationRequest.md)
 - [FundValuationSchedule](docs/FundValuationSchedule.md)
 - [FundingLeg](docs/FundingLeg.md)
 - [FundingLegModelOptions](docs/FundingLegModelOptions.md)
 - [Future](docs/Future.md)
 - [FutureExpiryEvent](docs/FutureExpiryEvent.md)
 - [FutureMarkToMarketEvent](docs/FutureMarkToMarketEvent.md)
 - [FuturesContractDetails](docs/FuturesContractDetails.md)
 - [FxConventions](docs/FxConventions.md)
 - [FxDependency](docs/FxDependency.md)
 - [FxForward](docs/FxForward.md)
 - [FxForwardCurveByQuoteReference](docs/FxForwardCurveByQuoteReference.md)
 - [FxForwardCurveData](docs/FxForwardCurveData.md)
 - [FxForwardModelOptions](docs/FxForwardModelOptions.md)
 - [FxForwardPipsCurveData](docs/FxForwardPipsCurveData.md)
 - [FxForwardSettlementEvent](docs/FxForwardSettlementEvent.md)
 - [FxForwardTenorCurveData](docs/FxForwardTenorCurveData.md)
 - [FxForwardTenorPipsCurveData](docs/FxForwardTenorPipsCurveData.md)
 - [FxForwardsDependency](docs/FxForwardsDependency.md)
 - [FxLinkedNotionalSchedule](docs/FxLinkedNotionalSchedule.md)
 - [FxOption](docs/FxOption.md)
 - [FxRateSchedule](docs/FxRateSchedule.md)
 - [FxShiftDefinition](docs/FxShiftDefinition.md)
 - [FxShiftMode](docs/FxShiftMode.md)
 - [FxSwap](docs/FxSwap.md)
 - [FxTenorConvention](docs/FxTenorConvention.md)
 - [FxVolDependency](docs/FxVolDependency.md)
 - [FxVolSurfaceData](docs/FxVolSurfaceData.md)
 - [GeneralLedgerProfileMapping](docs/GeneralLedgerProfileMapping.md)
 - [GeneralLedgerProfileRequest](docs/GeneralLedgerProfileRequest.md)
 - [GeneralLedgerProfileResponse](docs/GeneralLedgerProfileResponse.md)
 - [GeneratedEventDiagnostics](docs/GeneratedEventDiagnostics.md)
 - [GetAddressKeyAliasResponse](docs/GetAddressKeyAliasResponse.md)
 - [GetCdsFlowConventionsResponse](docs/GetCdsFlowConventionsResponse.md)
 - [GetComplexMarketDataResponse](docs/GetComplexMarketDataResponse.md)
 - [GetCounterpartyAgreementResponse](docs/GetCounterpartyAgreementResponse.md)
 - [GetCreditSupportAnnexResponse](docs/GetCreditSupportAnnexResponse.md)
 - [GetCustodianAccountsByPortfolioIdsResponse](docs/GetCustodianAccountsByPortfolioIdsResponse.md)
 - [GetDataMapResponse](docs/GetDataMapResponse.md)
 - [GetFlowConventionsResponse](docs/GetFlowConventionsResponse.md)
 - [GetIndexConventionResponse](docs/GetIndexConventionResponse.md)
 - [GetInstrumentsResponse](docs/GetInstrumentsResponse.md)
 - [GetPaymentInstructionsResponse](docs/GetPaymentInstructionsResponse.md)
 - [GetQuotesResponse](docs/GetQuotesResponse.md)
 - [GetRecipeComposerResponse](docs/GetRecipeComposerResponse.md)
 - [GetRecipeResponse](docs/GetRecipeResponse.md)
 - [GetReferencePortfolioConstituentsResponse](docs/GetReferencePortfolioConstituentsResponse.md)
 - [GetScenarioResponse](docs/GetScenarioResponse.md)
 - [GetStructuredResultDataResponse](docs/GetStructuredResultDataResponse.md)
 - [GetSubscriptionResponse](docs/GetSubscriptionResponse.md)
 - [GetTransferRequest](docs/GetTransferRequest.md)
 - [GetVirtualDocumentResponse](docs/GetVirtualDocumentResponse.md)
 - [GlobalLoanFacilityContractState](docs/GlobalLoanFacilityContractState.md)
 - [GlobalLoanFacilityReinitialisationEvent](docs/GlobalLoanFacilityReinitialisationEvent.md)
 - [GroupBySelectorComplianceParameter](docs/GroupBySelectorComplianceParameter.md)
 - [GroupByStep](docs/GroupByStep.md)
 - [GroupByStepRequest](docs/GroupByStepRequest.md)
 - [GroupCalculationComplianceParameter](docs/GroupCalculationComplianceParameter.md)
 - [GroupFilterPredicateComplianceParameter](docs/GroupFilterPredicateComplianceParameter.md)
 - [GroupFilterStep](docs/GroupFilterStep.md)
 - [GroupFilterStepRequest](docs/GroupFilterStepRequest.md)
 - [GroupOfMarketDataKeyRules](docs/GroupOfMarketDataKeyRules.md)
 - [GroupReconciliationAggregateAttributeRule](docs/GroupReconciliationAggregateAttributeRule.md)
 - [GroupReconciliationAggregateAttributeValues](docs/GroupReconciliationAggregateAttributeValues.md)
 - [GroupReconciliationAggregateComparisonRuleOperand](docs/GroupReconciliationAggregateComparisonRuleOperand.md)
 - [GroupReconciliationComparisonResult](docs/GroupReconciliationComparisonResult.md)
 - [GroupReconciliationComparisonRuleStringValueMap](docs/GroupReconciliationComparisonRuleStringValueMap.md)
 - [GroupReconciliationComparisonRuleTolerance](docs/GroupReconciliationComparisonRuleTolerance.md)
 - [GroupReconciliationComparisonRuleset](docs/GroupReconciliationComparisonRuleset.md)
 - [GroupReconciliationCoreAttributeRule](docs/GroupReconciliationCoreAttributeRule.md)
 - [GroupReconciliationCoreAttributeValues](docs/GroupReconciliationCoreAttributeValues.md)
 - [GroupReconciliationCoreComparisonRuleOperand](docs/GroupReconciliationCoreComparisonRuleOperand.md)
 - [GroupReconciliationDatePair](docs/GroupReconciliationDatePair.md)
 - [GroupReconciliationDates](docs/GroupReconciliationDates.md)
 - [GroupReconciliationDefinition](docs/GroupReconciliationDefinition.md)
 - [GroupReconciliationDefinitionComparisonRulesetIds](docs/GroupReconciliationDefinitionComparisonRulesetIds.md)
 - [GroupReconciliationDefinitionCurrencies](docs/GroupReconciliationDefinitionCurrencies.md)
 - [GroupReconciliationDefinitionPortfolioEntityIds](docs/GroupReconciliationDefinitionPortfolioEntityIds.md)
 - [GroupReconciliationDefinitionRecipeIds](docs/GroupReconciliationDefinitionRecipeIds.md)
 - [GroupReconciliationFilters](docs/GroupReconciliationFilters.md)
 - [GroupReconciliationInstanceId](docs/GroupReconciliationInstanceId.md)
 - [GroupReconciliationResultStatuses](docs/GroupReconciliationResultStatuses.md)
 - [GroupReconciliationResultTypes](docs/GroupReconciliationResultTypes.md)
 - [GroupReconciliationReviewStatuses](docs/GroupReconciliationReviewStatuses.md)
 - [GroupReconciliationRunDetails](docs/GroupReconciliationRunDetails.md)
 - [GroupReconciliationRunRequest](docs/GroupReconciliationRunRequest.md)
 - [GroupReconciliationRunResponse](docs/GroupReconciliationRunResponse.md)
 - [GroupReconciliationSummary](docs/GroupReconciliationSummary.md)
 - [GroupReconciliationUserReview](docs/GroupReconciliationUserReview.md)
 - [GroupReconciliationUserReviewAdd](docs/GroupReconciliationUserReviewAdd.md)
 - [GroupReconciliationUserReviewBreakCode](docs/GroupReconciliationUserReviewBreakCode.md)
 - [GroupReconciliationUserReviewComment](docs/GroupReconciliationUserReviewComment.md)
 - [GroupReconciliationUserReviewMatchKey](docs/GroupReconciliationUserReviewMatchKey.md)
 - [GroupReconciliationUserReviewRemove](docs/GroupReconciliationUserReviewRemove.md)
 - [GroupedResultOfAddressKey](docs/GroupedResultOfAddressKey.md)
 - [HoldingAdjustment](docs/HoldingAdjustment.md)
 - [HoldingAdjustmentWithDate](docs/HoldingAdjustmentWithDate.md)
 - [HoldingContext](docs/HoldingContext.md)
 - [HoldingContributor](docs/HoldingContributor.md)
 - [HoldingEntitlement](docs/HoldingEntitlement.md)
 - [HoldingEntitlementEntity](docs/HoldingEntitlementEntity.md)
 - [HoldingEntitlementRequest](docs/HoldingEntitlementRequest.md)
 - [HoldingEntitlementsResponse](docs/HoldingEntitlementsResponse.md)
 - [HoldingIdsRequest](docs/HoldingIdsRequest.md)
 - [HoldingPricingInfo](docs/HoldingPricingInfo.md)
 - [HoldingPropertyDelta](docs/HoldingPropertyDelta.md)
 - [HoldingsAdjustment](docs/HoldingsAdjustment.md)
 - [HoldingsAdjustmentHeader](docs/HoldingsAdjustmentHeader.md)
 - [HullWhiteModelOptions](docs/HullWhiteModelOptions.md)
 - [IUnitDefinitionDto](docs/IUnitDefinitionDto.md)
 - [IdSelectorDefinition](docs/IdSelectorDefinition.md)
 - [IdentifierDefinition](docs/IdentifierDefinition.md)
 - [IdentifierForResolution](docs/IdentifierForResolution.md)
 - [IdentifierPartSchema](docs/IdentifierPartSchema.md)
 - [IgnoredDistributionTag](docs/IgnoredDistributionTag.md)
 - [IncreaseInValueEvent](docs/IncreaseInValueEvent.md)
 - [IndexConvention](docs/IndexConvention.md)
 - [IndexModelOptions](docs/IndexModelOptions.md)
 - [IndexProjectionDependency](docs/IndexProjectionDependency.md)
 - [IndicativeAmountMetric](docs/IndicativeAmountMetric.md)
 - [IndustryClassifier](docs/IndustryClassifier.md)
 - [InflationConvexityOptions](docs/InflationConvexityOptions.md)
 - [InflationCurveData](docs/InflationCurveData.md)
 - [InflationCurveShiftDefinition](docs/InflationCurveShiftDefinition.md)
 - [InflationFixingDependency](docs/InflationFixingDependency.md)
 - [InflationIndexConventions](docs/InflationIndexConventions.md)
 - [InflationIndexationEvent](docs/InflationIndexationEvent.md)
 - [InflationLeg](docs/InflationLeg.md)
 - [InflationLinkedBond](docs/InflationLinkedBond.md)
 - [InflationSwap](docs/InflationSwap.md)
 - [InformationNoticeEvent](docs/InformationNoticeEvent.md)
 - [InformationalErrorEvent](docs/InformationalErrorEvent.md)
 - [InformationalEvent](docs/InformationalEvent.md)
 - [InitialMarginChange](docs/InitialMarginChange.md)
 - [InlineValuationRequest](docs/InlineValuationRequest.md)
 - [InlineValuationsReconciliationRequest](docs/InlineValuationsReconciliationRequest.md)
 - [InputTransition](docs/InputTransition.md)
 - [InstalmentCallEvent](docs/InstalmentCallEvent.md)
 - [InstantiateRecRequest](docs/InstantiateRecRequest.md)
 - [Instrument](docs/Instrument.md)
 - [InstrumentActivity](docs/InstrumentActivity.md)
 - [InstrumentActivityAdjustment](docs/InstrumentActivityAdjustment.md)
 - [InstrumentCapabilities](docs/InstrumentCapabilities.md)
 - [InstrumentCashFlow](docs/InstrumentCashFlow.md)
 - [InstrumentDefinition](docs/InstrumentDefinition.md)
 - [InstrumentDefinitionFormat](docs/InstrumentDefinitionFormat.md)
 - [InstrumentDeleteModes](docs/InstrumentDeleteModes.md)
 - [InstrumentEntity](docs/InstrumentEntity.md)
 - [InstrumentEvent](docs/InstrumentEvent.md)
 - [InstrumentEventActivity](docs/InstrumentEventActivity.md)
 - [InstrumentEventActivityAdjustment](docs/InstrumentEventActivityAdjustment.md)
 - [InstrumentEventConfiguration](docs/InstrumentEventConfiguration.md)
 - [InstrumentEventEntity](docs/InstrumentEventEntity.md)
 - [InstrumentEventHolder](docs/InstrumentEventHolder.md)
 - [InstrumentEventInstruction](docs/InstrumentEventInstruction.md)
 - [InstrumentEventInstructionEntity](docs/InstrumentEventInstructionEntity.md)
 - [InstrumentEventInstructionRequest](docs/InstrumentEventInstructionRequest.md)
 - [InstrumentEventInstructionsResponse](docs/InstrumentEventInstructionsResponse.md)
 - [InstrumentEventType](docs/InstrumentEventType.md)
 - [InstrumentIdTypeDescriptor](docs/InstrumentIdTypeDescriptor.md)
 - [InstrumentIdValue](docs/InstrumentIdValue.md)
 - [InstrumentLeg](docs/InstrumentLeg.md)
 - [InstrumentList](docs/InstrumentList.md)
 - [InstrumentListComplianceParameter](docs/InstrumentListComplianceParameter.md)
 - [InstrumentMatch](docs/InstrumentMatch.md)
 - [InstrumentModels](docs/InstrumentModels.md)
 - [InstrumentPaymentDiary](docs/InstrumentPaymentDiary.md)
 - [InstrumentPaymentDiaryLeg](docs/InstrumentPaymentDiaryLeg.md)
 - [InstrumentPaymentDiaryRow](docs/InstrumentPaymentDiaryRow.md)
 - [InstrumentProperties](docs/InstrumentProperties.md)
 - [InstrumentResolutionDetail](docs/InstrumentResolutionDetail.md)
 - [InstrumentSearchProperty](docs/InstrumentSearchProperty.md)
 - [InstrumentType](docs/InstrumentType.md)
 - [InterestPaymentEvent](docs/InterestPaymentEvent.md)
 - [InterestPaymentWithPrincipalEvent](docs/InterestPaymentWithPrincipalEvent.md)
 - [InterestRateSwap](docs/InterestRateSwap.md)
 - [InterestRateSwaption](docs/InterestRateSwaption.md)
 - [IntermediateComplianceStep](docs/IntermediateComplianceStep.md)
 - [IntermediateComplianceStepRequest](docs/IntermediateComplianceStepRequest.md)
 - [IntermediateSecuritiesDistributionEvent](docs/IntermediateSecuritiesDistributionEvent.md)
 - [InvestmentAccount](docs/InvestmentAccount.md)
 - [InvestmentPortfolio](docs/InvestmentPortfolio.md)
 - [InvestmentPortfolioIdentifier](docs/InvestmentPortfolioIdentifier.md)
 - [Investor](docs/Investor.md)
 - [InvestorIdentifier](docs/InvestorIdentifier.md)
 - [InvestorLoanFacilityReinitialisationEvent](docs/InvestorLoanFacilityReinitialisationEvent.md)
 - [InvestorRecord](docs/InvestorRecord.md)
 - [IrVolCubeData](docs/IrVolCubeData.md)
 - [IrVolDependency](docs/IrVolDependency.md)
 - [IsBusinessDayResponse](docs/IsBusinessDayResponse.md)
 - [ItemAndWorkspace](docs/ItemAndWorkspace.md)
 - [JournalEntryLine](docs/JournalEntryLine.md)
 - [JournalEntryLineShareClassBreakdown](docs/JournalEntryLineShareClassBreakdown.md)
 - [JournalEntryLinesQueryParameters](docs/JournalEntryLinesQueryParameters.md)
 - [KeyedMarketDataKeyRule](docs/KeyedMarketDataKeyRule.md)
 - [LabelValueSet](docs/LabelValueSet.md)
 - [LapseElection](docs/LapseElection.md)
 - [LatestAsAt](docs/LatestAsAt.md)
 - [LegDefinition](docs/LegDefinition.md)
 - [LegalEntity](docs/LegalEntity.md)
 - [LevelStep](docs/LevelStep.md)
 - [LifeCycleEventLineage](docs/LifeCycleEventLineage.md)
 - [LifeCycleEventValue](docs/LifeCycleEventValue.md)
 - [LineageMember](docs/LineageMember.md)
 - [Link](docs/Link.md)
 - [LiquidationPaymentEvent](docs/LiquidationPaymentEvent.md)
 - [LiquidityScheduleRow](docs/LiquidityScheduleRow.md)
 - [ListAggregationBlock](docs/ListAggregationBlock.md)
 - [ListAggregationReconciliation](docs/ListAggregationReconciliation.md)
 - [ListAggregationResponse](docs/ListAggregationResponse.md)
 - [ListComplexMarketDataWithMetaDataResponse](docs/ListComplexMarketDataWithMetaDataResponse.md)
 - [LoanFacility](docs/LoanFacility.md)
 - [LoanFacilityContractRolloverEvent](docs/LoanFacilityContractRolloverEvent.md)
 - [LoanFacilityDelayedCompensationPaymentEvent](docs/LoanFacilityDelayedCompensationPaymentEvent.md)
 - [LoanFacilityTaxLotAllocation](docs/LoanFacilityTaxLotAllocation.md)
 - [LoanFacilityTaxLotState](docs/LoanFacilityTaxLotState.md)
 - [LoanInterestCapitalisationEvent](docs/LoanInterestCapitalisationEvent.md)
 - [LoanInterestRepaymentEvent](docs/LoanInterestRepaymentEvent.md)
 - [LoanOptions](docs/LoanOptions.md)
 - [LoanPeriod](docs/LoanPeriod.md)
 - [LoanPrincipalRepaymentEvent](docs/LoanPrincipalRepaymentEvent.md)
 - [LockPeriodDiaryEntryRequest](docs/LockPeriodDiaryEntryRequest.md)
 - [LusidEntityDataset](docs/LusidEntityDataset.md)
 - [LusidEntityRecDefinitionDetails](docs/LusidEntityRecDefinitionDetails.md)
 - [LusidEntityResult](docs/LusidEntityResult.md)
 - [LusidInstrument](docs/LusidInstrument.md)
 - [LusidProblemDetails](docs/LusidProblemDetails.md)
 - [LusidTradeTicket](docs/LusidTradeTicket.md)
 - [LusidUniqueId](docs/LusidUniqueId.md)
 - [LusidValidationProblemDetails](docs/LusidValidationProblemDetails.md)
 - [ManagementFeeCurrencyTotals](docs/ManagementFeeCurrencyTotals.md)
 - [ManagementFeeLine](docs/ManagementFeeLine.md)
 - [ManagementFeeOffset](docs/ManagementFeeOffset.md)
 - [ManagementFeePrepaidSplit](docs/ManagementFeePrepaidSplit.md)
 - [ManagementFeeRequest](docs/ManagementFeeRequest.md)
 - [ManagementFeeResplitRequest](docs/ManagementFeeResplitRequest.md)
 - [ManagementFeeResplitResult](docs/ManagementFeeResplitResult.md)
 - [ManagementFeeResult](docs/ManagementFeeResult.md)
 - [ManagementFeeTotals](docs/ManagementFeeTotals.md)
 - [MappedString](docs/MappedString.md)
 - [Mapping](docs/Mapping.md)
 - [MappingRule](docs/MappingRule.md)
 - [MarginAccounts](docs/MarginAccounts.md)
 - [MarginCalculation](docs/MarginCalculation.md)
 - [MarginCall](docs/MarginCall.md)
 - [MarginCallKey](docs/MarginCallKey.md)
 - [MarginCallReference](docs/MarginCallReference.md)
 - [MarginExplanation](docs/MarginExplanation.md)
 - [MarginExplanationComponent](docs/MarginExplanationComponent.md)
 - [MarginItem](docs/MarginItem.md)
 - [MarginLine](docs/MarginLine.md)
 - [MarginRounding](docs/MarginRounding.md)
 - [MarginRun](docs/MarginRun.md)
 - [MarginRunAllocation](docs/MarginRunAllocation.md)
 - [MarginRunIssue](docs/MarginRunIssue.md)
 - [MarginRunOptimisation](docs/MarginRunOptimisation.md)
 - [MarginRunRequest](docs/MarginRunRequest.md)
 - [MarginRunShard](docs/MarginRunShard.md)
 - [MarginSettlementLag](docs/MarginSettlementLag.md)
 - [MarkComplianceRunV3IncompleteRequest](docs/MarkComplianceRunV3IncompleteRequest.md)
 - [MarkToMarketConventions](docs/MarkToMarketConventions.md)
 - [MarketContext](docs/MarketContext.md)
 - [MarketContextSuppliers](docs/MarketContextSuppliers.md)
 - [MarketDataFieldConfiguration](docs/MarketDataFieldConfiguration.md)
 - [MarketDataKeyRule](docs/MarketDataKeyRule.md)
 - [MarketDataOptions](docs/MarketDataOptions.md)
 - [MarketDataOptionsType](docs/MarketDataOptionsType.md)
 - [MarketDataOverrides](docs/MarketDataOverrides.md)
 - [MarketDataSpecificRule](docs/MarketDataSpecificRule.md)
 - [MarketDataType](docs/MarketDataType.md)
 - [MarketObservableType](docs/MarketObservableType.md)
 - [MarketOptions](docs/MarketOptions.md)
 - [MarketQuote](docs/MarketQuote.md)
 - [MasteredInstrument](docs/MasteredInstrument.md)
 - [MatchCriterion](docs/MatchCriterion.md)
 - [MatchingRuleset](docs/MatchingRuleset.md)
 - [MaturityEvent](docs/MaturityEvent.md)
 - [MbsCouponEvent](docs/MbsCouponEvent.md)
 - [MbsInterestDeferralEvent](docs/MbsInterestDeferralEvent.md)
 - [MbsInterestShortfallEvent](docs/MbsInterestShortfallEvent.md)
 - [MbsMaturityEvent](docs/MbsMaturityEvent.md)
 - [MbsPrincipalEvent](docs/MbsPrincipalEvent.md)
 - [MbsPrincipalWriteOffEvent](docs/MbsPrincipalWriteOffEvent.md)
 - [MdkrGroupShiftDefinition](docs/MdkrGroupShiftDefinition.md)
 - [Membership](docs/Membership.md)
 - [MembershipAmendmentRequest](docs/MembershipAmendmentRequest.md)
 - [MembershipAmendmentResponse](docs/MembershipAmendmentResponse.md)
 - [MembershipAndStatus](docs/MembershipAndStatus.md)
 - [MergerEvent](docs/MergerEvent.md)
 - [MetadataFieldDefinition](docs/MetadataFieldDefinition.md)
 - [MetadataFieldsToAdd](docs/MetadataFieldsToAdd.md)
 - [MetadataFieldsToRemove](docs/MetadataFieldsToRemove.md)
 - [MetadataFieldsToUpdate](docs/MetadataFieldsToUpdate.md)
 - [MetricValue](docs/MetricValue.md)
 - [MissingMovementOption](docs/MissingMovementOption.md)
 - [MixedLotConstituentsElection](docs/MixedLotConstituentsElection.md)
 - [ModelOptionShiftDefinition](docs/ModelOptionShiftDefinition.md)
 - [ModelOptionShiftMode](docs/ModelOptionShiftMode.md)
 - [ModelOptions](docs/ModelOptions.md)
 - [ModelOptionsType](docs/ModelOptionsType.md)
 - [ModelPackage](docs/ModelPackage.md)
 - [ModelSelection](docs/ModelSelection.md)
 - [MoveOrdersToDifferentBlocksRequest](docs/MoveOrdersToDifferentBlocksRequest.md)
 - [MovedOrderToDifferentBlockResponse](docs/MovedOrderToDifferentBlockResponse.md)
 - [MovementConditionMatch](docs/MovementConditionMatch.md)
 - [MovementSettlementSummary](docs/MovementSettlementSummary.md)
 - [MovementType](docs/MovementType.md)
 - [MultiCurrencyAmounts](docs/MultiCurrencyAmounts.md)
 - [NamedPrice](docs/NamedPrice.md)
 - [NavActivityAdjustment](docs/NavActivityAdjustment.md)
 - [NavActivityAdjustmentResponse](docs/NavActivityAdjustmentResponse.md)
 - [NavActivityAdjustmentResponseType](docs/NavActivityAdjustmentResponseType.md)
 - [NavActivityAdjustmentType](docs/NavActivityAdjustmentType.md)
 - [NavReportEvent](docs/NavReportEvent.md)
 - [NavSettlementConfiguration](docs/NavSettlementConfiguration.md)
 - [NavSettlementConfigurationCategory](docs/NavSettlementConfigurationCategory.md)
 - [NavType](docs/NavType.md)
 - [NavTypeCatchUp](docs/NavTypeCatchUp.md)
 - [NavTypeDefinition](docs/NavTypeDefinition.md)
 - [NavTypeFallback](docs/NavTypeFallback.md)
 - [NavTypeHoldingsRequest](docs/NavTypeHoldingsRequest.md)
 - [NavTypeSelection](docs/NavTypeSelection.md)
 - [NettingRecommendation](docs/NettingRecommendation.md)
 - [NewInstrument](docs/NewInstrument.md)
 - [NextPeriodApportionment](docs/NextPeriodApportionment.md)
 - [NextPeriodApportionmentMember](docs/NextPeriodApportionmentMember.md)
 - [NextPeriodApportionmentNode](docs/NextPeriodApportionmentNode.md)
 - [NextValueInSequenceResponse](docs/NextValueInSequenceResponse.md)
 - [NoticeConvention](docs/NoticeConvention.md)
 - [NumericComparisonType](docs/NumericComparisonType.md)
 - [OddLotSalePurchaseEvent](docs/OddLotSalePurchaseEvent.md)
 - [OpaqueDependency](docs/OpaqueDependency.md)
 - [OpaqueMarketData](docs/OpaqueMarketData.md)
 - [OpaqueModelOptions](docs/OpaqueModelOptions.md)
 - [OpenCloseMovementQueryParameters](docs/OpenCloseMovementQueryParameters.md)
 - [OpenCloseMovementRecord](docs/OpenCloseMovementRecord.md)
 - [OpenEvent](docs/OpenEvent.md)
 - [OperandType](docs/OperandType.md)
 - [Operation](docs/Operation.md)
 - [OperationType](docs/OperationType.md)
 - [Operator](docs/Operator.md)
 - [OptionEntry](docs/OptionEntry.md)
 - [OptionExerciseCashEvent](docs/OptionExerciseCashEvent.md)
 - [OptionExerciseElection](docs/OptionExerciseElection.md)
 - [OptionExercisePhysicalEvent](docs/OptionExercisePhysicalEvent.md)
 - [OptionalitySchedule](docs/OptionalitySchedule.md)
 - [Order](docs/Order.md)
 - [OrderBreachHistory](docs/OrderBreachHistory.md)
 - [OrderBySpec](docs/OrderBySpec.md)
 - [OrderFlowConfiguration](docs/OrderFlowConfiguration.md)
 - [OrderGraphBlock](docs/OrderGraphBlock.md)
 - [OrderGraphBlockAllocationDetail](docs/OrderGraphBlockAllocationDetail.md)
 - [OrderGraphBlockAllocationSynopsis](docs/OrderGraphBlockAllocationSynopsis.md)
 - [OrderGraphBlockExecutionDetail](docs/OrderGraphBlockExecutionDetail.md)
 - [OrderGraphBlockExecutionSynopsis](docs/OrderGraphBlockExecutionSynopsis.md)
 - [OrderGraphBlockOrderDetail](docs/OrderGraphBlockOrderDetail.md)
 - [OrderGraphBlockOrderSynopsis](docs/OrderGraphBlockOrderSynopsis.md)
 - [OrderGraphBlockPlacementDetail](docs/OrderGraphBlockPlacementDetail.md)
 - [OrderGraphBlockPlacementSynopsis](docs/OrderGraphBlockPlacementSynopsis.md)
 - [OrderGraphBlockTransactionDetail](docs/OrderGraphBlockTransactionDetail.md)
 - [OrderGraphBlockTransactionSynopsis](docs/OrderGraphBlockTransactionSynopsis.md)
 - [OrderGraphPlacement](docs/OrderGraphPlacement.md)
 - [OrderGraphPlacementAllocationDetail](docs/OrderGraphPlacementAllocationDetail.md)
 - [OrderGraphPlacementAllocationSynopsis](docs/OrderGraphPlacementAllocationSynopsis.md)
 - [OrderGraphPlacementChildPlacementDetail](docs/OrderGraphPlacementChildPlacementDetail.md)
 - [OrderGraphPlacementExecutionDetail](docs/OrderGraphPlacementExecutionDetail.md)
 - [OrderGraphPlacementExecutionSynopsis](docs/OrderGraphPlacementExecutionSynopsis.md)
 - [OrderGraphPlacementOrderDetail](docs/OrderGraphPlacementOrderDetail.md)
 - [OrderGraphPlacementOrderSynopsis](docs/OrderGraphPlacementOrderSynopsis.md)
 - [OrderGraphPlacementPlacementSynopsis](docs/OrderGraphPlacementPlacementSynopsis.md)
 - [OrderInstruction](docs/OrderInstruction.md)
 - [OrderInstructionRequest](docs/OrderInstructionRequest.md)
 - [OrderInstructionSetRequest](docs/OrderInstructionSetRequest.md)
 - [OrderRequest](docs/OrderRequest.md)
 - [OrderRuleBreach](docs/OrderRuleBreach.md)
 - [OrderSetRequest](docs/OrderSetRequest.md)
 - [OrderUpdateRequest](docs/OrderUpdateRequest.md)
 - [OtcConfirmation](docs/OtcConfirmation.md)
 - [OutputTransaction](docs/OutputTransaction.md)
 - [OutputTransition](docs/OutputTransition.md)
 - [OverrideDefinitionRequest](docs/OverrideDefinitionRequest.md)
 - [OverrideDefinitionResponse](docs/OverrideDefinitionResponse.md)
 - [OverrideEntryResponse](docs/OverrideEntryResponse.md)
 - [OverrideVirtualTransactionsRequest](docs/OverrideVirtualTransactionsRequest.md)
 - [OversubscribeElection](docs/OversubscribeElection.md)
 - [PackAccount](docs/PackAccount.md)
 - [PackPostingRule](docs/PackPostingRule.md)
 - [PackRegisterDelta](docs/PackRegisterDelta.md)
 - [PackTransactionType](docs/PackTransactionType.md)
 - [PackTypeContract](docs/PackTypeContract.md)
 - [PackageRequest](docs/PackageRequest.md)
 - [PackageSetRequest](docs/PackageSetRequest.md)
 - [PagedResourceListOfAbor](docs/PagedResourceListOfAbor.md)
 - [PagedResourceListOfAborConfiguration](docs/PagedResourceListOfAborConfiguration.md)
 - [PagedResourceListOfAccount](docs/PagedResourceListOfAccount.md)
 - [PagedResourceListOfAddressKeyDefinition](docs/PagedResourceListOfAddressKeyDefinition.md)
 - [PagedResourceListOfAllocation](docs/PagedResourceListOfAllocation.md)
 - [PagedResourceListOfAllocationEvent](docs/PagedResourceListOfAllocationEvent.md)
 - [PagedResourceListOfAllocationMap](docs/PagedResourceListOfAllocationMap.md)
 - [PagedResourceListOfAmortisationRuleSet](docs/PagedResourceListOfAmortisationRuleSet.md)
 - [PagedResourceListOfBlock](docs/PagedResourceListOfBlock.md)
 - [PagedResourceListOfCalendar](docs/PagedResourceListOfCalendar.md)
 - [PagedResourceListOfChartOfAccounts](docs/PagedResourceListOfChartOfAccounts.md)
 - [PagedResourceListOfCheckDefinition](docs/PagedResourceListOfCheckDefinition.md)
 - [PagedResourceListOfCleardownModuleResponse](docs/PagedResourceListOfCleardownModuleResponse.md)
 - [PagedResourceListOfCleardownModuleRule](docs/PagedResourceListOfCleardownModuleRule.md)
 - [PagedResourceListOfClosedPeriod](docs/PagedResourceListOfClosedPeriod.md)
 - [PagedResourceListOfCollateralAgreement](docs/PagedResourceListOfCollateralAgreement.md)
 - [PagedResourceListOfCollateralSubstitution](docs/PagedResourceListOfCollateralSubstitution.md)
 - [PagedResourceListOfComplianceBreachV3Response](docs/PagedResourceListOfComplianceBreachV3Response.md)
 - [PagedResourceListOfComplianceRuleResponse](docs/PagedResourceListOfComplianceRuleResponse.md)
 - [PagedResourceListOfComplianceRuleV3Response](docs/PagedResourceListOfComplianceRuleV3Response.md)
 - [PagedResourceListOfComplianceRunInfoV2](docs/PagedResourceListOfComplianceRunInfoV2.md)
 - [PagedResourceListOfComplianceRunV3Info](docs/PagedResourceListOfComplianceRunV3Info.md)
 - [PagedResourceListOfComplianceRunV3PortfolioResultInfo](docs/PagedResourceListOfComplianceRunV3PortfolioResultInfo.md)
 - [PagedResourceListOfComplianceTemplate](docs/PagedResourceListOfComplianceTemplate.md)
 - [PagedResourceListOfCorporateActionSource](docs/PagedResourceListOfCorporateActionSource.md)
 - [PagedResourceListOfCurrencyGroupResponse](docs/PagedResourceListOfCurrencyGroupResponse.md)
 - [PagedResourceListOfCustodianAccount](docs/PagedResourceListOfCustodianAccount.md)
 - [PagedResourceListOfCustomEntityDefinition](docs/PagedResourceListOfCustomEntityDefinition.md)
 - [PagedResourceListOfCustomEntityResponse](docs/PagedResourceListOfCustomEntityResponse.md)
 - [PagedResourceListOfCustomEntityType](docs/PagedResourceListOfCustomEntityType.md)
 - [PagedResourceListOfCutLabelDefinition](docs/PagedResourceListOfCutLabelDefinition.md)
 - [PagedResourceListOfDataTypeSummary](docs/PagedResourceListOfDataTypeSummary.md)
 - [PagedResourceListOfDeemedDisposalDefinition](docs/PagedResourceListOfDeemedDisposalDefinition.md)
 - [PagedResourceListOfDialectId](docs/PagedResourceListOfDialectId.md)
 - [PagedResourceListOfDiaryEntry](docs/PagedResourceListOfDiaryEntry.md)
 - [PagedResourceListOfEligibleCollateralSchedule](docs/PagedResourceListOfEligibleCollateralSchedule.md)
 - [PagedResourceListOfExecution](docs/PagedResourceListOfExecution.md)
 - [PagedResourceListOfFacility](docs/PagedResourceListOfFacility.md)
 - [PagedResourceListOfFee](docs/PagedResourceListOfFee.md)
 - [PagedResourceListOfFeeType](docs/PagedResourceListOfFeeType.md)
 - [PagedResourceListOfFund](docs/PagedResourceListOfFund.md)
 - [PagedResourceListOfFundCalendarEntries](docs/PagedResourceListOfFundCalendarEntries.md)
 - [PagedResourceListOfFundCalendarEntry](docs/PagedResourceListOfFundCalendarEntry.md)
 - [PagedResourceListOfFundConfiguration](docs/PagedResourceListOfFundConfiguration.md)
 - [PagedResourceListOfFundStructure](docs/PagedResourceListOfFundStructure.md)
 - [PagedResourceListOfGeneralLedgerProfileResponse](docs/PagedResourceListOfGeneralLedgerProfileResponse.md)
 - [PagedResourceListOfGetAddressKeyAliasResponse](docs/PagedResourceListOfGetAddressKeyAliasResponse.md)
 - [PagedResourceListOfGetScenarioResponse](docs/PagedResourceListOfGetScenarioResponse.md)
 - [PagedResourceListOfGetSubscriptionResponse](docs/PagedResourceListOfGetSubscriptionResponse.md)
 - [PagedResourceListOfGroupReconciliationComparisonResult](docs/PagedResourceListOfGroupReconciliationComparisonResult.md)
 - [PagedResourceListOfGroupReconciliationComparisonRuleset](docs/PagedResourceListOfGroupReconciliationComparisonRuleset.md)
 - [PagedResourceListOfGroupReconciliationDefinition](docs/PagedResourceListOfGroupReconciliationDefinition.md)
 - [PagedResourceListOfHoldingEntitlement](docs/PagedResourceListOfHoldingEntitlement.md)
 - [PagedResourceListOfIdentifierDefinition](docs/PagedResourceListOfIdentifierDefinition.md)
 - [PagedResourceListOfInstrument](docs/PagedResourceListOfInstrument.md)
 - [PagedResourceListOfInstrumentEventHolder](docs/PagedResourceListOfInstrumentEventHolder.md)
 - [PagedResourceListOfInstrumentEventInstruction](docs/PagedResourceListOfInstrumentEventInstruction.md)
 - [PagedResourceListOfItemAndWorkspace](docs/PagedResourceListOfItemAndWorkspace.md)
 - [PagedResourceListOfLegalEntity](docs/PagedResourceListOfLegalEntity.md)
 - [PagedResourceListOfMarginCall](docs/PagedResourceListOfMarginCall.md)
 - [PagedResourceListOfMarginLine](docs/PagedResourceListOfMarginLine.md)
 - [PagedResourceListOfMarginRun](docs/PagedResourceListOfMarginRun.md)
 - [PagedResourceListOfMatchingRuleset](docs/PagedResourceListOfMatchingRuleset.md)
 - [PagedResourceListOfNettingRecommendation](docs/PagedResourceListOfNettingRecommendation.md)
 - [PagedResourceListOfOrder](docs/PagedResourceListOfOrder.md)
 - [PagedResourceListOfOrderBreachHistory](docs/PagedResourceListOfOrderBreachHistory.md)
 - [PagedResourceListOfOrderGraphBlock](docs/PagedResourceListOfOrderGraphBlock.md)
 - [PagedResourceListOfOrderGraphPlacement](docs/PagedResourceListOfOrderGraphPlacement.md)
 - [PagedResourceListOfOrderInstruction](docs/PagedResourceListOfOrderInstruction.md)
 - [PagedResourceListOfPackage](docs/PagedResourceListOfPackage.md)
 - [PagedResourceListOfParticipation](docs/PagedResourceListOfParticipation.md)
 - [PagedResourceListOfPartnerAllocationTableSummary](docs/PagedResourceListOfPartnerAllocationTableSummary.md)
 - [PagedResourceListOfPaymentInstruction](docs/PagedResourceListOfPaymentInstruction.md)
 - [PagedResourceListOfPerson](docs/PagedResourceListOfPerson.md)
 - [PagedResourceListOfPlacement](docs/PagedResourceListOfPlacement.md)
 - [PagedResourceListOfPortfolioGroup](docs/PagedResourceListOfPortfolioGroup.md)
 - [PagedResourceListOfPortfolioGroupSearchResult](docs/PagedResourceListOfPortfolioGroupSearchResult.md)
 - [PagedResourceListOfPortfolioSearchResult](docs/PagedResourceListOfPortfolioSearchResult.md)
 - [PagedResourceListOfPostingModuleResponse](docs/PagedResourceListOfPostingModuleResponse.md)
 - [PagedResourceListOfPostingModuleRuleResponse](docs/PagedResourceListOfPostingModuleRuleResponse.md)
 - [PagedResourceListOfProcessingGroup](docs/PagedResourceListOfProcessingGroup.md)
 - [PagedResourceListOfPropertyDefinition](docs/PagedResourceListOfPropertyDefinition.md)
 - [PagedResourceListOfPropertyDefinitionSearchResult](docs/PagedResourceListOfPropertyDefinitionSearchResult.md)
 - [PagedResourceListOfRecDefinition](docs/PagedResourceListOfRecDefinition.md)
 - [PagedResourceListOfRecInstance](docs/PagedResourceListOfRecInstance.md)
 - [PagedResourceListOfRecResult](docs/PagedResourceListOfRecResult.md)
 - [PagedResourceListOfRecResultSet](docs/PagedResourceListOfRecResultSet.md)
 - [PagedResourceListOfRecResultStreakMember](docs/PagedResourceListOfRecResultStreakMember.md)
 - [PagedResourceListOfReconciliation](docs/PagedResourceListOfReconciliation.md)
 - [PagedResourceListOfReferenceListResponse](docs/PagedResourceListOfReferenceListResponse.md)
 - [PagedResourceListOfRelationalDataPointResponse](docs/PagedResourceListOfRelationalDataPointResponse.md)
 - [PagedResourceListOfRelationalDatasetDefinition](docs/PagedResourceListOfRelationalDatasetDefinition.md)
 - [PagedResourceListOfRelationshipDefinition](docs/PagedResourceListOfRelationshipDefinition.md)
 - [PagedResourceListOfResourceRecord](docs/PagedResourceListOfResourceRecord.md)
 - [PagedResourceListOfSequenceDefinition](docs/PagedResourceListOfSequenceDefinition.md)
 - [PagedResourceListOfStagedModification](docs/PagedResourceListOfStagedModification.md)
 - [PagedResourceListOfStagedModificationsRequestedChangeInterval](docs/PagedResourceListOfStagedModificationsRequestedChangeInterval.md)
 - [PagedResourceListOfStagingRuleSet](docs/PagedResourceListOfStagingRuleSet.md)
 - [PagedResourceListOfTaxChange](docs/PagedResourceListOfTaxChange.md)
 - [PagedResourceListOfTaxCostRecord](docs/PagedResourceListOfTaxCostRecord.md)
 - [PagedResourceListOfTaxpayerScope](docs/PagedResourceListOfTaxpayerScope.md)
 - [PagedResourceListOfTimeline](docs/PagedResourceListOfTimeline.md)
 - [PagedResourceListOfTransactionTemplate](docs/PagedResourceListOfTransactionTemplate.md)
 - [PagedResourceListOfTransactionTemplateSpecification](docs/PagedResourceListOfTransactionTemplateSpecification.md)
 - [PagedResourceListOfTranslationScriptId](docs/PagedResourceListOfTranslationScriptId.md)
 - [PagedResourceListOfValuationAddressKeyTemplate](docs/PagedResourceListOfValuationAddressKeyTemplate.md)
 - [PagedResourceListOfValuationPointInstrument](docs/PagedResourceListOfValuationPointInstrument.md)
 - [PagedResourceListOfValuationPointInstrumentEvent](docs/PagedResourceListOfValuationPointInstrumentEvent.md)
 - [PagedResourceListOfValuationPointOverview](docs/PagedResourceListOfValuationPointOverview.md)
 - [PagedResourceListOfVersion](docs/PagedResourceListOfVersion.md)
 - [PagedResourceListOfVirtualRow](docs/PagedResourceListOfVirtualRow.md)
 - [PagedResourceListOfWithholdingTaxConfiguration](docs/PagedResourceListOfWithholdingTaxConfiguration.md)
 - [PagedResourceListOfWithholdingTaxDataset](docs/PagedResourceListOfWithholdingTaxDataset.md)
 - [PagedResourceListOfWorkspace](docs/PagedResourceListOfWorkspace.md)
 - [PagedResourceListOfWorkspaceItem](docs/PagedResourceListOfWorkspaceItem.md)
 - [PariPassuEvent](docs/PariPassuEvent.md)
 - [PartialCallEvent](docs/PartialCallEvent.md)
 - [PartialClosureConstituent](docs/PartialClosureConstituent.md)
 - [PartialDefeasanceEvent](docs/PartialDefeasanceEvent.md)
 - [PartialRedemptionWithoutReductionOfNominalValueEvent](docs/PartialRedemptionWithoutReductionOfNominalValueEvent.md)
 - [Participation](docs/Participation.md)
 - [ParticipationRequest](docs/ParticipationRequest.md)
 - [ParticipationSetRequest](docs/ParticipationSetRequest.md)
 - [PartnerAllocation](docs/PartnerAllocation.md)
 - [PartnerAllocationPool](docs/PartnerAllocationPool.md)
 - [PartnerAllocationPoolSources](docs/PartnerAllocationPoolSources.md)
 - [PartnerAllocationRunRequest](docs/PartnerAllocationRunRequest.md)
 - [PartnerAllocationRunResult](docs/PartnerAllocationRunResult.md)
 - [PartnerAllocationTable](docs/PartnerAllocationTable.md)
 - [PartnerAllocationTableBucketOutcome](docs/PartnerAllocationTableBucketOutcome.md)
 - [PartnerAllocationTableContentRequest](docs/PartnerAllocationTableContentRequest.md)
 - [PartnerAllocationTableDryRunResult](docs/PartnerAllocationTableDryRunResult.md)
 - [PartnerAllocationTableRequest](docs/PartnerAllocationTableRequest.md)
 - [PartnerAllocationTableRow](docs/PartnerAllocationTableRow.md)
 - [PartnerAllocationTableSummary](docs/PartnerAllocationTableSummary.md)
 - [PartnerCapitalAccount](docs/PartnerCapitalAccount.md)
 - [PartnerCapitalAccountMemo](docs/PartnerCapitalAccountMemo.md)
 - [PartnerCapitalAccountRow](docs/PartnerCapitalAccountRow.md)
 - [PartnerCapitalAccountRowDetail](docs/PartnerCapitalAccountRowDetail.md)
 - [PartnerInterestShare](docs/PartnerInterestShare.md)
 - [PartnerPerformance](docs/PartnerPerformance.md)
 - [PartnerPerformanceCashFlow](docs/PartnerPerformanceCashFlow.md)
 - [PartnerPerformanceMeasures](docs/PartnerPerformanceMeasures.md)
 - [PartnerStatement](docs/PartnerStatement.md)
 - [PartnerStatementDiff](docs/PartnerStatementDiff.md)
 - [PartnerStatementLine](docs/PartnerStatementLine.md)
 - [PartnerStatementLineDifference](docs/PartnerStatementLineDifference.md)
 - [PartnerStatementRequest](docs/PartnerStatementRequest.md)
 - [PartnershipAccountingConfiguration](docs/PartnershipAccountingConfiguration.md)
 - [PartnershipAccountingValuationPointData](docs/PartnershipAccountingValuationPointData.md)
 - [PartnershipAllocationProblem](docs/PartnershipAllocationProblem.md)
 - [PartnershipConfigPack](docs/PartnershipConfigPack.md)
 - [PartnershipTypeCheckResult](docs/PartnershipTypeCheckResult.md)
 - [PartnershipTypeDifference](docs/PartnershipTypeDifference.md)
 - [PartyTerms](docs/PartyTerms.md)
 - [PaymentDetailsApplicableEntity](docs/PaymentDetailsApplicableEntity.md)
 - [PaymentDetailsReference](docs/PaymentDetailsReference.md)
 - [PaymentDetailsReferenceResponse](docs/PaymentDetailsReferenceResponse.md)
 - [PaymentDetailsSeriesIdentifiers](docs/PaymentDetailsSeriesIdentifiers.md)
 - [PaymentDiaryFailureMode](docs/PaymentDiaryFailureMode.md)
 - [PaymentInKindEvent](docs/PaymentInKindEvent.md)
 - [PaymentInstruction](docs/PaymentInstruction.md)
 - [PaymentInstructionRequest](docs/PaymentInstructionRequest.md)
 - [PaymentInstructionStatus](docs/PaymentInstructionStatus.md)
 - [PaymentInstructionStatusTransitionRequest](docs/PaymentInstructionStatusTransitionRequest.md)
 - [PaymentInstructionsResponse](docs/PaymentInstructionsResponse.md)
 - [PaymentRecordReference](docs/PaymentRecordReference.md)
 - [PercentCheckStep](docs/PercentCheckStep.md)
 - [PercentCheckStepRequest](docs/PercentCheckStepRequest.md)
 - [PerformanceReturn](docs/PerformanceReturn.md)
 - [PerformanceReturnsMetric](docs/PerformanceReturnsMetric.md)
 - [PeriodDiaryEntriesReopenedResponse](docs/PeriodDiaryEntriesReopenedResponse.md)
 - [PeriodType](docs/PeriodType.md)
 - [PerpetualEntityState](docs/PerpetualEntityState.md)
 - [PerpetualProperty](docs/PerpetualProperty.md)
 - [Person](docs/Person.md)
 - [PikBondCashCouponEvent](docs/PikBondCashCouponEvent.md)
 - [PikBondCouponEvent](docs/PikBondCouponEvent.md)
 - [PikBondInterestCapitalisationEvent](docs/PikBondInterestCapitalisationEvent.md)
 - [PikBondInterestEvent](docs/PikBondInterestEvent.md)
 - [PikBondPrincipalEvent](docs/PikBondPrincipalEvent.md)
 - [PikElection](docs/PikElection.md)
 - [PikSchedule](docs/PikSchedule.md)
 - [PlaceBlocksRequest](docs/PlaceBlocksRequest.md)
 - [Placement](docs/Placement.md)
 - [PlacementAllocationsToSave](docs/PlacementAllocationsToSave.md)
 - [PlacementRequest](docs/PlacementRequest.md)
 - [PlacementSetRequest](docs/PlacementSetRequest.md)
 - [PlacementUpdateRequest](docs/PlacementUpdateRequest.md)
 - [PnlJournalEntryLine](docs/PnlJournalEntryLine.md)
 - [PopulateResultProperty](docs/PopulateResultProperty.md)
 - [Portfolio](docs/Portfolio.md)
 - [PortfolioCashFlow](docs/PortfolioCashFlow.md)
 - [PortfolioCashLadder](docs/PortfolioCashLadder.md)
 - [PortfolioContentsRecDefinitionDetails](docs/PortfolioContentsRecDefinitionDetails.md)
 - [PortfolioDetails](docs/PortfolioDetails.md)
 - [PortfolioEntity](docs/PortfolioEntity.md)
 - [PortfolioEntityId](docs/PortfolioEntityId.md)
 - [PortfolioEntityIdWithDetails](docs/PortfolioEntityIdWithDetails.md)
 - [PortfolioGroup](docs/PortfolioGroup.md)
 - [PortfolioGroupIdComplianceParameter](docs/PortfolioGroupIdComplianceParameter.md)
 - [PortfolioGroupIdList](docs/PortfolioGroupIdList.md)
 - [PortfolioGroupIdListComplianceParameter](docs/PortfolioGroupIdListComplianceParameter.md)
 - [PortfolioGroupProperties](docs/PortfolioGroupProperties.md)
 - [PortfolioGroupSearchResult](docs/PortfolioGroupSearchResult.md)
 - [PortfolioHolding](docs/PortfolioHolding.md)
 - [PortfolioHoldingDataset](docs/PortfolioHoldingDataset.md)
 - [PortfolioHoldingEntitlementRequest](docs/PortfolioHoldingEntitlementRequest.md)
 - [PortfolioHoldingResult](docs/PortfolioHoldingResult.md)
 - [PortfolioHoldingWashSale](docs/PortfolioHoldingWashSale.md)
 - [PortfolioId](docs/PortfolioId.md)
 - [PortfolioIdComplianceParameter](docs/PortfolioIdComplianceParameter.md)
 - [PortfolioIdList](docs/PortfolioIdList.md)
 - [PortfolioIdListComplianceParameter](docs/PortfolioIdListComplianceParameter.md)
 - [PortfolioProperties](docs/PortfolioProperties.md)
 - [PortfolioReconciliationRequest](docs/PortfolioReconciliationRequest.md)
 - [PortfolioResultDataKeyRule](docs/PortfolioResultDataKeyRule.md)
 - [PortfolioReturnBreakdown](docs/PortfolioReturnBreakdown.md)
 - [PortfolioSearchResult](docs/PortfolioSearchResult.md)
 - [PortfolioSettlementConfiguration](docs/PortfolioSettlementConfiguration.md)
 - [PortfolioSettlementInstruction](docs/PortfolioSettlementInstruction.md)
 - [PortfolioSettlementInstructionAdjustment](docs/PortfolioSettlementInstructionAdjustment.md)
 - [PortfolioTimeZoneConventions](docs/PortfolioTimeZoneConventions.md)
 - [PortfolioTradeTicket](docs/PortfolioTradeTicket.md)
 - [PortfolioTransaction](docs/PortfolioTransaction.md)
 - [PortfolioTransactionAdjustment](docs/PortfolioTransactionAdjustment.md)
 - [PortfolioTransactionDataset](docs/PortfolioTransactionDataset.md)
 - [PortfolioTransactionResult](docs/PortfolioTransactionResult.md)
 - [PortfolioType](docs/PortfolioType.md)
 - [PortfolioWeight](docs/PortfolioWeight.md)
 - [PortfolioWithWarnings](docs/PortfolioWithWarnings.md)
 - [PortfolioWithoutHref](docs/PortfolioWithoutHref.md)
 - [PortfoliosReconciliationRequest](docs/PortfoliosReconciliationRequest.md)
 - [PostCloseActivitiesRequest](docs/PostCloseActivitiesRequest.md)
 - [PostCloseActivity](docs/PostCloseActivity.md)
 - [PostingModuleDetails](docs/PostingModuleDetails.md)
 - [PostingModuleRequest](docs/PostingModuleRequest.md)
 - [PostingModuleResponse](docs/PostingModuleResponse.md)
 - [PostingModuleRule](docs/PostingModuleRule.md)
 - [PostingModuleRuleResponse](docs/PostingModuleRuleResponse.md)
 - [PostingModuleRulesUpdatedResponse](docs/PostingModuleRulesUpdatedResponse.md)
 - [PreTradeConfiguration](docs/PreTradeConfiguration.md)
 - [PreferredShare](docs/PreferredShare.md)
 - [PreferredShareAllOfIdentifiers](docs/PreferredShareAllOfIdentifiers.md)
 - [Premium](docs/Premium.md)
 - [PresentationConfiguration](docs/PresentationConfiguration.md)
 - [PreviewAllocationsRequest](docs/PreviewAllocationsRequest.md)
 - [PreviewBlocksRequest](docs/PreviewBlocksRequest.md)
 - [PreviousFundCalendarEntry](docs/PreviousFundCalendarEntry.md)
 - [PreviousFundValuationPointData](docs/PreviousFundValuationPointData.md)
 - [PreviousNAV](docs/PreviousNAV.md)
 - [PreviousShareClassBreakdown](docs/PreviousShareClassBreakdown.md)
 - [PreviousValuationPoint](docs/PreviousValuationPoint.md)
 - [PriceShiftDefinition](docs/PriceShiftDefinition.md)
 - [PriceShiftMode](docs/PriceShiftMode.md)
 - [PricingContext](docs/PricingContext.md)
 - [PricingMethodology](docs/PricingMethodology.md)
 - [PricingMethodologyAudit](docs/PricingMethodologyAudit.md)
 - [PricingMethodologyEngineProposal](docs/PricingMethodologyEngineProposal.md)
 - [PricingMethodologyOverride](docs/PricingMethodologyOverride.md)
 - [PricingMethodologyOverrideRequest](docs/PricingMethodologyOverrideRequest.md)
 - [PricingMethodologyOverrideTier](docs/PricingMethodologyOverrideTier.md)
 - [PricingMethodologyResult](docs/PricingMethodologyResult.md)
 - [PricingModel](docs/PricingModel.md)
 - [PricingOptions](docs/PricingOptions.md)
 - [PrimarySchedule](docs/PrimarySchedule.md)
 - [PriorityIssueEvent](docs/PriorityIssueEvent.md)
 - [ProcessedCommand](docs/ProcessedCommand.md)
 - [ProcessingGroup](docs/ProcessingGroup.md)
 - [ProcessingGroupExtraNavPoint](docs/ProcessingGroupExtraNavPoint.md)
 - [ProcessingGroupMemberOverride](docs/ProcessingGroupMemberOverride.md)
 - [ProcessingGroupNavPoint](docs/ProcessingGroupNavPoint.md)
 - [ProcessingGroupNavPointMember](docs/ProcessingGroupNavPointMember.md)
 - [ProcessingGroupNavPoints](docs/ProcessingGroupNavPoints.md)
 - [ProcessingGroupNextScheduledDetails](docs/ProcessingGroupNextScheduledDetails.md)
 - [ProcessingGroupRequest](docs/ProcessingGroupRequest.md)
 - [ProcessingGroupSchedule](docs/ProcessingGroupSchedule.md)
 - [ProcessingGroupWorkflowLinkStatus](docs/ProcessingGroupWorkflowLinkStatus.md)
 - [Property](docs/Property.md)
 - [PropertyDefinition](docs/PropertyDefinition.md)
 - [PropertyDefinitionEntity](docs/PropertyDefinitionEntity.md)
 - [PropertyDefinitionSearchResult](docs/PropertyDefinitionSearchResult.md)
 - [PropertyDefinitionType](docs/PropertyDefinitionType.md)
 - [PropertyDomain](docs/PropertyDomain.md)
 - [PropertyFilter](docs/PropertyFilter.md)
 - [PropertyInterval](docs/PropertyInterval.md)
 - [PropertyIntervalTimeSeries](docs/PropertyIntervalTimeSeries.md)
 - [PropertyKeyComplianceParameter](docs/PropertyKeyComplianceParameter.md)
 - [PropertyKeyListComplianceParameter](docs/PropertyKeyListComplianceParameter.md)
 - [PropertyLifeTime](docs/PropertyLifeTime.md)
 - [PropertyList](docs/PropertyList.md)
 - [PropertyListComplianceParameter](docs/PropertyListComplianceParameter.md)
 - [PropertyReferenceDataValue](docs/PropertyReferenceDataValue.md)
 - [PropertySchema](docs/PropertySchema.md)
 - [PropertyType](docs/PropertyType.md)
 - [PropertyValue](docs/PropertyValue.md)
 - [PropertyValueEquals](docs/PropertyValueEquals.md)
 - [PropertyValueIn](docs/PropertyValueIn.md)
 - [ProposedBlockAndOrders](docs/ProposedBlockAndOrders.md)
 - [ProtectionPayoutCashFlowEvent](docs/ProtectionPayoutCashFlowEvent.md)
 - [PutRedemptionEvent](docs/PutRedemptionEvent.md)
 - [QualifierDefinition](docs/QualifierDefinition.md)
 - [QualifierDefinitionRequest](docs/QualifierDefinitionRequest.md)
 - [QualifyingInvestmentsCrossing](docs/QualifyingInvestmentsCrossing.md)
 - [QualifyingInvestmentsHistory](docs/QualifyingInvestmentsHistory.md)
 - [QualifyingInvestmentsObservation](docs/QualifyingInvestmentsObservation.md)
 - [QuantityInstructed](docs/QuantityInstructed.md)
 - [QueryApplicableHoldingEntitlementsRequest](docs/QueryApplicableHoldingEntitlementsRequest.md)
 - [QueryApplicableInstrumentEventsRequest](docs/QueryApplicableInstrumentEventsRequest.md)
 - [QueryBucketCashFlowDrillDownRequest](docs/QueryBucketCashFlowDrillDownRequest.md)
 - [QueryBucketedCashFlowsRequest](docs/QueryBucketedCashFlowsRequest.md)
 - [QueryCashFlowsRequest](docs/QueryCashFlowsRequest.md)
 - [QueryFundCashStatementParameters](docs/QueryFundCashStatementParameters.md)
 - [QueryInstrumentEventsRequest](docs/QueryInstrumentEventsRequest.md)
 - [QueryRelationalDatasetRequest](docs/QueryRelationalDatasetRequest.md)
 - [QueryTradeTicketsRequest](docs/QueryTradeTicketsRequest.md)
 - [QueryWithholdingTaxClaimCorrectionsRequest](docs/QueryWithholdingTaxClaimCorrectionsRequest.md)
 - [QueryWithholdingTaxClaimsRequest](docs/QueryWithholdingTaxClaimsRequest.md)
 - [QueryableKey](docs/QueryableKey.md)
 - [QueryableKeysForMetricsRequest](docs/QueryableKeysForMetricsRequest.md)
 - [QueryableKeysForMetricsResponse](docs/QueryableKeysForMetricsResponse.md)
 - [Quote](docs/Quote.md)
 - [QuoteAccessMetadataRule](docs/QuoteAccessMetadataRule.md)
 - [QuoteAccessMetadataRuleId](docs/QuoteAccessMetadataRuleId.md)
 - [QuoteActivity](docs/QuoteActivity.md)
 - [QuoteActivityAdjustment](docs/QuoteActivityAdjustment.md)
 - [QuoteDependency](docs/QuoteDependency.md)
 - [QuoteId](docs/QuoteId.md)
 - [QuoteInstrumentIdType](docs/QuoteInstrumentIdType.md)
 - [QuoteMetadataFilter](docs/QuoteMetadataFilter.md)
 - [QuoteSeriesId](docs/QuoteSeriesId.md)
 - [QuoteType](docs/QuoteType.md)
 - [RankMarginCallRequest](docs/RankMarginCallRequest.md)
 - [RateBreakdownComponent](docs/RateBreakdownComponent.md)
 - [RateCurveShiftDefinition](docs/RateCurveShiftDefinition.md)
 - [RateCurveShiftMode](docs/RateCurveShiftMode.md)
 - [RateCurveShiftScale](docs/RateCurveShiftScale.md)
 - [RawVendorEvent](docs/RawVendorEvent.md)
 - [ReOpenPeriodDiaryEntryRequest](docs/ReOpenPeriodDiaryEntryRequest.md)
 - [ReactivatedNavTypesResponse](docs/ReactivatedNavTypesResponse.md)
 - [RealisedGainLoss](docs/RealisedGainLoss.md)
 - [RealisedGainLossChargeableGains](docs/RealisedGainLossChargeableGains.md)
 - [RealisedGainLossMatchedLot](docs/RealisedGainLossMatchedLot.md)
 - [RealisedGainLossRecognition](docs/RealisedGainLossRecognition.md)
 - [RealisedGainLossWashSale](docs/RealisedGainLossWashSale.md)
 - [RealisedGainLossWashSalePart](docs/RealisedGainLossWashSalePart.md)
 - [RealisedGainLossWashSaleReplacement](docs/RealisedGainLossWashSaleReplacement.md)
 - [RecActivitySinceEffectiveAt](docs/RecActivitySinceEffectiveAt.md)
 - [RecActivityWindow](docs/RecActivityWindow.md)
 - [RecAdoptedResultCounts](docs/RecAdoptedResultCounts.md)
 - [RecAgedResult](docs/RecAgedResult.md)
 - [RecApprovalDecision](docs/RecApprovalDecision.md)
 - [RecAsAtPolicy](docs/RecAsAtPolicy.md)
 - [RecBusinessDayLookbackSide](docs/RecBusinessDayLookbackSide.md)
 - [RecCapability](docs/RecCapability.md)
 - [RecClosedExceptionCounts](docs/RecClosedExceptionCounts.md)
 - [RecClosedPeriodReference](docs/RecClosedPeriodReference.md)
 - [RecClosedPeriods](docs/RecClosedPeriods.md)
 - [RecDatasetSchema](docs/RecDatasetSchema.md)
 - [RecDatasetSchemas](docs/RecDatasetSchemas.md)
 - [RecDatePolicy](docs/RecDatePolicy.md)
 - [RecDatesReconciled](docs/RecDatesReconciled.md)
 - [RecDefByTaxLots](docs/RecDefByTaxLots.md)
 - [RecDefCurrencies](docs/RecDefCurrencies.md)
 - [RecDefRecipeIds](docs/RecDefRecipeIds.md)
 - [RecDefRuleset](docs/RecDefRuleset.md)
 - [RecDefSideNames](docs/RecDefSideNames.md)
 - [RecDefSource](docs/RecDefSource.md)
 - [RecDefinition](docs/RecDefinition.md)
 - [RecDefinitionDetails](docs/RecDefinitionDetails.md)
 - [RecExceptionCountByClosureType](docs/RecExceptionCountByClosureType.md)
 - [RecExceptionCountByResultType](docs/RecExceptionCountByResultType.md)
 - [RecExecution](docs/RecExecution.md)
 - [RecInstance](docs/RecInstance.md)
 - [RecInstanceId](docs/RecInstanceId.md)
 - [RecInstanceNextAbsent](docs/RecInstanceNextAbsent.md)
 - [RecInstanceSummary](docs/RecInstanceSummary.md)
 - [RecLinkedBy](docs/RecLinkedBy.md)
 - [RecLinkedResult](docs/RecLinkedResult.md)
 - [RecLinkedResultInstance](docs/RecLinkedResultInstance.md)
 - [RecMatchCountByResultType](docs/RecMatchCountByResultType.md)
 - [RecMatchCounts](docs/RecMatchCounts.md)
 - [RecOpenExceptionCounts](docs/RecOpenExceptionCounts.md)
 - [RecRequestedResultRevision](docs/RecRequestedResultRevision.md)
 - [RecRequiredApproval](docs/RecRequiredApproval.md)
 - [RecResult](docs/RecResult.md)
 - [RecResultAdoptedBy](docs/RecResultAdoptedBy.md)
 - [RecResultAssignmentUpdate](docs/RecResultAssignmentUpdate.md)
 - [RecResultCountByReviewStatus](docs/RecResultCountByReviewStatus.md)
 - [RecResultCounts](docs/RecResultCounts.md)
 - [RecResultCustomEntityItem](docs/RecResultCustomEntityItem.md)
 - [RecResultDecisionGroup](docs/RecResultDecisionGroup.md)
 - [RecResultDecisionUpdate](docs/RecResultDecisionUpdate.md)
 - [RecResultException](docs/RecResultException.md)
 - [RecResultExternalIdentifiersItem](docs/RecResultExternalIdentifiersItem.md)
 - [RecResultHoldingImpact](docs/RecResultHoldingImpact.md)
 - [RecResultHoldingItem](docs/RecResultHoldingItem.md)
 - [RecResultItem](docs/RecResultItem.md)
 - [RecResultItemDetails](docs/RecResultItemDetails.md)
 - [RecResultLinkKey](docs/RecResultLinkKey.md)
 - [RecResultRelationalDataItem](docs/RecResultRelationalDataItem.md)
 - [RecResultResourceIdItem](docs/RecResultResourceIdItem.md)
 - [RecResultReview](docs/RecResultReview.md)
 - [RecResultReviewingInstance](docs/RecResultReviewingInstance.md)
 - [RecResultSet](docs/RecResultSet.md)
 - [RecResultSetApprovalDecisionRequest](docs/RecResultSetApprovalDecisionRequest.md)
 - [RecResultSettlementActivityItem](docs/RecResultSettlementActivityItem.md)
 - [RecResultStreak](docs/RecResultStreak.md)
 - [RecResultStreakComment](docs/RecResultStreakComment.md)
 - [RecResultStreakMember](docs/RecResultStreakMember.md)
 - [RecResultStreakPredecessor](docs/RecResultStreakPredecessor.md)
 - [RecResultSubStreak](docs/RecResultSubStreak.md)
 - [RecResultTransactionItem](docs/RecResultTransactionItem.md)
 - [RecReview](docs/RecReview.md)
 - [RecReviewConfiguration](docs/RecReviewConfiguration.md)
 - [RecReviewPreviousInstances](docs/RecReviewPreviousInstances.md)
 - [RecReviewRequiredApproval](docs/RecReviewRequiredApproval.md)
 - [RecReviewRequirementRule](docs/RecReviewRequirementRule.md)
 - [RecRunLog](docs/RecRunLog.md)
 - [RecRunLogEntry](docs/RecRunLogEntry.md)
 - [RecSubmission](docs/RecSubmission.md)
 - [RecSupersededRun](docs/RecSupersededRun.md)
 - [RecTimeOfDay](docs/RecTimeOfDay.md)
 - [RecUserComment](docs/RecUserComment.md)
 - [RecallableCapitalExpiryEvent](docs/RecallableCapitalExpiryEvent.md)
 - [RecipeBlock](docs/RecipeBlock.md)
 - [RecipeComposer](docs/RecipeComposer.md)
 - [RecipeProvenance](docs/RecipeProvenance.md)
 - [RecipeValue](docs/RecipeValue.md)
 - [RecloseClosedPeriodRequest](docs/RecloseClosedPeriodRequest.md)
 - [RecloseClosedPeriodResponse](docs/RecloseClosedPeriodResponse.md)
 - [ReclosedClosedPeriod](docs/ReclosedClosedPeriod.md)
 - [RecognisedLotAmortisation](docs/RecognisedLotAmortisation.md)
 - [RecombineStep](docs/RecombineStep.md)
 - [RecommendedSortBy](docs/RecommendedSortBy.md)
 - [ReconcileDateTimeRule](docs/ReconcileDateTimeRule.md)
 - [ReconcileNumericRule](docs/ReconcileNumericRule.md)
 - [ReconcileStringRule](docs/ReconcileStringRule.md)
 - [ReconciledTransaction](docs/ReconciledTransaction.md)
 - [Reconciliation](docs/Reconciliation.md)
 - [ReconciliationBreak](docs/ReconciliationBreak.md)
 - [ReconciliationConfiguration](docs/ReconciliationConfiguration.md)
 - [ReconciliationId](docs/ReconciliationId.md)
 - [ReconciliationLeftRightAddressKeyPair](docs/ReconciliationLeftRightAddressKeyPair.md)
 - [ReconciliationLine](docs/ReconciliationLine.md)
 - [ReconciliationRequest](docs/ReconciliationRequest.md)
 - [ReconciliationResponse](docs/ReconciliationResponse.md)
 - [ReconciliationRule](docs/ReconciliationRule.md)
 - [ReconciliationRuleType](docs/ReconciliationRuleType.md)
 - [ReconciliationSideConfiguration](docs/ReconciliationSideConfiguration.md)
 - [ReconciliationTransactions](docs/ReconciliationTransactions.md)
 - [RecordCounterpartyDemandRequest](docs/RecordCounterpartyDemandRequest.md)
 - [RecyclingTerms](docs/RecyclingTerms.md)
 - [ReferenceData](docs/ReferenceData.md)
 - [ReferenceInstrument](docs/ReferenceInstrument.md)
 - [ReferenceList](docs/ReferenceList.md)
 - [ReferenceListRequest](docs/ReferenceListRequest.md)
 - [ReferenceListResponse](docs/ReferenceListResponse.md)
 - [ReferenceListType](docs/ReferenceListType.md)
 - [ReferencePortfolioConstituent](docs/ReferencePortfolioConstituent.md)
 - [ReferencePortfolioConstituentRequest](docs/ReferencePortfolioConstituentRequest.md)
 - [ReferencePortfolioWeightType](docs/ReferencePortfolioWeightType.md)
 - [RegisterDeltaMovement](docs/RegisterDeltaMovement.md)
 - [RegistryLine](docs/RegistryLine.md)
 - [RelatedEntity](docs/RelatedEntity.md)
 - [Relation](docs/Relation.md)
 - [RelationDefinition](docs/RelationDefinition.md)
 - [RelationalDataPointFieldValueResponse](docs/RelationalDataPointFieldValueResponse.md)
 - [RelationalDataPointResponse](docs/RelationalDataPointResponse.md)
 - [RelationalDataSeriesResponse](docs/RelationalDataSeriesResponse.md)
 - [RelationalDatasetDefinition](docs/RelationalDatasetDefinition.md)
 - [RelationalDatasetFieldDefinition](docs/RelationalDatasetFieldDefinition.md)
 - [RelationalDatasetFieldsToAdd](docs/RelationalDatasetFieldsToAdd.md)
 - [RelationalDatasetFieldsToRemove](docs/RelationalDatasetFieldsToRemove.md)
 - [RelationalDatasetFieldsToUpdate](docs/RelationalDatasetFieldsToUpdate.md)
 - [Relationship](docs/Relationship.md)
 - [RelationshipDefinition](docs/RelationshipDefinition.md)
 - [RelativeDateOffset](docs/RelativeDateOffset.md)
 - [Repo](docs/Repo.md)
 - [RepoCashFlowEvent](docs/RepoCashFlowEvent.md)
 - [RepoPartialClosureEvent](docs/RepoPartialClosureEvent.md)
 - [ReportingPrice](docs/ReportingPrice.md)
 - [RepurchaseOfferEvent](docs/RepurchaseOfferEvent.md)
 - [RequestedChanges](docs/RequestedChanges.md)
 - [ResetEvent](docs/ResetEvent.md)
 - [ResetSchedule](docs/ResetSchedule.md)
 - [ResolveTenorsRequest](docs/ResolveTenorsRequest.md)
 - [ResolveTenorsResponse](docs/ResolveTenorsResponse.md)
 - [ResolveWithholdingTaxRequest](docs/ResolveWithholdingTaxRequest.md)
 - [ResolvedCustodianAccount](docs/ResolvedCustodianAccount.md)
 - [ResourceId](docs/ResourceId.md)
 - [ResourceListOfAccessControlledResource](docs/ResourceListOfAccessControlledResource.md)
 - [ResourceListOfAccessMetadataValueOf](docs/ResourceListOfAccessMetadataValueOf.md)
 - [ResourceListOfAddressKeyDefinition](docs/ResourceListOfAddressKeyDefinition.md)
 - [ResourceListOfAggregatedReturn](docs/ResourceListOfAggregatedReturn.md)
 - [ResourceListOfAggregationQuery](docs/ResourceListOfAggregationQuery.md)
 - [ResourceListOfAllocation](docs/ResourceListOfAllocation.md)
 - [ResourceListOfAllocationEventNotice](docs/ResourceListOfAllocationEventNotice.md)
 - [ResourceListOfAllocationPaymentHold](docs/ResourceListOfAllocationPaymentHold.md)
 - [ResourceListOfApplicableHoldingEntitlement](docs/ResourceListOfApplicableHoldingEntitlement.md)
 - [ResourceListOfApplicableInstrumentEvent](docs/ResourceListOfApplicableInstrumentEvent.md)
 - [ResourceListOfBlock](docs/ResourceListOfBlock.md)
 - [ResourceListOfBlockAndOrders](docs/ResourceListOfBlockAndOrders.md)
 - [ResourceListOfCalendarDate](docs/ResourceListOfCalendarDate.md)
 - [ResourceListOfChange](docs/ResourceListOfChange.md)
 - [ResourceListOfChangeHistory](docs/ResourceListOfChangeHistory.md)
 - [ResourceListOfChangeInterval](docs/ResourceListOfChangeInterval.md)
 - [ResourceListOfChangeIntervalWithOrderManagementDetail](docs/ResourceListOfChangeIntervalWithOrderManagementDetail.md)
 - [ResourceListOfClosedPeriod](docs/ResourceListOfClosedPeriod.md)
 - [ResourceListOfClosedPeriodVersion](docs/ResourceListOfClosedPeriodVersion.md)
 - [ResourceListOfComplianceBreachedOrderInfo](docs/ResourceListOfComplianceBreachedOrderInfo.md)
 - [ResourceListOfComplianceRule](docs/ResourceListOfComplianceRule.md)
 - [ResourceListOfComplianceRuleResult](docs/ResourceListOfComplianceRuleResult.md)
 - [ResourceListOfComplianceRunInfo](docs/ResourceListOfComplianceRunInfo.md)
 - [ResourceListOfConstituentsAdjustmentHeader](docs/ResourceListOfConstituentsAdjustmentHeader.md)
 - [ResourceListOfCorporateAction](docs/ResourceListOfCorporateAction.md)
 - [ResourceListOfDataModelSummary](docs/ResourceListOfDataModelSummary.md)
 - [ResourceListOfDataType](docs/ResourceListOfDataType.md)
 - [ResourceListOfExecution](docs/ResourceListOfExecution.md)
 - [ResourceListOfFeeCalculationBaseKey](docs/ResourceListOfFeeCalculationBaseKey.md)
 - [ResourceListOfFeeRule](docs/ResourceListOfFeeRule.md)
 - [ResourceListOfFundTaxExceptionItem](docs/ResourceListOfFundTaxExceptionItem.md)
 - [ResourceListOfGetCdsFlowConventionsResponse](docs/ResourceListOfGetCdsFlowConventionsResponse.md)
 - [ResourceListOfGetCounterpartyAgreementResponse](docs/ResourceListOfGetCounterpartyAgreementResponse.md)
 - [ResourceListOfGetCreditSupportAnnexResponse](docs/ResourceListOfGetCreditSupportAnnexResponse.md)
 - [ResourceListOfGetFlowConventionsResponse](docs/ResourceListOfGetFlowConventionsResponse.md)
 - [ResourceListOfGetIndexConventionResponse](docs/ResourceListOfGetIndexConventionResponse.md)
 - [ResourceListOfGetRecipeComposerResponse](docs/ResourceListOfGetRecipeComposerResponse.md)
 - [ResourceListOfGetRecipeResponse](docs/ResourceListOfGetRecipeResponse.md)
 - [ResourceListOfHoldingsAdjustmentHeader](docs/ResourceListOfHoldingsAdjustmentHeader.md)
 - [ResourceListOfIUnitDefinitionDto](docs/ResourceListOfIUnitDefinitionDto.md)
 - [ResourceListOfInstrumentCashFlow](docs/ResourceListOfInstrumentCashFlow.md)
 - [ResourceListOfInstrumentEventHolder](docs/ResourceListOfInstrumentEventHolder.md)
 - [ResourceListOfInstrumentIdTypeDescriptor](docs/ResourceListOfInstrumentIdTypeDescriptor.md)
 - [ResourceListOfInvestmentAccount](docs/ResourceListOfInvestmentAccount.md)
 - [ResourceListOfInvestorRecord](docs/ResourceListOfInvestorRecord.md)
 - [ResourceListOfLegalEntity](docs/ResourceListOfLegalEntity.md)
 - [ResourceListOfListComplexMarketDataWithMetaDataResponse](docs/ResourceListOfListComplexMarketDataWithMetaDataResponse.md)
 - [ResourceListOfMapping](docs/ResourceListOfMapping.md)
 - [ResourceListOfMovedOrderToDifferentBlockResponse](docs/ResourceListOfMovedOrderToDifferentBlockResponse.md)
 - [ResourceListOfNavActivityAdjustmentResponse](docs/ResourceListOfNavActivityAdjustmentResponse.md)
 - [ResourceListOfOrder](docs/ResourceListOfOrder.md)
 - [ResourceListOfOrderInstruction](docs/ResourceListOfOrderInstruction.md)
 - [ResourceListOfOutputTransaction](docs/ResourceListOfOutputTransaction.md)
 - [ResourceListOfPackage](docs/ResourceListOfPackage.md)
 - [ResourceListOfParticipation](docs/ResourceListOfParticipation.md)
 - [ResourceListOfPartnerStatement](docs/ResourceListOfPartnerStatement.md)
 - [ResourceListOfPerformanceReturn](docs/ResourceListOfPerformanceReturn.md)
 - [ResourceListOfPerson](docs/ResourceListOfPerson.md)
 - [ResourceListOfPlacement](docs/ResourceListOfPlacement.md)
 - [ResourceListOfPortfolio](docs/ResourceListOfPortfolio.md)
 - [ResourceListOfPortfolioCashFlow](docs/ResourceListOfPortfolioCashFlow.md)
 - [ResourceListOfPortfolioCashLadder](docs/ResourceListOfPortfolioCashLadder.md)
 - [ResourceListOfPortfolioTradeTicket](docs/ResourceListOfPortfolioTradeTicket.md)
 - [ResourceListOfProcessedCommand](docs/ResourceListOfProcessedCommand.md)
 - [ResourceListOfProperty](docs/ResourceListOfProperty.md)
 - [ResourceListOfPropertyDefinition](docs/ResourceListOfPropertyDefinition.md)
 - [ResourceListOfPropertyInterval](docs/ResourceListOfPropertyInterval.md)
 - [ResourceListOfPropertyIntervalTimeSeries](docs/ResourceListOfPropertyIntervalTimeSeries.md)
 - [ResourceListOfProposedBlockAndOrders](docs/ResourceListOfProposedBlockAndOrders.md)
 - [ResourceListOfQueryableKey](docs/ResourceListOfQueryableKey.md)
 - [ResourceListOfQuote](docs/ResourceListOfQuote.md)
 - [ResourceListOfQuoteAccessMetadataRule](docs/ResourceListOfQuoteAccessMetadataRule.md)
 - [ResourceListOfReconciliationBreak](docs/ResourceListOfReconciliationBreak.md)
 - [ResourceListOfRelation](docs/ResourceListOfRelation.md)
 - [ResourceListOfRelationship](docs/ResourceListOfRelationship.md)
 - [ResourceListOfReturnsEntity](docs/ResourceListOfReturnsEntity.md)
 - [ResourceListOfRulesInterval](docs/ResourceListOfRulesInterval.md)
 - [ResourceListOfScenarioTemplateDefinition](docs/ResourceListOfScenarioTemplateDefinition.md)
 - [ResourceListOfScopeDefinition](docs/ResourceListOfScopeDefinition.md)
 - [ResourceListOfSeries](docs/ResourceListOfSeries.md)
 - [ResourceListOfSideDefinition](docs/ResourceListOfSideDefinition.md)
 - [ResourceListOfString](docs/ResourceListOfString.md)
 - [ResourceListOfTaxClassification](docs/ResourceListOfTaxClassification.md)
 - [ResourceListOfTaxClassificationExceptionRecord](docs/ResourceListOfTaxClassificationExceptionRecord.md)
 - [ResourceListOfTaxClient](docs/ResourceListOfTaxClient.md)
 - [ResourceListOfTaxExceptionItem](docs/ResourceListOfTaxExceptionItem.md)
 - [ResourceListOfTaxProvision](docs/ResourceListOfTaxProvision.md)
 - [ResourceListOfTaxRuleSet](docs/ResourceListOfTaxRuleSet.md)
 - [ResourceListOfTaxTakeOnLoadedRecord](docs/ResourceListOfTaxTakeOnLoadedRecord.md)
 - [ResourceListOfTransaction](docs/ResourceListOfTransaction.md)
 - [ResourceListOfTransactionFeeType](docs/ResourceListOfTransactionFeeType.md)
 - [ResourceListOfTransactionSettlementInstruction](docs/ResourceListOfTransactionSettlementInstruction.md)
 - [ResourceListOfTransactionType](docs/ResourceListOfTransactionType.md)
 - [ResourceListOfTransfer](docs/ResourceListOfTransfer.md)
 - [ResourceListOfValueType](docs/ResourceListOfValueType.md)
 - [ResourceListOfVirtualTransactionOverrideRecord](docs/ResourceListOfVirtualTransactionOverrideRecord.md)
 - [ResourceListOfWithholdingTaxClaim](docs/ResourceListOfWithholdingTaxClaim.md)
 - [ResourceListOfWithholdingTaxClaimCorrections](docs/ResourceListOfWithholdingTaxClaimCorrections.md)
 - [ResourceListWithPostBodiesOfSettlementActivityToSettlementActivityQuery](docs/ResourceListWithPostBodiesOfSettlementActivityToSettlementActivityQuery.md)
 - [ResourceListWithWarningsOfFundPartner](docs/ResourceListWithWarningsOfFundPartner.md)
 - [ResourceListWithWarningsOfPartnerCapitalAccount](docs/ResourceListWithWarningsOfPartnerCapitalAccount.md)
 - [ResourceRecord](docs/ResourceRecord.md)
 - [ResponseMetaData](docs/ResponseMetaData.md)
 - [ResultAxisDefinition](docs/ResultAxisDefinition.md)
 - [ResultDataKeyRule](docs/ResultDataKeyRule.md)
 - [ResultDataSchema](docs/ResultDataSchema.md)
 - [ResultKeyRule](docs/ResultKeyRule.md)
 - [ResultKeyRuleType](docs/ResultKeyRuleType.md)
 - [ResultND](docs/ResultND.md)
 - [ResultValue](docs/ResultValue.md)
 - [ResultValue0D](docs/ResultValue0D.md)
 - [ResultValueBool](docs/ResultValueBool.md)
 - [ResultValueCurrency](docs/ResultValueCurrency.md)
 - [ResultValueDateTimeOffset](docs/ResultValueDateTimeOffset.md)
 - [ResultValueDecimal](docs/ResultValueDecimal.md)
 - [ResultValueDictionary](docs/ResultValueDictionary.md)
 - [ResultValueInt](docs/ResultValueInt.md)
 - [ResultValueString](docs/ResultValueString.md)
 - [ResultValueType](docs/ResultValueType.md)
 - [RetainElection](docs/RetainElection.md)
 - [ReturnMetric](docs/ReturnMetric.md)
 - [ReturnZeroPvOptions](docs/ReturnZeroPvOptions.md)
 - [ReturnsEntity](docs/ReturnsEntity.md)
 - [ReturnsMetric](docs/ReturnsMetric.md)
 - [ReturnsMetricWindow](docs/ReturnsMetricWindow.md)
 - [RevaluationProblem](docs/RevaluationProblem.md)
 - [ReverseStockSplitEvent](docs/ReverseStockSplitEvent.md)
 - [ReverseStressRequest](docs/ReverseStressRequest.md)
 - [ReverseStressResponse](docs/ReverseStressResponse.md)
 - [ReverseStressRung](docs/ReverseStressRung.md)
 - [RevertValuationPointDataRequest](docs/RevertValuationPointDataRequest.md)
 - [RevertValuationPointResponse](docs/RevertValuationPointResponse.md)
 - [RiskBumpOptions](docs/RiskBumpOptions.md)
 - [RollInterestUpdates](docs/RollInterestUpdates.md)
 - [RollPrincipalUpdates](docs/RollPrincipalUpdates.md)
 - [RolloverConstituent](docs/RolloverConstituent.md)
 - [RoundingConfiguration](docs/RoundingConfiguration.md)
 - [RoundingConfigurationComponent](docs/RoundingConfigurationComponent.md)
 - [RoundingConvention](docs/RoundingConvention.md)
 - [RulesInterval](docs/RulesInterval.md)
 - [RunCheckRequest](docs/RunCheckRequest.md)
 - [RunCheckResponse](docs/RunCheckResponse.md)
 - [RunComplianceV3Request](docs/RunComplianceV3Request.md)
 - [RunStandardComplianceV3Request](docs/RunStandardComplianceV3Request.md)
 - [SaveAllocationsRequest](docs/SaveAllocationsRequest.md)
 - [ScalingMethodology](docs/ScalingMethodology.md)
 - [ScenarioCashFlowForecastOverride](docs/ScenarioCashFlowForecastOverride.md)
 - [ScenarioCashFlowRule](docs/ScenarioCashFlowRule.md)
 - [ScenarioDefinition](docs/ScenarioDefinition.md)
 - [ScenarioDiagnostics](docs/ScenarioDiagnostics.md)
 - [ScenarioPreviewAppliedShift](docs/ScenarioPreviewAppliedShift.md)
 - [ScenarioPreviewRequest](docs/ScenarioPreviewRequest.md)
 - [ScenarioPreviewResponse](docs/ScenarioPreviewResponse.md)
 - [ScenarioReference](docs/ScenarioReference.md)
 - [ScenarioShiftDefinition](docs/ScenarioShiftDefinition.md)
 - [ScenarioShiftType](docs/ScenarioShiftType.md)
 - [ScenarioTemplateDefinition](docs/ScenarioTemplateDefinition.md)
 - [ScenarioTemplateParameter](docs/ScenarioTemplateParameter.md)
 - [Schedule](docs/Schedule.md)
 - [ScheduleType](docs/ScheduleType.md)
 - [Schema](docs/Schema.md)
 - [ScopeDefinition](docs/ScopeDefinition.md)
 - [ScripDividendEvent](docs/ScripDividendEvent.md)
 - [ScriptMapReference](docs/ScriptMapReference.md)
 - [SecurityElection](docs/SecurityElection.md)
 - [SecurityOfferConstituent](docs/SecurityOfferConstituent.md)
 - [SecurityOfferElection](docs/SecurityOfferElection.md)
 - [SecurityWriteOffEvent](docs/SecurityWriteOffEvent.md)
 - [SellEntitlementElection](docs/SellEntitlementElection.md)
 - [SequenceDefinition](docs/SequenceDefinition.md)
 - [Series](docs/Series.md)
 - [SeriesBreakdown](docs/SeriesBreakdown.md)
 - [SeriesConfiguration](docs/SeriesConfiguration.md)
 - [SeriesDefinition](docs/SeriesDefinition.md)
 - [SeriesDefinitionRequest](docs/SeriesDefinitionRequest.md)
 - [SeriesIdentifierField](docs/SeriesIdentifierField.md)
 - [ServiceApiEndpoints](docs/ServiceApiEndpoints.md)
 - [SetAmortisationRulesRequest](docs/SetAmortisationRulesRequest.md)
 - [SetComplianceV3PortfolioAssignmentRequest](docs/SetComplianceV3PortfolioAssignmentRequest.md)
 - [SetExternalDealingEstimatesCompletenessRequest](docs/SetExternalDealingEstimatesCompletenessRequest.md)
 - [SetExternalDealingEstimatesCompletenessResponse](docs/SetExternalDealingEstimatesCompletenessResponse.md)
 - [SetHoldingsForNavTypesRequest](docs/SetHoldingsForNavTypesRequest.md)
 - [SetHoldingsForNavTypesResponse](docs/SetHoldingsForNavTypesResponse.md)
 - [SetLegalEntityIdentifiersRequest](docs/SetLegalEntityIdentifiersRequest.md)
 - [SetLegalEntityPropertiesRequest](docs/SetLegalEntityPropertiesRequest.md)
 - [SetPersonIdentifiersRequest](docs/SetPersonIdentifiersRequest.md)
 - [SetPersonPropertiesRequest](docs/SetPersonPropertiesRequest.md)
 - [SetSequencePurposeRequest](docs/SetSequencePurposeRequest.md)
 - [SetShareClassInstrumentsRequest](docs/SetShareClassInstrumentsRequest.md)
 - [SetTransactionConfigurationAlias](docs/SetTransactionConfigurationAlias.md)
 - [SetTransactionConfigurationSourceRequest](docs/SetTransactionConfigurationSourceRequest.md)
 - [SettleExpectedActivityRuleNames](docs/SettleExpectedActivityRuleNames.md)
 - [SettleExpectedActivityWritebackConfiguration](docs/SettleExpectedActivityWritebackConfiguration.md)
 - [SettleExpectedActivityWritebackSuggestion](docs/SettleExpectedActivityWritebackSuggestion.md)
 - [SettlementActivity](docs/SettlementActivity.md)
 - [SettlementActivityQuery](docs/SettlementActivityQuery.md)
 - [SettlementConfigurationCategory](docs/SettlementConfigurationCategory.md)
 - [SettlementConfigurationMethodOverride](docs/SettlementConfigurationMethodOverride.md)
 - [SettlementConfigurationTolerance](docs/SettlementConfigurationTolerance.md)
 - [SettlementCycle](docs/SettlementCycle.md)
 - [SettlementFx](docs/SettlementFx.md)
 - [SettlementInLieu](docs/SettlementInLieu.md)
 - [SettlementInstructionAmendRequest](docs/SettlementInstructionAmendRequest.md)
 - [SettlementInstructionQuery](docs/SettlementInstructionQuery.md)
 - [SettlementInstructionRequest](docs/SettlementInstructionRequest.md)
 - [SettlementInstructionWithTransaction](docs/SettlementInstructionWithTransaction.md)
 - [SettlementProblem](docs/SettlementProblem.md)
 - [SettlementSchedule](docs/SettlementSchedule.md)
 - [SettlementToleranceInForce](docs/SettlementToleranceInForce.md)
 - [SettlementToleranceOutcome](docs/SettlementToleranceOutcome.md)
 - [ShareClass](docs/ShareClass.md)
 - [ShareClassAmount](docs/ShareClassAmount.md)
 - [ShareClassBreakdown](docs/ShareClassBreakdown.md)
 - [ShareClassClosure](docs/ShareClassClosure.md)
 - [ShareClassData](docs/ShareClassData.md)
 - [ShareClassDealingBreakdown](docs/ShareClassDealingBreakdown.md)
 - [ShareClassDefinition](docs/ShareClassDefinition.md)
 - [ShareClassDetails](docs/ShareClassDetails.md)
 - [ShareClassPnlBreakdown](docs/ShareClassPnlBreakdown.md)
 - [ShareClassProperties](docs/ShareClassProperties.md)
 - [ShareClassRoundingConvention](docs/ShareClassRoundingConvention.md)
 - [SharesPremiumDividendEvent](docs/SharesPremiumDividendEvent.md)
 - [ShiftValueCondition](docs/ShiftValueCondition.md)
 - [SideConfigurationData](docs/SideConfigurationData.md)
 - [SideConfigurationDataRequest](docs/SideConfigurationDataRequest.md)
 - [SideDefinition](docs/SideDefinition.md)
 - [SideDefinitionRequest](docs/SideDefinitionRequest.md)
 - [SideHoldingNotPriced](docs/SideHoldingNotPriced.md)
 - [SideHoldingReadAtMid](docs/SideHoldingReadAtMid.md)
 - [SideMarketDataReadAtMid](docs/SideMarketDataReadAtMid.md)
 - [SidesDefinitionRequest](docs/SidesDefinitionRequest.md)
 - [SimpleCashFlowLoan](docs/SimpleCashFlowLoan.md)
 - [SimpleInstrument](docs/SimpleInstrument.md)
 - [SimpleModelOptions](docs/SimpleModelOptions.md)
 - [SimpleRoundingConvention](docs/SimpleRoundingConvention.md)
 - [SinglePriceDealing](docs/SinglePriceDealing.md)
 - [SingleValuationPointQueryParameters](docs/SingleValuationPointQueryParameters.md)
 - [SmithWilsonOptions](docs/SmithWilsonOptions.md)
 - [SortOrder](docs/SortOrder.md)
 - [SpecificHoldingPricingInfo](docs/SpecificHoldingPricingInfo.md)
 - [SpinOffEvent](docs/SpinOffEvent.md)
 - [SplitMapping](docs/SplitMapping.md)
 - [SplitRateRounding](docs/SplitRateRounding.md)
 - [SpreadCurveData](docs/SpreadCurveData.md)
 - [SpreadCurveDependency](docs/SpreadCurveDependency.md)
 - [SpreadCurveReference](docs/SpreadCurveReference.md)
 - [StagedModification](docs/StagedModification.md)
 - [StagedModificationDecision](docs/StagedModificationDecision.md)
 - [StagedModificationDecisionRequest](docs/StagedModificationDecisionRequest.md)
 - [StagedModificationEffectiveRange](docs/StagedModificationEffectiveRange.md)
 - [StagedModificationSourceEntity](docs/StagedModificationSourceEntity.md)
 - [StagedModificationStagingRule](docs/StagedModificationStagingRule.md)
 - [StagedModificationsEntityHrefs](docs/StagedModificationsEntityHrefs.md)
 - [StagedModificationsInfo](docs/StagedModificationsInfo.md)
 - [StagedModificationsRequestedChangeInterval](docs/StagedModificationsRequestedChangeInterval.md)
 - [StagingRule](docs/StagingRule.md)
 - [StagingRuleApprovalCriteria](docs/StagingRuleApprovalCriteria.md)
 - [StagingRuleMatchCriteria](docs/StagingRuleMatchCriteria.md)
 - [StagingRuleSet](docs/StagingRuleSet.md)
 - [StepSchedule](docs/StepSchedule.md)
 - [StockDividendEvent](docs/StockDividendEvent.md)
 - [StockSplitEvent](docs/StockSplitEvent.md)
 - [StoredOverrideDefinition](docs/StoredOverrideDefinition.md)
 - [Strategy](docs/Strategy.md)
 - [StringComparisonType](docs/StringComparisonType.md)
 - [StringComplianceParameter](docs/StringComplianceParameter.md)
 - [StringList](docs/StringList.md)
 - [StringListComplianceParameter](docs/StringListComplianceParameter.md)
 - [StringMapList](docs/StringMapList.md)
 - [StringMapPair](docs/StringMapPair.md)
 - [StripBond](docs/StripBond.md)
 - [StripBondCashflowEvent](docs/StripBondCashflowEvent.md)
 - [StripBondModelOptions](docs/StripBondModelOptions.md)
 - [StructuredResultData](docs/StructuredResultData.md)
 - [StructuredResultDataId](docs/StructuredResultDataId.md)
 - [StructuredResultDataResult](docs/StructuredResultDataResult.md)
 - [StructuredResultDataset](docs/StructuredResultDataset.md)
 - [SubHoldingKeyValueEquals](docs/SubHoldingKeyValueEquals.md)
 - [SubmitRecResultSetReviewRequest](docs/SubmitRecResultSetReviewRequest.md)
 - [SubscribeElection](docs/SubscribeElection.md)
 - [SubscriptionDefinition](docs/SubscriptionDefinition.md)
 - [SupersedePostingModuleRuleRequest](docs/SupersedePostingModuleRuleRequest.md)
 - [SupplementalAttribute](docs/SupplementalAttribute.md)
 - [SupplementalAttributeValues](docs/SupplementalAttributeValues.md)
 - [SuppressionEntryResponse](docs/SuppressionEntryResponse.md)
 - [SwapCashFlowEvent](docs/SwapCashFlowEvent.md)
 - [SwapPrincipalEvent](docs/SwapPrincipalEvent.md)
 - [SweepBlocksRequest](docs/SweepBlocksRequest.md)
 - [SweepBlocksResponse](docs/SweepBlocksResponse.md)
 - [SwingBaseline](docs/SwingBaseline.md)
 - [SwingPolicy](docs/SwingPolicy.md)
 - [SwingPricingDecision](docs/SwingPricingDecision.md)
 - [SwingPricingRule](docs/SwingPricingRule.md)
 - [SwingSpreadApplied](docs/SwingSpreadApplied.md)
 - [SwingSpreadTier](docs/SwingSpreadTier.md)
 - [SwingSpreadTierBounds](docs/SwingSpreadTierBounds.md)
 - [SwingSpreads](docs/SwingSpreads.md)
 - [SwingTrigger](docs/SwingTrigger.md)
 - [SwingTriggerEvaluation](docs/SwingTriggerEvaluation.md)
 - [TargetTaxLot](docs/TargetTaxLot.md)
 - [TargetTaxLotRequest](docs/TargetTaxLotRequest.md)
 - [TaxAccountingPeriod](docs/TaxAccountingPeriod.md)
 - [TaxChange](docs/TaxChange.md)
 - [TaxChangeCause](docs/TaxChangeCause.md)
 - [TaxChangeField](docs/TaxChangeField.md)
 - [TaxClassification](docs/TaxClassification.md)
 - [TaxClassificationDecisionStep](docs/TaxClassificationDecisionStep.md)
 - [TaxClassificationDetail](docs/TaxClassificationDetail.md)
 - [TaxClassificationException](docs/TaxClassificationException.md)
 - [TaxClassificationExceptionRecord](docs/TaxClassificationExceptionRecord.md)
 - [TaxClassificationFieldVersion](docs/TaxClassificationFieldVersion.md)
 - [TaxClassificationInputs](docs/TaxClassificationInputs.md)
 - [TaxClient](docs/TaxClient.md)
 - [TaxCostRecord](docs/TaxCostRecord.md)
 - [TaxCostRecordRequest](docs/TaxCostRecordRequest.md)
 - [TaxDeemedDisposalResponse](docs/TaxDeemedDisposalResponse.md)
 - [TaxDeemedDisposalsResponse](docs/TaxDeemedDisposalsResponse.md)
 - [TaxExceptionItem](docs/TaxExceptionItem.md)
 - [TaxExceptionRootCause](docs/TaxExceptionRootCause.md)
 - [TaxFundReconciliationHoldingResponse](docs/TaxFundReconciliationHoldingResponse.md)
 - [TaxFundReconciliationProxyRow](docs/TaxFundReconciliationProxyRow.md)
 - [TaxFundReconciliationResponse](docs/TaxFundReconciliationResponse.md)
 - [TaxLateChangeAcknowledgement](docs/TaxLateChangeAcknowledgement.md)
 - [TaxLateChangeAcknowledgementRequest](docs/TaxLateChangeAcknowledgementRequest.md)
 - [TaxLateChangeCorrectionLine](docs/TaxLateChangeCorrectionLine.md)
 - [TaxLateChangeCorrections](docs/TaxLateChangeCorrections.md)
 - [TaxLateChangeFigure](docs/TaxLateChangeFigure.md)
 - [TaxLateChangeImpact](docs/TaxLateChangeImpact.md)
 - [TaxLateChangeItemCount](docs/TaxLateChangeItemCount.md)
 - [TaxLateTransaction](docs/TaxLateTransaction.md)
 - [TaxLedgerReconciliationHoldingResponse](docs/TaxLedgerReconciliationHoldingResponse.md)
 - [TaxLedgerReconciliationResponse](docs/TaxLedgerReconciliationResponse.md)
 - [TaxPortfolioSyncStatus](docs/TaxPortfolioSyncStatus.md)
 - [TaxProvision](docs/TaxProvision.md)
 - [TaxProvisionMovement](docs/TaxProvisionMovement.md)
 - [TaxReconciliationBridgeRow](docs/TaxReconciliationBridgeRow.md)
 - [TaxReconciliationDifferenceRow](docs/TaxReconciliationDifferenceRow.md)
 - [TaxReturnDisposalRow](docs/TaxReturnDisposalRow.md)
 - [TaxReturnExcludedRow](docs/TaxReturnExcludedRow.md)
 - [TaxReturnLoanRelationshipRow](docs/TaxReturnLoanRelationshipRow.md)
 - [TaxReturnMemoRow](docs/TaxReturnMemoRow.md)
 - [TaxReturnPriorPeriodLine](docs/TaxReturnPriorPeriodLine.md)
 - [TaxReturnResponse](docs/TaxReturnResponse.md)
 - [TaxReturnSpreadInstalment](docs/TaxReturnSpreadInstalment.md)
 - [TaxReturnTransitionRequest](docs/TaxReturnTransitionRequest.md)
 - [TaxReturnVintage](docs/TaxReturnVintage.md)
 - [TaxReturnWorkflowStep](docs/TaxReturnWorkflowStep.md)
 - [TaxRule](docs/TaxRule.md)
 - [TaxRuleSet](docs/TaxRuleSet.md)
 - [TaxSyncStatus](docs/TaxSyncStatus.md)
 - [TaxTakeOnCheckRecordRow](docs/TaxTakeOnCheckRecordRow.md)
 - [TaxTakeOnCheckResponse](docs/TaxTakeOnCheckResponse.md)
 - [TaxTakeOnCheckRow](docs/TaxTakeOnCheckRow.md)
 - [TaxTakeOnCheckSummary](docs/TaxTakeOnCheckSummary.md)
 - [TaxTakeOnHistoryEntry](docs/TaxTakeOnHistoryEntry.md)
 - [TaxTakeOnLoadedRecord](docs/TaxTakeOnLoadedRecord.md)
 - [TaxTakeOnReconciliationResponse](docs/TaxTakeOnReconciliationResponse.md)
 - [TaxTakeOnReopenRequest](docs/TaxTakeOnReopenRequest.md)
 - [TaxTakeOnSignOffDetails](docs/TaxTakeOnSignOffDetails.md)
 - [TaxTakeOnSignOffRequest](docs/TaxTakeOnSignOffRequest.md)
 - [TaxTakeOnStatusResponse](docs/TaxTakeOnStatusResponse.md)
 - [TaxpayerScope](docs/TaxpayerScope.md)
 - [TaxpayerScopeTaxYearEnd](docs/TaxpayerScopeTaxYearEnd.md)
 - [TemplateField](docs/TemplateField.md)
 - [TenderEvent](docs/TenderEvent.md)
 - [TenderOfferElection](docs/TenderOfferElection.md)
 - [TermDeposit](docs/TermDeposit.md)
 - [TermDepositInterestEvent](docs/TermDepositInterestEvent.md)
 - [TermDepositPrincipalEvent](docs/TermDepositPrincipalEvent.md)
 - [TerminationEvent](docs/TerminationEvent.md)
 - [ThresholdAllocation](docs/ThresholdAllocation.md)
 - [TimeZoneConventions](docs/TimeZoneConventions.md)
 - [Timeline](docs/Timeline.md)
 - [ToBeAnnounced](docs/ToBeAnnounced.md)
 - [ToBeAnnouncedOption](docs/ToBeAnnouncedOption.md)
 - [ToleranceBase](docs/ToleranceBase.md)
 - [TotalReturnSwap](docs/TotalReturnSwap.md)
 - [TotalReturnSwapCashFlowEvent](docs/TotalReturnSwapCashFlowEvent.md)
 - [Touch](docs/Touch.md)
 - [TradeReference](docs/TradeReference.md)
 - [TradeTicket](docs/TradeTicket.md)
 - [TradeTicketType](docs/TradeTicketType.md)
 - [TradingConventions](docs/TradingConventions.md)
 - [Transaction](docs/Transaction.md)
 - [TransactionConfigurationData](docs/TransactionConfigurationData.md)
 - [TransactionConfigurationDataRequest](docs/TransactionConfigurationDataRequest.md)
 - [TransactionConfigurationMovementData](docs/TransactionConfigurationMovementData.md)
 - [TransactionConfigurationMovementDataRequest](docs/TransactionConfigurationMovementDataRequest.md)
 - [TransactionConfigurationTypeAlias](docs/TransactionConfigurationTypeAlias.md)
 - [TransactionCurrencyAndAmount](docs/TransactionCurrencyAndAmount.md)
 - [TransactionDateWindows](docs/TransactionDateWindows.md)
 - [TransactionDiagnostics](docs/TransactionDiagnostics.md)
 - [TransactionEntity](docs/TransactionEntity.md)
 - [TransactionEntityLink](docs/TransactionEntityLink.md)
 - [TransactionFeeCapitalisation](docs/TransactionFeeCapitalisation.md)
 - [TransactionFeeType](docs/TransactionFeeType.md)
 - [TransactionFieldMap](docs/TransactionFieldMap.md)
 - [TransactionMatchingAlternativeId](docs/TransactionMatchingAlternativeId.md)
 - [TransactionPrice](docs/TransactionPrice.md)
 - [TransactionPriceAndType](docs/TransactionPriceAndType.md)
 - [TransactionPriceType](docs/TransactionPriceType.md)
 - [TransactionPropertyMap](docs/TransactionPropertyMap.md)
 - [TransactionPropertyMapping](docs/TransactionPropertyMapping.md)
 - [TransactionPropertyMappingRequest](docs/TransactionPropertyMappingRequest.md)
 - [TransactionQueryMode](docs/TransactionQueryMode.md)
 - [TransactionQueryParameters](docs/TransactionQueryParameters.md)
 - [TransactionReconciliationRequest](docs/TransactionReconciliationRequest.md)
 - [TransactionReconciliationRequestV2](docs/TransactionReconciliationRequestV2.md)
 - [TransactionRequest](docs/TransactionRequest.md)
 - [TransactionRoles](docs/TransactionRoles.md)
 - [TransactionSetConfigurationData](docs/TransactionSetConfigurationData.md)
 - [TransactionSetConfigurationDataRequest](docs/TransactionSetConfigurationDataRequest.md)
 - [TransactionSettlementBucket](docs/TransactionSettlementBucket.md)
 - [TransactionSettlementInstruction](docs/TransactionSettlementInstruction.md)
 - [TransactionSettlementMovement](docs/TransactionSettlementMovement.md)
 - [TransactionSettlementStatus](docs/TransactionSettlementStatus.md)
 - [TransactionSettlementSummary](docs/TransactionSettlementSummary.md)
 - [TransactionStatus](docs/TransactionStatus.md)
 - [TransactionTemplate](docs/TransactionTemplate.md)
 - [TransactionTemplateRequest](docs/TransactionTemplateRequest.md)
 - [TransactionTemplateSpecification](docs/TransactionTemplateSpecification.md)
 - [TransactionType](docs/TransactionType.md)
 - [TransactionTypeAlias](docs/TransactionTypeAlias.md)
 - [TransactionTypeCalculation](docs/TransactionTypeCalculation.md)
 - [TransactionTypeDetails](docs/TransactionTypeDetails.md)
 - [TransactionTypeMovement](docs/TransactionTypeMovement.md)
 - [TransactionTypePropertyMapping](docs/TransactionTypePropertyMapping.md)
 - [TransactionTypeRequest](docs/TransactionTypeRequest.md)
 - [TransactionsReconciliationsResponse](docs/TransactionsReconciliationsResponse.md)
 - [Transfer](docs/Transfer.md)
 - [TransferAgencyDates](docs/TransferAgencyDates.md)
 - [TransferAgencyExcludedOrder](docs/TransferAgencyExcludedOrder.md)
 - [TransferAgencyOrderEstimateResult](docs/TransferAgencyOrderEstimateResult.md)
 - [TransferAgencyOrderResult](docs/TransferAgencyOrderResult.md)
 - [TransferAgencyOrderToEstimate](docs/TransferAgencyOrderToEstimate.md)
 - [TransferAgencyOrdersResponse](docs/TransferAgencyOrdersResponse.md)
 - [TransferAgencyTransactionCancellationResult](docs/TransferAgencyTransactionCancellationResult.md)
 - [TransferAgencyTransactionFromOrderResult](docs/TransferAgencyTransactionFromOrderResult.md)
 - [TransitionEvent](docs/TransitionEvent.md)
 - [TransitionPaymentInstructionsResponse](docs/TransitionPaymentInstructionsResponse.md)
 - [TransitionRecInstanceRequest](docs/TransitionRecInstanceRequest.md)
 - [TranslateEntitiesInlinedRequest](docs/TranslateEntitiesInlinedRequest.md)
 - [TranslateEntitiesRequest](docs/TranslateEntitiesRequest.md)
 - [TranslateEntitiesResponse](docs/TranslateEntitiesResponse.md)
 - [TranslateInstrumentDefinitionsRequest](docs/TranslateInstrumentDefinitionsRequest.md)
 - [TranslateInstrumentDefinitionsResponse](docs/TranslateInstrumentDefinitionsResponse.md)
 - [TranslateTradeTicketRequest](docs/TranslateTradeTicketRequest.md)
 - [TranslateTradeTicketsResponse](docs/TranslateTradeTicketsResponse.md)
 - [TranslationContext](docs/TranslationContext.md)
 - [TranslationInput](docs/TranslationInput.md)
 - [TranslationResult](docs/TranslationResult.md)
 - [TranslationScript](docs/TranslationScript.md)
 - [TranslationScriptId](docs/TranslationScriptId.md)
 - [TrialBalance](docs/TrialBalance.md)
 - [TrialBalanceQueryParameters](docs/TrialBalanceQueryParameters.md)
 - [TriggerEvent](docs/TriggerEvent.md)
 - [TypedResourceId](docs/TypedResourceId.md)
 - [UnattributedAmount](docs/UnattributedAmount.md)
 - [UnconfirmClosedPeriodRequest](docs/UnconfirmClosedPeriodRequest.md)
 - [UnitDimension](docs/UnitDimension.md)
 - [UnitSchema](docs/UnitSchema.md)
 - [UnitisationData](docs/UnitisationData.md)
 - [UnitsRatio](docs/UnitsRatio.md)
 - [UnknownProceedsElection](docs/UnknownProceedsElection.md)
 - [UnmatchedBreakdown](docs/UnmatchedBreakdown.md)
 - [UnmatchedHoldingMethod](docs/UnmatchedHoldingMethod.md)
 - [UnresolvedCustodianAccountType](docs/UnresolvedCustodianAccountType.md)
 - [UnsettledTransaction](docs/UnsettledTransaction.md)
 - [UnsettledTransactionCounterLegRevaluation](docs/UnsettledTransactionCounterLegRevaluation.md)
 - [UnsettledTransactionRevaluation](docs/UnsettledTransactionRevaluation.md)
 - [UpdateAmortisationRuleSetDetailsRequest](docs/UpdateAmortisationRuleSetDetailsRequest.md)
 - [UpdateCalendarRequest](docs/UpdateCalendarRequest.md)
 - [UpdateCheckDefinitionRequest](docs/UpdateCheckDefinitionRequest.md)
 - [UpdateCheckDefinitionRuleSet](docs/UpdateCheckDefinitionRuleSet.md)
 - [UpdateComplianceTemplateRequest](docs/UpdateComplianceTemplateRequest.md)
 - [UpdateCustomDataModelRequest](docs/UpdateCustomDataModelRequest.md)
 - [UpdateCustomEntityDefinitionRequest](docs/UpdateCustomEntityDefinitionRequest.md)
 - [UpdateCustomEntityTypeRequest](docs/UpdateCustomEntityTypeRequest.md)
 - [UpdateCutLabelDefinitionRequest](docs/UpdateCutLabelDefinitionRequest.md)
 - [UpdateDataTypeRequest](docs/UpdateDataTypeRequest.md)
 - [UpdateDeemedDisposalDefinitionRequest](docs/UpdateDeemedDisposalDefinitionRequest.md)
 - [UpdateDepositAmountEvent](docs/UpdateDepositAmountEvent.md)
 - [UpdateDerivedPropertyDefinitionRequest](docs/UpdateDerivedPropertyDefinitionRequest.md)
 - [UpdateFeeTypeRequest](docs/UpdateFeeTypeRequest.md)
 - [UpdateGroupReconciliationComparisonRulesetRequest](docs/UpdateGroupReconciliationComparisonRulesetRequest.md)
 - [UpdateGroupReconciliationDefinitionRequest](docs/UpdateGroupReconciliationDefinitionRequest.md)
 - [UpdateIdentifierDefinitionRequest](docs/UpdateIdentifierDefinitionRequest.md)
 - [UpdateInstrumentIdentifierRequest](docs/UpdateInstrumentIdentifierRequest.md)
 - [UpdateMarketDataFieldConfigurationRequest](docs/UpdateMarketDataFieldConfigurationRequest.md)
 - [UpdateMatchingRulesetRequest](docs/UpdateMatchingRulesetRequest.md)
 - [UpdateOrdersResponse](docs/UpdateOrdersResponse.md)
 - [UpdatePlacementsResponse](docs/UpdatePlacementsResponse.md)
 - [UpdatePortfolioGroupRequest](docs/UpdatePortfolioGroupRequest.md)
 - [UpdatePortfolioRequest](docs/UpdatePortfolioRequest.md)
 - [UpdatePropertyDefinitionRequest](docs/UpdatePropertyDefinitionRequest.md)
 - [UpdateRecDefinitionRequest](docs/UpdateRecDefinitionRequest.md)
 - [UpdateReconciliationRequest](docs/UpdateReconciliationRequest.md)
 - [UpdateReferenceDataRequest](docs/UpdateReferenceDataRequest.md)
 - [UpdateRelationalDatasetDefinitionRequest](docs/UpdateRelationalDatasetDefinitionRequest.md)
 - [UpdateRelationalDatasetDetails](docs/UpdateRelationalDatasetDetails.md)
 - [UpdateRelationalDatasetFieldSchema](docs/UpdateRelationalDatasetFieldSchema.md)
 - [UpdateRelationshipDefinitionRequest](docs/UpdateRelationshipDefinitionRequest.md)
 - [UpdateSeriesIdentifierField](docs/UpdateSeriesIdentifierField.md)
 - [UpdateStagingRuleSetRequest](docs/UpdateStagingRuleSetRequest.md)
 - [UpdateTaxRuleSetRequest](docs/UpdateTaxRuleSetRequest.md)
 - [UpdateTimelineRequest](docs/UpdateTimelineRequest.md)
 - [UpdateTransactionFeeTypeRequest](docs/UpdateTransactionFeeTypeRequest.md)
 - [UpdateUnitRequest](docs/UpdateUnitRequest.md)
 - [UpdateValuationPointRequest](docs/UpdateValuationPointRequest.md)
 - [UpsertAddressKeyAliasRequest](docs/UpsertAddressKeyAliasRequest.md)
 - [UpsertCdsFlowConventionsRequest](docs/UpsertCdsFlowConventionsRequest.md)
 - [UpsertCollateralAgreementRequest](docs/UpsertCollateralAgreementRequest.md)
 - [UpsertComplexMarketDataRequest](docs/UpsertComplexMarketDataRequest.md)
 - [UpsertComplianceRuleGroupV3Request](docs/UpsertComplianceRuleGroupV3Request.md)
 - [UpsertComplianceRuleRequest](docs/UpsertComplianceRuleRequest.md)
 - [UpsertComplianceRuleV3Request](docs/UpsertComplianceRuleV3Request.md)
 - [UpsertComplianceRunSummaryRequest](docs/UpsertComplianceRunSummaryRequest.md)
 - [UpsertComplianceRunSummaryResult](docs/UpsertComplianceRunSummaryResult.md)
 - [UpsertCorporateActionRequest](docs/UpsertCorporateActionRequest.md)
 - [UpsertCorporateActionsResponse](docs/UpsertCorporateActionsResponse.md)
 - [UpsertCounterpartyAgreementRequest](docs/UpsertCounterpartyAgreementRequest.md)
 - [UpsertCreditSupportAnnexRequest](docs/UpsertCreditSupportAnnexRequest.md)
 - [UpsertCurrencyGroupRequest](docs/UpsertCurrencyGroupRequest.md)
 - [UpsertCustomEntitiesResponse](docs/UpsertCustomEntitiesResponse.md)
 - [UpsertCustomEntityAccessMetadataRequest](docs/UpsertCustomEntityAccessMetadataRequest.md)
 - [UpsertDataQualityRule](docs/UpsertDataQualityRule.md)
 - [UpsertDialectRequest](docs/UpsertDialectRequest.md)
 - [UpsertEligibleCollateralScheduleRequest](docs/UpsertEligibleCollateralScheduleRequest.md)
 - [UpsertEntityResolverRequest](docs/UpsertEntityResolverRequest.md)
 - [UpsertExternalDealingEstimateResult](docs/UpsertExternalDealingEstimateResult.md)
 - [UpsertExternalDealingEstimatesRequest](docs/UpsertExternalDealingEstimatesRequest.md)
 - [UpsertExternalDealingEstimatesResponse](docs/UpsertExternalDealingEstimatesResponse.md)
 - [UpsertFlowConventionsRequest](docs/UpsertFlowConventionsRequest.md)
 - [UpsertFundBookmarkRequest](docs/UpsertFundBookmarkRequest.md)
 - [UpsertIndexConventionRequest](docs/UpsertIndexConventionRequest.md)
 - [UpsertInstrumentEventRequest](docs/UpsertInstrumentEventRequest.md)
 - [UpsertInstrumentEventsResponse](docs/UpsertInstrumentEventsResponse.md)
 - [UpsertInstrumentPropertiesResponse](docs/UpsertInstrumentPropertiesResponse.md)
 - [UpsertInstrumentPropertyRequest](docs/UpsertInstrumentPropertyRequest.md)
 - [UpsertInstrumentsResponse](docs/UpsertInstrumentsResponse.md)
 - [UpsertInvestmentAccountRequest](docs/UpsertInvestmentAccountRequest.md)
 - [UpsertInvestmentAccountsResponse](docs/UpsertInvestmentAccountsResponse.md)
 - [UpsertInvestorRecordRequest](docs/UpsertInvestorRecordRequest.md)
 - [UpsertInvestorRecordsResponse](docs/UpsertInvestorRecordsResponse.md)
 - [UpsertLegalEntitiesResponse](docs/UpsertLegalEntitiesResponse.md)
 - [UpsertLegalEntityAccessMetadataRequest](docs/UpsertLegalEntityAccessMetadataRequest.md)
 - [UpsertLegalEntityRequest](docs/UpsertLegalEntityRequest.md)
 - [UpsertPersonAccessMetadataRequest](docs/UpsertPersonAccessMetadataRequest.md)
 - [UpsertPersonRequest](docs/UpsertPersonRequest.md)
 - [UpsertPersonsResponse](docs/UpsertPersonsResponse.md)
 - [UpsertPortfolioAccessMetadataRequest](docs/UpsertPortfolioAccessMetadataRequest.md)
 - [UpsertPortfolioGroupAccessMetadataRequest](docs/UpsertPortfolioGroupAccessMetadataRequest.md)
 - [UpsertPortfolioTransactionsResponse](docs/UpsertPortfolioTransactionsResponse.md)
 - [UpsertQuoteAccessMetadataRuleRequest](docs/UpsertQuoteAccessMetadataRuleRequest.md)
 - [UpsertQuoteRequest](docs/UpsertQuoteRequest.md)
 - [UpsertQuotesResponse](docs/UpsertQuotesResponse.md)
 - [UpsertRecDefinitionPropertiesResponse](docs/UpsertRecDefinitionPropertiesResponse.md)
 - [UpsertRecipeComposerRequest](docs/UpsertRecipeComposerRequest.md)
 - [UpsertRecipeRequest](docs/UpsertRecipeRequest.md)
 - [UpsertReferencePortfolioConstituentPropertiesRequest](docs/UpsertReferencePortfolioConstituentPropertiesRequest.md)
 - [UpsertReferencePortfolioConstituentPropertiesResponse](docs/UpsertReferencePortfolioConstituentPropertiesResponse.md)
 - [UpsertReferencePortfolioConstituentsRequest](docs/UpsertReferencePortfolioConstituentsRequest.md)
 - [UpsertReferencePortfolioConstituentsResponse](docs/UpsertReferencePortfolioConstituentsResponse.md)
 - [UpsertRelationalDataPointRequest](docs/UpsertRelationalDataPointRequest.md)
 - [UpsertResourceRecordRequest](docs/UpsertResourceRecordRequest.md)
 - [UpsertResultValuesDataRequest](docs/UpsertResultValuesDataRequest.md)
 - [UpsertReturnsResponse](docs/UpsertReturnsResponse.md)
 - [UpsertScenarioRequest](docs/UpsertScenarioRequest.md)
 - [UpsertSingleStructuredDataResponse](docs/UpsertSingleStructuredDataResponse.md)
 - [UpsertStructuredDataResponse](docs/UpsertStructuredDataResponse.md)
 - [UpsertStructuredResultDataRequest](docs/UpsertStructuredResultDataRequest.md)
 - [UpsertSubscriptionRequest](docs/UpsertSubscriptionRequest.md)
 - [UpsertTaxCostRecordsResponse](docs/UpsertTaxCostRecordsResponse.md)
 - [UpsertTaxTreatmentOverrideRequest](docs/UpsertTaxTreatmentOverrideRequest.md)
 - [UpsertTaxpayerScopeRequest](docs/UpsertTaxpayerScopeRequest.md)
 - [UpsertTransactionPropertiesResponse](docs/UpsertTransactionPropertiesResponse.md)
 - [UpsertTransferAgencyOrderRequest](docs/UpsertTransferAgencyOrderRequest.md)
 - [UpsertTransferAgencyTransactionFromOrderRequest](docs/UpsertTransferAgencyTransactionFromOrderRequest.md)
 - [UpsertTransferAgencyTransactionsFromOrdersResponse](docs/UpsertTransferAgencyTransactionsFromOrdersResponse.md)
 - [UpsertTranslationScriptRequest](docs/UpsertTranslationScriptRequest.md)
 - [UpsertValuationAddressKeyTemplateRequest](docs/UpsertValuationAddressKeyTemplateRequest.md)
 - [UpsertValuationPointRequest](docs/UpsertValuationPointRequest.md)
 - [UpsertVirtualTransactionOverrideResponse](docs/UpsertVirtualTransactionOverrideResponse.md)
 - [UpsertWithholdingTaxClaimDeadlineRequest](docs/UpsertWithholdingTaxClaimDeadlineRequest.md)
 - [UpsertWithholdingTaxConfigurationRequest](docs/UpsertWithholdingTaxConfigurationRequest.md)
 - [UpsertWithholdingTaxDeMinimisCutOffRequest](docs/UpsertWithholdingTaxDeMinimisCutOffRequest.md)
 - [UpsertWithholdingTaxRateRequest](docs/UpsertWithholdingTaxRateRequest.md)
 - [User](docs/User.md)
 - [ValidateExpressionRequest](docs/ValidateExpressionRequest.md)
 - [ValidateExpressionResponse](docs/ValidateExpressionResponse.md)
 - [ValuationAddressKeyTemplate](docs/ValuationAddressKeyTemplate.md)
 - [ValuationPoint](docs/ValuationPoint.md)
 - [ValuationPointDataQueryParameters](docs/ValuationPointDataQueryParameters.md)
 - [ValuationPointDataRequest](docs/ValuationPointDataRequest.md)
 - [ValuationPointDataResponse](docs/ValuationPointDataResponse.md)
 - [ValuationPointDiagnostic](docs/ValuationPointDiagnostic.md)
 - [ValuationPointEntity](docs/ValuationPointEntity.md)
 - [ValuationPointInstrument](docs/ValuationPointInstrument.md)
 - [ValuationPointInstrumentEvent](docs/ValuationPointInstrumentEvent.md)
 - [ValuationPointOverview](docs/ValuationPointOverview.md)
 - [ValuationPointResourceListOfAccountedComplexMarketData](docs/ValuationPointResourceListOfAccountedComplexMarketData.md)
 - [ValuationPointResourceListOfAccountedQuote](docs/ValuationPointResourceListOfAccountedQuote.md)
 - [ValuationPointResourceListOfAccountedTransaction](docs/ValuationPointResourceListOfAccountedTransaction.md)
 - [ValuationPointResourceListOfFundCashStatementLocalCurrency](docs/ValuationPointResourceListOfFundCashStatementLocalCurrency.md)
 - [ValuationPointResourceListOfFundCashStatementRow](docs/ValuationPointResourceListOfFundCashStatementRow.md)
 - [ValuationPointResourceListOfFundJournalEntryLine](docs/ValuationPointResourceListOfFundJournalEntryLine.md)
 - [ValuationPointResourceListOfPnlJournalEntryLine](docs/ValuationPointResourceListOfPnlJournalEntryLine.md)
 - [ValuationPointResourceListOfTrialBalance](docs/ValuationPointResourceListOfTrialBalance.md)
 - [ValuationPointResourceListOfUnsettledTransaction](docs/ValuationPointResourceListOfUnsettledTransaction.md)
 - [ValuationPointResourceListOfValuationPointSettlementActivity](docs/ValuationPointResourceListOfValuationPointSettlementActivity.md)
 - [ValuationPointSettlementActivity](docs/ValuationPointSettlementActivity.md)
 - [ValuationPointSettlementActivityQueryParameters](docs/ValuationPointSettlementActivityQueryParameters.md)
 - [ValuationRequest](docs/ValuationRequest.md)
 - [ValuationSchedule](docs/ValuationSchedule.md)
 - [ValuationsReconciliationRequest](docs/ValuationsReconciliationRequest.md)
 - [ValueType](docs/ValueType.md)
 - [VendorDependency](docs/VendorDependency.md)
 - [VendorLibrary](docs/VendorLibrary.md)
 - [VendorModelRule](docs/VendorModelRule.md)
 - [Version](docs/Version.md)
 - [VersionSummaryDto](docs/VersionSummaryDto.md)
 - [VersionedResourceListOfA2BDataRecord](docs/VersionedResourceListOfA2BDataRecord.md)
 - [VersionedResourceListOfA2BMovementRecord](docs/VersionedResourceListOfA2BMovementRecord.md)
 - [VersionedResourceListOfFundA2BDataRecord](docs/VersionedResourceListOfFundA2BDataRecord.md)
 - [VersionedResourceListOfFundA2BMovementRecord](docs/VersionedResourceListOfFundA2BMovementRecord.md)
 - [VersionedResourceListOfHoldingContributor](docs/VersionedResourceListOfHoldingContributor.md)
 - [VersionedResourceListOfJournalEntryLine](docs/VersionedResourceListOfJournalEntryLine.md)
 - [VersionedResourceListOfOpenCloseMovementRecord](docs/VersionedResourceListOfOpenCloseMovementRecord.md)
 - [VersionedResourceListOfOutputTransaction](docs/VersionedResourceListOfOutputTransaction.md)
 - [VersionedResourceListOfPortfolioHolding](docs/VersionedResourceListOfPortfolioHolding.md)
 - [VersionedResourceListOfTransaction](docs/VersionedResourceListOfTransaction.md)
 - [VersionedResourceListOfTransactionSettlementInstruction](docs/VersionedResourceListOfTransactionSettlementInstruction.md)
 - [VersionedResourceListOfTrialBalance](docs/VersionedResourceListOfTrialBalance.md)
 - [VersionedResourceListWithPostBodiesOfSettlementInstructionWithTransactionToSettlementInstructionQuery](docs/VersionedResourceListWithPostBodiesOfSettlementInstructionWithTransactionToSettlementInstructionQuery.md)
 - [VersionedResourceListWithWarningsOfPortfolioHolding](docs/VersionedResourceListWithWarningsOfPortfolioHolding.md)
 - [VersionedResourceListWithWarningsOfRegistryLine](docs/VersionedResourceListWithWarningsOfRegistryLine.md)
 - [VirtualDocument](docs/VirtualDocument.md)
 - [VirtualDocumentRow](docs/VirtualDocumentRow.md)
 - [VirtualRow](docs/VirtualRow.md)
 - [VirtualTransactionOverrideRecord](docs/VirtualTransactionOverrideRecord.md)
 - [VirtualTransactionOverridesResponse](docs/VirtualTransactionOverridesResponse.md)
 - [VolCubeOptions](docs/VolCubeOptions.md)
 - [VolSurfaceShiftDefinition](docs/VolSurfaceShiftDefinition.md)
 - [VolSurfaceShiftMode](docs/VolSurfaceShiftMode.md)
 - [VolatilityMetric](docs/VolatilityMetric.md)
 - [VolatilitySwap](docs/VolatilitySwap.md)
 - [Warning](docs/Warning.md)
 - [WarrantsExerciseEvent](docs/WarrantsExerciseEvent.md)
 - [WashSaleTakeOn](docs/WashSaleTakeOn.md)
 - [WeekendMask](docs/WeekendMask.md)
 - [WeightedAllocationServiceRunRequest](docs/WeightedAllocationServiceRunRequest.md)
 - [WeightedInstrument](docs/WeightedInstrument.md)
 - [WeightedInstrumentInLineLookupIdentifiers](docs/WeightedInstrumentInLineLookupIdentifiers.md)
 - [WeightedInstruments](docs/WeightedInstruments.md)
 - [WholeLoanFacility](docs/WholeLoanFacility.md)
 - [WhtParameters](docs/WhtParameters.md)
 - [WithholdingTaxAlternativeMatch](docs/WithholdingTaxAlternativeMatch.md)
 - [WithholdingTaxClaim](docs/WithholdingTaxClaim.md)
 - [WithholdingTaxClaimCorrections](docs/WithholdingTaxClaimCorrections.md)
 - [WithholdingTaxClaimDeadline](docs/WithholdingTaxClaimDeadline.md)
 - [WithholdingTaxClaimFutureBooking](docs/WithholdingTaxClaimFutureBooking.md)
 - [WithholdingTaxClaimInstruction](docs/WithholdingTaxClaimInstruction.md)
 - [WithholdingTaxClaimInstructionCorrection](docs/WithholdingTaxClaimInstructionCorrection.md)
 - [WithholdingTaxClaimInstructionPart](docs/WithholdingTaxClaimInstructionPart.md)
 - [WithholdingTaxClaimPart](docs/WithholdingTaxClaimPart.md)
 - [WithholdingTaxClaimYearEnd](docs/WithholdingTaxClaimYearEnd.md)
 - [WithholdingTaxConfiguration](docs/WithholdingTaxConfiguration.md)
 - [WithholdingTaxDataset](docs/WithholdingTaxDataset.md)
 - [WithholdingTaxDatasetDefinitions](docs/WithholdingTaxDatasetDefinitions.md)
 - [WithholdingTaxDeMinimisCutOff](docs/WithholdingTaxDeMinimisCutOff.md)
 - [WithholdingTaxMatchedRule](docs/WithholdingTaxMatchedRule.md)
 - [WithholdingTaxRateResponse](docs/WithholdingTaxRateResponse.md)
 - [WithholdingTaxRateSplit](docs/WithholdingTaxRateSplit.md)
 - [WithholdingTaxRateTiers](docs/WithholdingTaxRateTiers.md)
 - [WithholdingTaxReliefAtSourceFlags](docs/WithholdingTaxReliefAtSourceFlags.md)
 - [WithholdingTaxResolution](docs/WithholdingTaxResolution.md)
 - [WithholdingTaxResolutionProvenance](docs/WithholdingTaxResolutionProvenance.md)
 - [WithholdingTaxUnresolvedDimension](docs/WithholdingTaxUnresolvedDimension.md)
 - [WithholdingTaxValueSource](docs/WithholdingTaxValueSource.md)
 - [Workspace](docs/Workspace.md)
 - [WorkspaceCreationRequest](docs/WorkspaceCreationRequest.md)
 - [WorkspaceItem](docs/WorkspaceItem.md)
 - [WorkspaceItemCreationRequest](docs/WorkspaceItemCreationRequest.md)
 - [WorkspaceItemUpdateRequest](docs/WorkspaceItemUpdateRequest.md)
 - [WorkspacePermittedItemActions](docs/WorkspacePermittedItemActions.md)
 - [WorkspaceUpdateRequest](docs/WorkspaceUpdateRequest.md)
 - [WorkspaceVisibility](docs/WorkspaceVisibility.md)
 - [WorthlessEvent](docs/WorthlessEvent.md)
 - [WritebackConfiguration](docs/WritebackConfiguration.md)
 - [WritebackResultPattern](docs/WritebackResultPattern.md)
 - [WritebackSuggestion](docs/WritebackSuggestion.md)
 - [YearMonthDay](docs/YearMonthDay.md)
 - [YieldCurveData](docs/YieldCurveData.md)

