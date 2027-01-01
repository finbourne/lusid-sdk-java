# FundsApi

All URIs are relative to *https://fbn-prd.lusid.com/api*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**acceptEstimateValuationPoint**](FundsApi.md#acceptEstimateValuationPoint) | **POST** /api/funds/{scope}/{code}/valuationpoints/$acceptestimate | [EARLY ACCESS] AcceptEstimateValuationPoint: Accepts an Estimate Valuation Point. |
| [**accrueCarry**](FundsApi.md#accrueCarry) | **POST** /api/funds/{scope}/{code}/carry/$accrue | [EARLY ACCESS] AccrueCarry: [EXPERIMENTAL] AccrueCarry: Accrue carried interest to the Fund&#39;s partners. |
| [**acknowledgeTaxLateChanges**](FundsApi.md#acknowledgeTaxLateChanges) | **POST** /api/funds/{scope}/{code}/tax/late-changes/$acknowledge | [EARLY ACCESS] AcknowledgeTaxLateChanges: [EARLY ACCESS] AcknowledgeTaxLateChanges: Acknowledge the changes made to a tax period after its tax return went Final. |
| [**addAllocationGroups**](FundsApi.md#addAllocationGroups) | **POST** /api/funds/{scope}/{code}/allocationgroups | [EARLY ACCESS] AddAllocationGroups: Add Allocation Groups to a Fund. |
| [**addSeries**](FundsApi.md#addSeries) | **POST** /api/funds/{scope}/{code}/series | [EARLY ACCESS] AddSeries: Add Series to a Fund. |
| [**addShareClasses**](FundsApi.md#addShareClasses) | **POST** /api/funds/{scope}/{code}/shareclasses | [EXPERIMENTAL] AddShareClasses: Add ShareClasses to a Fund. |
| [**advanceTaxReturn**](FundsApi.md#advanceTaxReturn) | **POST** /api/funds/{scope}/{code}/tax/return/$advance | [EARLY ACCESS] AdvanceTaxReturn: [EARLY ACCESS] AdvanceTaxReturn: Advance the tax return one workflow step. |
| [**approveTaxProvision**](FundsApi.md#approveTaxProvision) | **POST** /api/funds/{scope}/{code}/valuationpoints/{diaryEntryCode}/tax/provision/$approve | [EARLY ACCESS] ApproveTaxProvision: [EARLY ACCESS] ApproveTaxProvision: Approve the deferred-tax provision of a Valuation Point. |
| [**calculateManagementFees**](FundsApi.md#calculateManagementFees) | **POST** /api/funds/{scope}/{code}/fees/$calculate | [EARLY ACCESS] CalculateManagementFees: [EXPERIMENTAL] CalculateManagementFees: Calculate the management fee per partner for a period. |
| [**cancelAdjustHoldingsForFund**](FundsApi.md#cancelAdjustHoldingsForFund) | **DELETE** /api/funds/{scope}/{code}/holdings | [EXPERIMENTAL] CancelAdjustHoldingsForFund: Cancel adjust holdings for Fund |
| [**checkPartnershipTransactionTypes**](FundsApi.md#checkPartnershipTransactionTypes) | **GET** /api/funds/{scope}/{code}/partnershipaccounting/typecheck | [EARLY ACCESS] CheckPartnershipTransactionTypes: [EXPERIMENTAL] CheckPartnershipTransactionTypes: Check the Fund&#39;s transaction types against its partnership configuration pack. |
| [**createFacility**](FundsApi.md#createFacility) | **POST** /api/funds/{scope}/{code}/facilities | [EARLY ACCESS] CreateFacility: [EARLY ACCESS] CreateFacility: Create a Facility. |
| [**createFee**](FundsApi.md#createFee) | **POST** /api/funds/{scope}/{code}/fees | [EARLY ACCESS] CreateFee: Create a Fee. |
| [**createFund**](FundsApi.md#createFund) | **POST** /api/funds/{scope} | [EARLY ACCESS] CreateFund: Create a Fund. |
| [**createFundV2**](FundsApi.md#createFundV2) | **POST** /api/funds/v2/{scope} | [EARLY ACCESS] CreateFundV2: Create a Fund V2 (Preview). |
| [**createPartnerAllocationTable**](FundsApi.md#createPartnerAllocationTable) | **POST** /api/funds/{scope}/{code}/partnerallocationtables | [EARLY ACCESS] CreatePartnerAllocationTable: [EXPERIMENTAL] CreatePartnerAllocationTable: Supply a partner allocation table for a period of the Fund. |
| [**createValuationPoint**](FundsApi.md#createValuationPoint) | **POST** /api/funds/{scope}/{code}/valuationpoints/$create | [EARLY ACCESS] CreateValuationPoint: Create a Valuation Point. |
| [**deactivateNavTypes**](FundsApi.md#deactivateNavTypes) | **POST** /api/funds/{scope}/{code}/deactivateNavTypes | [EARLY ACCESS] DeactivateNavTypes: Deactivate NAV types on a Fund. |
| [**deleteBookmark**](FundsApi.md#deleteBookmark) | **DELETE** /api/funds/{scope}/{code}/bookmarks/{bookmarkCode} | [EARLY ACCESS] DeleteBookmark: Delete a Bookmark. |
| [**deleteFacility**](FundsApi.md#deleteFacility) | **DELETE** /api/funds/{scope}/{code}/facilities/{facilityCode} | [EARLY ACCESS] DeleteFacility: [EARLY ACCESS] DeleteFacility: Delete a Facility. |
| [**deleteFee**](FundsApi.md#deleteFee) | **DELETE** /api/funds/{scope}/{code}/fees/{feeCode} | [EARLY ACCESS] DeleteFee: Delete a Fee. |
| [**deleteFund**](FundsApi.md#deleteFund) | **DELETE** /api/funds/{scope}/{code} | [EARLY ACCESS] DeleteFund: Delete a Fund. |
| [**deleteNavActivityAdjustments**](FundsApi.md#deleteNavActivityAdjustments) | **POST** /api/funds/{scope}/{code}/navAdjustment/$delete | [EARLY ACCESS] DeleteNavActivityAdjustments: Delete Nav activity adjustments. |
| [**deletePartnerAllocationTable**](FundsApi.md#deletePartnerAllocationTable) | **DELETE** /api/funds/{scope}/{code}/partnerallocationtables/{tableCode} | [EARLY ACCESS] DeletePartnerAllocationTable: [EXPERIMENTAL] DeletePartnerAllocationTable: Delete a partner allocation table. |
| [**deleteSeries**](FundsApi.md#deleteSeries) | **DELETE** /api/funds/{scope}/{code}/shareclasses/{shareClassCode}/series/{seriesIdentifier} | [EARLY ACCESS] DeleteSeries: [EARLY ACCESS] DeleteSeries: Remove a Series from a Share Class of a Fund. |
| [**deleteTaxCostRecord**](FundsApi.md#deleteTaxCostRecord) | **DELETE** /api/funds/{scope}/{code}/taxcostrecords/{taxCostRecordCode} | [EXPERIMENTAL] DeleteTaxCostRecord: [EXPERIMENTAL] DeleteTaxCostRecord: Delete a Tax Cost Record. |
| [**deleteValuationPoint**](FundsApi.md#deleteValuationPoint) | **DELETE** /api/funds/{scope}/{code}/valuationpoints/{diaryEntryCode} | [EARLY ACCESS] DeleteValuationPoint: Delete a Valuation Point. |
| [**diffPartnerStatement**](FundsApi.md#diffPartnerStatement) | **GET** /api/funds/{scope}/{code}/partners/{investorRecordId}/statements/{statementId}/$diff | [EARLY ACCESS] DiffPartnerStatement: [EXPERIMENTAL] DiffPartnerStatement: Compare two of a partner&#39;s statements. |
| [**dryRunPartnerAllocationTable**](FundsApi.md#dryRunPartnerAllocationTable) | **POST** /api/funds/{scope}/{code}/partnerallocationtables/{tableCode}/$dryrun | [EARLY ACCESS] DryRunPartnerAllocationTable: [EXPERIMENTAL] DryRunPartnerAllocationTable: Dry-run a partner allocation table. |
| [**finaliseCandidateValuationPoint**](FundsApi.md#finaliseCandidateValuationPoint) | **POST** /api/funds/{scope}/{code}/valuationpoints/$finalisecandidate | [EARLY ACCESS] FinaliseCandidateValuationPoint: Finalise a Candidate Valuation Point. |
| [**getA2BDataForFund**](FundsApi.md#getA2BDataForFund) | **POST** /api/funds/{scope}/{code}/valuationpoints/a2b/$query | [EARLY ACCESS] GetA2BDataForFund: Get A2B data for a Fund. |
| [**getA2BMovementsForFund**](FundsApi.md#getA2BMovementsForFund) | **POST** /api/funds/{scope}/{code}/valuationpoints/a2bmovements/$query | [EARLY ACCESS] GetA2BMovementsForFund: Get A2B movements for transaction portfolios in a Fund. |
| [**getFacility**](FundsApi.md#getFacility) | **GET** /api/funds/{scope}/{code}/facilities/{facilityCode} | [EARLY ACCESS] GetFacility: [EARLY ACCESS] GetFacility: Get a Facility for a specified Fund. |
| [**getFee**](FundsApi.md#getFee) | **GET** /api/funds/{scope}/{code}/fees/{feeCode} | [EARLY ACCESS] GetFee: Get a Fee for a specified Fund. |
| [**getFeeProperties**](FundsApi.md#getFeeProperties) | **GET** /api/funds/{scope}/{code}/fees/{feeCode}/properties | [EARLY ACCESS] GetFeeProperties: Get Fee properties. |
| [**getFund**](FundsApi.md#getFund) | **GET** /api/funds/{scope}/{code} | [EARLY ACCESS] GetFund: Get a Fund. |
| [**getFundPerformance**](FundsApi.md#getFundPerformance) | **GET** /api/funds/{scope}/{code}/performance | [EARLY ACCESS] GetFundPerformance: [EARLY ACCESS] GetFundPerformance: Get a fund&#39;s performance measures over all its partners. |
| [**getFundProperties**](FundsApi.md#getFundProperties) | **GET** /api/funds/{scope}/{code}/properties | [EARLY ACCESS] GetFundProperties: Get Fund properties. |
| [**getFundTaxScope**](FundsApi.md#getFundTaxScope) | **GET** /api/funds/{scope}/{code}/tax/scope | [EARLY ACCESS] GetFundTaxScope: [EARLY ACCESS] GetFundTaxScope: Get the UK chargeable-gains tax scope of a fund. |
| [**getHoldingContributorsForFund**](FundsApi.md#getHoldingContributorsForFund) | **POST** /api/funds/{scope}/{code}/holdings/{holdingId}/contributors | [EARLY ACCESS] GetHoldingContributorsForFund: Get holdings contributors for transaction portfolios in a Fund. |
| [**getHoldingsForFund**](FundsApi.md#getHoldingsForFund) | **POST** /api/funds/{scope}/{code}/$holdings | [EARLY ACCESS] GetHoldingsForFund: Get holdings for transaction portfolios in a Fund. |
| [**getOpenCloseMovementReportForFund**](FundsApi.md#getOpenCloseMovementReportForFund) | **POST** /api/funds/{scope}/{code}/valuationpoints/openclose/$query | [EARLY ACCESS] GetOpenCloseMovementReportForFund: Get the open, close and movement report for a Fund. |
| [**getPartnerAllocationTable**](FundsApi.md#getPartnerAllocationTable) | **GET** /api/funds/{scope}/{code}/partnerallocationtables/{tableCode} | [EARLY ACCESS] GetPartnerAllocationTable: [EXPERIMENTAL] GetPartnerAllocationTable: Get a partner allocation table of the Fund. |
| [**getPartnerCapitalAccount**](FundsApi.md#getPartnerCapitalAccount) | **GET** /api/funds/{scope}/{code}/partners/{irScope}/{irCode}/capitalaccount | [EARLY ACCESS] GetPartnerCapitalAccount: [EARLY ACCESS] GetPartnerCapitalAccount: Get a partner&#39;s capital account statement. |
| [**getPartnerPerformance**](FundsApi.md#getPartnerPerformance) | **GET** /api/funds/{scope}/{code}/partners/{irScope}/{irCode}/performance | [EARLY ACCESS] GetPartnerPerformance: [EARLY ACCESS] GetPartnerPerformance: Get a partner&#39;s performance measures. |
| [**getPartnerUnfundedReconciliation**](FundsApi.md#getPartnerUnfundedReconciliation) | **GET** /api/funds/{scope}/{code}/partners/{investorRecordId}/unfundedreconciliation | [EARLY ACCESS] GetPartnerUnfundedReconciliation: [EARLY ACCESS] GetPartnerUnfundedReconciliation: Get a partner&#39;s unfunded commitment statement. |
| [**getPartners**](FundsApi.md#getPartners) | **GET** /api/funds/{scope}/{code}/partners | [EARLY ACCESS] GetPartners: [EARLY ACCESS] GetPartners: Get the partners of a partnership fund. |
| [**getPartnershipConfigPack**](FundsApi.md#getPartnershipConfigPack) | **GET** /api/funds/{scope}/{code}/partnershipaccounting/configpack | [EARLY ACCESS] GetPartnershipConfigPack: [EXPERIMENTAL] GetPartnershipConfigPack: Get the partnership configuration pack of a Fund. |
| [**getRegistryForFund**](FundsApi.md#getRegistryForFund) | **GET** /api/funds/{scope}/{code}/registry | [EARLY ACCESS] GetRegistryForFund: [EARLY ACCESS] GetRegistryForFund: Get the registry of a Fund. |
| [**getSeries**](FundsApi.md#getSeries) | **GET** /api/funds/{scope}/{code}/series | [EARLY ACCESS] GetSeries: [EARLY ACCESS] GetSeries: List the Series of a Fund. |
| [**getTaxDeemedDisposal**](FundsApi.md#getTaxDeemedDisposal) | **GET** /api/funds/{scope}/{code}/tax/deemed-disposals/{holdingId}/{date} | [EARLY ACCESS] GetTaxDeemedDisposal: [EARLY ACCESS] GetTaxDeemedDisposal: Get one deemed disposal. |
| [**getTaxDeemedDisposals**](FundsApi.md#getTaxDeemedDisposals) | **GET** /api/funds/{scope}/{code}/tax/deemed-disposals | [EARLY ACCESS] GetTaxDeemedDisposals: [EARLY ACCESS] GetTaxDeemedDisposals: List the deemed disposals of a Fund or company. |
| [**getTaxFundReconciliation**](FundsApi.md#getTaxFundReconciliation) | **GET** /api/funds/{scope}/{code}/tax/fund-reconciliation | [EARLY ACCESS] GetTaxFundReconciliation: [EARLY ACCESS] GetTaxFundReconciliation: Reconcile a company&#39;s tax figures to its member funds. |
| [**getTaxFundReconciliationHolding**](FundsApi.md#getTaxFundReconciliationHolding) | **GET** /api/funds/{scope}/{code}/tax/fund-reconciliation/holdings/{holdingId} | [EARLY ACCESS] GetTaxFundReconciliationHolding: [EARLY ACCESS] GetTaxFundReconciliationHolding: Drill into one holding of the company-to-funds reconciliation. |
| [**getTaxLateChangeImpact**](FundsApi.md#getTaxLateChangeImpact) | **GET** /api/funds/{scope}/{code}/tax/late-changes/impact | [EARLY ACCESS] GetTaxLateChangeImpact: [EARLY ACCESS] GetTaxLateChangeImpact: Get the impact of the changes made to a tax period after its tax return went Final. |
| [**getTaxLedgerReconciliation**](FundsApi.md#getTaxLedgerReconciliation) | **GET** /api/funds/{scope}/{code}/tax/ledger-reconciliation | [EARLY ACCESS] GetTaxLedgerReconciliation: [EARLY ACCESS] GetTaxLedgerReconciliation: Reconcile the tax figures of a Fund or company to its ledger. |
| [**getTaxLedgerReconciliationHolding**](FundsApi.md#getTaxLedgerReconciliationHolding) | **GET** /api/funds/{scope}/{code}/tax/ledger-reconciliation/holdings/{holdingId} | [EARLY ACCESS] GetTaxLedgerReconciliationHolding: [EARLY ACCESS] GetTaxLedgerReconciliationHolding: Drill into one holding of the tax-to-ledger reconciliation. |
| [**getTaxProvision**](FundsApi.md#getTaxProvision) | **GET** /api/funds/{scope}/{code}/tax/provision | [EARLY ACCESS] GetTaxProvision: [EARLY ACCESS] GetTaxProvision: Get the deferred-tax provision of a Valuation Point. |
| [**getTaxReturn**](FundsApi.md#getTaxReturn) | **GET** /api/funds/{scope}/{code}/tax/return | [EARLY ACCESS] GetTaxReturn: [EARLY ACCESS] GetTaxReturn: Get the year-end tax return of a Fund or company. |
| [**getTaxSyncStatus**](FundsApi.md#getTaxSyncStatus) | **GET** /api/funds/{scope}/{code}/tax/sync | [EARLY ACCESS] GetTaxSyncStatus: [EARLY ACCESS] GetTaxSyncStatus: Get the tax sync position of each portfolio in a Fund. |
| [**getTaxTakeOnReconciliation**](FundsApi.md#getTaxTakeOnReconciliation) | **GET** /api/funds/{scope}/{code}/tax/take-on/reconciliation | [EARLY ACCESS] GetTaxTakeOnReconciliation: [EARLY ACCESS] GetTaxTakeOnReconciliation: Reconcile the chargeable gains take-on of a Fund or company. |
| [**getTaxTakeOnReconciliationCheck**](FundsApi.md#getTaxTakeOnReconciliationCheck) | **GET** /api/funds/{scope}/{code}/tax/take-on/reconciliation/checks/{checkId} | [EARLY ACCESS] GetTaxTakeOnReconciliationCheck: [EARLY ACCESS] GetTaxTakeOnReconciliationCheck: Drill into one check of the take-on reconciliation. |
| [**getTaxTakeOnStatus**](FundsApi.md#getTaxTakeOnStatus) | **GET** /api/funds/{scope}/{code}/tax/take-on/status | [EARLY ACCESS] GetTaxTakeOnStatus: [EARLY ACCESS] GetTaxTakeOnStatus: Get how far the chargeable gains take-on of a Fund or company has got. |
| [**getValuationForFund**](FundsApi.md#getValuationForFund) | **POST** /api/funds/{scope}/{code}/$valuation | [EARLY ACCESS] GetValuationForFund: Perform valuation for a Fund. |
| [**getValuationPointData**](FundsApi.md#getValuationPointData) | **POST** /api/funds/{scope}/{code}/valuationpoints/$query | [EARLY ACCESS] GetValuationPointData: Get Valuation Point Data for a Fund. |
| [**getValuationPointJournalEntryLines**](FundsApi.md#getValuationPointJournalEntryLines) | **POST** /api/funds/{scope}/{code}/valuationpoints/journalentrylines/$query | [EARLY ACCESS] GetValuationPointJournalEntryLines: Get the Journal Entry Lines for the given Fund. |
| [**getValuationPointPnlSummary**](FundsApi.md#getValuationPointPnlSummary) | **POST** /api/funds/{scope}/{code}/valuationpoints/pnlsummary/$query | [EARLY ACCESS] GetValuationPointPnlSummary: Get a PnL summary for the given Valuation Point in the Fund. |
| [**getValuationPointQuotes**](FundsApi.md#getValuationPointQuotes) | **POST** /api/funds/{scope}/{code}/valuationpoints/quotes/$query | [EARLY ACCESS] GetValuationPointQuotes: Get the Quotes for the given Fund and Valuation Point. |
| [**getValuationPointSettlementActivity**](FundsApi.md#getValuationPointSettlementActivity) | **POST** /api/funds/{scope}/{code}/valuationpoints/settlementactivity/$query | [EARLY ACCESS] GetValuationPointSettlementActivity: Get the Settlement Activity for the given Fund. |
| [**getValuationPointTransactions**](FundsApi.md#getValuationPointTransactions) | **POST** /api/funds/{scope}/{code}/valuationpoints/transactions/$query | [EARLY ACCESS] GetValuationPointTransactions: Get the Transactions for the given Fund. |
| [**getValuationPointTrialBalance**](FundsApi.md#getValuationPointTrialBalance) | **POST** /api/funds/{scope}/{code}/valuationpoints/trialbalance/$query | [EARLY ACCESS] GetValuationPointTrialBalance: Get Trial Balance for the given Fund. |
| [**getValuationPointUnsettledTransactions**](FundsApi.md#getValuationPointUnsettledTransactions) | **POST** /api/funds/{scope}/{code}/valuationpoints/unsettledtransactions/$query | [EARLY ACCESS] GetValuationPointUnsettledTransactions: Get Unsettled Transactions for the given Fund. |
| [**listFacilities**](FundsApi.md#listFacilities) | **GET** /api/funds/{scope}/{code}/facilities | [EARLY ACCESS] ListFacilities: [EARLY ACCESS] ListFacilities: List Facilities for a specified Fund. |
| [**listFeeCalculationBaseKeys**](FundsApi.md#listFeeCalculationBaseKeys) | **GET** /api/funds/{scope}/{code}/fees/$calculationbasekeys | [EARLY ACCESS] ListFeeCalculationBaseKeys: List the keys the calculation base of a Fee can use. |
| [**listFees**](FundsApi.md#listFees) | **GET** /api/funds/{scope}/{code}/fees | [EARLY ACCESS] ListFees: List Fees for a specified Fund. |
| [**listFundCalendar**](FundsApi.md#listFundCalendar) | **GET** /api/funds/{scope}/{code}/calendar | [EARLY ACCESS] ListFundCalendar: List Fund Calendar. |
| [**listFundCalendarEntries**](FundsApi.md#listFundCalendarEntries) | **GET** /api/funds/{scope}/{code}/calendars | [EARLY ACCESS] ListFundCalendarEntries: List Fund Calendar Entries. |
| [**listFunds**](FundsApi.md#listFunds) | **GET** /api/funds | [EARLY ACCESS] ListFunds: List Funds. |
| [**listNavActivityAdjustments**](FundsApi.md#listNavActivityAdjustments) | **GET** /api/funds/{scope}/{code}/navAdjustment | [EARLY ACCESS] ListNavActivityAdjustments: List NAV adjustment activities applied to a valuation point |
| [**listPartnerAllocationTables**](FundsApi.md#listPartnerAllocationTables) | **GET** /api/funds/{scope}/{code}/partnerallocationtables | [EARLY ACCESS] ListPartnerAllocationTables: [EXPERIMENTAL] ListPartnerAllocationTables: List the partner allocation tables of the Fund. |
| [**listPartnerCapitalAccounts**](FundsApi.md#listPartnerCapitalAccounts) | **GET** /api/funds/{scope}/{code}/capitalaccounts | [EARLY ACCESS] ListPartnerCapitalAccounts: [EARLY ACCESS] ListPartnerCapitalAccounts: List the capital account statements of a fund&#39;s partners. |
| [**listPartnerStatements**](FundsApi.md#listPartnerStatements) | **GET** /api/funds/{scope}/{code}/partners/{investorRecordId}/statements | [EARLY ACCESS] ListPartnerStatements: [EXPERIMENTAL] ListPartnerStatements: List the statements produced for a partner. |
| [**listTaxChanges**](FundsApi.md#listTaxChanges) | **GET** /api/funds/{scope}/{code}/tax/changes | [EARLY ACCESS] ListTaxChanges: [EARLY ACCESS] ListTaxChanges: List what changed in the tax records of a Fund between two asAt times. |
| [**listTaxClients**](FundsApi.md#listTaxClients) | **GET** /api/tax/clients | [EARLY ACCESS] ListTaxClients: [EARLY ACCESS] ListTaxClients: List the clients of the tax area. |
| [**listTaxCostRecords**](FundsApi.md#listTaxCostRecords) | **GET** /api/funds/{scope}/{code}/taxcostrecords | [EXPERIMENTAL] ListTaxCostRecords: [EXPERIMENTAL] ListTaxCostRecords: List Tax Cost Records for a specified Fund. |
| [**listTaxExceptions**](FundsApi.md#listTaxExceptions) | **GET** /api/funds/{scope}/{code}/tax/exceptions | [EARLY ACCESS] ListTaxExceptions: [EARLY ACCESS] ListTaxExceptions: List the open tax exceptions of a Fund. |
| [**listTaxExceptionsAcrossFunds**](FundsApi.md#listTaxExceptionsAcrossFunds) | **GET** /api/tax/exceptions | [EARLY ACCESS] ListTaxExceptionsAcrossFunds: [EARLY ACCESS] ListTaxExceptionsAcrossFunds: List the open tax exceptions across every Fund. |
| [**listTaxLateChanges**](FundsApi.md#listTaxLateChanges) | **GET** /api/funds/{scope}/{code}/tax/late-changes | [EARLY ACCESS] ListTaxLateChanges: [EARLY ACCESS] ListTaxLateChanges: List the items of a tax period that changed after its tax return went Final. |
| [**listTaxProvisions**](FundsApi.md#listTaxProvisions) | **GET** /api/funds/{scope}/{code}/tax/provisions | [EARLY ACCESS] ListTaxProvisions: [EARLY ACCESS] ListTaxProvisions: List the deferred-tax provisions of a Fund. |
| [**listTaxTakeOnRecords**](FundsApi.md#listTaxTakeOnRecords) | **GET** /api/funds/{scope}/{code}/tax/take-on/records | [EARLY ACCESS] ListTaxTakeOnRecords: [EARLY ACCESS] ListTaxTakeOnRecords: List the chargeable gains take-on of a Fund or company as it was loaded. |
| [**listValuationPointComplexMarketData**](FundsApi.md#listValuationPointComplexMarketData) | **POST** /api/funds/{scope}/{code}/valuationpoints/complexmarketdata/$query | [EARLY ACCESS] ListValuationPointComplexMarketData: List the Complex Market Data for the given Fund and Valuation Point. |
| [**listValuationPointInstrumentEvents**](FundsApi.md#listValuationPointInstrumentEvents) | **GET** /api/funds/{scope}/{code}/valuationpoints/instrumentevents/$query | [EARLY ACCESS] ListValuationPointInstrumentEvents: List the instrument events of a valuation point |
| [**listValuationPointInstruments**](FundsApi.md#listValuationPointInstruments) | **GET** /api/funds/{scope}/{code}/valuationpoints/instruments/$query | [EARLY ACCESS] ListValuationPointInstruments: List Instruments inside a valuation point |
| [**listValuationPointOverview**](FundsApi.md#listValuationPointOverview) | **GET** /api/funds/{scope}/{code}/valuationPointOverview | [EARLY ACCESS] ListValuationPointOverview: List Valuation Points Overview for a given Fund. |
| [**patchFee**](FundsApi.md#patchFee) | **PATCH** /api/funds/{scope}/{code}/fees/{feeCode} | [EARLY ACCESS] PatchFee: Patch Fee. |
| [**patchFund**](FundsApi.md#patchFund) | **PATCH** /api/funds/{scope}/{code} | [EARLY ACCESS] PatchFund: Patch a Fund. |
| [**patchNavType**](FundsApi.md#patchNavType) | **PATCH** /api/funds/{scope}/{code}/navtypes/{navTypeCode} | [EXPERIMENTAL] PatchNavType: Patch a NAV type of a Fund. |
| [**producePartnerStatement**](FundsApi.md#producePartnerStatement) | **POST** /api/funds/{scope}/{code}/partners/{investorRecordId}/statements | [EARLY ACCESS] ProducePartnerStatement: [EXPERIMENTAL] ProducePartnerStatement: Produce a partner&#39;s capital statement for a period. |
| [**queryCashStatement**](FundsApi.md#queryCashStatement) | **POST** /api/funds/{scope}/{code}/valuationpoints/cashstatement/$query | [DEPRECATED] QueryCashStatement: [DEPRECATED] QueryCashStatement: Query cash statement for a Fund valuation point. |
| [**queryCashStatementLocalCurrency**](FundsApi.md#queryCashStatementLocalCurrency) | **POST** /api/funds/{scope}/{code}/valuationpoints/cashstatementlocalcurrency/$query | [EARLY ACCESS] QueryCashStatementLocalCurrency: [EXPERIMENTAL] QueryCashStatementLocalCurrency: Query the local-currency cash statement for a Fund valuation point. |
| [**reactivateNavTypes**](FundsApi.md#reactivateNavTypes) | **POST** /api/funds/{scope}/{code}/reactivateNavTypes | [EXPERIMENTAL] ReactivateNavTypes: [EXPERIMENTAL] ReactivateNavTypes: Reactivate previously deactivated NAV types on a Fund. |
| [**recalculateApportionmentFactors**](FundsApi.md#recalculateApportionmentFactors) | **POST** /api/funds/{scope}/{code}/valuationpoints/{valuationPointCode}/$recalculateapportionmentfactors | [EXPERIMENTAL] RecalculateApportionmentFactors: Recalculates the apportionment factors for the period after the Fund&#39;s last Final Valuation Point. |
| [**reopenTaxTakeOn**](FundsApi.md#reopenTaxTakeOn) | **POST** /api/funds/{scope}/{code}/tax/take-on/reopen | [EARLY ACCESS] ReopenTaxTakeOn: [EARLY ACCESS] ReopenTaxTakeOn: Reopen a signed-off chargeable gains take-on. |
| [**replacePartnerAllocationTable**](FundsApi.md#replacePartnerAllocationTable) | **PUT** /api/funds/{scope}/{code}/partnerallocationtables/{tableCode} | [EARLY ACCESS] ReplacePartnerAllocationTable: [EXPERIMENTAL] ReplacePartnerAllocationTable: Replace the content of a partner allocation table. |
| [**reseedFacilityBalance**](FundsApi.md#reseedFacilityBalance) | **POST** /api/funds/{scope}/{code}/facilities/{facilityCode}/$reseed | [EARLY ACCESS] ReseedFacilityBalance: [EARLY ACCESS] ReseedFacilityBalance: Re-seed a Facility&#39;s balance from its booked draws and repayments. |
| [**resplitPrepaidManagementFees**](FundsApi.md#resplitPrepaidManagementFees) | **POST** /api/funds/{scope}/{code}/fees/$resplit | [EARLY ACCESS] ResplitPrepaidManagementFees: [EXPERIMENTAL] ResplitPrepaidManagementFees: Re-split the Fund&#39;s prepaid management fee periods. |
| [**revertValuationPointToEstimate**](FundsApi.md#revertValuationPointToEstimate) | **POST** /api/funds/{scope}/{code}/valuationpoints/$reverttoestimate | [EARLY ACCESS] RevertValuationPointToEstimate: Reverts a Final Valuation Point to Estimate. |
| [**runPartnerAllocations**](FundsApi.md#runPartnerAllocations) | **POST** /api/funds/{scope}/{code}/partnerallocations/$run | [EARLY ACCESS] RunPartnerAllocations: [EXPERIMENTAL] RunPartnerAllocations: Allocate a period&#39;s income to the Fund&#39;s partners. |
| [**sendBackTaxReturn**](FundsApi.md#sendBackTaxReturn) | **POST** /api/funds/{scope}/{code}/tax/return/$sendback | [EARLY ACCESS] SendBackTaxReturn: [EARLY ACCESS] SendBackTaxReturn: Send the tax return back one workflow step. |
| [**setExternalDealingEstimatesCompleteness**](FundsApi.md#setExternalDealingEstimatesCompleteness) | **POST** /api/funds/{scope}/{code}/dealingestimates/$external/completeness | [EARLY ACCESS] SetExternalDealingEstimatesCompleteness: [EARLY ACCESS] SetExternalDealingEstimatesCompleteness: Declare a dealing point&#39;s external dealing estimates complete or not |
| [**setHoldingsForFund**](FundsApi.md#setHoldingsForFund) | **PUT** /api/funds/{scope}/{code}/holdings | [EXPERIMENTAL] SetHoldingsForFund: Set holdings for a Fund. |
| [**setHoldingsForNavTypesForFund**](FundsApi.md#setHoldingsForNavTypesForFund) | **PUT** /api/funds/{scope}/{code}/navtypes/holdings | [EXPERIMENTAL] SetHoldingsForNavTypesForFund: [EXPERIMENTAL] SetHoldingsForNavTypesForFund: Set holdings for multiple NAV types of a Fund. |
| [**setShareClassInstruments**](FundsApi.md#setShareClassInstruments) | **PUT** /api/funds/{scope}/{code}/shareclasses | [EARLY ACCESS] SetShareClassInstruments: Set the ShareClass Instruments on a Fund. |
| [**signOffTaxTakeOn**](FundsApi.md#signOffTaxTakeOn) | **POST** /api/funds/{scope}/{code}/tax/take-on/sign-off | [EARLY ACCESS] SignOffTaxTakeOn: [EARLY ACCESS] SignOffTaxTakeOn: Sign off the chargeable gains take-on of a Fund or company. |
| [**updateFacility**](FundsApi.md#updateFacility) | **PUT** /api/funds/{scope}/{code}/facilities/{facilityCode} | [EARLY ACCESS] UpdateFacility: [EARLY ACCESS] UpdateFacility: Update a Facility. |
| [**updateValuationPoint**](FundsApi.md#updateValuationPoint) | **PUT** /api/funds/{scope}/{code}/valuationpoints | [EARLY ACCESS] UpdateValuationPoint: Update a Valuation Point. |
| [**upsertBookmark**](FundsApi.md#upsertBookmark) | **POST** /api/funds/{scope}/{code}/bookmarks | [EARLY ACCESS] UpsertBookmark: Upsert a bookmark. |
| [**upsertDiaryEntryTypeValuationPoint**](FundsApi.md#upsertDiaryEntryTypeValuationPoint) | **POST** /api/funds/{scope}/{code}/valuationpoints | [EARLY ACCESS] UpsertDiaryEntryTypeValuationPoint: Upsert a Valuation Point. |
| [**upsertExternalDealingEstimates**](FundsApi.md#upsertExternalDealingEstimates) | **POST** /api/funds/{scope}/{code}/dealingestimates/$external | [EARLY ACCESS] UpsertExternalDealingEstimates: Load dealing estimates sent by an external transfer agent |
| [**upsertFeeProperties**](FundsApi.md#upsertFeeProperties) | **POST** /api/funds/{scope}/{code}/fees/{feeCode}/properties/$upsert | [EARLY ACCESS] UpsertFeeProperties: Upsert Fee properties. |
| [**upsertFundProperties**](FundsApi.md#upsertFundProperties) | **POST** /api/funds/{scope}/{code}/properties/$upsert | [EARLY ACCESS] UpsertFundProperties: Upsert Fund properties. |
| [**upsertNavActivityAdjustments**](FundsApi.md#upsertNavActivityAdjustments) | **POST** /api/funds/{scope}/{code}/navAdjustment | [EARLY ACCESS] UpsertNavActivityAdjustments: Upsert NAV adjustment activities to a valuation point |
| [**upsertShareClassProperties**](FundsApi.md#upsertShareClassProperties) | **POST** /api/funds/{scope}/{code}/shareclasses/{shareClassShortCode}/properties/$upsert | [EARLY ACCESS] UpsertShareClassProperties: Upsert Share Class properties. |
| [**upsertTaxCostRecords**](FundsApi.md#upsertTaxCostRecords) | **POST** /api/funds/{scope}/{code}/taxcostrecords | [EXPERIMENTAL] UpsertTaxCostRecords: [EXPERIMENTAL] UpsertTaxCostRecords: Upsert Tax Cost Records for a specified Fund. |



## acceptEstimateValuationPoint

> AcceptEstimateValuationPointResponse acceptEstimateValuationPoint(scope, code, valuationPointDataRequest, navTypeCode)

[EARLY ACCESS] AcceptEstimateValuationPoint: Accepts an Estimate Valuation Point.

Accepts the specified estimate Valuation Point.  Should the Valuation Point differ since the Valuation Point was last run, both Valuation Points will be returned and status will be marked as &#39;Candidate&#39;,  otherwise it will be marked as &#39;Final&#39;.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataRequest valuationPointDataRequest = new ValuationPointDataRequest(); // ValuationPointDataRequest | The valuationPointDataRequest which contains the Diary Entry code for the Estimate Valuation Point to move to Candidate or Final state.
        String navTypeCode = "navTypeCode_example"; // String | When provided, accepts the Valuation Point of the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // AcceptEstimateValuationPointResponse result = apiInstance.acceptEstimateValuationPoint(scope, code, valuationPointDataRequest, navTypeCode).execute(opts);

            AcceptEstimateValuationPointResponse result = apiInstance.acceptEstimateValuationPoint(scope, code, valuationPointDataRequest, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#acceptEstimateValuationPoint");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataRequest** | [**ValuationPointDataRequest**](ValuationPointDataRequest.md)| The valuationPointDataRequest which contains the Diary Entry code for the Estimate Valuation Point to move to Candidate or Final state. | |
| **navTypeCode** | **String**| When provided, accepts the Valuation Point of the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**AcceptEstimateValuationPointResponse**](AcceptEstimateValuationPointResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Accepted Estimate point and status after being Accepted |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## accrueCarry

> CarryAccrualResult accrueCarry(scope, code, carryAccrualRequest, asAt)

[EARLY ACCESS] AccrueCarry: [EXPERIMENTAL] AccrueCarry: Accrue carried interest to the Fund&#39;s partners.

Take the carry each partner has earned to the period end, as the waterfall states it, and book the movement  against what is already accrued on the books.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        CarryAccrualRequest carryAccrualRequest = new CarryAccrualRequest(); // CarryAccrualRequest | The carry to accrue.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund. Defaults to return the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // CarryAccrualResult result = apiInstance.accrueCarry(scope, code, carryAccrualRequest, asAt).execute(opts);

            CarryAccrualResult result = apiInstance.accrueCarry(scope, code, carryAccrualRequest, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#accrueCarry");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **carryAccrualRequest** | [**CarryAccrualRequest**](CarryAccrualRequest.md)| The carry to accrue. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund. Defaults to return the latest version if not specified. | [optional] |

### Return type

[**CarryAccrualResult**](CarryAccrualResult.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The carry accrual movement per partner. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## acknowledgeTaxLateChanges

> TaxLateChangeImpact acknowledgeTaxLateChanges(scope, code, taxLateChangeAcknowledgementRequest)

[EARLY ACCESS] AcknowledgeTaxLateChanges: [EARLY ACCESS] AcknowledgeTaxLateChanges: Acknowledge the changes made to a tax period after its tax return went Final.

Records that the user of the request has seen and accepts the late changes to a tax period as they stand now, with the reason given. Nothing is posted or held: the ledger of the Tax NAV type books its corrections whether or not the late changes are acknowledged. The request carries the impactDigest of the impact that was read with GetTaxLateChangeImpact. It is refused when the return is not Final, when the period has no late changes, and when the impactDigest is not that of the late changes as they stand now, because the period&#39;s records have changed since the impact was read: read the impact again and acknowledge what it shows. The impact is returned with acknowledged true and the acknowledgement added to its acknowledgements. Acknowledging the same late changes again, as the same user and for the same reason, records nothing more. When the period&#39;s records change again the digest changes, acknowledged goes back to false and the earlier acknowledgements stay on the record. Each acknowledgement is also a row of ListTaxLateChanges and of ListTaxChanges, at the level Acknowledgement.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        TaxLateChangeAcknowledgementRequest taxLateChangeAcknowledgementRequest = new TaxLateChangeAcknowledgementRequest(); // TaxLateChangeAcknowledgementRequest | The tax period, the digest of the impact that was read and the reason the late changes are accepted.
        try {
            // uncomment the below to set overrides at the request level
            // TaxLateChangeImpact result = apiInstance.acknowledgeTaxLateChanges(scope, code, taxLateChangeAcknowledgementRequest).execute(opts);

            TaxLateChangeImpact result = apiInstance.acknowledgeTaxLateChanges(scope, code, taxLateChangeAcknowledgementRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#acknowledgeTaxLateChanges");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **taxLateChangeAcknowledgementRequest** | [**TaxLateChangeAcknowledgementRequest**](TaxLateChangeAcknowledgementRequest.md)| The tax period, the digest of the impact that was read and the reason the late changes are accepted. | |

### Return type

[**TaxLateChangeImpact**](TaxLateChangeImpact.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The impact of the late changes to the tax period, with the acknowledgement on it. |  -  |
| **400** | The details of the input related failure |  -  |
| **409** | The impactDigest is not that of the late changes as they stand now. |  -  |
| **422** | The acknowledgements stored for the tax period cannot be read. |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## addAllocationGroups

> Fund addAllocationGroups(scope, code, allocationGroupDefinition)

[EARLY ACCESS] AddAllocationGroups: Add Allocation Groups to a Fund.

Add the given Allocation Group definitions to the Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        List<AllocationGroupDefinition> allocationGroupDefinition = Arrays.asList(); // List<AllocationGroupDefinition> | The definitions of the Allocation Groups to add to the Fund.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.addAllocationGroups(scope, code, allocationGroupDefinition).execute(opts);

            Fund result = apiInstance.addAllocationGroups(scope, code, allocationGroupDefinition).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#addAllocationGroups");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **allocationGroupDefinition** | [**List&lt;AllocationGroupDefinition&gt;**](AllocationGroupDefinition.md)| The definitions of the Allocation Groups to add to the Fund. | |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Fund with the added Allocation Groups. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## addSeries

> Fund addSeries(scope, code, seriesDefinitionRequest)

[EARLY ACCESS] AddSeries: Add Series to a Fund.

Add the given Series definitions to the specified Share Classes of the Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        List<SeriesDefinitionRequest> seriesDefinitionRequest = Arrays.asList(); // List<SeriesDefinitionRequest> | The definitions of the Series to add.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.addSeries(scope, code, seriesDefinitionRequest).execute(opts);

            Fund result = apiInstance.addSeries(scope, code, seriesDefinitionRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#addSeries");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **seriesDefinitionRequest** | [**List&lt;SeriesDefinitionRequest&gt;**](SeriesDefinitionRequest.md)| The definitions of the Series to add. | |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Fund with the added Series. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## addShareClasses

> Fund addShareClasses(scope, code, shareClassDefinition)

[EXPERIMENTAL] AddShareClasses: Add ShareClasses to a Fund.

Add new ShareClass definitions to the Fund. All requested ShareClassShortCodes must be new;  to update existing share classes use PatchFund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        List<ShareClassDefinition> shareClassDefinition = Arrays.asList(); // List<ShareClassDefinition> | The definitions of the ShareClasses to add to the Fund.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.addShareClasses(scope, code, shareClassDefinition).execute(opts);

            Fund result = apiInstance.addShareClasses(scope, code, shareClassDefinition).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#addShareClasses");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **shareClassDefinition** | [**List&lt;ShareClassDefinition&gt;**](ShareClassDefinition.md)| The definitions of the ShareClasses to add to the Fund. | |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Fund with the added ShareClasses. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## advanceTaxReturn

> TaxReturnResponse advanceTaxReturn(scope, code, taxReturnTransitionRequest, effectiveAt, taxPeriod)

[EARLY ACCESS] AdvanceTaxReturn: [EARLY ACCESS] AdvanceTaxReturn: Advance the tax return one workflow step.

Moves the return from Draft to Prepared, Prepared to Reviewed, Reviewed to SignedOff or SignedOff to Final. Advancing past Reviewed requires the tax records to be in sync with the ledger. Each step is recorded with the supplied reason.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        TaxReturnTransitionRequest taxReturnTransitionRequest = new TaxReturnTransitionRequest(); // TaxReturnTransitionRequest | The reason for advancing the return.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional accounting period label that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxReturnResponse result = apiInstance.advanceTaxReturn(scope, code, taxReturnTransitionRequest, effectiveAt, taxPeriod).execute(opts);

            TaxReturnResponse result = apiInstance.advanceTaxReturn(scope, code, taxReturnTransitionRequest, effectiveAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#advanceTaxReturn");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **taxReturnTransitionRequest** | [**TaxReturnTransitionRequest**](TaxReturnTransitionRequest.md)| The reason for advancing the return. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **taxPeriod** | **String**| An optional accounting period label that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxReturnResponse**](TaxReturnResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The tax return after the transition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## approveTaxProvision

> TaxProvision approveTaxProvision(scope, code, diaryEntryCode, navTypeCode)

[EARLY ACCESS] ApproveTaxProvision: [EARLY ACCESS] ApproveTaxProvision: Approve the deferred-tax provision of a Valuation Point.

Moves the Valuation Point&#39;s deferred-tax provision from Estimate to Approved, stores it as the official  document and books the movement since the previous approved Valuation Point as an accrual on the Fund.  Approving an already approved provision fails. Until tax elections can be configured on the Fund every  provision is struck under the default elections: a 20% rate, indexation allowance applied and losses carried  forward.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String diaryEntryCode = "diaryEntryCode_example"; // String | The Diary Entry code of the Valuation Point whose provision is approved.
        String navTypeCode = "navTypeCode_example"; // String | When provided, approves the provision of the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // TaxProvision result = apiInstance.approveTaxProvision(scope, code, diaryEntryCode, navTypeCode).execute(opts);

            TaxProvision result = apiInstance.approveTaxProvision(scope, code, diaryEntryCode, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#approveTaxProvision");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **diaryEntryCode** | **String**| The Diary Entry code of the Valuation Point whose provision is approved. | |
| **navTypeCode** | **String**| When provided, approves the provision of the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**TaxProvision**](TaxProvision.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The approved deferred-tax provision |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## calculateManagementFees

> ManagementFeeResult calculateManagementFees(scope, code, managementFeeRequest, asAt)

[EARLY ACCESS] CalculateManagementFees: [EXPERIMENTAL] CalculateManagementFees: Calculate the management fee per partner for a period.

Charge the Fund&#39;s management fee on each partner&#39;s capital base for the period, net of any fee income offsets,  and book the net fee unless the request asks only for the calculation.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ManagementFeeRequest managementFeeRequest = new ManagementFeeRequest(); // ManagementFeeRequest | The fee period, basis and offsets.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund. Defaults to return the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ManagementFeeResult result = apiInstance.calculateManagementFees(scope, code, managementFeeRequest, asAt).execute(opts);

            ManagementFeeResult result = apiInstance.calculateManagementFees(scope, code, managementFeeRequest, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#calculateManagementFees");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **managementFeeRequest** | [**ManagementFeeRequest**](ManagementFeeRequest.md)| The fee period, basis and offsets. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund. Defaults to return the latest version if not specified. | [optional] |

### Return type

[**ManagementFeeResult**](ManagementFeeResult.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The management fee per partner. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## cancelAdjustHoldingsForFund

> DeletedEntityResponse cancelAdjustHoldingsForFund(scope, code, effectiveAt, navTypeCode)

[EXPERIMENTAL] CancelAdjustHoldingsForFund: Cancel adjust holdings for Fund

Cancel all previous holding adjustments made on the derived portfolio a Fund maintains for a NAV type  at a specified effective datetime.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which the holding adjustments should be undone.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.cancelAdjustHoldingsForFund(scope, code, effectiveAt, navTypeCode).execute(opts);

            DeletedEntityResponse result = apiInstance.cancelAdjustHoldingsForFund(scope, code, effectiveAt, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#cancelAdjustHoldingsForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which the holding adjustments should be undone. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the holding adjustments were cancelled |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## checkPartnershipTransactionTypes

> PartnershipTypeCheckResult checkPartnershipTransactionTypes(scope, code, asAt)

[EARLY ACCESS] CheckPartnershipTransactionTypes: [EXPERIMENTAL] CheckPartnershipTransactionTypes: Check the Fund&#39;s transaction types against its partnership configuration pack.

Resolve every transaction type the Fund&#39;s portfolios book with, through their transaction type scope and each  source in it, and compare the register balance deltas each type&#39;s movements carry against the type contract of  the Fund&#39;s partnership configuration pack. A type whose deltas are not its contract, counted with repeats, is  returned as a difference with the deltas expected and the deltas carried; a Fund whose types all match has the  status Ok and no differences. A type the contract names, or that moves a register balance, whose movements book  through a side the Fund&#39;s transaction type scope does not define is a difference too, naming the missing sides.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund and its transaction types. Defaults to return the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // PartnershipTypeCheckResult result = apiInstance.checkPartnershipTransactionTypes(scope, code, asAt).execute(opts);

            PartnershipTypeCheckResult result = apiInstance.checkPartnershipTransactionTypes(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#checkPartnershipTransactionTypes");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund and its transaction types. Defaults to return the latest version if not specified. | [optional] |

### Return type

[**PartnershipTypeCheckResult**](PartnershipTypeCheckResult.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The outcome of checking the Fund&#39;s transaction types against its pack. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createFacility

> Facility createFacility(scope, code, facilityRequest)

[EARLY ACCESS] CreateFacility: [EARLY ACCESS] CreateFacility: Create a Facility.

Create the given Facility against a Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        FacilityRequest facilityRequest = new FacilityRequest(); // FacilityRequest | The Facility to create.
        try {
            // uncomment the below to set overrides at the request level
            // Facility result = apiInstance.createFacility(scope, code, facilityRequest).execute(opts);

            Facility result = apiInstance.createFacility(scope, code, facilityRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#createFacility");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **facilityRequest** | [**FacilityRequest**](FacilityRequest.md)| The Facility to create. | |

### Return type

[**Facility**](Facility.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The newly created Facility. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createFee

> Fee createFee(scope, code, feeRequest, navTypeCode)

[EARLY ACCESS] CreateFee: Create a Fee.

Create the given Fee.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        FeeRequest feeRequest = new FeeRequest(); // FeeRequest | The Fee to create.
        String navTypeCode = "navTypeCode_example"; // String | When provided, creates the Fee against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // Fee result = apiInstance.createFee(scope, code, feeRequest, navTypeCode).execute(opts);

            Fee result = apiInstance.createFee(scope, code, feeRequest, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#createFee");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **feeRequest** | [**FeeRequest**](FeeRequest.md)| The Fee to create. | |
| **navTypeCode** | **String**| When provided, creates the Fee against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**Fee**](Fee.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The newly created Fee. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createFund

> Fund createFund(scope, fundRequest)

[EARLY ACCESS] CreateFund: Create a Fund.

Create the given Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        FundRequest fundRequest = new FundRequest(); // FundRequest | The definition of the Fund.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.createFund(scope, fundRequest).execute(opts);

            Fund result = apiInstance.createFund(scope, fundRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#createFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **fundRequest** | [**FundRequest**](FundRequest.md)| The definition of the Fund. | |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The newly created Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createFundV2

> Fund createFundV2(scope, fundDefinitionRequest)

[EARLY ACCESS] CreateFundV2: Create a Fund V2 (Preview).

Create the given V2 Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        FundDefinitionRequest fundDefinitionRequest = new FundDefinitionRequest(); // FundDefinitionRequest | The definition of the Fund.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.createFundV2(scope, fundDefinitionRequest).execute(opts);

            Fund result = apiInstance.createFundV2(scope, fundDefinitionRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#createFundV2");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **fundDefinitionRequest** | [**FundDefinitionRequest**](FundDefinitionRequest.md)| The definition of the Fund. | |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The newly created Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createPartnerAllocationTable

> PartnerAllocationTable createPartnerAllocationTable(scope, code, partnerAllocationTableRequest)

[EARLY ACCESS] CreatePartnerAllocationTable: [EXPERIMENTAL] CreatePartnerAllocationTable: Supply a partner allocation table for a period of the Fund.

Store the amounts of one period&#39;s profit and loss that each investor record takes exactly, bucket by bucket.  The table is created a Draft at version 1, and is identified by the scope of the Fund and the code in the  request. A Fund has one table for a period, so a second table for the same period is refused. Nothing is  allocated or booked.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        PartnerAllocationTableRequest partnerAllocationTableRequest = new PartnerAllocationTableRequest(); // PartnerAllocationTableRequest | The table: its code, its period, its declarations of completeness and its rows.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerAllocationTable result = apiInstance.createPartnerAllocationTable(scope, code, partnerAllocationTableRequest).execute(opts);

            PartnerAllocationTable result = apiInstance.createPartnerAllocationTable(scope, code, partnerAllocationTableRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#createPartnerAllocationTable");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **partnerAllocationTableRequest** | [**PartnerAllocationTableRequest**](PartnerAllocationTableRequest.md)| The table: its code, its period, its declarations of completeness and its rows. | |

### Return type

[**PartnerAllocationTable**](PartnerAllocationTable.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The newly created partner allocation table. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createValuationPoint

> ValuationPoint createValuationPoint(scope, code, createValuationPointRequest, navTypeCode)

[EARLY ACCESS] CreateValuationPoint: Create a Valuation Point.

Insert the estimate Valuation Point.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        CreateValuationPointRequest createValuationPointRequest = new CreateValuationPointRequest(); // CreateValuationPointRequest | The Valuation Point Estimate definition to create.
        String navTypeCode = "navTypeCode_example"; // String | When provided, creates the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPoint result = apiInstance.createValuationPoint(scope, code, createValuationPointRequest, navTypeCode).execute(opts);

            ValuationPoint result = apiInstance.createValuationPoint(scope, code, createValuationPointRequest, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#createValuationPoint");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **createValuationPointRequest** | [**CreateValuationPointRequest**](CreateValuationPointRequest.md)| The Valuation Point Estimate definition to create. | |
| **navTypeCode** | **String**| When provided, creates the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**ValuationPoint**](ValuationPoint.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The created estimated Valuation Point |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deactivateNavTypes

> Fund deactivateNavTypes(scope, code, requestBody, deleteMode)

[EARLY ACCESS] DeactivateNavTypes: Deactivate NAV types on a Fund.

Deactivate the given NAV types on the Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        List<String> requestBody = ["NavTypeCode1","NavTypeCode2"]; // List<String> | The codes of the nav types to be deactivated.
        String deleteMode = "Soft"; // String | The delete mode to use. Default value: Soft. Available values: Soft, Hard.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.deactivateNavTypes(scope, code, requestBody, deleteMode).execute(opts);

            Fund result = apiInstance.deactivateNavTypes(scope, code, requestBody, deleteMode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deactivateNavTypes");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **requestBody** | [**List&lt;String&gt;**](String.md)| The codes of the nav types to be deactivated. | |
| **deleteMode** | **String**| The delete mode to use. Default value: Soft. Available values: Soft, Hard. | [optional] [enum: Soft, Hard] |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Fund with the specified NAV types deactivated. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteBookmark

> DeletedEntityResponse deleteBookmark(scope, code, bookmarkCode, navTypeCode)

[EARLY ACCESS] DeleteBookmark: Delete a Bookmark.

Deletes the given Bookmark.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String bookmarkCode = "bookmarkCode_example"; // String | The bookmark code for the bookmark to be deleted.
        String navTypeCode = "navTypeCode_example"; // String | When provided, deletes the Bookmark against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteBookmark(scope, code, bookmarkCode, navTypeCode).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteBookmark(scope, code, bookmarkCode, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deleteBookmark");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **bookmarkCode** | **String**| The bookmark code for the bookmark to be deleted. | |
| **navTypeCode** | **String**| When provided, deletes the Bookmark against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Bookmark was deleted |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteFacility

> DeletedEntityResponse deleteFacility(scope, code, facilityCode)

[EARLY ACCESS] DeleteFacility: [EARLY ACCESS] DeleteFacility: Delete a Facility.

Delete the given Facility.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String facilityCode = "facilityCode_example"; // String | The code of the Facility to be deleted.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteFacility(scope, code, facilityCode).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteFacility(scope, code, facilityCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deleteFacility");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **facilityCode** | **String**| The code of the Facility to be deleted. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Facility was deleted |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteFee

> DeletedEntityResponse deleteFee(scope, code, feeCode)

[EARLY ACCESS] DeleteFee: Delete a Fee.

Delete the given Fee.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String feeCode = "feeCode_example"; // String | The code of the Fee to be deleted.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteFee(scope, code, feeCode).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteFee(scope, code, feeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deleteFee");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **feeCode** | **String**| The code of the Fee to be deleted. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Fee was deleted |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteFund

> DeletedEntityResponse deleteFund(scope, code)

[EARLY ACCESS] DeleteFund: Delete a Fund.

Delete the given Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund to be deleted.
        String code = "code_example"; // String | The code of the Fund to be deleted. Together with the scope this uniquely identifies the Fund.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteFund(scope, code).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteFund(scope, code).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deleteFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund to be deleted. | |
| **code** | **String**| The code of the Fund to be deleted. Together with the scope this uniquely identifies the Fund. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Fund was deleted |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteNavActivityAdjustments

> DeletedEntityResponse deleteNavActivityAdjustments(scope, code, valuationPointCode, navActivityAdjustmentResponse, navTypeCode, valuationPointCodeVariant)

[EARLY ACCESS] DeleteNavActivityAdjustments: Delete Nav activity adjustments.

Delete Nav activity adjustments on a Valuation Point.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope is the unique identifier for the given Fund.
        String valuationPointCode = "valuationPointCode_example"; // String | The valuation point Code to delete the adjustment from
        List<NavActivityAdjustmentResponse> navActivityAdjustmentResponse = Arrays.asList(); // List<NavActivityAdjustmentResponse> | The request describing the Nav activity adjustments to delete from a specific valuation point and nav type
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        String valuationPointCodeVariant = "valuationPointCodeVariant_example"; // String | The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteNavActivityAdjustments(scope, code, valuationPointCode, navActivityAdjustmentResponse, navTypeCode, valuationPointCodeVariant).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteNavActivityAdjustments(scope, code, valuationPointCode, navActivityAdjustmentResponse, navTypeCode, valuationPointCodeVariant).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deleteNavActivityAdjustments");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope is the unique identifier for the given Fund. | |
| **valuationPointCode** | **String**| The valuation point Code to delete the adjustment from | |
| **navActivityAdjustmentResponse** | [**List&lt;NavActivityAdjustmentResponse&gt;**](NavActivityAdjustmentResponse.md)| The request describing the Nav activity adjustments to delete from a specific valuation point and nav type | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **valuationPointCodeVariant** | **String**| The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType. | [optional] |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Nav activity adjustments were deleted |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deletePartnerAllocationTable

> DeletedEntityResponse deletePartnerAllocationTable(scope, code, tableCode)

[EARLY ACCESS] DeletePartnerAllocationTable: [EXPERIMENTAL] DeletePartnerAllocationTable: Delete a partner allocation table.

Delete a table that is a Draft, Computed or Reversed. A table that is booked is not deleted.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String tableCode = "tableCode_example"; // String | The code of the partner allocation table.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deletePartnerAllocationTable(scope, code, tableCode).execute(opts);

            DeletedEntityResponse result = apiInstance.deletePartnerAllocationTable(scope, code, tableCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deletePartnerAllocationTable");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **tableCode** | **String**| The code of the partner allocation table. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the partner allocation table was deleted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteSeries

> DeletedEntityResponse deleteSeries(scope, code, shareClassCode, seriesIdentifier)

[EARLY ACCESS] DeleteSeries: [EARLY ACCESS] DeleteSeries: Remove a Series from a Share Class of a Fund.

Removes the Series from the Share Class. A Series that still has units in issue cannot be removed.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String shareClassCode = "shareClassCode_example"; // String | The short code of the Share Class the Series belongs to.
        String seriesIdentifier = "seriesIdentifier_example"; // String | The identifier of the Series to remove.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteSeries(scope, code, shareClassCode, seriesIdentifier).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteSeries(scope, code, shareClassCode, seriesIdentifier).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deleteSeries");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **shareClassCode** | **String**| The short code of the Share Class the Series belongs to. | |
| **seriesIdentifier** | **String**| The identifier of the Series to remove. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Series was removed. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteTaxCostRecord

> DeletedEntityResponse deleteTaxCostRecord(scope, code, taxCostRecordCode)

[EXPERIMENTAL] DeleteTaxCostRecord: [EXPERIMENTAL] DeleteTaxCostRecord: Delete a Tax Cost Record.

Delete the given Tax Cost Record.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String taxCostRecordCode = "taxCostRecordCode_example"; // String | The code of the Tax Cost Record to be deleted.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteTaxCostRecord(scope, code, taxCostRecordCode).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteTaxCostRecord(scope, code, taxCostRecordCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deleteTaxCostRecord");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **taxCostRecordCode** | **String**| The code of the Tax Cost Record to be deleted. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Tax Cost Record was deleted |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteValuationPoint

> DeletedEntityResponse deleteValuationPoint(scope, code, diaryEntryCode, diaryEntryCodeVariant, navTypeCode)

[EARLY ACCESS] DeleteValuationPoint: Delete a Valuation Point.

Deletes the given Valuation Point.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String diaryEntryCode = "diaryEntryCode_example"; // String | The diary entry code for the valuation Point to be deleted.
        String diaryEntryCodeVariant = "diaryEntryCodeVariant_example"; // String | The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType. This is working only for the Estimates.
        String navTypeCode = "navTypeCode_example"; // String | When provided, deletes the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteValuationPoint(scope, code, diaryEntryCode, diaryEntryCodeVariant, navTypeCode).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteValuationPoint(scope, code, diaryEntryCode, diaryEntryCodeVariant, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#deleteValuationPoint");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **diaryEntryCode** | **String**| The diary entry code for the valuation Point to be deleted. | |
| **diaryEntryCodeVariant** | **String**| The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType. This is working only for the Estimates. | [optional] |
| **navTypeCode** | **String**| When provided, deletes the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Valuation Point was deleted |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## diffPartnerStatement

> PartnerStatementDiff diffPartnerStatement(scope, code, investorRecordId, statementId, against)

[EARLY ACCESS] DiffPartnerStatement: [EXPERIMENTAL] DiffPartnerStatement: Compare two of a partner&#39;s statements.

Compare a partner&#39;s statement against another produced for the same partner, figure by figure.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String investorRecordId = "investorRecordId_example"; // String | The investor record the statements are for.
        String statementId = "statementId_example"; // String | The identifier of the statement to compare.
        String against = "against_example"; // String | The identifier of the statement to compare against.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerStatementDiff result = apiInstance.diffPartnerStatement(scope, code, investorRecordId, statementId, against).execute(opts);

            PartnerStatementDiff result = apiInstance.diffPartnerStatement(scope, code, investorRecordId, statementId, against).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#diffPartnerStatement");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **investorRecordId** | **String**| The investor record the statements are for. | |
| **statementId** | **String**| The identifier of the statement to compare. | |
| **against** | **String**| The identifier of the statement to compare against. | |

### Return type

[**PartnerStatementDiff**](PartnerStatementDiff.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The figures that differ between the two statements. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## dryRunPartnerAllocationTable

> PartnerAllocationTableDryRunResult dryRunPartnerAllocationTable(scope, code, tableCode, navTypeCode)

[EARLY ACCESS] DryRunPartnerAllocationTable: [EXPERIMENTAL] DryRunPartnerAllocationTable: Dry-run a partner allocation table.

Allocate the table&#39;s period with each of its rows taken exactly and the rest of each pool shared across the  other partners, and say what became of each bucket the table holds. Nothing is booked. A table whose dry run  passes is marked Computed; a dry run that is refused leaves the table as it is.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String tableCode = "tableCode_example"; // String | The code of the partner allocation table.
        String navTypeCode = "navTypeCode_example"; // String | The NAV type to allocate under. Defaults to the Fund's primary NAV type.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerAllocationTableDryRunResult result = apiInstance.dryRunPartnerAllocationTable(scope, code, tableCode, navTypeCode).execute(opts);

            PartnerAllocationTableDryRunResult result = apiInstance.dryRunPartnerAllocationTable(scope, code, tableCode, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#dryRunPartnerAllocationTable");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **tableCode** | **String**| The code of the partner allocation table. | |
| **navTypeCode** | **String**| The NAV type to allocate under. Defaults to the Fund&#39;s primary NAV type. | [optional] |

### Return type

[**PartnerAllocationTableDryRunResult**](PartnerAllocationTableDryRunResult.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The dry run of the partner allocation table. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## finaliseCandidateValuationPoint

> ValuationPointDataResponse finaliseCandidateValuationPoint(scope, code, valuationPointDataRequest, navTypeCode)

[EARLY ACCESS] FinaliseCandidateValuationPoint: Finalise a Candidate Valuation Point.

Moves a &#39;Candidate&#39; status Valuation Point to status &#39;Final&#39;.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataRequest valuationPointDataRequest = new ValuationPointDataRequest(); // ValuationPointDataRequest | The details of the Valuation Point to mark as final.
        String navTypeCode = "navTypeCode_example"; // String | When provided, finalises the Valuation Point of the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointDataResponse result = apiInstance.finaliseCandidateValuationPoint(scope, code, valuationPointDataRequest, navTypeCode).execute(opts);

            ValuationPointDataResponse result = apiInstance.finaliseCandidateValuationPoint(scope, code, valuationPointDataRequest, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#finaliseCandidateValuationPoint");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataRequest** | [**ValuationPointDataRequest**](ValuationPointDataRequest.md)| The details of the Valuation Point to mark as final. | |
| **navTypeCode** | **String**| When provided, finalises the Valuation Point of the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**ValuationPointDataResponse**](ValuationPointDataResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Valuation Point response as a result of it be marked as Final. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getA2BDataForFund

> VersionedResourceListOfFundA2BDataRecord getA2BDataForFund(scope, code, valuationPointDataQueryParameters, navTypeCode, asAt, filter, propertyKeys)

[EARLY ACCESS] GetA2BDataForFund: Get A2B data for a Fund.

Get the A2B data for transaction portfolios in a specified Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for querying the A2B data. This includes start and end dates.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to resolve the fund and the timeline. Defaults   to return the latest version if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the \"Instrument\" domain to decorate onto   the A2B data. These take the format {domain}/{scope}/{code} e.g. \"Instrument/system/Name\".
        try {
            // uncomment the below to set overrides at the request level
            // VersionedResourceListOfFundA2BDataRecord result = apiInstance.getA2BDataForFund(scope, code, valuationPointDataQueryParameters, navTypeCode, asAt, filter, propertyKeys).execute(opts);

            VersionedResourceListOfFundA2BDataRecord result = apiInstance.getA2BDataForFund(scope, code, valuationPointDataQueryParameters, navTypeCode, asAt, filter, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getA2BDataForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for querying the A2B data. This includes start and end dates. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to resolve the fund and the timeline. Defaults   to return the latest version if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the \&quot;Instrument\&quot; domain to decorate onto   the A2B data. These take the format {domain}/{scope}/{code} e.g. \&quot;Instrument/system/Name\&quot;. | [optional] |

### Return type

[**VersionedResourceListOfFundA2BDataRecord**](VersionedResourceListOfFundA2BDataRecord.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The A2B data for transaction portfolios in a Fund |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getA2BMovementsForFund

> VersionedResourceListOfFundA2BMovementRecord getA2BMovementsForFund(scope, code, valuationPointDataQueryParameters, navTypeCode, asAt, filter, propertyKeys)

[EARLY ACCESS] GetA2BMovementsForFund: Get A2B movements for transaction portfolios in a Fund.

Get the A2B movement records of transaction portfolios in a specified Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for querying the A2B movements. This includes start and end dates.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to resolve the fund and the timeline. Defaults   to return the latest version if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the \"Instrument\" domain to decorate onto   the A2B movements. These take the format {domain}/{scope}/{code} e.g. \"Instrument/system/Name\".
        try {
            // uncomment the below to set overrides at the request level
            // VersionedResourceListOfFundA2BMovementRecord result = apiInstance.getA2BMovementsForFund(scope, code, valuationPointDataQueryParameters, navTypeCode, asAt, filter, propertyKeys).execute(opts);

            VersionedResourceListOfFundA2BMovementRecord result = apiInstance.getA2BMovementsForFund(scope, code, valuationPointDataQueryParameters, navTypeCode, asAt, filter, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getA2BMovementsForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for querying the A2B movements. This includes start and end dates. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to resolve the fund and the timeline. Defaults   to return the latest version if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the \&quot;Instrument\&quot; domain to decorate onto   the A2B movements. These take the format {domain}/{scope}/{code} e.g. \&quot;Instrument/system/Name\&quot;. | [optional] |

### Return type

[**VersionedResourceListOfFundA2BMovementRecord**](VersionedResourceListOfFundA2BMovementRecord.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The A2B movement records of transaction portfolios for a Fund |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getFacility

> Facility getFacility(scope, code, facilityCode, effectiveAt, asAt)

[EARLY ACCESS] GetFacility: [EARLY ACCESS] GetFacility: Get a Facility for a specified Fund.

Retrieve a Facility for a specified Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String facilityCode = "facilityCode_example"; // String | The code of the Facility.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to retrieve the Facility. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the Facility. Defaults to returning the latest version of the Facility if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // Facility result = apiInstance.getFacility(scope, code, facilityCode, effectiveAt, asAt).execute(opts);

            Facility result = apiInstance.getFacility(scope, code, facilityCode, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getFacility");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **facilityCode** | **String**| The code of the Facility. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to retrieve the Facility. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the Facility. Defaults to returning the latest version of the Facility if not specified. | [optional] |

### Return type

[**Facility**](Facility.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Facility definition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getFee

> Fee getFee(scope, code, feeCode, effectiveAt, asAt, propertyKeys)

[EARLY ACCESS] GetFee: Get a Fee for a specified Fund.

Retrieve a fee for a specified Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String feeCode = "feeCode_example"; // String | The code of the Fee.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to retrieve the Fee properties. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the Fee. Defaults to returning the latest version of the Fee if not specified.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Fee' domain to decorate onto the Fee.   These must take the format {domain}/{scope}/{code}, for example 'Fee/Account/Id'. If no properties are specified, then no properties will be returned.
        try {
            // uncomment the below to set overrides at the request level
            // Fee result = apiInstance.getFee(scope, code, feeCode, effectiveAt, asAt, propertyKeys).execute(opts);

            Fee result = apiInstance.getFee(scope, code, feeCode, effectiveAt, asAt, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getFee");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **feeCode** | **String**| The code of the Fee. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to retrieve the Fee properties. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the Fee. Defaults to returning the latest version of the Fee if not specified. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Fee&#39; domain to decorate onto the Fee.   These must take the format {domain}/{scope}/{code}, for example &#39;Fee/Account/Id&#39;. If no properties are specified, then no properties will be returned. | [optional] |

### Return type

[**Fee**](Fee.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Fee definition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getFeeProperties

> FeeProperties getFeeProperties(scope, code, feeCode, effectiveAt, asAt)

[EARLY ACCESS] GetFeeProperties: Get Fee properties.

Get all the properties of a single fee.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String feeCode = "feeCode_example"; // String | The code of the Fee to get the properties for.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to list the Fee's properties. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Fee's properties. Defaults to return the latest version of each property if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // FeeProperties result = apiInstance.getFeeProperties(scope, code, feeCode, effectiveAt, asAt).execute(opts);

            FeeProperties result = apiInstance.getFeeProperties(scope, code, feeCode, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getFeeProperties");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **feeCode** | **String**| The code of the Fee to get the properties for. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to list the Fee&#39;s properties. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Fee&#39;s properties. Defaults to return the latest version of each property if not specified. | [optional] |

### Return type

[**FeeProperties**](FeeProperties.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The properties of the specified fee |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getFund

> Fund getFund(scope, code, effectiveAt, asAt, propertyKeys)

[EARLY ACCESS] GetFund: Get a Fund.

Retrieve the definition of a particular Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to retrieve the Fund properties. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the Fund definition. Defaults to returning the latest version of the Fund definition if not specified.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Fund' domain to decorate onto the Fund.   These must take the format {domain}/{scope}/{code}, for example 'Fund/Manager/Id'. If no properties are specified, then no properties will be returned.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.getFund(scope, code, effectiveAt, asAt, propertyKeys).execute(opts);

            Fund result = apiInstance.getFund(scope, code, effectiveAt, asAt, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to retrieve the Fund properties. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the Fund definition. Defaults to returning the latest version of the Fund definition if not specified. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Fund&#39; domain to decorate onto the Fund.   These must take the format {domain}/{scope}/{code}, for example &#39;Fund/Manager/Id&#39;. If no properties are specified, then no properties will be returned. | [optional] |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Fund definition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getFundPerformance

> PartnerPerformance getFundPerformance(scope, code, navTypeCode, asAt)

[EARLY ACCESS] GetFundPerformance: [EARLY ACCESS] GetFundPerformance: Get a fund&#39;s performance measures over all its partners.

The fund&#39;s PIC, DPI, RVPI, TVPI and net IRR built from the capital activity of every partner on the  register, open or closed, with the same optional with- and without-facility views as the partner read.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String navTypeCode = "navTypeCode_example"; // String | The NAV type to read the register and ledger under. Defaults to the fund's primary NAV type.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the fund. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerPerformance result = apiInstance.getFundPerformance(scope, code, navTypeCode, asAt).execute(opts);

            PartnerPerformance result = apiInstance.getFundPerformance(scope, code, navTypeCode, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getFundPerformance");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **navTypeCode** | **String**| The NAV type to read the register and ledger under. Defaults to the fund&#39;s primary NAV type. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the fund. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**PartnerPerformance**](PartnerPerformance.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The fund&#39;s performance measures over all its partners. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getFundProperties

> FundProperties getFundProperties(scope, code, effectiveAt, asAt)

[EARLY ACCESS] GetFundProperties: Get Fund properties.

Get all the properties of a single fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund to list the properties for.
        String code = "code_example"; // String | The code of the Fund to list the properties for. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to list the Fund's properties. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Fund's properties. Defaults to return the latest version of each property if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // FundProperties result = apiInstance.getFundProperties(scope, code, effectiveAt, asAt).execute(opts);

            FundProperties result = apiInstance.getFundProperties(scope, code, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getFundProperties");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund to list the properties for. | |
| **code** | **String**| The code of the Fund to list the properties for. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to list the Fund&#39;s properties. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Fund&#39;s properties. Defaults to return the latest version of each property if not specified. | [optional] |

### Return type

[**FundProperties**](FundProperties.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The properties of the specified fund |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getFundTaxScope

> FundTaxScope getFundTaxScope(scope, code, effectiveAt, asAt)

[EARLY ACCESS] GetFundTaxScope: [EARLY ACCESS] GetFundTaxScope: Get the UK chargeable-gains tax scope of a fund.

Returns the fund&#39;s portfolios within the UK chargeable-gains regime and the exclusions the regime&#39;s figures  apply. A fund portfolio is in scope when its own details elect the regime. A NAV type that elects the regime  puts its derived portfolio for each fund portfolio in scope, since that is where the fund accounts for the  holdings under the election.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to read the tax scope. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the tax scope. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // FundTaxScope result = apiInstance.getFundTaxScope(scope, code, effectiveAt, asAt).execute(opts);

            FundTaxScope result = apiInstance.getFundTaxScope(scope, code, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getFundTaxScope");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to read the tax scope. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the tax scope. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**FundTaxScope**](FundTaxScope.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The tax scope of the requested Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getHoldingContributorsForFund

> VersionedResourceListOfHoldingContributor getHoldingContributorsForFund(scope, code, holdingId, valuationPointDataQueryParameters, navTypeCode, includeHistoric, taxLotId, includeUnsettledMovements, limit, asAt, page)

[EARLY ACCESS] GetHoldingContributorsForFund: Get holdings contributors for transaction portfolios in a Fund.

Get the holdings of transaction portfolios in a specified Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        Long holdingId = 56L; // Long | The unique holding identifier
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for querying the holdings.This can be a date, valuationPoint or a bookmark.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        Boolean includeHistoric = false; // Boolean | If true, transactions from previously closed holdings are returned.   If false, only transactions from last time position is opened.
        String taxLotId = "taxLotId_example"; // String | Constrains the Holding Contributors to those which contributed to the specified tax lot.
        Boolean includeUnsettledMovements = false; // Boolean | If true, contributing transaction which have not settled yet will also be returned. False by default
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to build the transactions. Defaults to return the latest   version of each transaction if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing transactions from a previous call to GetHoldingContributors.
        try {
            // uncomment the below to set overrides at the request level
            // VersionedResourceListOfHoldingContributor result = apiInstance.getHoldingContributorsForFund(scope, code, holdingId, valuationPointDataQueryParameters, navTypeCode, includeHistoric, taxLotId, includeUnsettledMovements, limit, asAt, page).execute(opts);

            VersionedResourceListOfHoldingContributor result = apiInstance.getHoldingContributorsForFund(scope, code, holdingId, valuationPointDataQueryParameters, navTypeCode, includeHistoric, taxLotId, includeUnsettledMovements, limit, asAt, page).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getHoldingContributorsForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **holdingId** | **Long**| The unique holding identifier | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for querying the holdings.This can be a date, valuationPoint or a bookmark. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **includeHistoric** | **Boolean**| If true, transactions from previously closed holdings are returned.   If false, only transactions from last time position is opened. | [optional] [default to false] |
| **taxLotId** | **String**| Constrains the Holding Contributors to those which contributed to the specified tax lot. | [optional] |
| **includeUnsettledMovements** | **Boolean**| If true, contributing transaction which have not settled yet will also be returned. False by default | [optional] [default to false] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to build the transactions. Defaults to return the latest   version of each transaction if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing transactions from a previous call to GetHoldingContributors. | [optional] |

### Return type

[**VersionedResourceListOfHoldingContributor**](VersionedResourceListOfHoldingContributor.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested holding contributors from the specified Fund and NavType. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getHoldingsForFund

> VersionedResourceListOfPortfolioHolding getHoldingsForFund(scope, code, singleValuationPointQueryParameters, navTypeCode, asAt, filter, propertyKeys, byTaxlots, includeSettlementEventsAfterDays)

[EARLY ACCESS] GetHoldingsForFund: Get holdings for transaction portfolios in a Fund.

Get the holdings of transaction portfolios in a specified Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        SingleValuationPointQueryParameters singleValuationPointQueryParameters = new SingleValuationPointQueryParameters(); // SingleValuationPointQueryParameters | The arguments to use for querying the holdings.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the holdings of transaction portfolios in the Fund. Defaults   to return the latest version of the holdings if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the \"Instrument\", \"Holding\" or \"Portfolio\",\"CustodianAccount\" or \"LegalEntity\" domain to decorate onto domain to decorate onto   the holdings. These take the format {domain}/{scope}/{code} e.g. \"Instrument/system/Name\" or \"Holding/system/Cost\".
        Boolean byTaxlots = true; // Boolean | Whether to expand the holdings to return the underlying tax-lots. Defaults to False.
        Integer includeSettlementEventsAfterDays = 56; // Integer | Number of days ahead to bring back settlements from, in relation to the specified effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // VersionedResourceListOfPortfolioHolding result = apiInstance.getHoldingsForFund(scope, code, singleValuationPointQueryParameters, navTypeCode, asAt, filter, propertyKeys, byTaxlots, includeSettlementEventsAfterDays).execute(opts);

            VersionedResourceListOfPortfolioHolding result = apiInstance.getHoldingsForFund(scope, code, singleValuationPointQueryParameters, navTypeCode, asAt, filter, propertyKeys, byTaxlots, includeSettlementEventsAfterDays).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getHoldingsForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **singleValuationPointQueryParameters** | [**SingleValuationPointQueryParameters**](SingleValuationPointQueryParameters.md)| The arguments to use for querying the holdings. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the holdings of transaction portfolios in the Fund. Defaults   to return the latest version of the holdings if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the \&quot;Instrument\&quot;, \&quot;Holding\&quot; or \&quot;Portfolio\&quot;,\&quot;CustodianAccount\&quot; or \&quot;LegalEntity\&quot; domain to decorate onto domain to decorate onto   the holdings. These take the format {domain}/{scope}/{code} e.g. \&quot;Instrument/system/Name\&quot; or \&quot;Holding/system/Cost\&quot;. | [optional] |
| **byTaxlots** | **Boolean**| Whether to expand the holdings to return the underlying tax-lots. Defaults to False. | [optional] |
| **includeSettlementEventsAfterDays** | **Integer**| Number of days ahead to bring back settlements from, in relation to the specified effectiveAt. | [optional] |

### Return type

[**VersionedResourceListOfPortfolioHolding**](VersionedResourceListOfPortfolioHolding.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The holdings of transaction portfolios for a Fund |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getOpenCloseMovementReportForFund

> VersionedResourceListOfOpenCloseMovementRecord getOpenCloseMovementReportForFund(scope, code, openCloseMovementQueryParameters, navTypeCode, asAt, filter)

[EARLY ACCESS] GetOpenCloseMovementReportForFund: Get the open, close and movement report for a Fund.

Get, for each instrument held by the transaction portfolios of a Fund (or each kept sub-holding key), the  net asset economic buckets at the opening and closing of a valuation point window, the period&#39;s movements  by economic bucket classified as the journal entry lines classify them, and the requested valuation  metrics and instrument properties. Signs follow the journal entry line convention.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OpenCloseMovementQueryParameters openCloseMovementQueryParameters = new OpenCloseMovementQueryParameters(); // OpenCloseMovementQueryParameters | The window, the sub-holding keys to keep separate, the instrument property keys and the valuation metrics to report.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to resolve the fund and the timeline. Defaults   to return the latest version if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        try {
            // uncomment the below to set overrides at the request level
            // VersionedResourceListOfOpenCloseMovementRecord result = apiInstance.getOpenCloseMovementReportForFund(scope, code, openCloseMovementQueryParameters, navTypeCode, asAt, filter).execute(opts);

            VersionedResourceListOfOpenCloseMovementRecord result = apiInstance.getOpenCloseMovementReportForFund(scope, code, openCloseMovementQueryParameters, navTypeCode, asAt, filter).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getOpenCloseMovementReportForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **openCloseMovementQueryParameters** | [**OpenCloseMovementQueryParameters**](OpenCloseMovementQueryParameters.md)| The window, the sub-holding keys to keep separate, the instrument property keys and the valuation metrics to report. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to resolve the fund and the timeline. Defaults   to return the latest version if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |

### Return type

[**VersionedResourceListOfOpenCloseMovementRecord**](VersionedResourceListOfOpenCloseMovementRecord.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The open, close and movement report for transaction portfolios in a Fund |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getPartnerAllocationTable

> PartnerAllocationTable getPartnerAllocationTable(scope, code, tableCode, asAt)

[EARLY ACCESS] GetPartnerAllocationTable: [EXPERIMENTAL] GetPartnerAllocationTable: Get a partner allocation table of the Fund.

Retrieve the table with its rows, its status and its version.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String tableCode = "tableCode_example"; // String | The code of the partner allocation table.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the table. Defaults to return the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerAllocationTable result = apiInstance.getPartnerAllocationTable(scope, code, tableCode, asAt).execute(opts);

            PartnerAllocationTable result = apiInstance.getPartnerAllocationTable(scope, code, tableCode, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getPartnerAllocationTable");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **tableCode** | **String**| The code of the partner allocation table. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the table. Defaults to return the latest version if not specified. | [optional] |

### Return type

[**PartnerAllocationTable**](PartnerAllocationTable.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested partner allocation table. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getPartnerCapitalAccount

> PartnerCapitalAccount getPartnerCapitalAccount(scope, code, irScope, irCode, periodStart, periodEnd, navTypeCode, asAt)

[EARLY ACCESS] GetPartnerCapitalAccount: [EARLY ACCESS] GetPartnerCapitalAccount: Get a partner&#39;s capital account statement.

One partner&#39;s capital account over a period, rolled from beginning capital through contributions,  distributions, transfers, allocated income, fees, gains and carried interest to ending capital, with  quarter-, year- and inception-to-date columns. The memo block carries the commitment position. The  statement is an estimate until a final valuation point covers the period end.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String irScope = "irScope_example"; // String | The scope of the partner's investor record.
        String irCode = "irCode_example"; // String | The code of the partner's investor record.
        OffsetDateTime periodStart = OffsetDateTime.now(); // OffsetDateTime | The effective datetime the statement period opens at. Defaults to the start of the quarter containing the period end.
        OffsetDateTime periodEnd = OffsetDateTime.now(); // OffsetDateTime | The effective datetime the statement period closes at. Defaults to the current LUSID system datetime.
        String navTypeCode = "navTypeCode_example"; // String | The NAV type to read the register and ledger under. Defaults to the fund's primary NAV type.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the fund. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerCapitalAccount result = apiInstance.getPartnerCapitalAccount(scope, code, irScope, irCode, periodStart, periodEnd, navTypeCode, asAt).execute(opts);

            PartnerCapitalAccount result = apiInstance.getPartnerCapitalAccount(scope, code, irScope, irCode, periodStart, periodEnd, navTypeCode, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getPartnerCapitalAccount");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **irScope** | **String**| The scope of the partner&#39;s investor record. | |
| **irCode** | **String**| The code of the partner&#39;s investor record. | |
| **periodStart** | **OffsetDateTime**| The effective datetime the statement period opens at. Defaults to the start of the quarter containing the period end. | [optional] |
| **periodEnd** | **OffsetDateTime**| The effective datetime the statement period closes at. Defaults to the current LUSID system datetime. | [optional] |
| **navTypeCode** | **String**| The NAV type to read the register and ledger under. Defaults to the fund&#39;s primary NAV type. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the fund. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**PartnerCapitalAccount**](PartnerCapitalAccount.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The partner&#39;s capital account statement over the period. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getPartnerPerformance

> PartnerPerformance getPartnerPerformance(scope, code, irScope, irCode, navTypeCode, asAt)

[EARLY ACCESS] GetPartnerPerformance: [EARLY ACCESS] GetPartnerPerformance: Get a partner&#39;s performance measures.

One partner&#39;s paid-in to committed (PIC), distributions to paid-in (DPI), residual value to paid-in (RVPI),  total value to paid-in (TVPI) and net IRR, together with the dated cash flows the IRR was solved from.  Where any of the partner&#39;s events were financed by a subscription facility, the measures are also given  with and without the facility, the latter re-dating facility-funded calls to the deal funding date.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String irScope = "irScope_example"; // String | The scope of the partner's investor record.
        String irCode = "irCode_example"; // String | The code of the partner's investor record.
        String navTypeCode = "navTypeCode_example"; // String | The NAV type to read the register and ledger under. Defaults to the fund's primary NAV type.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the fund. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerPerformance result = apiInstance.getPartnerPerformance(scope, code, irScope, irCode, navTypeCode, asAt).execute(opts);

            PartnerPerformance result = apiInstance.getPartnerPerformance(scope, code, irScope, irCode, navTypeCode, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getPartnerPerformance");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **irScope** | **String**| The scope of the partner&#39;s investor record. | |
| **irCode** | **String**| The code of the partner&#39;s investor record. | |
| **navTypeCode** | **String**| The NAV type to read the register and ledger under. Defaults to the fund&#39;s primary NAV type. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the fund. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**PartnerPerformance**](PartnerPerformance.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The partner&#39;s performance measures. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getPartnerUnfundedReconciliation

> FundPartnerUnfundedReconciliation getPartnerUnfundedReconciliation(scope, code, investorRecordId, from, to, asAt)

[EARLY ACCESS] GetPartnerUnfundedReconciliation: [EARLY ACCESS] GetPartnerUnfundedReconciliation: Get a partner&#39;s unfunded commitment statement.

Reconciles one partner&#39;s unfunded commitment over a period: the register&#39;s opening unfunded, less capital  called inside the commitment, plus recallable distributions, less recallable distributions that expired,  plus or minus commitment changes and transfers, gives the closing unfunded, which is checked against the  register&#39;s unfunded at the close. Every booked allocation to the partner in the period is listed with the  ILPA transaction type it is reported under.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String investorRecordId = "investorRecordId_example"; // String | The investor record of the partner.
        String from = "from_example"; // String | The effective datetime or cut label the statement opens at.
        String to = "to_example"; // String | The effective datetime or cut label the statement closes at. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the register and the booked events. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // FundPartnerUnfundedReconciliation result = apiInstance.getPartnerUnfundedReconciliation(scope, code, investorRecordId, from, to, asAt).execute(opts);

            FundPartnerUnfundedReconciliation result = apiInstance.getPartnerUnfundedReconciliation(scope, code, investorRecordId, from, to, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getPartnerUnfundedReconciliation");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **investorRecordId** | **String**| The investor record of the partner. | |
| **from** | **String**| The effective datetime or cut label the statement opens at. | |
| **to** | **String**| The effective datetime or cut label the statement closes at. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the register and the booked events. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**FundPartnerUnfundedReconciliation**](FundPartnerUnfundedReconciliation.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The partner&#39;s unfunded commitment statement over the period. |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getPartners

> ResourceListWithWarningsOfFundPartner getPartners(scope, code, effectiveAt, asAt, includeClosed, page, limit)

[EARLY ACCESS] GetPartners: [EARLY ACCESS] GetPartners: Get the partners of a partnership fund.

Lists the register lines of a partnership-accounting fund with each partner&#39;s capital balances at the  requested effective date, together with totals across the whole register. Committed capital is totalled per  commitment currency, and each line&#39;s share of commitments is of the total in its own currency; amounts in  different currencies are never added together.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to read the register. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the register. Defaults to returning the latest version if not specified.
        Boolean includeClosed = true; // Boolean | Whether to include register lines with no remaining commitment or funded capital. Defaults to false.
        String page = "page_example"; // String | The pagination token to use to continue listing partners; this value is returned from the previous call.   If a pagination token is provided, the effectiveAt and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListWithWarningsOfFundPartner result = apiInstance.getPartners(scope, code, effectiveAt, asAt, includeClosed, page, limit).execute(opts);

            ResourceListWithWarningsOfFundPartner result = apiInstance.getPartners(scope, code, effectiveAt, asAt, includeClosed, page, limit).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getPartners");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to read the register. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the register. Defaults to returning the latest version if not specified. | [optional] |
| **includeClosed** | **Boolean**| Whether to include register lines with no remaining commitment or funded capital. Defaults to false. | [optional] |
| **page** | **String**| The pagination token to use to continue listing partners; this value is returned from the previous call.   If a pagination token is provided, the effectiveAt and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |

### Return type

[**ResourceListWithWarningsOfFundPartner**](ResourceListWithWarningsOfFundPartner.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The partners of the requested Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getPartnershipConfigPack

> PartnershipConfigPack getPartnershipConfigPack(scope, code, asAt)

[EARLY ACCESS] GetPartnershipConfigPack: [EXPERIMENTAL] GetPartnershipConfigPack: Get the partnership configuration pack of a Fund.

Resolve the partnership configuration pack the Fund&#39;s configuration names: the partnership transaction types,  the accounts partner capital is posted to and the rules that move each type between them.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the pack. Defaults to return the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // PartnershipConfigPack result = apiInstance.getPartnershipConfigPack(scope, code, asAt).execute(opts);

            PartnershipConfigPack result = apiInstance.getPartnershipConfigPack(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getPartnershipConfigPack");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the pack. Defaults to return the latest version if not specified. | [optional] |

### Return type

[**PartnershipConfigPack**](PartnershipConfigPack.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The partnership configuration pack the Fund runs on. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getRegistryForFund

> VersionedResourceListWithWarningsOfRegistryLine getRegistryForFund(scope, code, effectiveAt, asAt, filter, propertyKeys, navTypeCode, investorRecordId, commitmentLineId, limit, page)

[EARLY ACCESS] GetRegistryForFund: [EARLY ACCESS] GetRegistryForFund: Get the registry of a Fund.

Get the register lines of a Fund at the given effective and asAt datetimes: the registry lines of its  transaction portfolios, each tagged with the portfolio it sits in, with their units, cost and capital  balances. Registry lines are never holdings, so they do not appear in the holdings of the Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to retrieve the registry. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the registry. Defaults to return the latest version if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the \"Instrument\" or \"Holding\" domain to decorate onto   the lines. These take the format {domain}/{scope}/{code} e.g. \"Instrument/system/Name\" or \"Holding/system/CommittedCapital\".
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        String investorRecordId = "investorRecordId_example"; // String | When provided, only the lines of this investor record are returned, named as the lines' investorRecordId serves it.
        String commitmentLineId = "commitmentLineId_example"; // String | When provided, only the lines of this commitment line are returned.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 5000 if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing registry lines from a previous call to get the registry.   This value is returned from the previous call. If a pagination token is provided, the effectiveAt, asAt, filter,   propertyKeys, investorRecordId and commitmentLineId must not change between calls.
        try {
            // uncomment the below to set overrides at the request level
            // VersionedResourceListWithWarningsOfRegistryLine result = apiInstance.getRegistryForFund(scope, code, effectiveAt, asAt, filter, propertyKeys, navTypeCode, investorRecordId, commitmentLineId, limit, page).execute(opts);

            VersionedResourceListWithWarningsOfRegistryLine result = apiInstance.getRegistryForFund(scope, code, effectiveAt, asAt, filter, propertyKeys, navTypeCode, investorRecordId, commitmentLineId, limit, page).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getRegistryForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to retrieve the registry. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the registry. Defaults to return the latest version if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the \&quot;Instrument\&quot; or \&quot;Holding\&quot; domain to decorate onto   the lines. These take the format {domain}/{scope}/{code} e.g. \&quot;Instrument/system/Name\&quot; or \&quot;Holding/system/CommittedCapital\&quot;. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **investorRecordId** | **String**| When provided, only the lines of this investor record are returned, named as the lines&#39; investorRecordId serves it. | [optional] |
| **commitmentLineId** | **String**| When provided, only the lines of this commitment line are returned. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 5000 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing registry lines from a previous call to get the registry.   This value is returned from the previous call. If a pagination token is provided, the effectiveAt, asAt, filter,   propertyKeys, investorRecordId and commitmentLineId must not change between calls. | [optional] |

### Return type

[**VersionedResourceListWithWarningsOfRegistryLine**](VersionedResourceListWithWarningsOfRegistryLine.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The registry lines of the transaction portfolios of a Fund |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getSeries

> ResourceListOfSeries getSeries(scope, code, shareClassCode, effectiveAt, asAt)

[EARLY ACCESS] GetSeries: [EARLY ACCESS] GetSeries: List the Series of a Fund.

Lists the Series defined on the Share Classes of the Fund, optionally restricted to a single Share Class.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String shareClassCode = "shareClassCode_example"; // String | Optionally, the short code of the Share Class whose Series to list. Defaults to all Share Classes.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to read the Fund. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfSeries result = apiInstance.getSeries(scope, code, shareClassCode, effectiveAt, asAt).execute(opts);

            ResourceListOfSeries result = apiInstance.getSeries(scope, code, shareClassCode, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getSeries");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **shareClassCode** | **String**| Optionally, the short code of the Share Class whose Series to list. Defaults to all Share Classes. | [optional] |
| **effectiveAt** | **String**| The effective datetime or cut label at which to read the Fund. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**ResourceListOfSeries**](ResourceListOfSeries.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Series of the requested Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxDeemedDisposal

> TaxDeemedDisposalResponse getTaxDeemedDisposal(scope, code, holdingId, date, asAt, taxPeriod)

[EARLY ACCESS] GetTaxDeemedDisposal: [EARLY ACCESS] GetTaxDeemedDisposal: Get one deemed disposal.

Returns the deemed disposal of a holding on a given date.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String holdingId = "holdingId_example"; // String | The identifier of the holding to drill into, as returned by the parent reconciliation.
        String date = "date_example"; // String | The date of the deemed disposal.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the deemed disposal. Defaults to returning the latest version if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional accounting period label that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxDeemedDisposalResponse result = apiInstance.getTaxDeemedDisposal(scope, code, holdingId, date, asAt, taxPeriod).execute(opts);

            TaxDeemedDisposalResponse result = apiInstance.getTaxDeemedDisposal(scope, code, holdingId, date, asAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxDeemedDisposal");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **holdingId** | **String**| The identifier of the holding to drill into, as returned by the parent reconciliation. | |
| **date** | **String**| The date of the deemed disposal. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the deemed disposal. Defaults to returning the latest version if not specified. | [optional] |
| **taxPeriod** | **String**| An optional accounting period label that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxDeemedDisposalResponse**](TaxDeemedDisposalResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The deemed disposal. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxDeemedDisposals

> TaxDeemedDisposalsResponse getTaxDeemedDisposals(scope, code, effectiveAt, asAt, taxPeriod)

[EARLY ACCESS] GetTaxDeemedDisposals: [EARLY ACCESS] GetTaxDeemedDisposals: List the deemed disposals of a Fund or company.

Returns the period-end deemed disposals, the vintages they roll into and the seven-year spreading matrix. A company&#39;s disposals are actual and a fund&#39;s are notional.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the deemed disposals. Defaults to returning the latest version if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional accounting period label that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxDeemedDisposalsResponse result = apiInstance.getTaxDeemedDisposals(scope, code, effectiveAt, asAt, taxPeriod).execute(opts);

            TaxDeemedDisposalsResponse result = apiInstance.getTaxDeemedDisposals(scope, code, effectiveAt, asAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxDeemedDisposals");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the deemed disposals. Defaults to returning the latest version if not specified. | [optional] |
| **taxPeriod** | **String**| An optional accounting period label that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxDeemedDisposalsResponse**](TaxDeemedDisposalsResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The deemed disposals for the period. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxFundReconciliation

> TaxFundReconciliationResponse getTaxFundReconciliation(scope, code, effectiveAt, asAt, taxPeriod)

[EARLY ACCESS] GetTaxFundReconciliation: [EARLY ACCESS] GetTaxFundReconciliation: Reconcile a company&#39;s tax figures to its member funds.

Compares the company&#39;s return total to the sum of its member funds&#39; notional figures and explains each difference by scope, pool averaging, matching, indexation, the kink test or an out-of-sync holding. Only available for a company; a fund returns a failure.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional accounting period label that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxFundReconciliationResponse result = apiInstance.getTaxFundReconciliation(scope, code, effectiveAt, asAt, taxPeriod).execute(opts);

            TaxFundReconciliationResponse result = apiInstance.getTaxFundReconciliation(scope, code, effectiveAt, asAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxFundReconciliation");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified. | [optional] |
| **taxPeriod** | **String**| An optional accounting period label that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxFundReconciliationResponse**](TaxFundReconciliationResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The company-to-funds reconciliation for the period. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxFundReconciliationHolding

> TaxFundReconciliationHoldingResponse getTaxFundReconciliationHolding(scope, code, holdingId, effectiveAt, asAt, taxPeriod)

[EARLY ACCESS] GetTaxFundReconciliationHolding: [EARLY ACCESS] GetTaxFundReconciliationHolding: Drill into one holding of the company-to-funds reconciliation.

Returns the company figure for a holding beside each member fund&#39;s notional figure, with the category and explanation of any difference.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String holdingId = "holdingId_example"; // String | The identifier of the holding to drill into, as returned by the parent reconciliation.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional accounting period label that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxFundReconciliationHoldingResponse result = apiInstance.getTaxFundReconciliationHolding(scope, code, holdingId, effectiveAt, asAt, taxPeriod).execute(opts);

            TaxFundReconciliationHoldingResponse result = apiInstance.getTaxFundReconciliationHolding(scope, code, holdingId, effectiveAt, asAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxFundReconciliationHolding");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **holdingId** | **String**| The identifier of the holding to drill into, as returned by the parent reconciliation. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified. | [optional] |
| **taxPeriod** | **String**| An optional accounting period label that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxFundReconciliationHoldingResponse**](TaxFundReconciliationHoldingResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The holding-level reconciliation. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxLateChangeImpact

> TaxLateChangeImpact getTaxLateChangeImpact(scope, code, effectiveAt, asAt, taxPeriod)

[EARLY ACCESS] GetTaxLateChangeImpact: [EARLY ACCESS] GetTaxLateChangeImpact: Get the impact of the changes made to a tax period after its tax return went Final.

A late change is a transaction dated on or before the end of a tax period that is booked, amended or cancelled after the period&#39;s tax return went Final. This compares the tax records of the period as they stood when the return went Final with how they stand at asAt, and returns the return&#39;s headline figures before and after, the number of changed items at each level, the late transactions and instrument events behind the difference, and the reversal and true-up lines the ledger of the Tax NAV type has posted for them. The impactDigest identifies the late changes found, and stays the same at any later asAt until the period&#39;s records change again. A return that is not Final has no late changes: its status is returned with finalAsAt absent and everything else empty. The late transactions are those of the Fund&#39;s own portfolios. The return of a company also moves with a late transaction of one of its member funds, which shows in the figures and the changed items but is not listed. Where the provisions of more than 12 valuation points would have to be computed again they are left out of the comparison and provisionsCompared is false. A read that finds more than 2,000 changed items is refused. The correction lines are read from the ledger up to the time of the request, so the Fund must be able to be valued at that time. They are the ledger&#39;s reversal and true-up lines only. The change in the unrealised gain on the units a late disposal takes is not a correction line, so the ledger figure can move by less or more than the net total of the corrections.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the tax period. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the tax records as they stand. Defaults to the latest version if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional tax period label, a calendar year as four digits, that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxLateChangeImpact result = apiInstance.getTaxLateChangeImpact(scope, code, effectiveAt, asAt, taxPeriod).execute(opts);

            TaxLateChangeImpact result = apiInstance.getTaxLateChangeImpact(scope, code, effectiveAt, asAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxLateChangeImpact");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the tax period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the tax records as they stand. Defaults to the latest version if not specified. | [optional] |
| **taxPeriod** | **String**| An optional tax period label, a calendar year as four digits, that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxLateChangeImpact**](TaxLateChangeImpact.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The impact of the late changes to the tax period. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxLedgerReconciliation

> TaxLedgerReconciliationResponse getTaxLedgerReconciliation(scope, code, effectiveAt, asAt, taxPeriod)

[EARLY ACCESS] GetTaxLedgerReconciliation: [EARLY ACCESS] GetTaxLedgerReconciliation: Reconcile the tax figures of a Fund or company to its ledger.

Compares the ledger&#39;s capital gain or loss for the period to the comparable tax figure, explains each difference as an excluded holding, a tax cost adjustment or an out-of-sync holding, and bridges from the ledger figure to the return total.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional accounting period label that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxLedgerReconciliationResponse result = apiInstance.getTaxLedgerReconciliation(scope, code, effectiveAt, asAt, taxPeriod).execute(opts);

            TaxLedgerReconciliationResponse result = apiInstance.getTaxLedgerReconciliation(scope, code, effectiveAt, asAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxLedgerReconciliation");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified. | [optional] |
| **taxPeriod** | **String**| An optional accounting period label that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxLedgerReconciliationResponse**](TaxLedgerReconciliationResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The tax-to-ledger reconciliation for the period. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxLedgerReconciliationHolding

> TaxLedgerReconciliationHoldingResponse getTaxLedgerReconciliationHolding(scope, code, holdingId, effectiveAt, asAt, taxPeriod)

[EARLY ACCESS] GetTaxLedgerReconciliationHolding: [EARLY ACCESS] GetTaxLedgerReconciliationHolding: Drill into one holding of the tax-to-ledger reconciliation.

Returns the ledger and tax figures of a single holding side by side with the category and explanation of any difference.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String holdingId = "holdingId_example"; // String | The identifier of the holding to drill into, as returned by the parent reconciliation.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional accounting period label that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxLedgerReconciliationHoldingResponse result = apiInstance.getTaxLedgerReconciliationHolding(scope, code, holdingId, effectiveAt, asAt, taxPeriod).execute(opts);

            TaxLedgerReconciliationHoldingResponse result = apiInstance.getTaxLedgerReconciliationHolding(scope, code, holdingId, effectiveAt, asAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxLedgerReconciliationHolding");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **holdingId** | **String**| The identifier of the holding to drill into, as returned by the parent reconciliation. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified. | [optional] |
| **taxPeriod** | **String**| An optional accounting period label that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxLedgerReconciliationHoldingResponse**](TaxLedgerReconciliationHoldingResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The holding-level reconciliation. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxProvision

> TaxProvision getTaxProvision(scope, code, diaryEntryCode, asAt, navTypeCode)

[EARLY ACCESS] GetTaxProvision: [EARLY ACCESS] GetTaxProvision: Get the deferred-tax provision of a Valuation Point.

Returns the deferred-tax provision struck for the specified Valuation Point. Where the provision has been  approved by the asAt it is returned as stored, otherwise a live estimate is returned. Until tax elections  can be configured on the Fund every provision is struck under the default elections: a 20% rate, indexation  allowance applied and losses carried forward.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String diaryEntryCode = "diaryEntryCode_example"; // String | The Diary Entry code of the Valuation Point the provision is for.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the provision. Defaults to returning the latest version if not specified.
        String navTypeCode = "navTypeCode_example"; // String | When provided, the provision of the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // TaxProvision result = apiInstance.getTaxProvision(scope, code, diaryEntryCode, asAt, navTypeCode).execute(opts);

            TaxProvision result = apiInstance.getTaxProvision(scope, code, diaryEntryCode, asAt, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxProvision");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **diaryEntryCode** | **String**| The Diary Entry code of the Valuation Point the provision is for. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the provision. Defaults to returning the latest version if not specified. | [optional] |
| **navTypeCode** | **String**| When provided, the provision of the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**TaxProvision**](TaxProvision.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The deferred-tax provision of the Valuation Point |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxReturn

> TaxReturnResponse getTaxReturn(scope, code, effectiveAt, asAt, taxPeriod)

[EARLY ACCESS] GetTaxReturn: [EARLY ACCESS] GetTaxReturn: Get the year-end tax return of a Fund or company.

Returns the chargeable gains on actual disposals (line A), the spread instalments of deemed disposals (line D), the loan relationship net credit or debit (line LR, company level), the holdings outside the regime, the memo rows and the workflow history for the accounting period containing effectiveAt.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the return. Defaults to returning the latest version if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional accounting period label that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxReturnResponse result = apiInstance.getTaxReturn(scope, code, effectiveAt, asAt, taxPeriod).execute(opts);

            TaxReturnResponse result = apiInstance.getTaxReturn(scope, code, effectiveAt, asAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxReturn");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the return. Defaults to returning the latest version if not specified. | [optional] |
| **taxPeriod** | **String**| An optional accounting period label that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxReturnResponse**](TaxReturnResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The tax return for the period. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxSyncStatus

> TaxSyncStatus getTaxSyncStatus(scope, code, asAt)

[EARLY ACCESS] GetTaxSyncStatus: [EARLY ACCESS] GetTaxSyncStatus: Get the tax sync position of each portfolio in a Fund.

For each portfolio in the Fund, compares the asAt the tax engine last processed the Fund (its latest valuation  point) with the asAt of the latest transaction booked to the portfolio, and says whether the tax position has  caught up.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // TaxSyncStatus result = apiInstance.getTaxSyncStatus(scope, code, asAt).execute(opts);

            TaxSyncStatus result = apiInstance.getTaxSyncStatus(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxSyncStatus");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**TaxSyncStatus**](TaxSyncStatus.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The tax sync position of each portfolio in the requested Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxTakeOnReconciliation

> TaxTakeOnReconciliationResponse getTaxTakeOnReconciliation(scope, code, effectiveAt, asAt)

[EARLY ACCESS] GetTaxTakeOnReconciliation: [EARLY ACCESS] GetTaxTakeOnReconciliation: Reconcile the chargeable gains take-on of a Fund or company.

Compares what LUSID holds against the take-on as it was loaded, one row for each check: the position of each holding, the position rolled forward to the take-on date by the trades booked since, the units of each pool across the funds of a company, and the units, cost, indexed cost and indexation date of each pool record and of each addition to a 1982 holding. Each row carries both figures, their difference, the tolerance and a status.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label of the take-on date. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // TaxTakeOnReconciliationResponse result = apiInstance.getTaxTakeOnReconciliation(scope, code, effectiveAt, asAt).execute(opts);

            TaxTakeOnReconciliationResponse result = apiInstance.getTaxTakeOnReconciliation(scope, code, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxTakeOnReconciliation");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label of the take-on date. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**TaxTakeOnReconciliationResponse**](TaxTakeOnReconciliationResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The take-on reconciliation. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxTakeOnReconciliationCheck

> TaxTakeOnCheckResponse getTaxTakeOnReconciliationCheck(scope, code, checkId, effectiveAt, asAt)

[EARLY ACCESS] GetTaxTakeOnReconciliationCheck: [EARLY ACCESS] GetTaxTakeOnReconciliationCheck: Drill into one check of the take-on reconciliation.

Returns one check of the take-on reconciliation with the records behind each side: the loaded lots, additions and window trades that make up the expected figure, and the LUSID tax lots, additions and holdings that make up the actual figure.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String checkId = "checkId_example"; // String | The identifier of the check to drill into, as returned by the parent reconciliation.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label of the take-on date. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // TaxTakeOnCheckResponse result = apiInstance.getTaxTakeOnReconciliationCheck(scope, code, checkId, effectiveAt, asAt).execute(opts);

            TaxTakeOnCheckResponse result = apiInstance.getTaxTakeOnReconciliationCheck(scope, code, checkId, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxTakeOnReconciliationCheck");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **checkId** | **String**| The identifier of the check to drill into, as returned by the parent reconciliation. | |
| **effectiveAt** | **String**| The effective datetime or cut label of the take-on date. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the reconciliation. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**TaxTakeOnCheckResponse**](TaxTakeOnCheckResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The check and the records behind it. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxTakeOnStatus

> TaxTakeOnStatusResponse getTaxTakeOnStatus(scope, code, effectiveAt, asAt)

[EARLY ACCESS] GetTaxTakeOnStatus: [EARLY ACCESS] GetTaxTakeOnStatus: Get how far the chargeable gains take-on of a Fund or company has got.

Returns the state of the take-on: NotStarted when no take-on record is loaded on or before the take-on date, Loaded when records are loaded and a reconciliation check fails, Reconciled when no check fails and at least one passes, and SignedOff once it has been signed off. With it come the number of reconciliation checks by status, the sign-off in force with who signed it and when, and every sign-off and reopening. Where portfolios are locked while no sign-off is in force, as a sign-off or a reopening that failed part way leaves them, the history ends with a LockWithoutSignOff entry that names them. Once the take-on is signed off the take-on date returned is the date that was signed off, whatever effectiveAt is given.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label of the take-on date. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the status. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // TaxTakeOnStatusResponse result = apiInstance.getTaxTakeOnStatus(scope, code, effectiveAt, asAt).execute(opts);

            TaxTakeOnStatusResponse result = apiInstance.getTaxTakeOnStatus(scope, code, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getTaxTakeOnStatus");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label of the take-on date. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the status. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**TaxTakeOnStatusResponse**](TaxTakeOnStatusResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The status of the take-on. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getValuationForFund

> ListAggregationResponse getValuationForFund(scope, code, navTypeCode, auditMode, fundValuationRequest)

[EARLY ACCESS] GetValuationForFund: Perform valuation for a Fund.

Perform valuation on a specified Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        Boolean auditMode = false; // Boolean | When true, builds the valuation from the values stored for the valuation point and does not run the valuation engine. The stored values are aggregated as the request specifies. Returns no data if none are stored. A requested metric with no stored value is named in a warning. With no metrics, returns every stored key that has a value, under the operation its valuation template gives it; a key with no value on any holding is not returned. Defaults to false.
        FundValuationRequest fundValuationRequest = new FundValuationRequest(); // FundValuationRequest | The request specifying the dates (or DiaryEntry) on which to calculate a set of valuation metrics.
        try {
            // uncomment the below to set overrides at the request level
            // ListAggregationResponse result = apiInstance.getValuationForFund(scope, code, navTypeCode, auditMode, fundValuationRequest).execute(opts);

            ListAggregationResponse result = apiInstance.getValuationForFund(scope, code, navTypeCode, auditMode, fundValuationRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getValuationForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **auditMode** | **Boolean**| When true, builds the valuation from the values stored for the valuation point and does not run the valuation engine. The stored values are aggregated as the request specifies. Returns no data if none are stored. A requested metric with no stored value is named in a warning. With no metrics, returns every stored key that has a value, under the operation its valuation template gives it; a key with no value on any holding is not returned. Defaults to false. | [optional] [default to false] |
| **fundValuationRequest** | [**FundValuationRequest**](FundValuationRequest.md)| The request specifying the dates (or DiaryEntry) on which to calculate a set of valuation metrics. | [optional] |

### Return type

[**ListAggregationResponse**](ListAggregationResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getValuationPointData

> ValuationPointDataResponse getValuationPointData(scope, code, valuationPointDataQueryParameters, asAt, navTypeCode)

[EARLY ACCESS] GetValuationPointData: Get Valuation Point Data for a Fund.

Retrieves the Valuation Point data between given dates or Valuation Point codes.  The endpoint will internally extract all &#39;Assets&#39; and &#39;Liabilities&#39; from the Fund&#39;s Trial balance to produce a GAV.  Start date will be assumed from the last &#39;official&#39; ValuationPoint and EndDate will be as provided.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for querying the Valuation Point data.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the Fund definition. Defaults to returning the latest version of the Fund definition if not specified.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointDataResponse result = apiInstance.getValuationPointData(scope, code, valuationPointDataQueryParameters, asAt, navTypeCode).execute(opts);

            ValuationPointDataResponse result = apiInstance.getValuationPointData(scope, code, valuationPointDataQueryParameters, asAt, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getValuationPointData");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for querying the Valuation Point data. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the Fund definition. Defaults to returning the latest version of the Fund definition if not specified. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**ValuationPointDataResponse**](ValuationPointDataResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Valuation Point data for the Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getValuationPointJournalEntryLines

> ValuationPointResourceListOfFundJournalEntryLine getValuationPointJournalEntryLines(scope, code, valuationPointDataQueryParameters, generalLedgerProfileCode, asAt, filter, limit, page, propertyKeys, navTypeCode, bucketSetCode, sortBy)

[EARLY ACCESS] GetValuationPointJournalEntryLines: Get the Journal Entry Lines for the given Fund.

Gets the Journal Entry Lines for the given Valuation Point for a Fund.     The Journal Entry Lines have been generated from transactions, translated via posting rules and used in the valuation point.     Unless sortBy is given, lines are returned grouped by portfolio, ordered by portfolio scope and then code (ordinal), with each portfolio&#39;s lines in the order the accounting engine produced them, so the order is stable across pages.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for querying the Journal Entry Lines.
        String generalLedgerProfileCode = "generalLedgerProfileCode_example"; // String | The optional code of a General Ledger Profile used to decorate Journal Entry Lines with levels.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve Journal Entry Lines. Defaults to returning the latest version if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. The fields returned can be filtered on, named as they are returned,   for example \"local.amount gt 100\" or \"economicBucket eq 'NA_Cost'\". A level is filtered by its zero-based position, for example   \"levels[0] eq 'Assets'\" or \"sourceLevels[1] eq 'Account.Code'\", and a property by its key, for example   \"properties[Transaction/MyScope/MyProperty] eq 'Value'\". For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Journal Entry Lines from a previous call to GetValuationPointJournalEntryLines.   The filter, sortBy and asAt must not have changed since the original request.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Instrument', 'Transaction', 'Portfolio', 'Account', 'LegalEntity' or 'CustodianAccount'   domain to decorate onto the Journal Entry Lines.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        String bucketSetCode = "bucketSetCode_example"; // String | When provided, each line's bucketMemberships report only this bucket set's classification of it.   Otherwise, every bucket set covering the NAV Type is reported.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of at most 2 fields to sort by, each optionally suffixed by \" ASC\" or \" DESC\" (ascending if neither is given)   and named as in the filter, for example \"local.amount DESC\". Any single-valued field of a Journal Entry Line can be sorted on,   including local.amount, local.currency, base.amount, units, accountingDate, activityDate, asAtDate, sourceId, sourceType,   generalLedgerAccountCode, economicBucket, movementName, txnType, holdingType, journalEntryLineType, ledgerColumn, postingRule,   portfolioId.scope, portfolioId.code, custodianAccountId.scope, custodianAccountId.code, a level by its zero-based position   (levels[0], sourceLevels[1]), a property (properties[Transaction/MyScope/MyProperty]) and a sub-holding key.   The sort is applied to the whole result after the filter and before pagination. Text is sorted ignoring case, lines with no value   for a field are always last, and lines which are equal on every field are returned in the order they would be without a sort.   A property that is sorted on is returned on the lines, whether or not it is in propertyKeys.   The request fails if a field is unknown or cannot be sorted on.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfFundJournalEntryLine result = apiInstance.getValuationPointJournalEntryLines(scope, code, valuationPointDataQueryParameters, generalLedgerProfileCode, asAt, filter, limit, page, propertyKeys, navTypeCode, bucketSetCode, sortBy).execute(opts);

            ValuationPointResourceListOfFundJournalEntryLine result = apiInstance.getValuationPointJournalEntryLines(scope, code, valuationPointDataQueryParameters, generalLedgerProfileCode, asAt, filter, limit, page, propertyKeys, navTypeCode, bucketSetCode, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getValuationPointJournalEntryLines");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for querying the Journal Entry Lines. | |
| **generalLedgerProfileCode** | **String**| The optional code of a General Ledger Profile used to decorate Journal Entry Lines with levels. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve Journal Entry Lines. Defaults to returning the latest version if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. The fields returned can be filtered on, named as they are returned,   for example \&quot;local.amount gt 100\&quot; or \&quot;economicBucket eq &#39;NA_Cost&#39;\&quot;. A level is filtered by its zero-based position, for example   \&quot;levels[0] eq &#39;Assets&#39;\&quot; or \&quot;sourceLevels[1] eq &#39;Account.Code&#39;\&quot;, and a property by its key, for example   \&quot;properties[Transaction/MyScope/MyProperty] eq &#39;Value&#39;\&quot;. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Journal Entry Lines from a previous call to GetValuationPointJournalEntryLines.   The filter, sortBy and asAt must not have changed since the original request. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Instrument&#39;, &#39;Transaction&#39;, &#39;Portfolio&#39;, &#39;Account&#39;, &#39;LegalEntity&#39; or &#39;CustodianAccount&#39;   domain to decorate onto the Journal Entry Lines. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **bucketSetCode** | **String**| When provided, each line&#39;s bucketMemberships report only this bucket set&#39;s classification of it.   Otherwise, every bucket set covering the NAV Type is reported. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of at most 2 fields to sort by, each optionally suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot; (ascending if neither is given)   and named as in the filter, for example \&quot;local.amount DESC\&quot;. Any single-valued field of a Journal Entry Line can be sorted on,   including local.amount, local.currency, base.amount, units, accountingDate, activityDate, asAtDate, sourceId, sourceType,   generalLedgerAccountCode, economicBucket, movementName, txnType, holdingType, journalEntryLineType, ledgerColumn, postingRule,   portfolioId.scope, portfolioId.code, custodianAccountId.scope, custodianAccountId.code, a level by its zero-based position   (levels[0], sourceLevels[1]), a property (properties[Transaction/MyScope/MyProperty]) and a sub-holding key.   The sort is applied to the whole result after the filter and before pagination. Text is sorted ignoring case, lines with no value   for a field are always last, and lines which are equal on every field are returned in the order they would be without a sort.   A property that is sorted on is returned on the lines, whether or not it is in propertyKeys.   The request fails if a field is unknown or cannot be sorted on. | [optional] |

### Return type

[**ValuationPointResourceListOfFundJournalEntryLine**](ValuationPointResourceListOfFundJournalEntryLine.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Journal Entry Lines for the specified Valuation Point for a Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getValuationPointPnlSummary

> ValuationPointResourceListOfPnlJournalEntryLine getValuationPointPnlSummary(scope, code, valuationPointDataQueryParameters, generalLedgerProfileCode, asAt, filter, limit, page, navTypeCode)

[EARLY ACCESS] GetValuationPointPnlSummary: Get a PnL summary for the given Valuation Point in the Fund.

Gets the PnL Summary lines from the Journal Entry Lines produced when calculating the Valuation Point.     Only the Journal Entry Lines selected by the pnlFilters and externalFeeFilters of the Fund Configuration are returned. If the Fund Configuration has neither pnlFilters nor externalFeeFilters, no rows are returned.     Rows are returned ordered by PnL bucket (ordinal), then portfolio scope and code (ordinal), then accounting date, activity date and source id, with the remaining Journal Entry Line fields as tie-breakers, so the order is total and stable across pages.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for generating the PnL summary.
        String generalLedgerProfileCode = "generalLedgerProfileCode_example"; // String | The optional code of a General Ledger Profile used to decorate Journal Entry Lines with levels.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve PnL summary. Defaults to returning the latest version   of each transaction if not specified.
        String filter = "filter_example"; // String | \"Expression to filter the result set.\"
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing results from a previous call to GetValuationPointPnlSummary.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfPnlJournalEntryLine result = apiInstance.getValuationPointPnlSummary(scope, code, valuationPointDataQueryParameters, generalLedgerProfileCode, asAt, filter, limit, page, navTypeCode).execute(opts);

            ValuationPointResourceListOfPnlJournalEntryLine result = apiInstance.getValuationPointPnlSummary(scope, code, valuationPointDataQueryParameters, generalLedgerProfileCode, asAt, filter, limit, page, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getValuationPointPnlSummary");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for generating the PnL summary. | |
| **generalLedgerProfileCode** | **String**| The optional code of a General Ledger Profile used to decorate Journal Entry Lines with levels. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve PnL summary. Defaults to returning the latest version   of each transaction if not specified. | [optional] |
| **filter** | **String**| \&quot;Expression to filter the result set.\&quot; | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing results from a previous call to GetValuationPointPnlSummary. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**ValuationPointResourceListOfPnlJournalEntryLine**](ValuationPointResourceListOfPnlJournalEntryLine.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested PnL summary for the specified Valuation Point for a Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getValuationPointQuotes

> ValuationPointResourceListOfAccountedQuote getValuationPointQuotes(scope, code, valuationPointDataQueryParameters, asAt, limit, page, navTypeCode, timeZone)

[EARLY ACCESS] GetValuationPointQuotes: Get the Quotes for the given Fund and Valuation Point.

Gets all quotes within the effective date range of the specified Valuation Point for a Fund,  including any quotes added via a Complex Close (Post-Close Activity).     Quotes are returned ordered by quote series (provider, price source, instrument identifier type, instrument identifier, quote type and field, comparing text ordinally) and then by effective date, so the order is stable across pages.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for querying the quotes.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve quotes. Defaults to returning the latest version   of each quote if not specified.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing quotes from a previous call to GetValuationPointQuotes.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        String timeZone = "timeZone_example"; // String | The IANA time zone identifier (e.g. \"Asia/Hong_Kong\") the valuation runs in.   Defaults to UTC. The time zones of the portfolios of the Fund are not used.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfAccountedQuote result = apiInstance.getValuationPointQuotes(scope, code, valuationPointDataQueryParameters, asAt, limit, page, navTypeCode, timeZone).execute(opts);

            ValuationPointResourceListOfAccountedQuote result = apiInstance.getValuationPointQuotes(scope, code, valuationPointDataQueryParameters, asAt, limit, page, navTypeCode, timeZone).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getValuationPointQuotes");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for querying the quotes. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve quotes. Defaults to returning the latest version   of each quote if not specified. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing quotes from a previous call to GetValuationPointQuotes. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **timeZone** | **String**| The IANA time zone identifier (e.g. \&quot;Asia/Hong_Kong\&quot;) the valuation runs in.   Defaults to UTC. The time zones of the portfolios of the Fund are not used. | [optional] |

### Return type

[**ValuationPointResourceListOfAccountedQuote**](ValuationPointResourceListOfAccountedQuote.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested quotes for the specified Valuation Point for a Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getValuationPointSettlementActivity

> ValuationPointResourceListOfValuationPointSettlementActivity getValuationPointSettlementActivity(scope, code, valuationPointSettlementActivityQueryParameters, asAt, showCancelledTransactions, navTypeCode)

[EARLY ACCESS] GetValuationPointSettlementActivity: Get the Settlement Activity for the given Fund.

Gets everything that settled in the portfolios of a Fund between two Valuation Points, read as at the end Valuation Point: one row for each settled cash, stock and deferred cash movement whose activity date is after the start and on or before the end.     A change to settled activity dated in a period accepted before the start is reported as a Reversal row for what was reported, with the same sign, and a TrueUp row for what replaced it. Each carries the reason for the correction and the Valuation Point it corrects. Net settled is Default plus TrueUp minus Reversal.     Rows are returned ordered by portfolio (scope then code, ordinal), then by activity date and activity id, so the order is stable across pages.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointSettlementActivityQueryParameters valuationPointSettlementActivityQueryParameters = new ValuationPointSettlementActivityQueryParameters(); // ValuationPointSettlementActivityQueryParameters | The arguments to use for querying the settlement activity.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the report. Defaults to latest.
        Boolean showCancelledTransactions = true; // Boolean | Option to specify whether or not to include, with a status of Amended or Cancelled,   settlement that was known at the start and is no longer so at the end. Defaults to False if not specified.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfValuationPointSettlementActivity result = apiInstance.getValuationPointSettlementActivity(scope, code, valuationPointSettlementActivityQueryParameters, asAt, showCancelledTransactions, navTypeCode).execute(opts);

            ValuationPointResourceListOfValuationPointSettlementActivity result = apiInstance.getValuationPointSettlementActivity(scope, code, valuationPointSettlementActivityQueryParameters, asAt, showCancelledTransactions, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getValuationPointSettlementActivity");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointSettlementActivityQueryParameters** | [**ValuationPointSettlementActivityQueryParameters**](ValuationPointSettlementActivityQueryParameters.md)| The arguments to use for querying the settlement activity. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the report. Defaults to latest. | [optional] |
| **showCancelledTransactions** | **Boolean**| Option to specify whether or not to include, with a status of Amended or Cancelled,   settlement that was known at the start and is no longer so at the end. Defaults to False if not specified. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**ValuationPointResourceListOfValuationPointSettlementActivity**](ValuationPointResourceListOfValuationPointSettlementActivity.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The settlement activity between the specified Valuation Points for a Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getValuationPointTransactions

> ValuationPointResourceListOfAccountedTransaction getValuationPointTransactions(scope, code, valuationPointDataQueryParameters, asAt, filter, limit, page, propertyKeys, navTypeCode, dataModelScope, dataModelCode, showCancelledTransactions, membershipType, returnExcludedTransactions, sortBy)

[EARLY ACCESS] GetValuationPointTransactions: Get the Transactions for the given Fund.

Gets the Transactions for the given Valuation Point for a Fund.     Unless sortBy is given, transactions are returned grouped by portfolio, ordered by portfolio scope and then code (ordinal), with each portfolio&#39;s transactions in the order the accounting engine produced them, so the order is stable across pages.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for querying the transactions.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve transactions. Defaults to returning the latest version   of each transaction if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. The fields returned can be filtered on, named as they are returned, for example   \"transaction.type eq 'Buy'\" or \"journalEntryAction eq 'Reversal'\". The portfolio is filtered with portfolioId.scope and portfolioId.code,   the custodian account with transaction.custodianAccount.custodianAccountId.scope and transaction.custodianAccount.custodianAccountId.code,   an instrument identifier with transaction.instrumentIdentifiers[Instrument/default/Figi] and a property with   properties[Transaction/MyScope/MyProperty]. Of the version, only transaction.version.effectiveFrom can be filtered on.   For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing transactions from a previous call to GetValuationPointTransactions.   The filter, sortBy and asAt must not have changed since the original request.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Instrument', 'Transaction', 'Portfolio', 'Account', 'LegalEntity' or 'CustodianAccount'   domain to decorate onto the transactions.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        String dataModelScope = "dataModelScope_example"; // String | The optional scope of a Custom Data Model to use
        String dataModelCode = "dataModelCode_example"; // String | The optional code of a Custom Data Model to use
        Boolean showCancelledTransactions = true; // Boolean | Option to specify whether or not to include cancelled transactions,   including previous versions of transactions which have since been amended.   Defaults to False if not specified.
        String membershipType = "membershipType_example"; // String | The membership types of the specified Custom Data Model to return. Default value: Member. Available values: All, Member, Candidate.
        Boolean returnExcludedTransactions = true; // Boolean | Option to specify whether or not to include transactions excluded by the   NavType's TransactionExclusionFilter, flagged with isExcluded. The reversal of a previously included version of   a transaction that has since been amended to be excluded is returned regardless of this option.   Defaults to False if not specified.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of at most 2 fields to sort by, each optionally suffixed by \" ASC\" or \" DESC\" (ascending if neither is given)   and named as in the filter, for example \"transaction.transactionDate DESC\". Any single-valued field can be sorted on, including   accountingDate, journalEntryAction, portfolioId.scope, portfolioId.code, and on the transaction: transactionId, type, description,   transactionDate, settlementDate, entryDateTime, units, transactionPrice.price, transactionAmount, totalConsideration.amount,   totalConsideration.currency, transactionCurrency, exchangeRate, instrumentUid, instrumentScope, source, transactionStatus,   version.effectiveFrom, custodianAccount.custodianAccountId.code, an instrument identifier   (transaction.instrumentIdentifiers[Instrument/default/Figi]) and a property (properties[Transaction/MyScope/MyProperty]).   The sort is applied to the whole result after the filter and before pagination. Text is sorted ignoring case, transactions with no   value for a field are always last, and transactions which are equal on every field are returned in the order they would be without a sort.   A property that is sorted on is returned on the transactions, whether or not it is in propertyKeys.   The request fails if a field is unknown or cannot be sorted on.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfAccountedTransaction result = apiInstance.getValuationPointTransactions(scope, code, valuationPointDataQueryParameters, asAt, filter, limit, page, propertyKeys, navTypeCode, dataModelScope, dataModelCode, showCancelledTransactions, membershipType, returnExcludedTransactions, sortBy).execute(opts);

            ValuationPointResourceListOfAccountedTransaction result = apiInstance.getValuationPointTransactions(scope, code, valuationPointDataQueryParameters, asAt, filter, limit, page, propertyKeys, navTypeCode, dataModelScope, dataModelCode, showCancelledTransactions, membershipType, returnExcludedTransactions, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getValuationPointTransactions");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for querying the transactions. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve transactions. Defaults to returning the latest version   of each transaction if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. The fields returned can be filtered on, named as they are returned, for example   \&quot;transaction.type eq &#39;Buy&#39;\&quot; or \&quot;journalEntryAction eq &#39;Reversal&#39;\&quot;. The portfolio is filtered with portfolioId.scope and portfolioId.code,   the custodian account with transaction.custodianAccount.custodianAccountId.scope and transaction.custodianAccount.custodianAccountId.code,   an instrument identifier with transaction.instrumentIdentifiers[Instrument/default/Figi] and a property with   properties[Transaction/MyScope/MyProperty]. Of the version, only transaction.version.effectiveFrom can be filtered on.   For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing transactions from a previous call to GetValuationPointTransactions.   The filter, sortBy and asAt must not have changed since the original request. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Instrument&#39;, &#39;Transaction&#39;, &#39;Portfolio&#39;, &#39;Account&#39;, &#39;LegalEntity&#39; or &#39;CustodianAccount&#39;   domain to decorate onto the transactions. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **dataModelScope** | **String**| The optional scope of a Custom Data Model to use | [optional] |
| **dataModelCode** | **String**| The optional code of a Custom Data Model to use | [optional] |
| **showCancelledTransactions** | **Boolean**| Option to specify whether or not to include cancelled transactions,   including previous versions of transactions which have since been amended.   Defaults to False if not specified. | [optional] |
| **membershipType** | **String**| The membership types of the specified Custom Data Model to return. Default value: Member. Available values: All, Member, Candidate. | [optional] |
| **returnExcludedTransactions** | **Boolean**| Option to specify whether or not to include transactions excluded by the   NavType&#39;s TransactionExclusionFilter, flagged with isExcluded. The reversal of a previously included version of   a transaction that has since been amended to be excluded is returned regardless of this option.   Defaults to False if not specified. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of at most 2 fields to sort by, each optionally suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot; (ascending if neither is given)   and named as in the filter, for example \&quot;transaction.transactionDate DESC\&quot;. Any single-valued field can be sorted on, including   accountingDate, journalEntryAction, portfolioId.scope, portfolioId.code, and on the transaction: transactionId, type, description,   transactionDate, settlementDate, entryDateTime, units, transactionPrice.price, transactionAmount, totalConsideration.amount,   totalConsideration.currency, transactionCurrency, exchangeRate, instrumentUid, instrumentScope, source, transactionStatus,   version.effectiveFrom, custodianAccount.custodianAccountId.code, an instrument identifier   (transaction.instrumentIdentifiers[Instrument/default/Figi]) and a property (properties[Transaction/MyScope/MyProperty]).   The sort is applied to the whole result after the filter and before pagination. Text is sorted ignoring case, transactions with no   value for a field are always last, and transactions which are equal on every field are returned in the order they would be without a sort.   A property that is sorted on is returned on the transactions, whether or not it is in propertyKeys.   The request fails if a field is unknown or cannot be sorted on. | [optional] |

### Return type

[**ValuationPointResourceListOfAccountedTransaction**](ValuationPointResourceListOfAccountedTransaction.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested transactions for the specified Valuation Point for a Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getValuationPointTrialBalance

> ValuationPointResourceListOfTrialBalance getValuationPointTrialBalance(scope, code, valuationPointDataQueryParameters, generalLedgerProfileCode, asAt, filter, limit, page, propertyKeys, navTypeCode, excludeCleardownModule)

[EARLY ACCESS] GetValuationPointTrialBalance: Get Trial Balance for the given Fund.

Gets the Trial Balance for the given Valuation Point for a Fund.     The Trial Balance has been generated from transactions, translated via Posting Rules  and aggregated based on a General Ledger Profile (where specified).     Rows are returned ordered by General Ledger Account Code (ordinal, with rows no posting rule mapped first) and then by Levels, so the order is stable across pages.     Supplying the X-LUSID-SuppressImbalanceValidation header suppresses the imbalance check.  Any caller with access to this endpoint may use it; it is not role-restricted.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for generating the Trial Balance.
        String generalLedgerProfileCode = "generalLedgerProfileCode_example"; // String | The optional code of a General Ledger Profile used to decorate Journal Entry Lines with levels.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the Trial Balance.   Defaults to returning the latest version if not specified.
        String filter = "filter_example"; // String | Expression to filter the results by.   For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this number.   Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Trial Balances.   This token is returned from the previous call.   If a pagination token is provided, the filter, effectiveAt and asAt fields   must not have changed since the original request.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Instrument', 'Transaction', 'Portfolio', 'Account', 'LegalEntity' or 'CustodianAccount'   domain to decorate onto the TrialBalance.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        Boolean excludeCleardownModule = false; // Boolean | If this is set to true, no Cleardown Module will be applied to the Trial Balance. Defaults to false.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfTrialBalance result = apiInstance.getValuationPointTrialBalance(scope, code, valuationPointDataQueryParameters, generalLedgerProfileCode, asAt, filter, limit, page, propertyKeys, navTypeCode, excludeCleardownModule).execute(opts);

            ValuationPointResourceListOfTrialBalance result = apiInstance.getValuationPointTrialBalance(scope, code, valuationPointDataQueryParameters, generalLedgerProfileCode, asAt, filter, limit, page, propertyKeys, navTypeCode, excludeCleardownModule).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getValuationPointTrialBalance");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for generating the Trial Balance. | |
| **generalLedgerProfileCode** | **String**| The optional code of a General Ledger Profile used to decorate Journal Entry Lines with levels. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the Trial Balance.   Defaults to returning the latest version if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results by.   For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this number.   Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Trial Balances.   This token is returned from the previous call.   If a pagination token is provided, the filter, effectiveAt and asAt fields   must not have changed since the original request. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Instrument&#39;, &#39;Transaction&#39;, &#39;Portfolio&#39;, &#39;Account&#39;, &#39;LegalEntity&#39; or &#39;CustodianAccount&#39;   domain to decorate onto the TrialBalance. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **excludeCleardownModule** | **Boolean**| If this is set to true, no Cleardown Module will be applied to the Trial Balance. Defaults to false. | [optional] [default to false] |

### Return type

[**ValuationPointResourceListOfTrialBalance**](ValuationPointResourceListOfTrialBalance.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Trial Balance for the specified Valuation Point for a Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getValuationPointUnsettledTransactions

> ValuationPointResourceListOfUnsettledTransaction getValuationPointUnsettledTransactions(scope, code, singleValuationPointQueryParameters, asAt, limit, page, propertyKeys, navTypeCode, filter)

[EARLY ACCESS] GetValuationPointUnsettledTransactions: Get Unsettled Transactions for the given Fund.

Gets all transactions that remain unsettled as at the specified Valuation Point for a Fund,  looking back from inception. Settlement status is point-in-time: post-cutoff settlement  activity does not alter the result.     Rows are returned ordered by portfolio (scope then code, ordinal), then by trade date, entry time, transaction id (ordinal) and sub-holding keys, so the order is total and stable across pages.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        SingleValuationPointQueryParameters singleValuationPointQueryParameters = new SingleValuationPointQueryParameters(); // SingleValuationPointQueryParameters | The arguments to use for querying the unsettled transactions.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the report. Defaults to latest.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing from a previous call.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Instrument', 'Transaction', 'Portfolio', or 'Account'   domain to decorate onto the transactions.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        String filter = "filter_example"; // String | Expression to filter the result set.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfUnsettledTransaction result = apiInstance.getValuationPointUnsettledTransactions(scope, code, singleValuationPointQueryParameters, asAt, limit, page, propertyKeys, navTypeCode, filter).execute(opts);

            ValuationPointResourceListOfUnsettledTransaction result = apiInstance.getValuationPointUnsettledTransactions(scope, code, singleValuationPointQueryParameters, asAt, limit, page, propertyKeys, navTypeCode, filter).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#getValuationPointUnsettledTransactions");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **singleValuationPointQueryParameters** | [**SingleValuationPointQueryParameters**](SingleValuationPointQueryParameters.md)| The arguments to use for querying the unsettled transactions. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the report. Defaults to latest. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing from a previous call. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Instrument&#39;, &#39;Transaction&#39;, &#39;Portfolio&#39;, or &#39;Account&#39;   domain to decorate onto the transactions. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **filter** | **String**| Expression to filter the result set. | [optional] |

### Return type

[**ValuationPointResourceListOfUnsettledTransaction**](ValuationPointResourceListOfUnsettledTransaction.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The unsettled transactions for the specified Valuation Point for a Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listFacilities

> PagedResourceListOfFacility listFacilities(scope, code, effectiveAt, asAt, page, limit, filter, sortBy)

[EARLY ACCESS] ListFacilities: [EARLY ACCESS] ListFacilities: List Facilities for a specified Fund.

List all the Facilities matching a particular criteria.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to list the Facilities. Defaults to the current LUSID   system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Facilities. Defaults to returning the latest version of each Facility if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing facilities; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results.   For example, to filter on the lender, specify \"lender eq 'Bank'\". For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names to sort by, each suffixed by \" ASC\" or \" DESC\".   The fields that can be sorted on are FacilityCode, DisplayName, Description, Lender, Limit, Currency,   RateReference, Margin, CommitmentFeeRate and DayCountConvention.   Sorting on any other field of a Facility returns a 400 that names the field.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfFacility result = apiInstance.listFacilities(scope, code, effectiveAt, asAt, page, limit, filter, sortBy).execute(opts);

            PagedResourceListOfFacility result = apiInstance.listFacilities(scope, code, effectiveAt, asAt, page, limit, filter, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listFacilities");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to list the Facilities. Defaults to the current LUSID   system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Facilities. Defaults to returning the latest version of each Facility if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing facilities; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results.   For example, to filter on the lender, specify \&quot;lender eq &#39;Bank&#39;\&quot;. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;.   The fields that can be sorted on are FacilityCode, DisplayName, Description, Lender, Limit, Currency,   RateReference, Margin, CommitmentFeeRate and DayCountConvention.   Sorting on any other field of a Facility returns a 400 that names the field. | [optional] |

### Return type

[**PagedResourceListOfFacility**](PagedResourceListOfFacility.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Facilities. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listFeeCalculationBaseKeys

> ResourceListOfFeeCalculationBaseKey listFeeCalculationBaseKeys(scope, code, navTypeCode, asAt)

[EARLY ACCESS] ListFeeCalculationBaseKeys: List the keys the calculation base of a Fee can use.

List every key the CalculationBase of a Fee of the specified Fund can use, with the ids its FundConfiguration defines.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String navTypeCode = "navTypeCode_example"; // String | When provided, lists the keys of a Fee against the specified NAV Type, with the bucket ids of the bucket sets that apply to it, otherwise the Primary NAV Type will be used.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund and its FundConfiguration. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfFeeCalculationBaseKey result = apiInstance.listFeeCalculationBaseKeys(scope, code, navTypeCode, asAt).execute(opts);

            ResourceListOfFeeCalculationBaseKey result = apiInstance.listFeeCalculationBaseKeys(scope, code, navTypeCode, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listFeeCalculationBaseKeys");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **navTypeCode** | **String**| When provided, lists the keys of a Fee against the specified NAV Type, with the bucket ids of the bucket sets that apply to it, otherwise the Primary NAV Type will be used. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund and its FundConfiguration. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**ResourceListOfFeeCalculationBaseKey**](ResourceListOfFeeCalculationBaseKey.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The keys the calculation base of a Fee of the requested Fund can use. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listFees

> PagedResourceListOfFee listFees(scope, code, effectiveAt, asAt, page, limit, filter, sortBy, propertyKeys)

[EARLY ACCESS] ListFees: List Fees for a specified Fund.

List all the Fees matching a particular criteria.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to list the TimeVariant properties for the Fees. Defaults to the current LUSID   system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Fees. Defaults to returning the latest version of each Fee if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing fees; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results.   For example, to filter on the treatment, specify \"treatment eq 'Monthly'\". For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\".   The fields that can be sorted on are FeeCode, DisplayName, Description, Origin, CalculationBase, AccrualCurrency,   Treatment, TotalAnnualAccrualAmount, FeeRatePercentage, PayableFrequency, BusinessDayConvention, StartDate, EndDate,   NavTypeCode, FeeTypeId.Scope, FeeTypeId.Code, PortfolioId.Scope, PortfolioId.Code, AnchorDate.Day and AnchorDate.Month.   To sort on a property from the 'Fee' domain, specify \"Properties[{domain}/{scope}/{code}]\", for example   \"Properties[Fee/Account/Id] ASC\". Sorting on any other field of a Fee returns a 400 that names the field.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Fee' domain to decorate onto each Fee.   These must take the format {domain}/{scope}/{code}, for example 'Fee/Account/Id'.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfFee result = apiInstance.listFees(scope, code, effectiveAt, asAt, page, limit, filter, sortBy, propertyKeys).execute(opts);

            PagedResourceListOfFee result = apiInstance.listFees(scope, code, effectiveAt, asAt, page, limit, filter, sortBy, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listFees");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to list the TimeVariant properties for the Fees. Defaults to the current LUSID   system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Fees. Defaults to returning the latest version of each Fee if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing fees; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results.   For example, to filter on the treatment, specify \&quot;treatment eq &#39;Monthly&#39;\&quot;. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;.   The fields that can be sorted on are FeeCode, DisplayName, Description, Origin, CalculationBase, AccrualCurrency,   Treatment, TotalAnnualAccrualAmount, FeeRatePercentage, PayableFrequency, BusinessDayConvention, StartDate, EndDate,   NavTypeCode, FeeTypeId.Scope, FeeTypeId.Code, PortfolioId.Scope, PortfolioId.Code, AnchorDate.Day and AnchorDate.Month.   To sort on a property from the &#39;Fee&#39; domain, specify \&quot;Properties[{domain}/{scope}/{code}]\&quot;, for example   \&quot;Properties[Fee/Account/Id] ASC\&quot;. Sorting on any other field of a Fee returns a 400 that names the field. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Fee&#39; domain to decorate onto each Fee.   These must take the format {domain}/{scope}/{code}, for example &#39;Fee/Account/Id&#39;. | [optional] |

### Return type

[**PagedResourceListOfFee**](PagedResourceListOfFee.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Fees. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listFundCalendar

> PagedResourceListOfFundCalendarEntry listFundCalendar(scope, code, asAt, page, limit, filter, sortBy, propertyKeys)

[EARLY ACCESS] ListFundCalendar: List Fund Calendar.

List all the Calendar Entries associated with the Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Calendar. Defaults to returning the latest version of each Calendar Entry if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Calendar Entries; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\".
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'ClosedPeriod' domain to decorate onto each item.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfFundCalendarEntry result = apiInstance.listFundCalendar(scope, code, asAt, page, limit, filter, sortBy, propertyKeys).execute(opts);

            PagedResourceListOfFundCalendarEntry result = apiInstance.listFundCalendar(scope, code, asAt, page, limit, filter, sortBy, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listFundCalendar");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Calendar. Defaults to returning the latest version of each Calendar Entry if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Calendar Entries; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;ClosedPeriod&#39; domain to decorate onto each item. | [optional] |

### Return type

[**PagedResourceListOfFundCalendarEntry**](PagedResourceListOfFundCalendarEntry.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Fund Calendar Entries. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listFundCalendarEntries

> PagedResourceListOfFundCalendarEntries listFundCalendarEntries(scope, code, asAt, page, limit, filter, sortBy, propertyKeys)

[EARLY ACCESS] ListFundCalendarEntries: List Fund Calendar Entries.

List all the Calendar Entries associated with the Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Calendar. Defaults to returning the latest version of each Calendar Entry if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Calendar Entries; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\".
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'DiaryEntry' domain to decorate onto each item.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfFundCalendarEntries result = apiInstance.listFundCalendarEntries(scope, code, asAt, page, limit, filter, sortBy, propertyKeys).execute(opts);

            PagedResourceListOfFundCalendarEntries result = apiInstance.listFundCalendarEntries(scope, code, asAt, page, limit, filter, sortBy, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listFundCalendarEntries");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Calendar. Defaults to returning the latest version of each Calendar Entry if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Calendar Entries; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;DiaryEntry&#39; domain to decorate onto each item. | [optional] |

### Return type

[**PagedResourceListOfFundCalendarEntries**](PagedResourceListOfFundCalendarEntries.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Fund Calendar Entries. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listFunds

> PagedResourceListOfFund listFunds(effectiveAt, asAt, page, limit, filter, sortBy, propertyKeys)

[EARLY ACCESS] ListFunds: List Funds.

List all the Funds matching particular criteria.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to list the TimeVariant properties for the Funds. Defaults to the current LUSID   system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Funds. Defaults to returning the latest version of each Fund if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Funds; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results.   For example, to filter on the Fund code, specify \"id.Code eq 'Fund1'\". For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\"
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Fund' domain to decorate onto each Fund.   These must take the format {domain}/{scope}/{code}, for example 'Fund/Manager/Id'.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfFund result = apiInstance.listFunds(effectiveAt, asAt, page, limit, filter, sortBy, propertyKeys).execute(opts);

            PagedResourceListOfFund result = apiInstance.listFunds(effectiveAt, asAt, page, limit, filter, sortBy, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listFunds");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **effectiveAt** | **String**| The effective datetime or cut label at which to list the TimeVariant properties for the Funds. Defaults to the current LUSID   system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Funds. Defaults to returning the latest version of each Fund if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Funds; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results.   For example, to filter on the Fund code, specify \&quot;id.Code eq &#39;Fund1&#39;\&quot;. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot; | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Fund&#39; domain to decorate onto each Fund.   These must take the format {domain}/{scope}/{code}, for example &#39;Fund/Manager/Id&#39;. | [optional] |

### Return type

[**PagedResourceListOfFund**](PagedResourceListOfFund.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Funds. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listNavActivityAdjustments

> ResourceListOfNavActivityAdjustmentResponse listNavActivityAdjustments(scope, code, valuationPointCode, navTypeCode, asAt, page, limit, filter, valuationPointCodeVariant)

[EARLY ACCESS] ListNavActivityAdjustments: List NAV adjustment activities applied to a valuation point

Lists the NAV adjustment activities applied to the specified valuation point for a Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope is the unique identifier for the given Fund.
        String valuationPointCode = "valuationPointCode_example"; // String | Fetch all NAV adjustment activities for this valuation point.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Nav activity adjustments. Defaults to returning the latest version of each adjustment if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Nav activity adjustments; this   value is returned from the previous call. If a pagination token is provided, the filter,   and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        String valuationPointCodeVariant = "valuationPointCodeVariant_example"; // String | The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfNavActivityAdjustmentResponse result = apiInstance.listNavActivityAdjustments(scope, code, valuationPointCode, navTypeCode, asAt, page, limit, filter, valuationPointCodeVariant).execute(opts);

            ResourceListOfNavActivityAdjustmentResponse result = apiInstance.listNavActivityAdjustments(scope, code, valuationPointCode, navTypeCode, asAt, page, limit, filter, valuationPointCodeVariant).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listNavActivityAdjustments");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope is the unique identifier for the given Fund. | |
| **valuationPointCode** | **String**| Fetch all NAV adjustment activities for this valuation point. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Nav activity adjustments. Defaults to returning the latest version of each adjustment if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Nav activity adjustments; this   value is returned from the previous call. If a pagination token is provided, the filter,   and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **valuationPointCodeVariant** | **String**| The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType. | [optional] |

### Return type

[**ResourceListOfNavActivityAdjustmentResponse**](ResourceListOfNavActivityAdjustmentResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested NAV activity adjustments for the specific valuation point and Nav type for the Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listPartnerAllocationTables

> PagedResourceListOfPartnerAllocationTableSummary listPartnerAllocationTables(scope, code, asAt, page, limit)

[EARLY ACCESS] ListPartnerAllocationTables: [EXPERIMENTAL] ListPartnerAllocationTables: List the partner allocation tables of the Fund.

List the partner allocation tables of the Fund a page at a time, by period start, then period end, then code. Each  table is listed without its rows, with how many it has. Get a table to read its rows.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the tables. Defaults to return the latest version of each if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing the tables; this value is returned from the previous call.   If a pagination token is provided, the asAt field must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified, which is also the most a page holds.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfPartnerAllocationTableSummary result = apiInstance.listPartnerAllocationTables(scope, code, asAt, page, limit).execute(opts);

            PagedResourceListOfPartnerAllocationTableSummary result = apiInstance.listPartnerAllocationTables(scope, code, asAt, page, limit).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listPartnerAllocationTables");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the tables. Defaults to return the latest version of each if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing the tables; this value is returned from the previous call.   If a pagination token is provided, the asAt field must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified, which is also the most a page holds. | [optional] |

### Return type

[**PagedResourceListOfPartnerAllocationTableSummary**](PagedResourceListOfPartnerAllocationTableSummary.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The partner allocation tables of the Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listPartnerCapitalAccounts

> ResourceListWithWarningsOfPartnerCapitalAccount listPartnerCapitalAccounts(scope, code, periodStart, periodEnd, navTypeCode, asAt, page, limit)

[EARLY ACCESS] ListPartnerCapitalAccounts: [EARLY ACCESS] ListPartnerCapitalAccounts: List the capital account statements of a fund&#39;s partners.

The capital account statement of every open partner on the fund&#39;s register over a period, paged in  register order.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OffsetDateTime periodStart = OffsetDateTime.now(); // OffsetDateTime | The effective datetime the statement period opens at. Defaults to the start of the quarter containing the period end.
        OffsetDateTime periodEnd = OffsetDateTime.now(); // OffsetDateTime | The effective datetime the statement period closes at. Defaults to the current LUSID system datetime.
        String navTypeCode = "navTypeCode_example"; // String | The NAV type to read the register and ledger under. Defaults to the fund's primary NAV type.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the fund. Defaults to returning the latest version if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing statements from a previous call. This value is returned from the previous call.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListWithWarningsOfPartnerCapitalAccount result = apiInstance.listPartnerCapitalAccounts(scope, code, periodStart, periodEnd, navTypeCode, asAt, page, limit).execute(opts);

            ResourceListWithWarningsOfPartnerCapitalAccount result = apiInstance.listPartnerCapitalAccounts(scope, code, periodStart, periodEnd, navTypeCode, asAt, page, limit).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listPartnerCapitalAccounts");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **periodStart** | **OffsetDateTime**| The effective datetime the statement period opens at. Defaults to the start of the quarter containing the period end. | [optional] |
| **periodEnd** | **OffsetDateTime**| The effective datetime the statement period closes at. Defaults to the current LUSID system datetime. | [optional] |
| **navTypeCode** | **String**| The NAV type to read the register and ledger under. Defaults to the fund&#39;s primary NAV type. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the fund. Defaults to returning the latest version if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing statements from a previous call. This value is returned from the previous call. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |

### Return type

[**ResourceListWithWarningsOfPartnerCapitalAccount**](ResourceListWithWarningsOfPartnerCapitalAccount.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The capital account statements of the fund&#39;s partners over the period. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listPartnerStatements

> ResourceListOfPartnerStatement listPartnerStatements(scope, code, investorRecordId)

[EARLY ACCESS] ListPartnerStatements: [EXPERIMENTAL] ListPartnerStatements: List the statements produced for a partner.

List every statement produced for the partner on this Fund, most recent first.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String investorRecordId = "investorRecordId_example"; // String | The investor record the statements are for.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfPartnerStatement result = apiInstance.listPartnerStatements(scope, code, investorRecordId).execute(opts);

            ResourceListOfPartnerStatement result = apiInstance.listPartnerStatements(scope, code, investorRecordId).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listPartnerStatements");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **investorRecordId** | **String**| The investor record the statements are for. | |

### Return type

[**ResourceListOfPartnerStatement**](ResourceListOfPartnerStatement.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The statements produced for the partner. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listTaxChanges

> PagedResourceListOfTaxChange listTaxChanges(scope, code, fromAsAt, toAsAt, effectiveAt, taxPeriod, level, cause, itemId, limit, page)

[EARLY ACCESS] ListTaxChanges: [EARLY ACCESS] ListTaxChanges: List what changed in the tax records of a Fund between two asAt times.

Compares the tax records of one tax period as they stood at fromAsAt with how they stand at toAsAt, and returns one row for each item that differs: a return line, a provision, a pool record, a holding, a disposal match or a classification. Each row carries the item&#39;s figures at both asAt times, the tax period and whether its return was Final at toAsAt, and the changes written between the two asAt times that explain it. Where no cause can be attributed the causes are empty, and where several changes explain a row all of them are returned. Pass level and itemId to compare one item. An acknowledgement of a Final return&#39;s late changes that was recorded after fromAsAt and no later than toAsAt is a row as well, at the level Acknowledgement, with who acknowledged, when and why as its cause. A Fund outside the UK chargeable gains regime has no rows. The two asAt times may be at most 31 days apart, and a read that finds more than 2,000 changed items is refused: narrow it with level, cause or itemId. A read is also refused where the provisions of more than 12 valuation points may have changed between the two asAt times and are not approved, since each of those is computed again from the Fund&#39;s records: bring the two asAt times closer together, or pass a level other than Provision. An instrument event is read only where the Fund holds or has traded its instrument. An event on an instrument held only through holdings adjustments and no longer held at the period end is not read, nor is an event a corporate action source inherits from another source: neither is named as a cause, and a provision changed only by one is not listed. The rows of a list are kept for up to 10 minutes for the user who read them, so that its later pages do not read the Fund again: a change to what that user is entitled to read is applied to a list already started only after that time.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OffsetDateTime fromAsAt = OffsetDateTime.now(); // OffsetDateTime | The earlier asAt datetime: the version of the tax records to compare from.
        OffsetDateTime toAsAt = OffsetDateTime.now(); // OffsetDateTime | The later asAt datetime: the version of the tax records to compare to. Defaults to the latest version if not specified.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the tax period. Defaults to the current LUSID system datetime if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional tax period label, a calendar year as four digits, that overrides the period selected by effectiveAt.
        String level = "level_example"; // String | Return only the rows at this level. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement.
        String cause = "cause_example"; // String | Return only the rows with a cause of this type. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement, or Unattributed for the rows with no cause.
        String itemId = "itemId_example"; // String | Return only the row of the item with this id, as given by a row's itemId.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified. At most 500.
        String page = "page_example"; // String | The pagination token to use to continue listing changes; this value is returned from the previous call. If a pagination token is provided, the fromAsAt, toAsAt, effectiveAt, taxPeriod, level, cause and itemId fields must not have changed since the original request.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfTaxChange result = apiInstance.listTaxChanges(scope, code, fromAsAt, toAsAt, effectiveAt, taxPeriod, level, cause, itemId, limit, page).execute(opts);

            PagedResourceListOfTaxChange result = apiInstance.listTaxChanges(scope, code, fromAsAt, toAsAt, effectiveAt, taxPeriod, level, cause, itemId, limit, page).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listTaxChanges");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **fromAsAt** | **OffsetDateTime**| The earlier asAt datetime: the version of the tax records to compare from. | |
| **toAsAt** | **OffsetDateTime**| The later asAt datetime: the version of the tax records to compare to. Defaults to the latest version if not specified. | [optional] |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the tax period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **taxPeriod** | **String**| An optional tax period label, a calendar year as four digits, that overrides the period selected by effectiveAt. | [optional] |
| **level** | **String**| Return only the rows at this level. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement. | [optional] |
| **cause** | **String**| Return only the rows with a cause of this type. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement, or Unattributed for the rows with no cause. | [optional] |
| **itemId** | **String**| Return only the row of the item with this id, as given by a row&#39;s itemId. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. At most 500. | [optional] |
| **page** | **String**| The pagination token to use to continue listing changes; this value is returned from the previous call. If a pagination token is provided, the fromAsAt, toAsAt, effectiveAt, taxPeriod, level, cause and itemId fields must not have changed since the original request. | [optional] |

### Return type

[**PagedResourceListOfTaxChange**](PagedResourceListOfTaxChange.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The changes to the tax records of the requested Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listTaxClients

> ResourceListOfTaxClient listTaxClients(effectiveAt, asAt)

[EARLY ACCESS] ListTaxClients: [EARLY ACCESS] ListTaxClients: List the clients of the tax area.

Lists the clients the caller can choose between on the tax pages. A client is a company: a Fund that holds  member Funds in a fund structure and is inside the UK chargeable gains regime. Each is identified by the scope  and code of its own Fund, which is the client ListTaxExceptionsAcrossFunds reports on a row, and carries the  member Funds it holds. Only companies and member Funds the caller is entitled to read are returned, ordered by  scope and code. The list is empty when there is none.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to read the Funds and the fund structures. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Funds and the fund structures. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfTaxClient result = apiInstance.listTaxClients(effectiveAt, asAt).execute(opts);

            ResourceListOfTaxClient result = apiInstance.listTaxClients(effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listTaxClients");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **effectiveAt** | **String**| The effective datetime or cut label at which to read the Funds and the fund structures. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Funds and the fund structures. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**ResourceListOfTaxClient**](ResourceListOfTaxClient.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The clients of the tax area the caller can see. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listTaxCostRecords

> PagedResourceListOfTaxCostRecord listTaxCostRecords(scope, code, effectiveAt, asAt, page, limit, filter, sortBy)

[EXPERIMENTAL] ListTaxCostRecords: [EXPERIMENTAL] ListTaxCostRecords: List Tax Cost Records for a specified Fund.

List all the Tax Cost Records matching a particular criteria.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to list the Tax Cost Records. Defaults to the current LUSID   system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Tax Cost Records. Defaults to returning the latest version of each record if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Tax Cost Records; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results.   For example, to filter on the portfolio code, specify \"portfolioCode eq 'MyPortfolio'\". For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names to sort by, each suffixed by \" ASC\" or \" DESC\"
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfTaxCostRecord result = apiInstance.listTaxCostRecords(scope, code, effectiveAt, asAt, page, limit, filter, sortBy).execute(opts);

            PagedResourceListOfTaxCostRecord result = apiInstance.listTaxCostRecords(scope, code, effectiveAt, asAt, page, limit, filter, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listTaxCostRecords");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to list the Tax Cost Records. Defaults to the current LUSID   system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Tax Cost Records. Defaults to returning the latest version of each record if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Tax Cost Records; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results.   For example, to filter on the portfolio code, specify \&quot;portfolioCode eq &#39;MyPortfolio&#39;\&quot;. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot; | [optional] |

### Return type

[**PagedResourceListOfTaxCostRecord**](PagedResourceListOfTaxCostRecord.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Tax Cost Records. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listTaxExceptions

> ResourceListOfTaxExceptionItem listTaxExceptions(scope, code, effectiveAt, asAt)

[EARLY ACCESS] ListTaxExceptions: [EARLY ACCESS] ListTaxExceptions: List the open tax exceptions of a Fund.

Lists the conditions blocking, or casting doubt on, the Fund&#39;s tax computation at the given effective and asAt  datetimes, ordered by tax at stake descending with unknown amounts last. A Fund outside the UK chargeable gains  regime has no exceptions.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to read the Fund. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfTaxExceptionItem result = apiInstance.listTaxExceptions(scope, code, effectiveAt, asAt).execute(opts);

            ResourceListOfTaxExceptionItem result = apiInstance.listTaxExceptions(scope, code, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listTaxExceptions");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to read the Fund. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**ResourceListOfTaxExceptionItem**](ResourceListOfTaxExceptionItem.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The open tax exceptions of the requested Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listTaxExceptionsAcrossFunds

> ResourceListOfFundTaxExceptionItem listTaxExceptionsAcrossFunds(effectiveAt, asAt, rootCause, clientScope, clientCode)

[EARLY ACCESS] ListTaxExceptionsAcrossFunds: [EARLY ACCESS] ListTaxExceptionsAcrossFunds: List the open tax exceptions across every Fund.

Lists the conditions blocking, or casting doubt on, the tax computation of every Fund the caller can see, each  row carrying the Fund and, where known, the client that owns it, identified as ListTaxClients identifies it.  Rows are ordered by tax at stake descending with unknown amounts last. Funds outside the UK chargeable gains  regime contribute no rows. Restricting the exceptions to a client keeps those of the company itself and of the  member Funds that carry it as their client.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to read the Funds. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Funds. Defaults to returning the latest version if not specified.
        String rootCause = "rootCause_example"; // String | Optionally, the root cause code to restrict the exceptions to, for example \"PoolOutOfSync\". Defaults to all root causes.
        String clientScope = "clientScope_example"; // String | Optionally, the scope of the client to restrict the exceptions to, as ListTaxClients identifies it. Supply it together with the clientCode. Defaults to all clients.
        String clientCode = "clientCode_example"; // String | Optionally, the code of the client to restrict the exceptions to, as ListTaxClients identifies it. Supply it together with the clientScope. Defaults to all clients.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfFundTaxExceptionItem result = apiInstance.listTaxExceptionsAcrossFunds(effectiveAt, asAt, rootCause, clientScope, clientCode).execute(opts);

            ResourceListOfFundTaxExceptionItem result = apiInstance.listTaxExceptionsAcrossFunds(effectiveAt, asAt, rootCause, clientScope, clientCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listTaxExceptionsAcrossFunds");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **effectiveAt** | **String**| The effective datetime or cut label at which to read the Funds. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Funds. Defaults to returning the latest version if not specified. | [optional] |
| **rootCause** | **String**| Optionally, the root cause code to restrict the exceptions to, for example \&quot;PoolOutOfSync\&quot;. Defaults to all root causes. | [optional] |
| **clientScope** | **String**| Optionally, the scope of the client to restrict the exceptions to, as ListTaxClients identifies it. Supply it together with the clientCode. Defaults to all clients. | [optional] |
| **clientCode** | **String**| Optionally, the code of the client to restrict the exceptions to, as ListTaxClients identifies it. Supply it together with the clientScope. Defaults to all clients. | [optional] |

### Return type

[**ResourceListOfFundTaxExceptionItem**](ResourceListOfFundTaxExceptionItem.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The open tax exceptions across the Funds the caller can see. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listTaxLateChanges

> PagedResourceListOfTaxChange listTaxLateChanges(scope, code, effectiveAt, asAt, taxPeriod, level, cause, itemId, limit, page)

[EARLY ACCESS] ListTaxLateChanges: [EARLY ACCESS] ListTaxLateChanges: List the items of a tax period that changed after its tax return went Final.

Compares the tax records of one tax period as they stood when its return went Final with how they stand at asAt, and returns one row for each item that differs: a return line, a provision, a pool record, a holding, a disposal match or a classification. These are the items the impact of GetTaxLateChangeImpact counts, with each item&#39;s figures before and after and the changes that explain it. Each acknowledgement recorded with AcknowledgeTaxLateChanges by asAt is a row as well, at the level Acknowledgement, with who acknowledged, when and why as its cause; these rows are not among the items the impact counts. A return that is not Final has no rows. Where the provisions of more than 12 valuation points would have to be computed again they are left out of the comparison. A read that finds more than 2,000 items after the filters are applied is refused: narrow it with level, cause or itemId.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the tax period. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the tax records as they stand. Defaults to the latest version if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional tax period label, a calendar year as four digits, that overrides the period selected by effectiveAt.
        String level = "level_example"; // String | Return only the rows at this level. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement.
        String cause = "cause_example"; // String | Return only the rows with a cause of this type. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement, or Unattributed for the rows with no cause.
        String itemId = "itemId_example"; // String | Return only the row of the item with this id, as given by a row's itemId.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified. At most 500.
        String page = "page_example"; // String | The pagination token to use to continue listing late changes; this value is returned from the previous call. If a pagination token is provided, the effectiveAt, asAt, taxPeriod, level, cause and itemId fields must not have changed since the original request.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfTaxChange result = apiInstance.listTaxLateChanges(scope, code, effectiveAt, asAt, taxPeriod, level, cause, itemId, limit, page).execute(opts);

            PagedResourceListOfTaxChange result = apiInstance.listTaxLateChanges(scope, code, effectiveAt, asAt, taxPeriod, level, cause, itemId, limit, page).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listTaxLateChanges");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the tax period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the tax records as they stand. Defaults to the latest version if not specified. | [optional] |
| **taxPeriod** | **String**| An optional tax period label, a calendar year as four digits, that overrides the period selected by effectiveAt. | [optional] |
| **level** | **String**| Return only the rows at this level. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement. | [optional] |
| **cause** | **String**| Return only the rows with a cause of this type. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement, or Unattributed for the rows with no cause. | [optional] |
| **itemId** | **String**| Return only the row of the item with this id, as given by a row&#39;s itemId. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. At most 500. | [optional] |
| **page** | **String**| The pagination token to use to continue listing late changes; this value is returned from the previous call. If a pagination token is provided, the effectiveAt, asAt, taxPeriod, level, cause and itemId fields must not have changed since the original request. | [optional] |

### Return type

[**PagedResourceListOfTaxChange**](PagedResourceListOfTaxChange.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The items of the tax period that changed after its tax return went Final. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listTaxProvisions

> ResourceListOfTaxProvision listTaxProvisions(scope, code, fromEffectiveAt, toEffectiveAt, asAt, navTypeCode)

[EARLY ACCESS] ListTaxProvisions: [EARLY ACCESS] ListTaxProvisions: List the deferred-tax provisions of a Fund.

Returns the deferred-tax provision of every Valuation Point whose effective date lies in the window, oldest first.  Unapproved Valuation Points are estimated live, so the window may cover at most 100 Valuation Points. Until tax  elections can be configured on the Fund every provision is struck under the default elections: a 20% rate,  indexation allowance applied and losses carried forward.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        OffsetDateTime fromEffectiveAt = OffsetDateTime.now(); // OffsetDateTime | The lower bound effective datetime (inclusive) of the Valuation Points to include. Defaults to the start of the Fund if not specified.
        OffsetDateTime toEffectiveAt = OffsetDateTime.now(); // OffsetDateTime | The upper bound effective datetime (inclusive) of the Valuation Points to include. Defaults to the latest Valuation Point if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the provisions. Defaults to returning the latest version if not specified.
        String navTypeCode = "navTypeCode_example"; // String | When provided, the provisions of the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfTaxProvision result = apiInstance.listTaxProvisions(scope, code, fromEffectiveAt, toEffectiveAt, asAt, navTypeCode).execute(opts);

            ResourceListOfTaxProvision result = apiInstance.listTaxProvisions(scope, code, fromEffectiveAt, toEffectiveAt, asAt, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listTaxProvisions");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **fromEffectiveAt** | **OffsetDateTime**| The lower bound effective datetime (inclusive) of the Valuation Points to include. Defaults to the start of the Fund if not specified. | [optional] |
| **toEffectiveAt** | **OffsetDateTime**| The upper bound effective datetime (inclusive) of the Valuation Points to include. Defaults to the latest Valuation Point if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the provisions. Defaults to returning the latest version if not specified. | [optional] |
| **navTypeCode** | **String**| When provided, the provisions of the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**ResourceListOfTaxProvision**](ResourceListOfTaxProvision.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The deferred-tax provisions of the Fund&#39;s Valuation Points in the window |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listTaxTakeOnRecords

> ResourceListOfTaxTakeOnLoadedRecord listTaxTakeOnRecords(scope, code, effectiveAt, asAt)

[EARLY ACCESS] ListTaxTakeOnRecords: [EARLY ACCESS] ListTaxTakeOnRecords: List the chargeable gains take-on of a Fund or company as it was loaded.

Returns the tax lots, and the additions to 1982 holdings, of the latest take-on loaded for each instrument on or before the take-on date, as they were loaded. These are the expected side of the take-on reconciliation.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label of the take-on date. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the records. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfTaxTakeOnLoadedRecord result = apiInstance.listTaxTakeOnRecords(scope, code, effectiveAt, asAt).execute(opts);

            ResourceListOfTaxTakeOnLoadedRecord result = apiInstance.listTaxTakeOnRecords(scope, code, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listTaxTakeOnRecords");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label of the take-on date. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the records. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**ResourceListOfTaxTakeOnLoadedRecord**](ResourceListOfTaxTakeOnLoadedRecord.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The take-on records as loaded. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listValuationPointComplexMarketData

> ValuationPointResourceListOfAccountedComplexMarketData listValuationPointComplexMarketData(scope, code, valuationPointDataQueryParameters, asAt, limit, page, navTypeCode, timeZone)

[EARLY ACCESS] ListValuationPointComplexMarketData: List the Complex Market Data for the given Fund and Valuation Point.

Lists the complex market data that the valuation of the specified Valuation Point consumed for a Fund,  including any items added via a Complex Close (Post-Close Activity).     Complex market data that is available but that the valuation did not consume is not listed, so a Fund whose holdings are all priced from quotes returns no rows.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ValuationPointDataQueryParameters valuationPointDataQueryParameters = new ValuationPointDataQueryParameters(); // ValuationPointDataQueryParameters | The arguments to use for querying the complex market data.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve complex market data. Defaults to returning the latest version   of each item if not specified.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing complex market data from a previous call to ListValuationPointComplexMarketData.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        String timeZone = "timeZone_example"; // String | The IANA time zone identifier (e.g. \"Asia/Hong_Kong\") the valuation runs in.   Defaults to UTC. The time zones of the portfolios of the Fund are not used.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfAccountedComplexMarketData result = apiInstance.listValuationPointComplexMarketData(scope, code, valuationPointDataQueryParameters, asAt, limit, page, navTypeCode, timeZone).execute(opts);

            ValuationPointResourceListOfAccountedComplexMarketData result = apiInstance.listValuationPointComplexMarketData(scope, code, valuationPointDataQueryParameters, asAt, limit, page, navTypeCode, timeZone).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listValuationPointComplexMarketData");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointDataQueryParameters** | [**ValuationPointDataQueryParameters**](ValuationPointDataQueryParameters.md)| The arguments to use for querying the complex market data. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve complex market data. Defaults to returning the latest version   of each item if not specified. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing complex market data from a previous call to ListValuationPointComplexMarketData. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **timeZone** | **String**| The IANA time zone identifier (e.g. \&quot;Asia/Hong_Kong\&quot;) the valuation runs in.   Defaults to UTC. The time zones of the portfolios of the Fund are not used. | [optional] |

### Return type

[**ValuationPointResourceListOfAccountedComplexMarketData**](ValuationPointResourceListOfAccountedComplexMarketData.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested complex market data for the specified Valuation Point for a Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listValuationPointInstrumentEvents

> PagedResourceListOfValuationPointInstrumentEvent listValuationPointInstrumentEvents(scope, code, valuationPointCode, navTypeCode, asAt, page, limit, filter, sortBy, valuationPointCodeVariant)

[EARLY ACCESS] ListValuationPointInstrumentEvents: List the instrument events of a valuation point

Lists the stored instrument events that a Valuation Point of a Fund uses, one for each stored event, and says  whether each was in the Valuation Point when it was struck or was added by a NAV activity adjustment.  An added event carries the asAt and source of its adjustment, so that it can be sent to the NAV activity  adjustment upsert or delete. Events that are generated from an instrument are not listed.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope is the unique identifier for the given Fund.
        String valuationPointCode = "valuationPointCode_example"; // String | The code of the Valuation Point to list the instrument events of.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the instrument events. Defaults to the latest datetime if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing instrument events; this   value is returned from the previous call. If a pagination token is provided, the valuationPointCode,   navTypeCode, valuationPointCodeVariant, filter, sortBy and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names to sort by, each suffixed by \" ASC\" or \" DESC\".
        String valuationPointCodeVariant = "valuationPointCodeVariant_example"; // String | The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfValuationPointInstrumentEvent result = apiInstance.listValuationPointInstrumentEvents(scope, code, valuationPointCode, navTypeCode, asAt, page, limit, filter, sortBy, valuationPointCodeVariant).execute(opts);

            PagedResourceListOfValuationPointInstrumentEvent result = apiInstance.listValuationPointInstrumentEvents(scope, code, valuationPointCode, navTypeCode, asAt, page, limit, filter, sortBy, valuationPointCodeVariant).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listValuationPointInstrumentEvents");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope is the unique identifier for the given Fund. | |
| **valuationPointCode** | **String**| The code of the Valuation Point to list the instrument events of. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the instrument events. Defaults to the latest datetime if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing instrument events; this   value is returned from the previous call. If a pagination token is provided, the valuationPointCode,   navTypeCode, valuationPointCodeVariant, filter, sortBy and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] |
| **valuationPointCodeVariant** | **String**| The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType. | [optional] |

### Return type

[**PagedResourceListOfValuationPointInstrumentEvent**](PagedResourceListOfValuationPointInstrumentEvent.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The stored instrument events used by the specified valuation point for the Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listValuationPointInstruments

> PagedResourceListOfValuationPointInstrument listValuationPointInstruments(scope, code, valuationPointCode, navTypeCode, asAt, page, limit, filter, sortBy, instrumentPropertyKeys, valuationPointCodeVariant)

[EARLY ACCESS] ListValuationPointInstruments: List Instruments inside a valuation point

Lists the Instruments linked to Transactions within a Valuation Point for a Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope is the unique identifier for the given Fund.
        String valuationPointCode = "valuationPointCode_example"; // String | Fetch all instruments for this valuation point.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the instruments. Defaults to returning the latest version of each instrument if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing instruments; this   value is returned from the previous call. If a pagination token is provided, the filter,   and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\".
        List<String> instrumentPropertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Instrument' domain to decorate onto   instruments, or from any domain that supports relationships to decorate onto related entities.   These must have the format {domain}/{scope}/{code}, for example 'Instrument/system/Name'.
        String valuationPointCodeVariant = "valuationPointCodeVariant_example"; // String | The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfValuationPointInstrument result = apiInstance.listValuationPointInstruments(scope, code, valuationPointCode, navTypeCode, asAt, page, limit, filter, sortBy, instrumentPropertyKeys, valuationPointCodeVariant).execute(opts);

            PagedResourceListOfValuationPointInstrument result = apiInstance.listValuationPointInstruments(scope, code, valuationPointCode, navTypeCode, asAt, page, limit, filter, sortBy, instrumentPropertyKeys, valuationPointCodeVariant).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listValuationPointInstruments");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope is the unique identifier for the given Fund. | |
| **valuationPointCode** | **String**| Fetch all instruments for this valuation point. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the instruments. Defaults to returning the latest version of each instrument if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing instruments; this   value is returned from the previous call. If a pagination token is provided, the filter,   and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] |
| **instrumentPropertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Instrument&#39; domain to decorate onto   instruments, or from any domain that supports relationships to decorate onto related entities.   These must have the format {domain}/{scope}/{code}, for example &#39;Instrument/system/Name&#39;. | [optional] |
| **valuationPointCodeVariant** | **String**| The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType. | [optional] |

### Return type

[**PagedResourceListOfValuationPointInstrument**](PagedResourceListOfValuationPointInstrument.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The instruments held at the specified valuation point for the Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listValuationPointOverview

> PagedResourceListOfValuationPointOverview listValuationPointOverview(scope, code, effectiveAt, asAt, page, limit, filter, propertyKeys, navTypeCode)

[EARLY ACCESS] ListValuationPointOverview: List Valuation Points Overview for a given Fund.

List the overview of all the Valuation Points that match the given criteria for a given Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to list the TimeVariant properties for the Valuation Points. Defaults to the current LUSID   system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Valuation Points. Defaults to returning the latest version of each Valuation Point if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Valuation Points; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results by.   For example, to filter on the NAV, specify \"NAV gt 300\". For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'DiaryEntry' domain to decorate onto each ValuationPoint.   These must take the format {domain}/{scope}/{code}, for example 'DiaryEntry/ValuationPoint/Id'.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfValuationPointOverview result = apiInstance.listValuationPointOverview(scope, code, effectiveAt, asAt, page, limit, filter, propertyKeys, navTypeCode).execute(opts);

            PagedResourceListOfValuationPointOverview result = apiInstance.listValuationPointOverview(scope, code, effectiveAt, asAt, page, limit, filter, propertyKeys, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#listValuationPointOverview");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to list the TimeVariant properties for the Valuation Points. Defaults to the current LUSID   system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Valuation Points. Defaults to returning the latest version of each Valuation Point if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Valuation Points; this   value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt   and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results by.   For example, to filter on the NAV, specify \&quot;NAV gt 300\&quot;. For more information about filtering   results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;DiaryEntry&#39; domain to decorate onto each ValuationPoint.   These must take the format {domain}/{scope}/{code}, for example &#39;DiaryEntry/ValuationPoint/Id&#39;. | [optional] |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**PagedResourceListOfValuationPointOverview**](PagedResourceListOfValuationPointOverview.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The overviews of the requested Valuation Points. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## patchFee

> Fee patchFee(scope, code, feeCode, operation)

[EARLY ACCESS] PatchFee: Patch Fee.

Create or update certain fields for a particular Fee.  The behaviour is defined by the JSON Patch specification.    Currently supported fields are: EndDate, ShareClasses.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String feeCode = "feeCode_example"; // String | The code of the Fee.
        List<Operation> operation = Arrays.asList(); // List<Operation> | The json patch document. For more information see: https://datatracker.ietf.org/doc/html/rfc6902.
        try {
            // uncomment the below to set overrides at the request level
            // Fee result = apiInstance.patchFee(scope, code, feeCode, operation).execute(opts);

            Fee result = apiInstance.patchFee(scope, code, feeCode, operation).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#patchFee");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **feeCode** | **String**| The code of the Fee. | |
| **operation** | [**List&lt;Operation&gt;**](Operation.md)| The json patch document. For more information see: https://datatracker.ietf.org/doc/html/rfc6902. | |

### Return type

[**Fee**](Fee.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The newly patched Fee. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## patchFund

> Fund patchFund(scope, code, operation, effectiveAt)

[EARLY ACCESS] PatchFund: Patch a Fund.

Update fields on a Fund.  The behaviour is defined by the JSON Patch specification.    Currently supported fields are: ShortCode, DisplayName, Description, BaseCurrency, PortfolioIds, FundConfigurationId, ShareClassInstruments, Type, TaxTransparency, InceptionDate, DecimalPlaces, ShareClassClosureTolerance, PrimaryNavType, AdditionalNavTypes, ShareClasses, PricingMethodology, ReportingPrices, DealingEstimates, WhtParameters, ValuationTemplateId, PartnershipAccountingPortfolioId, TimeZoneConventions.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        List<Operation> operation = Arrays.asList(); // List<Operation> | The json patch document. For more information see: https://datatracker.ietf.org/doc/html/rfc6902.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label from which the patch applies. If not specified, the patch applies for all time.   Only displayName, description, pricingMethodology, reportingPrices and dealingEstimates, or a field inside the first   and last, can be patched with an effectiveAt, and the Fund is returned as at that datetime.   A value patched with an effectiveAt stays in force from that datetime. A later patch of the same field without an effectiveAt   changes it only before that datetime; to change it from that datetime, patch it again with the same effectiveAt.   A field patched with an effectiveAt merges over the block in force at that datetime and does not carry into a version of   the block that starts later: a whole pricingMethodology or dealingEstimates set from a later datetime keeps its own values.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.patchFund(scope, code, operation, effectiveAt).execute(opts);

            Fund result = apiInstance.patchFund(scope, code, operation, effectiveAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#patchFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **operation** | [**List&lt;Operation&gt;**](Operation.md)| The json patch document. For more information see: https://datatracker.ietf.org/doc/html/rfc6902. | |
| **effectiveAt** | **String**| The effective datetime or cut label from which the patch applies. If not specified, the patch applies for all time.   Only displayName, description, pricingMethodology, reportingPrices and dealingEstimates, or a field inside the first   and last, can be patched with an effectiveAt, and the Fund is returned as at that datetime.   A value patched with an effectiveAt stays in force from that datetime. A later patch of the same field without an effectiveAt   changes it only before that datetime; to change it from that datetime, patch it again with the same effectiveAt.   A field patched with an effectiveAt merges over the block in force at that datetime and does not carry into a version of   the block that starts later: a whole pricingMethodology or dealingEstimates set from a later datetime keeps its own values. | [optional] |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## patchNavType

> Fund patchNavType(scope, code, navTypeCode, operation, effectiveAt)

[EXPERIMENTAL] PatchNavType: Patch a NAV type of a Fund.

Update fields on one NAV type of a Fund, primary or additional, named by its code. Each path names one field of the NAV type, for example /transactionExclusionFilter; a list or an object inside the NAV type is replaced whole. The change is validated, and applied to the NAV type&#39;s derived portfolios, as replacing the whole NAV type with PatchFund is. The other NAV types of the Fund are not changed. The code and leaderNavTypeCode cannot be changed, an inactive NAV type cannot be patched, and NAV types cannot be added or removed here. A NAV type that has a Final valuation point can still be patched, as it can with PatchFund, and the patch does not change its existing valuation points. The taxLotSelectionCostBasis, accountingMethod and amortisationMethod are the exception: once the NAV type has a Final valuation point, each is changed only with an effectiveAt, in a patch of those fields alone. The effectiveAt can be inside a Final period: a Final valuation point keeps its figures and the difference is trued up in the next open valuation point.  The behaviour is defined by the JSON Patch specification.    Currently supported fields are: DisplayName, Description, ChartOfAccountsId, PostingModuleCodes, CleardownModuleCodes, SettlementConfiguration, ValuationRecipeId, HoldingRecipeId, AccountingMethod, SubHoldingKeys, AmortisationMethod, TransactionTypeScope, CashGainLossCalculationDate, AmortisationRuleSetId, TransactionTemplateScope, TransactionExclusionFilter, PricingBasis, SwingPricing, NotionalDealingCostTableId, ValuationTemplateId, ChargeableGainsRegime, LossDeferralRegime, CashCostReliefMethod, AmortisationHorizon, ShareClassClosureResidualAccount, TaxLotSelectionCostBasis.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String navTypeCode = "navTypeCode_example"; // String | The code of the NAV type to patch.
        List<Operation> operation = Arrays.asList(); // List<Operation> | The json patch document, with paths relative to the NAV type. For more information see: https://datatracker.ietf.org/doc/html/rfc6902.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label from which a change to the taxLotSelectionCostBasis, accountingMethod or amortisationMethod applies. Without it such a change applies to the whole history of the NAV type, which is allowed only until the NAV type's first Final valuation point. After that it is required, and those must be the only fields in the patch. Disposals before it keep the lots they relieved and amortisation booked to it is kept. It can be on or before a Final valuation point: that valuation point keeps its figures, and the difference the change makes to its period is trued up in the next open valuation point. No other field of a NAV type can be patched with an effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.patchNavType(scope, code, navTypeCode, operation, effectiveAt).execute(opts);

            Fund result = apiInstance.patchNavType(scope, code, navTypeCode, operation, effectiveAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#patchNavType");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **navTypeCode** | **String**| The code of the NAV type to patch. | |
| **operation** | [**List&lt;Operation&gt;**](Operation.md)| The json patch document, with paths relative to the NAV type. For more information see: https://datatracker.ietf.org/doc/html/rfc6902. | |
| **effectiveAt** | **String**| The effective datetime or cut label from which a change to the taxLotSelectionCostBasis, accountingMethod or amortisationMethod applies. Without it such a change applies to the whole history of the NAV type, which is allowed only until the NAV type&#39;s first Final valuation point. After that it is required, and those must be the only fields in the patch. Disposals before it keep the lots they relieved and amortisation booked to it is kept. It can be on or before a Final valuation point: that valuation point keeps its figures, and the difference the change makes to its period is trued up in the next open valuation point. No other field of a NAV type can be patched with an effectiveAt. | [optional] |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Fund. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## producePartnerStatement

> PartnerStatement producePartnerStatement(scope, code, investorRecordId, partnerStatementRequest, asAt)

[EARLY ACCESS] ProducePartnerStatement: [EXPERIMENTAL] ProducePartnerStatement: Produce a partner&#39;s capital statement for a period.

Produce the capital account statement of one partner for the period: opening capital, contributions,  distributions, allocated income, carry and fees, and closing capital. The statement is kept so later  statements for the same period can be compared against it.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String investorRecordId = "investorRecordId_example"; // String | The investor record the statement is for.
        PartnerStatementRequest partnerStatementRequest = new PartnerStatementRequest(); // PartnerStatementRequest | The statement period.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund. Defaults to return the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerStatement result = apiInstance.producePartnerStatement(scope, code, investorRecordId, partnerStatementRequest, asAt).execute(opts);

            PartnerStatement result = apiInstance.producePartnerStatement(scope, code, investorRecordId, partnerStatementRequest, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#producePartnerStatement");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **investorRecordId** | **String**| The investor record the statement is for. | |
| **partnerStatementRequest** | [**PartnerStatementRequest**](PartnerStatementRequest.md)| The statement period. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund. Defaults to return the latest version if not specified. | [optional] |

### Return type

[**PartnerStatement**](PartnerStatement.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The partner&#39;s statement for the period. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## queryCashStatement

> ValuationPointResourceListOfFundCashStatementRow queryCashStatement(scope, code, queryFundCashStatementParameters, asAt, filter, limit, page, propertyKeys, navTypeCode)

[DEPRECATED] QueryCashStatement: [DEPRECATED] QueryCashStatement: Query cash statement for a Fund valuation point.

Deprecated: use QueryCashStatementLocalCurrency instead. Returns settled cash movements with  running balance, cost basis, average FX rate, and realised FX PnL for the specified Fund  valuation point period. The cash statement is derived from Journal Entry Lines filtered to  settled cash (HoldType&#x3D;&#39;B&#39;, SourceType&#x3D;LusidTransaction). Use the DisplayMode parameter on the  request body to choose between ShowReversal (full reversal/TrueUp detail) and Consolidated  (collapses reversals into AvgRateCorrection rows).

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        QueryFundCashStatementParameters queryFundCashStatementParameters = new QueryFundCashStatementParameters(); // QueryFundCashStatementParameters | The query parameters specifying the diary entry period and display mode.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the cash statement. Defaults to the latest version if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to get the next page of results.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys to decorate onto the cash statement rows.
        String navTypeCode = "navTypeCode_example"; // String | The code of the NAV type to use. Defaults to the primary NAV type if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfFundCashStatementRow result = apiInstance.queryCashStatement(scope, code, queryFundCashStatementParameters, asAt, filter, limit, page, propertyKeys, navTypeCode).execute(opts);

            ValuationPointResourceListOfFundCashStatementRow result = apiInstance.queryCashStatement(scope, code, queryFundCashStatementParameters, asAt, filter, limit, page, propertyKeys, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#queryCashStatement");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **queryFundCashStatementParameters** | [**QueryFundCashStatementParameters**](QueryFundCashStatementParameters.md)| The query parameters specifying the diary entry period and display mode. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the cash statement. Defaults to the latest version if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to get the next page of results. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys to decorate onto the cash statement rows. | [optional] |
| **navTypeCode** | **String**| The code of the NAV type to use. Defaults to the primary NAV type if not specified. | [optional] |

### Return type

[**ValuationPointResourceListOfFundCashStatementRow**](ValuationPointResourceListOfFundCashStatementRow.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The cash statement for the specified Fund valuation point. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## queryCashStatementLocalCurrency

> ValuationPointResourceListOfFundCashStatementLocalCurrency queryCashStatementLocalCurrency(scope, code, queryFundCashStatementParameters, asAt, filter, limit, page, propertyKeys, navTypeCode)

[EARLY ACCESS] QueryCashStatementLocalCurrency: [EXPERIMENTAL] QueryCashStatementLocalCurrency: Query the local-currency cash statement for a Fund valuation point.

Returns settled cash movements with a running balance in local currency for the specified Fund  valuation point period. The cash statement is derived from Journal Entry Lines filtered to  settled cash (HoldType&#x3D;&#39;B&#39;, SourceType&#x3D;LusidTransaction). Use the DisplayMode parameter on the  request body to choose between ShowReversal (full reversal/TrueUp detail) and Consolidated  (collapses each transaction&#39;s system-generated reversal/TrueUp rows into a single SystemCorrection  row carrying their net cashflow, while user-entered rows are always shown individually). Base  currency columns are out of scope for this variant and are not returned.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        QueryFundCashStatementParameters queryFundCashStatementParameters = new QueryFundCashStatementParameters(); // QueryFundCashStatementParameters | The query parameters specifying the diary entry period and display mode.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the cash statement. Defaults to the latest version if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set.
        Integer limit = 56; // Integer | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to get the next page of results.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys to decorate onto the cash statement rows.
        String navTypeCode = "navTypeCode_example"; // String | The code of the NAV type to use. Defaults to the primary NAV type if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPointResourceListOfFundCashStatementLocalCurrency result = apiInstance.queryCashStatementLocalCurrency(scope, code, queryFundCashStatementParameters, asAt, filter, limit, page, propertyKeys, navTypeCode).execute(opts);

            ValuationPointResourceListOfFundCashStatementLocalCurrency result = apiInstance.queryCashStatementLocalCurrency(scope, code, queryFundCashStatementParameters, asAt, filter, limit, page, propertyKeys, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#queryCashStatementLocalCurrency");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **queryFundCashStatementParameters** | [**QueryFundCashStatementParameters**](QueryFundCashStatementParameters.md)| The query parameters specifying the diary entry period and display mode. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the cash statement. Defaults to the latest version if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to get the next page of results. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys to decorate onto the cash statement rows. | [optional] |
| **navTypeCode** | **String**| The code of the NAV type to use. Defaults to the primary NAV type if not specified. | [optional] |

### Return type

[**ValuationPointResourceListOfFundCashStatementLocalCurrency**](ValuationPointResourceListOfFundCashStatementLocalCurrency.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The local-currency cash statement for the specified Fund valuation point. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## reactivateNavTypes

> ReactivatedNavTypesResponse reactivateNavTypes(scope, code, requestBody)

[EXPERIMENTAL] ReactivateNavTypes: [EXPERIMENTAL] ReactivateNavTypes: Reactivate previously deactivated NAV types on a Fund.

Returns the deactivated NAV types to Active. For followers, the response includes the number of valuation  points the leader finalised while the follower was dormant. Leaders reactivate with no catch-up counts.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        List<String> requestBody = ["NavTypeCode1","NavTypeCode2"]; // List<String> | The codes of the nav types to be reactivated.
        try {
            // uncomment the below to set overrides at the request level
            // ReactivatedNavTypesResponse result = apiInstance.reactivateNavTypes(scope, code, requestBody).execute(opts);

            ReactivatedNavTypesResponse result = apiInstance.reactivateNavTypes(scope, code, requestBody).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#reactivateNavTypes");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **requestBody** | [**List&lt;String&gt;**](String.md)| The codes of the nav types to be reactivated. | |

### Return type

[**ReactivatedNavTypesResponse**](ReactivatedNavTypesResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Fund with the specified NAV types reactivated, and catch-up counts for followers. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## recalculateApportionmentFactors

> NextPeriodApportionment recalculateApportionmentFactors(scope, code, valuationPointCode, navTypeCode)

[EXPERIMENTAL] RecalculateApportionmentFactors: Recalculates the apportionment factors for the period after the Fund&#39;s last Final Valuation Point.

Values the open period after the Valuation Point at the latest asAt and takes each Share Class&#39;s opening NAV  plus the dealing booked since, which gives the factors that withholding tax on a tax transparent Fund&#39;s income  splits by in that period. The factors are stored against the Valuation Point for the NAV Type as a new version;  earlier versions are kept. Each NAV Type has its own factors. The Valuation Point must be the Fund&#39;s last Final  Valuation Point, and the Fund must apportion by prior NAV plus dealing. Recalculating does not change the  Valuation Point itself.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String valuationPointCode = "valuationPointCode_example"; // String | The code of the Fund's last Final Valuation Point.
        String navTypeCode = "navTypeCode_example"; // String | When provided, recalculates the factors of the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // NextPeriodApportionment result = apiInstance.recalculateApportionmentFactors(scope, code, valuationPointCode, navTypeCode).execute(opts);

            NextPeriodApportionment result = apiInstance.recalculateApportionmentFactors(scope, code, valuationPointCode, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#recalculateApportionmentFactors");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **valuationPointCode** | **String**| The code of the Fund&#39;s last Final Valuation Point. | |
| **navTypeCode** | **String**| When provided, recalculates the factors of the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**NextPeriodApportionment**](NextPeriodApportionment.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The factors recalculated against the Valuation Point, as the version just stored |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## reopenTaxTakeOn

> TaxTakeOnStatusResponse reopenTaxTakeOn(scope, code, taxTakeOnReopenRequest)

[EARLY ACCESS] ReopenTaxTakeOn: [EARLY ACCESS] ReopenTaxTakeOn: Reopen a signed-off chargeable gains take-on.

Withdraws the sign-off of the take-on and lifts the lock on the holdings of its portfolios, so that they can be corrected and the take-on reconciled and signed off again. The reopening is recorded on the take-on&#39;s history with the user and the reason given. Portfolios that are locked while no sign-off is in force are released the same way. It is refused when the take-on is not signed off and no portfolio is locked, and, with nothing recorded, unless the caller may update every locked portfolio. The checks in the answer are those read just before the reopening was made, and the asAt of the answer is that of the reopening, so a change made in between is not in them: get the status of the take-on to see the checks as they stand.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        TaxTakeOnReopenRequest taxTakeOnReopenRequest = new TaxTakeOnReopenRequest(); // TaxTakeOnReopenRequest | The reason for reopening the take-on.
        try {
            // uncomment the below to set overrides at the request level
            // TaxTakeOnStatusResponse result = apiInstance.reopenTaxTakeOn(scope, code, taxTakeOnReopenRequest).execute(opts);

            TaxTakeOnStatusResponse result = apiInstance.reopenTaxTakeOn(scope, code, taxTakeOnReopenRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#reopenTaxTakeOn");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **taxTakeOnReopenRequest** | [**TaxTakeOnReopenRequest**](TaxTakeOnReopenRequest.md)| The reason for reopening the take-on. | |

### Return type

[**TaxTakeOnStatusResponse**](TaxTakeOnStatusResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The status of the take-on after the reopening. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## replacePartnerAllocationTable

> PartnerAllocationTable replacePartnerAllocationTable(scope, code, tableCode, partnerAllocationTableContentRequest)

[EARLY ACCESS] ReplacePartnerAllocationTable: [EXPERIMENTAL] ReplacePartnerAllocationTable: Replace the content of a partner allocation table.

Replace the table&#39;s declarations of completeness and its rows. The table keeps its period, takes the next  version and is a Draft again, as whatever a dry run computed from the content it held no longer stands.  Content the table already holds changes nothing and makes no new version. A table that is booked or reversed  is not replaced.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String tableCode = "tableCode_example"; // String | The code of the partner allocation table.
        PartnerAllocationTableContentRequest partnerAllocationTableContentRequest = new PartnerAllocationTableContentRequest(); // PartnerAllocationTableContentRequest | The content to replace the table's content with.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerAllocationTable result = apiInstance.replacePartnerAllocationTable(scope, code, tableCode, partnerAllocationTableContentRequest).execute(opts);

            PartnerAllocationTable result = apiInstance.replacePartnerAllocationTable(scope, code, tableCode, partnerAllocationTableContentRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#replacePartnerAllocationTable");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **tableCode** | **String**| The code of the partner allocation table. | |
| **partnerAllocationTableContentRequest** | [**PartnerAllocationTableContentRequest**](PartnerAllocationTableContentRequest.md)| The content to replace the table&#39;s content with. | |

### Return type

[**PartnerAllocationTable**](PartnerAllocationTable.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The partner allocation table with its content replaced. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## reseedFacilityBalance

> FacilityReseedResult reseedFacilityBalance(scope, code, facilityCode, dryRun)

[EARLY ACCESS] ReseedFacilityBalance: [EARLY ACCESS] ReseedFacilityBalance: Re-seed a Facility&#39;s balance from its booked draws and repayments.

Rebuild the balance a Facility&#39;s limit is judged on from the draws and repayments booked on it: DealFundings  drawn from it and capital calls repaying it, in Booked or Booking status, on allocation maps whose  structureMemberId is the Fund, and FacilityDrawEvents and FacilityRepaymentEvents in the sources of the Fund&#39;s  portfolios. Afterwards the balance is the booked draws and repayments. Running it again writes nothing. A  Facility with nothing booked on it is seeded with 0. Draws and repayments still in Booking status count, and  are named in a FacilityBookingInProgress warning.  A draw or repayment written at the same time makes the re-seed fail as a concurrent modification; retry it.  A draw or repayment naming the Facility on an allocation map whose structureMemberId is not a fund cannot be  attributed, and the re-seed is refused with 409 FacilityFlowsUnattributable naming them; nothing is written,  and draws, repayments, FacilityInterestEvents and FacilityCommitmentFeeEvents on the Facility are refused the  same way until the maps are fixed and the Facility is re-seeded.  With dryRun, nothing is written: the response says what a re-seed would write, or lists the draws and  repayments that cannot be attributed. Requires the Fund&#39;s update entitlement, except for a dry run.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String facilityCode = "facilityCode_example"; // String | The code of the Facility to re-seed.
        Boolean dryRun = true; // Boolean | Report what a re-seed would write, and any draws or repayments that cannot be attributed, without writing anything. Defaults to false.
        try {
            // uncomment the below to set overrides at the request level
            // FacilityReseedResult result = apiInstance.reseedFacilityBalance(scope, code, facilityCode, dryRun).execute(opts);

            FacilityReseedResult result = apiInstance.reseedFacilityBalance(scope, code, facilityCode, dryRun).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#reseedFacilityBalance");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **facilityCode** | **String**| The code of the Facility to re-seed. | |
| **dryRun** | **Boolean**| Report what a re-seed would write, and any draws or repayments that cannot be attributed, without writing anything. Defaults to false. | [optional] |

### Return type

[**FacilityReseedResult**](FacilityReseedResult.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The outcome of the re-seed, or of the dry run. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## resplitPrepaidManagementFees

> ManagementFeeResplitResult resplitPrepaidManagementFees(scope, code, managementFeeResplitRequest, asAt)

[EARLY ACCESS] ResplitPrepaidManagementFees: [EXPERIMENTAL] ResplitPrepaidManagementFees: Re-split the Fund&#39;s prepaid management fee periods.

Derive again, for every prepaid management fee period meeting the window, the split of its offsets between the  fee payable and a receivable from the manager, from the period&#39;s prepayment, its accruals and the payments to  the manager the Fund&#39;s books now hold, without calculating any fee again. A payment booked after a split leaves  it out of date until the period is re-split, which a valuation point over the period does before it is struck.  An unchanged split writes nothing, a re-split into a final period is its post-close activity, and a dry run  writes nothing and says which periods&#39; splits are out of date.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        ManagementFeeResplitRequest managementFeeResplitRequest = new ManagementFeeResplitRequest(); // ManagementFeeResplitRequest | The window to re-split, and whether to write.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund, on a dry run only. Defaults to return the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ManagementFeeResplitResult result = apiInstance.resplitPrepaidManagementFees(scope, code, managementFeeResplitRequest, asAt).execute(opts);

            ManagementFeeResplitResult result = apiInstance.resplitPrepaidManagementFees(scope, code, managementFeeResplitRequest, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#resplitPrepaidManagementFees");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **managementFeeResplitRequest** | [**ManagementFeeResplitRequest**](ManagementFeeResplitRequest.md)| The window to re-split, and whether to write. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund, on a dry run only. Defaults to return the latest version if not specified. | [optional] |

### Return type

[**ManagementFeeResplitResult**](ManagementFeeResplitResult.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The prepaid periods re-split and the fee transactions written. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## revertValuationPointToEstimate

> RevertValuationPointResponse revertValuationPointToEstimate(scope, code, revertValuationPointDataRequest, navTypeCode)

[EARLY ACCESS] RevertValuationPointToEstimate: Reverts a Final Valuation Point to Estimate.

Moves a &#39;Final&#39; status Valuation Point to status &#39;Estimate&#39;.  Returns the reverted Valuation Point alongside every variant that  finalising it had rejected.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        RevertValuationPointDataRequest revertValuationPointDataRequest = new RevertValuationPointDataRequest(); // RevertValuationPointDataRequest | The revertValuationPointRequest which contains the Diary Entry code for the Final Valuation Point to move to Estimate status.
        String navTypeCode = "navTypeCode_example"; // String | When provided, sets the status of the Valuation Point of the specified NAV Type to be Estimate.   Otherwise, the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // RevertValuationPointResponse result = apiInstance.revertValuationPointToEstimate(scope, code, revertValuationPointDataRequest, navTypeCode).execute(opts);

            RevertValuationPointResponse result = apiInstance.revertValuationPointToEstimate(scope, code, revertValuationPointDataRequest, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#revertValuationPointToEstimate");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **revertValuationPointDataRequest** | [**RevertValuationPointDataRequest**](RevertValuationPointDataRequest.md)| The revertValuationPointRequest which contains the Diary Entry code for the Final Valuation Point to move to Estimate status. | |
| **navTypeCode** | **String**| When provided, sets the status of the Valuation Point of the specified NAV Type to be Estimate.   Otherwise, the Primary NAV Type will be used. | [optional] |

### Return type

[**RevertValuationPointResponse**](RevertValuationPointResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The reverted Estimate Valuation Point, with every variant resurrected by the revert |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## runPartnerAllocations

> PartnerAllocationRunResult runPartnerAllocations(scope, code, partnerAllocationRunRequest, asAt)

[EARLY ACCESS] RunPartnerAllocations: [EXPERIMENTAL] RunPartnerAllocations: Allocate a period&#39;s income to the Fund&#39;s partners.

Share the Fund&#39;s income, gains and expenses for the period across the partners on its register, pool by pool,  and book the allocation unless the run is a dry run.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        PartnerAllocationRunRequest partnerAllocationRunRequest = new PartnerAllocationRunRequest(); // PartnerAllocationRunRequest | The period to allocate and how.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the Fund. Defaults to return the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // PartnerAllocationRunResult result = apiInstance.runPartnerAllocations(scope, code, partnerAllocationRunRequest, asAt).execute(opts);

            PartnerAllocationRunResult result = apiInstance.runPartnerAllocations(scope, code, partnerAllocationRunRequest, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#runPartnerAllocations");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **partnerAllocationRunRequest** | [**PartnerAllocationRunRequest**](PartnerAllocationRunRequest.md)| The period to allocate and how. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the Fund. Defaults to return the latest version if not specified. | [optional] |

### Return type

[**PartnerAllocationRunResult**](PartnerAllocationRunResult.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The allocation of the period to the partners. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## sendBackTaxReturn

> TaxReturnResponse sendBackTaxReturn(scope, code, taxReturnTransitionRequest, effectiveAt, taxPeriod)

[EARLY ACCESS] SendBackTaxReturn: [EARLY ACCESS] SendBackTaxReturn: Send the tax return back one workflow step.

Moves the return one step towards Draft, recording the supplied reason. A Final return cannot be sent back.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        TaxReturnTransitionRequest taxReturnTransitionRequest = new TaxReturnTransitionRequest(); // TaxReturnTransitionRequest | The reason for sending the return back.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified.
        String taxPeriod = "taxPeriod_example"; // String | An optional accounting period label that overrides the period selected by effectiveAt.
        try {
            // uncomment the below to set overrides at the request level
            // TaxReturnResponse result = apiInstance.sendBackTaxReturn(scope, code, taxReturnTransitionRequest, effectiveAt, taxPeriod).execute(opts);

            TaxReturnResponse result = apiInstance.sendBackTaxReturn(scope, code, taxReturnTransitionRequest, effectiveAt, taxPeriod).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#sendBackTaxReturn");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **taxReturnTransitionRequest** | [**TaxReturnTransitionRequest**](TaxReturnTransitionRequest.md)| The reason for sending the return back. | |
| **effectiveAt** | **String**| The effective datetime or cut label that selects the accounting period. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **taxPeriod** | **String**| An optional accounting period label that overrides the period selected by effectiveAt. | [optional] |

### Return type

[**TaxReturnResponse**](TaxReturnResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The tax return after the transition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## setExternalDealingEstimatesCompleteness

> SetExternalDealingEstimatesCompletenessResponse setExternalDealingEstimatesCompleteness(scope, code, setExternalDealingEstimatesCompletenessRequest)

[EARLY ACCESS] SetExternalDealingEstimatesCompleteness: [EARLY ACCESS] SetExternalDealingEstimatesCompleteness: Declare a dealing point&#39;s external dealing estimates complete or not

Declares the fund&#39;s external dealing estimates at a dealing point complete, or not, without resending or  changing any estimate. Leave the source system out to declare the whole dealing point, whatever systems  loaded it; name one to declare only that system&#39;s set. A system that loads estimates to the point  afterwards stands on its own set&#39;s completeness again. The dealing point is the exact date and time of the  valuation point that reads the estimates, and can be declared before that valuation point exists.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the fund.
        String code = "code_example"; // String | The code of the fund. Together with the scope this uniquely identifies the fund.
        SetExternalDealingEstimatesCompletenessRequest setExternalDealingEstimatesCompletenessRequest = new SetExternalDealingEstimatesCompletenessRequest(); // SetExternalDealingEstimatesCompletenessRequest | The dealing point, its completeness, and optionally one source system and a reason.
        try {
            // uncomment the below to set overrides at the request level
            // SetExternalDealingEstimatesCompletenessResponse result = apiInstance.setExternalDealingEstimatesCompleteness(scope, code, setExternalDealingEstimatesCompletenessRequest).execute(opts);

            SetExternalDealingEstimatesCompletenessResponse result = apiInstance.setExternalDealingEstimatesCompleteness(scope, code, setExternalDealingEstimatesCompletenessRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#setExternalDealingEstimatesCompleteness");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the fund. | |
| **code** | **String**| The code of the fund. Together with the scope this uniquely identifies the fund. | |
| **setExternalDealingEstimatesCompletenessRequest** | [**SetExternalDealingEstimatesCompletenessRequest**](SetExternalDealingEstimatesCompletenessRequest.md)| The dealing point, its completeness, and optionally one source system and a reason. | |

### Return type

[**SetExternalDealingEstimatesCompletenessResponse**](SetExternalDealingEstimatesCompletenessResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The declaration made and each share class&#39;s resulting completeness. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## setHoldingsForFund

> AdjustHolding setHoldingsForFund(scope, code, effectiveAt, adjustHoldingRequest, navTypeCode, reconciliationMethods, overrideMovementName, overrideOffsetMovementName)

[EXPERIMENTAL] SetHoldingsForFund: Set holdings for a Fund.

Set the holdings of the derived portfolio a Fund maintains for a NAV type to the provided targets. LUSID will  automatically construct adjustment transactions to ensure that the entire set of holdings for the derived  portfolio are always set to the provided targets for the specified effective datetime.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which the holdings should be set to the provided targets.
        List<AdjustHoldingRequest> adjustHoldingRequest = Arrays.asList(); // List<AdjustHoldingRequest> | The complete set of target holdings for the Fund's derived portfolio.
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        List<String> reconciliationMethods = Arrays.asList(); // List<String> | Optional parameter for specifying a reconciliation method: e.g. FxForward. Available values: FxForward.
        String overrideMovementName = "overrideMovementName_example"; // String | Optional parameter to override movement name for the set holdings.
        String overrideOffsetMovementName = "overrideOffsetMovementName_example"; // String | Optional parameter will create an additional offset movement for the set holdings with this new name and transaction type: CarryAsPnl
        try {
            // uncomment the below to set overrides at the request level
            // AdjustHolding result = apiInstance.setHoldingsForFund(scope, code, effectiveAt, adjustHoldingRequest, navTypeCode, reconciliationMethods, overrideMovementName, overrideOffsetMovementName).execute(opts);

            AdjustHolding result = apiInstance.setHoldingsForFund(scope, code, effectiveAt, adjustHoldingRequest, navTypeCode, reconciliationMethods, overrideMovementName, overrideOffsetMovementName).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#setHoldingsForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which the holdings should be set to the provided targets. | |
| **adjustHoldingRequest** | [**List&lt;AdjustHoldingRequest&gt;**](AdjustHoldingRequest.md)| The complete set of target holdings for the Fund&#39;s derived portfolio. | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **reconciliationMethods** | [**List&lt;String&gt;**](String.md)| Optional parameter for specifying a reconciliation method: e.g. FxForward. Available values: FxForward. | [optional] |
| **overrideMovementName** | **String**| Optional parameter to override movement name for the set holdings. | [optional] |
| **overrideOffsetMovementName** | **String**| Optional parameter will create an additional offset movement for the set holdings with this new name and transaction type: CarryAsPnl | [optional] |

### Return type

[**AdjustHolding**](AdjustHolding.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The version of the derived portfolio that contains the newly set holdings |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## setHoldingsForNavTypesForFund

> SetHoldingsForNavTypesResponse setHoldingsForNavTypesForFund(scope, code, effectiveAt, setHoldingsForNavTypesRequest)

[EXPERIMENTAL] SetHoldingsForNavTypesForFund: [EXPERIMENTAL] SetHoldingsForNavTypesForFund: Set holdings for multiple NAV types of a Fund.

Set the holdings of the derived portfolios a Fund maintains for multiple NAV types in a single request.  LUSID will automatically construct adjustment transactions to ensure that the entire set of holdings for each  derived portfolio are always set to the provided targets for the specified effective datetime.  All NAV types are validated upfront; writes proceed sequentially per NAV type, with per-NAV-type results.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which the holdings should be set to the provided targets.
        SetHoldingsForNavTypesRequest setHoldingsForNavTypesRequest = new SetHoldingsForNavTypesRequest(); // SetHoldingsForNavTypesRequest | The holdings to set per NAV type.
        try {
            // uncomment the below to set overrides at the request level
            // SetHoldingsForNavTypesResponse result = apiInstance.setHoldingsForNavTypesForFund(scope, code, effectiveAt, setHoldingsForNavTypesRequest).execute(opts);

            SetHoldingsForNavTypesResponse result = apiInstance.setHoldingsForNavTypesForFund(scope, code, effectiveAt, setHoldingsForNavTypesRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#setHoldingsForNavTypesForFund");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which the holdings should be set to the provided targets. | |
| **setHoldingsForNavTypesRequest** | [**SetHoldingsForNavTypesRequest**](SetHoldingsForNavTypesRequest.md)| The holdings to set per NAV type. | |

### Return type

[**SetHoldingsForNavTypesResponse**](SetHoldingsForNavTypesResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Per-NAV-type results of the set-holdings operation |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## setShareClassInstruments

> Fund setShareClassInstruments(scope, code, setShareClassInstrumentsRequest)

[EARLY ACCESS] SetShareClassInstruments: Set the ShareClass Instruments on a Fund.

Update the ShareClass Instruments on an existing Fund with the set of instruments provided.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        SetShareClassInstrumentsRequest setShareClassInstrumentsRequest = new SetShareClassInstrumentsRequest(); // SetShareClassInstrumentsRequest | The scopes and instrument identifiers for the instruments to be set.
        try {
            // uncomment the below to set overrides at the request level
            // Fund result = apiInstance.setShareClassInstruments(scope, code, setShareClassInstrumentsRequest).execute(opts);

            Fund result = apiInstance.setShareClassInstruments(scope, code, setShareClassInstrumentsRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#setShareClassInstruments");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **setShareClassInstrumentsRequest** | [**SetShareClassInstrumentsRequest**](SetShareClassInstrumentsRequest.md)| The scopes and instrument identifiers for the instruments to be set. | |

### Return type

[**Fund**](Fund.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Fund definition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## signOffTaxTakeOn

> TaxTakeOnStatusResponse signOffTaxTakeOn(scope, code, taxTakeOnSignOffRequest)

[EARLY ACCESS] SignOffTaxTakeOn: [EARLY ACCESS] SignOffTaxTakeOn: Sign off the chargeable gains take-on of a Fund or company.

Records that the take-on reconciles at the take-on date and locks it. The request names the take-on date and the asAt of the reconciliation that was read. It is refused unless that reconciliation has no failing check and at least one passing check, and unless the take-on records and the checks are the same now as they were at that asAt. It is also refused, with nothing recorded, unless the caller may update every portfolio it locks. Once signed off, every set holdings, adjust holdings and cancellation of either dated on or before the take-on date is refused, whether or not it states take-on balances, on each portfolio of the Fund and, for a company, of each member fund within its return, until the take-on is reopened. That includes the Fund&#39;s own portfolios as well as those its tax figures are read from. Transactions, and holdings dated after the take-on date, are not affected.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        TaxTakeOnSignOffRequest taxTakeOnSignOffRequest = new TaxTakeOnSignOffRequest(); // TaxTakeOnSignOffRequest | The take-on date and the asAt of the reconciliation being signed off.
        try {
            // uncomment the below to set overrides at the request level
            // TaxTakeOnStatusResponse result = apiInstance.signOffTaxTakeOn(scope, code, taxTakeOnSignOffRequest).execute(opts);

            TaxTakeOnStatusResponse result = apiInstance.signOffTaxTakeOn(scope, code, taxTakeOnSignOffRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#signOffTaxTakeOn");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **taxTakeOnSignOffRequest** | [**TaxTakeOnSignOffRequest**](TaxTakeOnSignOffRequest.md)| The take-on date and the asAt of the reconciliation being signed off. | |

### Return type

[**TaxTakeOnStatusResponse**](TaxTakeOnStatusResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The status of the take-on after the sign-off. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## updateFacility

> Facility updateFacility(scope, code, facilityCode, facilityRequest)

[EARLY ACCESS] UpdateFacility: [EARLY ACCESS] UpdateFacility: Update a Facility.

Replace the definition of a Facility of a Fund. The code, the Fund and the currency cannot change. Lowering  the limit below what is already drawn is accepted and the response carries a warning: the draws already  booked stand, and further draws are refused until the Facility is repaid within its limit.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String facilityCode = "facilityCode_example"; // String | The code of the Facility to update.
        FacilityRequest facilityRequest = new FacilityRequest(); // FacilityRequest | The Facility definition to store.
        try {
            // uncomment the below to set overrides at the request level
            // Facility result = apiInstance.updateFacility(scope, code, facilityCode, facilityRequest).execute(opts);

            Facility result = apiInstance.updateFacility(scope, code, facilityCode, facilityRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#updateFacility");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **facilityCode** | **String**| The code of the Facility to update. | |
| **facilityRequest** | [**FacilityRequest**](FacilityRequest.md)| The Facility definition to store. | |

### Return type

[**Facility**](Facility.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated Facility. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## updateValuationPoint

> ValuationPoint updateValuationPoint(scope, code, updateValuationPointRequest, navTypeCode)

[EARLY ACCESS] UpdateValuationPoint: Update a Valuation Point.

Updates an existing Valuation Point. Supplying a pricingMethodologyOverride approves or overrides the swing  decision the Valuation Point deals at, which additionally requires the ApprovePricingMethodology action on the Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        UpdateValuationPointRequest updateValuationPointRequest = new UpdateValuationPointRequest(); // UpdateValuationPointRequest | The Valuation Point Estimate definition to upsert.
        String navTypeCode = "navTypeCode_example"; // String | When provided, upserts the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // ValuationPoint result = apiInstance.updateValuationPoint(scope, code, updateValuationPointRequest, navTypeCode).execute(opts);

            ValuationPoint result = apiInstance.updateValuationPoint(scope, code, updateValuationPointRequest, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#updateValuationPoint");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **updateValuationPointRequest** | [**UpdateValuationPointRequest**](UpdateValuationPointRequest.md)| The Valuation Point Estimate definition to upsert. | |
| **navTypeCode** | **String**| When provided, upserts the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**ValuationPoint**](ValuationPoint.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated estimated Valuation Point |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertBookmark

> FundCalendarEntry upsertBookmark(scope, code, upsertFundBookmarkRequest, navTypeCode)

[EARLY ACCESS] UpsertBookmark: Upsert a bookmark.

This method will update or upsert a Bookmark for the Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        UpsertFundBookmarkRequest upsertFundBookmarkRequest = new UpsertFundBookmarkRequest(); // UpsertFundBookmarkRequest | The bookmark definition to upsert.
        String navTypeCode = "navTypeCode_example"; // String | When provided, upserts the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // FundCalendarEntry result = apiInstance.upsertBookmark(scope, code, upsertFundBookmarkRequest, navTypeCode).execute(opts);

            FundCalendarEntry result = apiInstance.upsertBookmark(scope, code, upsertFundBookmarkRequest, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#upsertBookmark");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **upsertFundBookmarkRequest** | [**UpsertFundBookmarkRequest**](UpsertFundBookmarkRequest.md)| The bookmark definition to upsert. | |
| **navTypeCode** | **String**| When provided, upserts the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**FundCalendarEntry**](FundCalendarEntry.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated or inserted Bookmark |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertDiaryEntryTypeValuationPoint

> DiaryEntry upsertDiaryEntryTypeValuationPoint(scope, code, upsertValuationPointRequest, navTypeCode)

[EARLY ACCESS] UpsertDiaryEntryTypeValuationPoint: Upsert a Valuation Point.

Insert the estimate Valuation Point.     If the Valuation Point does not exist, this method will create it in estimate state.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        UpsertValuationPointRequest upsertValuationPointRequest = new UpsertValuationPointRequest(); // UpsertValuationPointRequest | The Valuation Point Estimate definition to upsert.
        String navTypeCode = "navTypeCode_example"; // String | When provided, upserts the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used.
        try {
            // uncomment the below to set overrides at the request level
            // DiaryEntry result = apiInstance.upsertDiaryEntryTypeValuationPoint(scope, code, upsertValuationPointRequest, navTypeCode).execute(opts);

            DiaryEntry result = apiInstance.upsertDiaryEntryTypeValuationPoint(scope, code, upsertValuationPointRequest, navTypeCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#upsertDiaryEntryTypeValuationPoint");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **upsertValuationPointRequest** | [**UpsertValuationPointRequest**](UpsertValuationPointRequest.md)| The Valuation Point Estimate definition to upsert. | |
| **navTypeCode** | **String**| When provided, upserts the Valuation Point against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |

### Return type

[**DiaryEntry**](DiaryEntry.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated or inserted estimated Valuation Point |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertExternalDealingEstimates

> UpsertExternalDealingEstimatesResponse upsertExternalDealingEstimates(scope, code, requestBody)

[EARLY ACCESS] UpsertExternalDealingEstimates: Load dealing estimates sent by an external transfer agent

Loads the dealing estimates a third-party transfer agent dealt for the fund at a dealing point. Each request  key names one set: a dealing point, the sending source and the orders it dealt, each keyed by the source&#39;s own  line id. The orders are written in the fund&#39;s scope with the code  &#x60;{fundCode}-{source}-{yyyyMMddHHmmss}-{lineId}&#x60;, the dealing point written in UTC to the second, in the  External order state, priced at the dealing point, so the fund&#39;s External dealing source reads them at that  valuation point. A line whose code would exceed 64 characters is refused.     A set replaces what the same source sent before: every External order of that source for the fund&#39;s share  classes at the dealing point that the set does not restate is deleted, and the response names them. Two  sets in one request naming the same source and dealing point are refused after the first.     The fund must list External among its dealing estimate sources. Each line must name a share class of the  fund and exactly one of a positive number of units or a positive amount in a valid currency. A set sent  after its dealing point is loaded and flagged late; one sent exactly at the dealing point is on time.  Whether the set is complete is recorded on each order and is not yet enforced at pricing.     Each order carries the properties &#x60;Order/TA/PriceDate&#x60; (date), &#x60;Order/TA/DealingSource&#x60; (string),  &#x60;Order/TA/DealingSourceReference&#x60; (string), &#x60;Order/TA/Complete&#x60; (string, &#x60;True&#x60; or &#x60;False&#x60;),  &#x60;Order/TA/Late&#x60; (string, &#x60;True&#x60; or &#x60;False&#x60;) and &#x60;Order/TA/SentAt&#x60; (date). LUSID defines these as transfer  agency system properties.     Sets are validated independently: a set that fails validation is reported under failures and the others  still load. The sets that pass are then written together in one command, so a reader never sees half a  dealing point, and a refusal at write time fails the whole request and leaves the book as it was. A request  carries at most 200 sets and at most 2000 lines across all of them.  Each set&#39;s mode says whether it replaces what its source sent for the point before (Replace, the default) or adds to it (Add).

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the fund.
        String code = "code_example"; // String | The code of the fund. Together with the scope this uniquely identifies the fund.
        Map<String, UpsertExternalDealingEstimatesRequest> requestBody = new HashMap(); // Map<String, UpsertExternalDealingEstimatesRequest> | The sets to load, keyed by a correlation key of the caller's choosing.
        try {
            // uncomment the below to set overrides at the request level
            // UpsertExternalDealingEstimatesResponse result = apiInstance.upsertExternalDealingEstimates(scope, code, requestBody).execute(opts);

            UpsertExternalDealingEstimatesResponse result = apiInstance.upsertExternalDealingEstimates(scope, code, requestBody).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#upsertExternalDealingEstimates");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the fund. | |
| **code** | **String**| The code of the fund. Together with the scope this uniquely identifies the fund. | |
| **requestBody** | [**Map&lt;String, UpsertExternalDealingEstimatesRequest&gt;**](UpsertExternalDealingEstimatesRequest.md)| The sets to load, keyed by a correlation key of the caller&#39;s choosing. | |

### Return type

[**UpsertExternalDealingEstimatesResponse**](UpsertExternalDealingEstimatesResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The sets loaded and any that failed, keyed by the request key. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertFeeProperties

> FeeProperties upsertFeeProperties(scope, code, feeCode, requestBody)

[EARLY ACCESS] UpsertFeeProperties: Upsert Fee properties.

Update or insert one or more properties onto a single Fee. A property will be updated if it  already exists and inserted if it does not. All properties must be of the domain &#39;Fee&#39;.     Upserting a property that exists for an Fee, with a null value, will delete the instance of the property for that group.     Properties have an &lt;i&gt;effectiveFrom&lt;/i&gt; datetime for which the property is valid, and an &lt;i&gt;effectiveUntil&lt;/i&gt;  datetime until which the property is valid. Not supplying an &lt;i&gt;effectiveUntil&lt;/i&gt; datetime results in the property being  valid indefinitely, or until the next &lt;i&gt;effectiveFrom&lt;/i&gt; datetime of the property.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String feeCode = "feeCode_example"; // String | The code of the Fee to update or insert the properties onto.
        Map<String, Property> requestBody = new HashMap(); // Map<String, Property> | The properties to be updated or inserted onto the Fee. Each property in   the request must be keyed by its unique property key. This has the format {domain}/{scope}/{code} e.g. \"Fee/Manager/Id\".
        try {
            // uncomment the below to set overrides at the request level
            // FeeProperties result = apiInstance.upsertFeeProperties(scope, code, feeCode, requestBody).execute(opts);

            FeeProperties result = apiInstance.upsertFeeProperties(scope, code, feeCode, requestBody).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#upsertFeeProperties");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **feeCode** | **String**| The code of the Fee to update or insert the properties onto. | |
| **requestBody** | [**Map&lt;String, Property&gt;**](Property.md)| The properties to be updated or inserted onto the Fee. Each property in   the request must be keyed by its unique property key. This has the format {domain}/{scope}/{code} e.g. \&quot;Fee/Manager/Id\&quot;. | [optional] |

### Return type

[**FeeProperties**](FeeProperties.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated or inserted properties |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertFundProperties

> FundProperties upsertFundProperties(scope, code, requestBody)

[EARLY ACCESS] UpsertFundProperties: Upsert Fund properties.

Update or insert one or more properties onto a single Fund. A property will be updated if it  already exists and inserted if it does not. All properties must be of the domain &#39;Fund&#39;.     Upserting a property that exists for an Fund, with a null value, will delete the instance of the property for that group.     Properties have an &lt;i&gt;effectiveFrom&lt;/i&gt; datetime for which the property is valid, and an &lt;i&gt;effectiveUntil&lt;/i&gt;  datetime until which the property is valid. Not supplying an &lt;i&gt;effectiveUntil&lt;/i&gt; datetime results in the property being  valid indefinitely, or until the next &lt;i&gt;effectiveFrom&lt;/i&gt; datetime of the property.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        Map<String, Property> requestBody = new HashMap(); // Map<String, Property> | The properties to be updated or inserted onto the Fund. Each property in   the request must be keyed by its unique property key. This has the format {domain}/{scope}/{code} e.g. \"Fund/Manager/Id\".
        try {
            // uncomment the below to set overrides at the request level
            // FundProperties result = apiInstance.upsertFundProperties(scope, code, requestBody).execute(opts);

            FundProperties result = apiInstance.upsertFundProperties(scope, code, requestBody).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#upsertFundProperties");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **requestBody** | [**Map&lt;String, Property&gt;**](Property.md)| The properties to be updated or inserted onto the Fund. Each property in   the request must be keyed by its unique property key. This has the format {domain}/{scope}/{code} e.g. \&quot;Fund/Manager/Id\&quot;. | [optional] |

### Return type

[**FundProperties**](FundProperties.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated or inserted properties |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertNavActivityAdjustments

> OffsetDateTime upsertNavActivityAdjustments(scope, code, valuationPointCode, navActivityAdjustment, navTypeCode, valuationPointCodeVariant)

[EARLY ACCESS] UpsertNavActivityAdjustments: Upsert NAV adjustment activities to a valuation point

Upserts the NAV adjustment activities to the specified valuation point for a Fund.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope is the unique identifier for the given Fund.
        String valuationPointCode = "valuationPointCode_example"; // String | The valuation point Code to apply the adjustment to
        List<NavActivityAdjustment> navActivityAdjustment = Arrays.asList(); // List<NavActivityAdjustment> | The request describing the Nav activity adjustments to apply to a specific valuation point and nav type
        String navTypeCode = "navTypeCode_example"; // String | When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used.
        String valuationPointCodeVariant = "valuationPointCodeVariant_example"; // String | The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType.
        try {
            // uncomment the below to set overrides at the request level
            // OffsetDateTime result = apiInstance.upsertNavActivityAdjustments(scope, code, valuationPointCode, navActivityAdjustment, navTypeCode, valuationPointCodeVariant).execute(opts);

            OffsetDateTime result = apiInstance.upsertNavActivityAdjustments(scope, code, valuationPointCode, navActivityAdjustment, navTypeCode, valuationPointCodeVariant).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#upsertNavActivityAdjustments");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope is the unique identifier for the given Fund. | |
| **valuationPointCode** | **String**| The valuation point Code to apply the adjustment to | |
| **navActivityAdjustment** | [**List&lt;NavActivityAdjustment&gt;**](NavActivityAdjustment.md)| The request describing the Nav activity adjustments to apply to a specific valuation point and nav type | |
| **navTypeCode** | **String**| When provided, runs against the specified NAV Type, otherwise the Primary NAV Type will be used. | [optional] |
| **valuationPointCodeVariant** | **String**| The variant of the valuation point used in the request. Together with the valuation point code marks the unique branch for the NavType. | [optional] |

### Return type

[**OffsetDateTime**](OffsetDateTime.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The date and time of the successfully applied Nav Activity Adjustments. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertShareClassProperties

> ShareClassProperties upsertShareClassProperties(scope, code, shareClassShortCode, requestBody)

[EARLY ACCESS] UpsertShareClassProperties: Upsert Share Class properties.

Update or insert one or more Instrument-domain properties onto a single Share Class.  A property will be updated if it already exists and inserted if it does not.  Upserting with a null value deletes the property instance.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        String shareClassShortCode = "shareClassShortCode_example"; // String | The short code of the Share Class to update or insert the properties onto.
        Map<String, Property> requestBody = new HashMap(); // Map<String, Property> | The properties to be updated or inserted onto the Share Class, keyed by property key (e.g. \"Instrument/Manager/Id\").
        try {
            // uncomment the below to set overrides at the request level
            // ShareClassProperties result = apiInstance.upsertShareClassProperties(scope, code, shareClassShortCode, requestBody).execute(opts);

            ShareClassProperties result = apiInstance.upsertShareClassProperties(scope, code, shareClassShortCode, requestBody).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#upsertShareClassProperties");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **shareClassShortCode** | **String**| The short code of the Share Class to update or insert the properties onto. | |
| **requestBody** | [**Map&lt;String, Property&gt;**](Property.md)| The properties to be updated or inserted onto the Share Class, keyed by property key (e.g. \&quot;Instrument/Manager/Id\&quot;). | [optional] |

### Return type

[**ShareClassProperties**](ShareClassProperties.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated or inserted properties |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertTaxCostRecords

> UpsertTaxCostRecordsResponse upsertTaxCostRecords(scope, code, requestBody)

[EXPERIMENTAL] UpsertTaxCostRecords: [EXPERIMENTAL] UpsertTaxCostRecords: Upsert Tax Cost Records for a specified Fund.

Create or update Tax Cost Records for the given Fund. Each record is keyed by its code; a record with an  existing code is replaced in full.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.FundsApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class FundsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        String fileName = "secrets.json";
        try(PrintWriter writer = new PrintWriter(fileName, "UTF-8")) {
          writer.write("{" +
            "\"api\": {" +
            "    \"tokenUrl\": \"<your-token-url>\"," +
            "    \"lusidUrl\": \"https://<your-domain>.lusid.com/api\"," +
            "    \"username\": \"<your-username>\"," +
            "    \"password\": \"<your-password>\"," +
            "    \"clientId\": \"<your-client-id>\"," +
            "    \"clientSecret\": \"<your-client-secret>\"" +
            "  }" +
            "}");
        }

        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        // ApiFactory apiFactory = ApiFactoryBuilder.build(fileName, opts);
        // FundsApi apiInstance = apiFactory.build(FundsApi.class);

        FundsApi apiInstance = ApiFactoryBuilder.build(fileName).build(FundsApi.class);
        String scope = "scope_example"; // String | The scope of the Fund.
        String code = "code_example"; // String | The code of the Fund. Together with the scope this uniquely identifies the Fund.
        Map<String, TaxCostRecordRequest> requestBody = new HashMap(); // Map<String, TaxCostRecordRequest> | The Tax Cost Records to upsert, keyed by the code of each record.
        try {
            // uncomment the below to set overrides at the request level
            // UpsertTaxCostRecordsResponse result = apiInstance.upsertTaxCostRecords(scope, code, requestBody).execute(opts);

            UpsertTaxCostRecordsResponse result = apiInstance.upsertTaxCostRecords(scope, code, requestBody).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling FundsApi#upsertTaxCostRecords");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **scope** | **String**| The scope of the Fund. | |
| **code** | **String**| The code of the Fund. Together with the scope this uniquely identifies the Fund. | |
| **requestBody** | [**Map&lt;String, TaxCostRecordRequest&gt;**](TaxCostRecordRequest.md)| The Tax Cost Records to upsert, keyed by the code of each record. | |

### Return type

[**UpsertTaxCostRecordsResponse**](UpsertTaxCostRecordsResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Tax Cost Records upserted and any that failed, keyed by the record code. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

