# com.finbourne.lusid.model.UnresolvedCustodianAccountType

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accountType** | **String** |  | [default to String]
**accountSelector** | **String** | Available values: From, To. | [optional] [default to String]

```java
import com.finbourne.lusid.model.UnresolvedCustodianAccountType;
import java.util.*;
import java.lang.System;
import java.net.URI;

String AccountType = "example AccountType";
@jakarta.annotation.Nullable String AccountSelector = "example AccountSelector";


UnresolvedCustodianAccountType unresolvedCustodianAccountTypeInstance = new UnresolvedCustodianAccountType()
    .AccountType(AccountType)
    .AccountSelector(AccountSelector);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
