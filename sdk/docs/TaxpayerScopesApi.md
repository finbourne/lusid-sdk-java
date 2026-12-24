# TaxpayerScopesApi

All URIs are relative to *https://fbn-prd.lusid.com/api*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**deleteTaxpayerScope**](TaxpayerScopesApi.md#deleteTaxpayerScope) | **DELETE** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope. |
| [**getTaxpayerScope**](TaxpayerScopesApi.md#getTaxpayerScope) | **GET** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope. |
| [**listTaxpayerScopes**](TaxpayerScopesApi.md#listTaxpayerScopes) | **GET** /api/taxpayerscopes | [EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes. |
| [**upsertTaxpayerScope**](TaxpayerScopesApi.md#upsertTaxpayerScope) | **PUT** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope. |



## deleteTaxpayerScope

> DeletedEntityResponse deleteTaxpayerScope(scope, code, effectiveAt)

[EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.

Delete a Taxpayer Scope from the given effective datetime. It remains retrievable at earlier effective datetimes.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.TaxpayerScopesApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class TaxpayerScopesApiExample {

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
        // TaxpayerScopesApi apiInstance = apiFactory.build(TaxpayerScopesApi.class);

        TaxpayerScopesApi apiInstance = ApiFactoryBuilder.build(fileName).build(TaxpayerScopesApi.class);
        String scope = "scope_example"; // String | The scope of the Taxpayer Scope to be deleted.
        String code = "code_example"; // String | The code of the Taxpayer Scope to be deleted. Together with the scope this uniquely identifies the Taxpayer Scope.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label from which the Taxpayer Scope is deleted. Defaults to the current LUSID system datetime if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteTaxpayerScope(scope, code, effectiveAt).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteTaxpayerScope(scope, code, effectiveAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling TaxpayerScopesApi#deleteTaxpayerScope");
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
| **scope** | **String**| The scope of the Taxpayer Scope to be deleted. | |
| **code** | **String**| The code of the Taxpayer Scope to be deleted. Together with the scope this uniquely identifies the Taxpayer Scope. | |
| **effectiveAt** | **String**| The effective datetime or cut label from which the Taxpayer Scope is deleted. Defaults to the current LUSID system datetime if not specified. | [optional] |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Taxpayer Scope was deleted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getTaxpayerScope

> TaxpayerScope getTaxpayerScope(scope, code, effectiveAt, asAt)

[EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.

Retrieve a particular Taxpayer Scope, with the options in force at an effective and asAt datetime.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.TaxpayerScopesApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class TaxpayerScopesApiExample {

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
        // TaxpayerScopesApi apiInstance = apiFactory.build(TaxpayerScopesApi.class);

        TaxpayerScopesApi apiInstance = ApiFactoryBuilder.build(fileName).build(TaxpayerScopesApi.class);
        String scope = "scope_example"; // String | The scope of the Taxpayer Scope.
        String code = "code_example"; // String | The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to retrieve the Taxpayer Scope. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the Taxpayer Scope. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // TaxpayerScope result = apiInstance.getTaxpayerScope(scope, code, effectiveAt, asAt).execute(opts);

            TaxpayerScope result = apiInstance.getTaxpayerScope(scope, code, effectiveAt, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling TaxpayerScopesApi#getTaxpayerScope");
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
| **scope** | **String**| The scope of the Taxpayer Scope. | |
| **code** | **String**| The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to retrieve the Taxpayer Scope. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the Taxpayer Scope. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**TaxpayerScope**](TaxpayerScope.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Taxpayer Scope. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listTaxpayerScopes

> PagedResourceListOfTaxpayerScope listTaxpayerScopes(effectiveAt, asAt, page, limit, filter, sortBy)

[EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.

List all the Taxpayer Scopes matching the given criteria.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.TaxpayerScopesApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class TaxpayerScopesApiExample {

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
        // TaxpayerScopesApi apiInstance = apiFactory.build(TaxpayerScopesApi.class);

        TaxpayerScopesApi apiInstance = ApiFactoryBuilder.build(fileName).build(TaxpayerScopesApi.class);
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to list the Taxpayer Scopes. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list Taxpayer Scopes. Defaults to returning the latest version of each Taxpayer Scope if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Taxpayer Scopes; this value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt and asAt fields must not have changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results. The filterable fields are Id.Scope, Id.Code, DisplayName, Description, EquivalenceGroupDatasetId.Scope, EquivalenceGroupDatasetId.Code and Version. For example, to filter on the display name, specify \"DisplayName startswith 'Example'\". For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names to sort by, each suffixed by \" ASC\" or \" DESC\".
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfTaxpayerScope result = apiInstance.listTaxpayerScopes(effectiveAt, asAt, page, limit, filter, sortBy).execute(opts);

            PagedResourceListOfTaxpayerScope result = apiInstance.listTaxpayerScopes(effectiveAt, asAt, page, limit, filter, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling TaxpayerScopesApi#listTaxpayerScopes");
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
| **effectiveAt** | **String**| The effective datetime or cut label at which to list the Taxpayer Scopes. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list Taxpayer Scopes. Defaults to returning the latest version of each Taxpayer Scope if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Taxpayer Scopes; this value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt and asAt fields must not have changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results. The filterable fields are Id.Scope, Id.Code, DisplayName, Description, EquivalenceGroupDatasetId.Scope, EquivalenceGroupDatasetId.Code and Version. For example, to filter on the display name, specify \&quot;DisplayName startswith &#39;Example&#39;\&quot;. For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] |

### Return type

[**PagedResourceListOfTaxpayerScope**](PagedResourceListOfTaxpayerScope.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Taxpayer Scopes. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertTaxpayerScope

> TaxpayerScope upsertTaxpayerScope(scope, code, upsertTaxpayerScopeRequest)

[EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.

Create a Taxpayer Scope, or replace all of its options from an effective datetime. A change becomes a new  bitemporal version: the options in force at earlier effective datetimes, and as of earlier asAt datetimes,  remain retrievable. An option that the request leaves out takes its default, and not the value it had before.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.TaxpayerScopesApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class TaxpayerScopesApiExample {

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
        // TaxpayerScopesApi apiInstance = apiFactory.build(TaxpayerScopesApi.class);

        TaxpayerScopesApi apiInstance = ApiFactoryBuilder.build(fileName).build(TaxpayerScopesApi.class);
        String scope = "scope_example"; // String | The scope of the Taxpayer Scope.
        String code = "code_example"; // String | The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope.
        UpsertTaxpayerScopeRequest upsertTaxpayerScopeRequest = new UpsertTaxpayerScopeRequest(); // UpsertTaxpayerScopeRequest | The options of the Taxpayer Scope from the effective datetime in the request, or the current LUSID system datetime if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // TaxpayerScope result = apiInstance.upsertTaxpayerScope(scope, code, upsertTaxpayerScopeRequest).execute(opts);

            TaxpayerScope result = apiInstance.upsertTaxpayerScope(scope, code, upsertTaxpayerScopeRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling TaxpayerScopesApi#upsertTaxpayerScope");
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
| **scope** | **String**| The scope of the Taxpayer Scope. | |
| **code** | **String**| The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope. | |
| **upsertTaxpayerScopeRequest** | [**UpsertTaxpayerScopeRequest**](UpsertTaxpayerScopeRequest.md)| The options of the Taxpayer Scope from the effective datetime in the request, or the current LUSID system datetime if not specified. | |

### Return type

[**TaxpayerScope**](TaxpayerScope.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Taxpayer Scope as it stands from the effective datetime. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

