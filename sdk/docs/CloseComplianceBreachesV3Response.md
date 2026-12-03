# com.finbourne.lusid.model.CloseComplianceBreachesV3Response
The outcome of closing several compliance breaches: those closed, including any already closed, and those that  could not be closed with the reason.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**List&lt;ComplianceBreachV3Response&gt;**](ComplianceBreachV3Response.md) |  | [default to List<ComplianceBreachV3Response>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) |  | [default to Map<String, ErrorDetail>]

```java
import com.finbourne.lusid.model.CloseComplianceBreachesV3Response;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ComplianceBreachV3Response> Values = new List<ComplianceBreachV3Response>();
Map<String, ErrorDetail> Failed = new Map<String, ErrorDetail>();


CloseComplianceBreachesV3Response closeComplianceBreachesV3ResponseInstance = new CloseComplianceBreachesV3Response()
    .Values(Values)
    .Failed(Failed);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
