# com.finbourne.lusid.model.ValidateExpressionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expression** | **String** | The expression to validate. | [default to String]
**validateAs** | **String** | The kind of formula field to validate the expression as: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule or CustomDataModelCondition. A DerivedPropertyFormula is checked without knowing which property it derives, so a formula that refers back to that property, directly or through other derived properties, is reported valid but rejected when saved. Available values: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule, CustomDataModelCondition. | [default to String]
**entityType** | **String** | The entity type the expression is evaluated against. For ReconciliationRule this is a reconciliation type: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity, Portfolio or Person. A custom entity type is named with a &#39;~&#39; prefix. Exactly one of this and relationalDatasetDefinitionId must be specified. | [optional] [default to String]
**relationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**expectedValueType** | **String** | The value type the expression must resolve to: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition only accept Boolean. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] [default to String]
**customDataModelId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]

```java
import com.finbourne.lusid.model.ValidateExpressionRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String Expression = "example Expression";
String ValidateAs = "example ValidateAs";
@jakarta.annotation.Nullable String EntityType = "example EntityType";
ResourceId RelationalDatasetDefinitionId = new ResourceId();
@jakarta.annotation.Nullable String ExpectedValueType = "example ExpectedValueType";
ResourceId CustomDataModelId = new ResourceId();


ValidateExpressionRequest validateExpressionRequestInstance = new ValidateExpressionRequest()
    .Expression(Expression)
    .ValidateAs(ValidateAs)
    .EntityType(EntityType)
    .RelationalDatasetDefinitionId(RelationalDatasetDefinitionId)
    .ExpectedValueType(ExpectedValueType)
    .CustomDataModelId(CustomDataModelId);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
