# com.finbourne.lusid.model.ValidateExpressionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entityType** | **String** | The entity type the expression is evaluated against. For ReconciliationRule this is a reconciliation type: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity, Portfolio or Person. A custom entity type is named with a &#39;~&#39; prefix. Exactly one of this and relationalDatasetDefinitionId must be specified. | [optional] [default to String]
**relationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**expression** | **String** | The expression to validate. | [optional] [default to String]
**validateAs** | **String** | The kind of formula field to validate the expression as: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule or CustomDataModelCondition. A DerivedPropertyFormula is checked without knowing which property it derives, so a formula that refers back to that property, directly or through other derived properties, is reported valid but rejected when saved. Available values: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule, CustomDataModelCondition. | [optional] [default to String]
**expectedValueType** | **String** | The value type the expression must resolve to: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition only accept Boolean. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] [default to String]
**customDataModelId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**isValid** | **Boolean** | Whether the expression is valid for the requested usage. | [optional] [default to Boolean]
**resolvedValueType** | **String** | The value type the expression resolves to, when it is one of String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] [default to String]
**errors** | [**List&lt;ExpressionError&gt;**](ExpressionError.md) | The problems found with the expression, each with where in the expression it arose. Empty when the expression is valid. | [optional] [default to List<ExpressionError>]

```java
import com.finbourne.lusid.model.ValidateExpressionResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String EntityType = "example EntityType";
ResourceId RelationalDatasetDefinitionId = new ResourceId();
@jakarta.annotation.Nullable String Expression = "example Expression";
@jakarta.annotation.Nullable String ValidateAs = "example ValidateAs";
@jakarta.annotation.Nullable String ExpectedValueType = "example ExpectedValueType";
ResourceId CustomDataModelId = new ResourceId();
Boolean IsValid = true;
@jakarta.annotation.Nullable String ResolvedValueType = "example ResolvedValueType";
@jakarta.annotation.Nullable List<ExpressionError> Errors = new List<ExpressionError>();


ValidateExpressionResponse validateExpressionResponseInstance = new ValidateExpressionResponse()
    .EntityType(EntityType)
    .RelationalDatasetDefinitionId(RelationalDatasetDefinitionId)
    .Expression(Expression)
    .ValidateAs(ValidateAs)
    .ExpectedValueType(ExpectedValueType)
    .CustomDataModelId(CustomDataModelId)
    .IsValid(IsValid)
    .ResolvedValueType(ResolvedValueType)
    .Errors(Errors);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
