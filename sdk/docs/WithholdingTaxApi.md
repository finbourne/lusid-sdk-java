# WithholdingTaxApi

All URIs are relative to *https://fbn-prd.lusid.com/api*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**batchDeleteWithholdingTaxClaimDeadlines**](WithholdingTaxApi.md#batchDeleteWithholdingTaxClaimDeadlines) | **POST** /api/withholdingtax/claimdeadlines/{scope}/{code}/$batchDelete | [EARLY ACCESS] BatchDeleteWithholdingTaxClaimDeadlines: Batch delete Withholding Tax claim deadlines from a claim deadline dataset. |
| [**batchDeleteWithholdingTaxDeMinimisCutOffs**](WithholdingTaxApi.md#batchDeleteWithholdingTaxDeMinimisCutOffs) | **POST** /api/withholdingtax/deminimiscutoffs/{scope}/{code}/$batchDelete | [EARLY ACCESS] BatchDeleteWithholdingTaxDeMinimisCutOffs: Batch delete Withholding Tax de minimis cut-offs from a cut-off dataset. |
| [**batchDeleteWithholdingTaxRates**](WithholdingTaxApi.md#batchDeleteWithholdingTaxRates) | **POST** /api/withholdingtax/rates/{scope}/{code}/$batchDelete | [EARLY ACCESS] BatchDeleteWithholdingTaxRates: Batch delete Withholding Tax rate rows from a rate dataset. |
| [**batchUpsertWithholdingTaxClaimDeadlines**](WithholdingTaxApi.md#batchUpsertWithholdingTaxClaimDeadlines) | **POST** /api/withholdingtax/claimdeadlines/{scope}/{code}/$batchUpsert | [EARLY ACCESS] BatchUpsertWithholdingTaxClaimDeadlines: Batch upsert Withholding Tax claim deadlines. |
| [**batchUpsertWithholdingTaxDeMinimisCutOffs**](WithholdingTaxApi.md#batchUpsertWithholdingTaxDeMinimisCutOffs) | **POST** /api/withholdingtax/deminimiscutoffs/{scope}/{code}/$batchUpsert | [EARLY ACCESS] BatchUpsertWithholdingTaxDeMinimisCutOffs: Batch upsert Withholding Tax de minimis cut-offs. |
| [**batchUpsertWithholdingTaxRates**](WithholdingTaxApi.md#batchUpsertWithholdingTaxRates) | **POST** /api/withholdingtax/rates/{scope}/{code}/$batchUpsert | [EARLY ACCESS] BatchUpsertWithholdingTaxRates: Batch upsert Withholding Tax rate rows, applying the write-time gates before any row lands. |
| [**createWithholdingTaxClaimDeadlineDatasetDefinition**](WithholdingTaxApi.md#createWithholdingTaxClaimDeadlineDatasetDefinition) | **POST** /api/withholdingtax/datasetdefinitions/claimdeadline | [EARLY ACCESS] CreateWithholdingTaxClaimDeadlineDatasetDefinition: Create a Withholding Tax claim deadline dataset definition. |
| [**createWithholdingTaxDatasetDefinitions**](WithholdingTaxApi.md#createWithholdingTaxDatasetDefinitions) | **POST** /api/withholdingtax/datasetdefinitions | [EARLY ACCESS] CreateWithholdingTaxDatasetDefinitions: Create the Withholding Tax dataset definitions. |
| [**createWithholdingTaxDeMinimisCutOffDatasetDefinition**](WithholdingTaxApi.md#createWithholdingTaxDeMinimisCutOffDatasetDefinition) | **POST** /api/withholdingtax/datasetdefinitions/deminimiscutoff | [EARLY ACCESS] CreateWithholdingTaxDeMinimisCutOffDatasetDefinition: Create a Withholding Tax de minimis cut-off dataset definition. |
| [**deleteWithholdingTaxConfiguration**](WithholdingTaxApi.md#deleteWithholdingTaxConfiguration) | **DELETE** /api/withholdingtax/configurations/{scope}/{code} | [EARLY ACCESS] DeleteWithholdingTaxConfiguration: Delete a Withholding Tax Configuration. |
| [**deleteWithholdingTaxDatasetDefinition**](WithholdingTaxApi.md#deleteWithholdingTaxDatasetDefinition) | **DELETE** /api/withholdingtax/datasetdefinitions/{scope}/{code} | [EARLY ACCESS] DeleteWithholdingTaxDatasetDefinition: Delete a Withholding Tax dataset definition. |
| [**getWithholdingTaxConfiguration**](WithholdingTaxApi.md#getWithholdingTaxConfiguration) | **GET** /api/withholdingtax/configurations/{scope}/{code} | [EARLY ACCESS] GetWithholdingTaxConfiguration: Get a Withholding Tax Configuration. |
| [**getWithholdingTaxDatasetDefinition**](WithholdingTaxApi.md#getWithholdingTaxDatasetDefinition) | **GET** /api/withholdingtax/datasetdefinitions/{scope}/{code} | [EARLY ACCESS] GetWithholdingTaxDatasetDefinition: Get a Withholding Tax dataset definition. |
| [**listWithholdingTaxConfigurations**](WithholdingTaxApi.md#listWithholdingTaxConfigurations) | **GET** /api/withholdingtax/configurations | [EARLY ACCESS] ListWithholdingTaxConfigurations: List Withholding Tax Configurations. |
| [**listWithholdingTaxDatasetDefinitions**](WithholdingTaxApi.md#listWithholdingTaxDatasetDefinitions) | **GET** /api/withholdingtax/datasetdefinitions | [EARLY ACCESS] ListWithholdingTaxDatasetDefinitions: List Withholding Tax dataset definitions. |
| [**patchWithholdingTaxDatasetDefinition**](WithholdingTaxApi.md#patchWithholdingTaxDatasetDefinition) | **PATCH** /api/withholdingtax/datasetdefinitions/{scope}/{code} | [EARLY ACCESS] PatchWithholdingTaxDatasetDefinition: Patch a Withholding Tax dataset definition. |
| [**queryWithholdingTaxClaimCorrections**](WithholdingTaxApi.md#queryWithholdingTaxClaimCorrections) | **POST** /api/withholdingtax/claims/corrections/$query | [EARLY ACCESS] QueryWithholdingTaxClaimCorrections: Query the corrections of the instructions of a Withholding Tax reclaim claim. |
| [**queryWithholdingTaxClaims**](WithholdingTaxApi.md#queryWithholdingTaxClaims) | **POST** /api/withholdingtax/claims/$query | [EARLY ACCESS] QueryWithholdingTaxClaims: Query the Withholding Tax reclaim claims of portfolios. |
| [**resolveWithholdingTax**](WithholdingTaxApi.md#resolveWithholdingTax) | **POST** /api/withholdingtax/$resolve | [EARLY ACCESS] ResolveWithholdingTax: Resolve the Withholding Tax rate that booking would apply. |
| [**upsertWithholdingTaxConfiguration**](WithholdingTaxApi.md#upsertWithholdingTaxConfiguration) | **POST** /api/withholdingtax/configurations/{scope}/{code} | [EARLY ACCESS] UpsertWithholdingTaxConfiguration: Upsert a Withholding Tax Configuration. |



## batchDeleteWithholdingTaxClaimDeadlines

> BatchDeleteRelationalDataResponse batchDeleteWithholdingTaxClaimDeadlines(scope, code, requestBody, successMode)

[EARLY ACCESS] BatchDeleteWithholdingTaxClaimDeadlines: Batch delete Withholding Tax claim deadlines from a claim deadline dataset.

Delete rows of a claim deadline dataset. A row is named by its fund, its tax market and its effectiveAt.  Leave out the fund to name the row that applies to every fund; no other row is deleted. There is no  effectiveTo field: a deadline stops when its row is deleted or superseded.     The dataset must have been created as a claim deadline dataset, and its fields must be unchanged since.  A batch holds at most 5,000 rows. Deletes are bitemporal, so rows stay readable at a prior asAt.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The Scope of the claim deadline dataset's relational dataset definition.
        String code = "code_example"; // String | The Code of the claim deadline dataset's relational dataset definition.
        Map<String, DeleteWithholdingTaxClaimDeadlineRequest> requestBody = new HashMap(); // Map<String, DeleteWithholdingTaxClaimDeadlineRequest> | The claim deadlines to delete, keyed by a correlation id echoed back in the response. A   claim deadline is named by its fund, its tax market and its effectiveAt.
        String successMode = "Atomic"; // String | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status.
        try {
            // uncomment the below to set overrides at the request level
            // BatchDeleteRelationalDataResponse result = apiInstance.batchDeleteWithholdingTaxClaimDeadlines(scope, code, requestBody, successMode).execute(opts);

            BatchDeleteRelationalDataResponse result = apiInstance.batchDeleteWithholdingTaxClaimDeadlines(scope, code, requestBody, successMode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#batchDeleteWithholdingTaxClaimDeadlines");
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
| **scope** | **String**| The Scope of the claim deadline dataset&#39;s relational dataset definition. | |
| **code** | **String**| The Code of the claim deadline dataset&#39;s relational dataset definition. | |
| **requestBody** | [**Map&lt;String, DeleteWithholdingTaxClaimDeadlineRequest&gt;**](DeleteWithholdingTaxClaimDeadlineRequest.md)| The claim deadlines to delete, keyed by a correlation id echoed back in the response. A   claim deadline is named by its fund, its tax market and its effectiveAt. | |
| **successMode** | **String**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status. | [optional] [default to Atomic] |

### Return type

[**BatchDeleteRelationalDataResponse**](BatchDeleteRelationalDataResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The asAt datetime of each Withholding Tax claim deadline that was deleted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## batchDeleteWithholdingTaxDeMinimisCutOffs

> BatchDeleteRelationalDataResponse batchDeleteWithholdingTaxDeMinimisCutOffs(scope, code, requestBody, successMode)

[EARLY ACCESS] BatchDeleteWithholdingTaxDeMinimisCutOffs: Batch delete Withholding Tax de minimis cut-offs from a cut-off dataset.

Delete rows of a de minimis cut-off dataset. A row is named by its portfolio, its tax market, its instrument  type, its base currency and its effectiveAt. Leave out the portfolio, the tax market or the instrument type to  name the row that applies to every portfolio, every tax market or every instrument type; no other row is  deleted. There is no effectiveTo field: a cut-off stops when its row is deleted or superseded.     The dataset must have been created as a de minimis cut-off dataset, and its fields must be unchanged since.  A batch holds at most 5,000 rows. Deletes are bitemporal, so rows stay readable at a prior asAt.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The Scope of the cut-off dataset's relational dataset definition.
        String code = "code_example"; // String | The Code of the cut-off dataset's relational dataset definition.
        Map<String, DeleteWithholdingTaxDeMinimisCutOffRequest> requestBody = new HashMap(); // Map<String, DeleteWithholdingTaxDeMinimisCutOffRequest> | The cut-offs to delete, keyed by a correlation id echoed back in the response. A   cut-off is named by its portfolio, its tax market, its instrument type, its base currency and its   effectiveAt.
        String successMode = "Atomic"; // String | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status.
        try {
            // uncomment the below to set overrides at the request level
            // BatchDeleteRelationalDataResponse result = apiInstance.batchDeleteWithholdingTaxDeMinimisCutOffs(scope, code, requestBody, successMode).execute(opts);

            BatchDeleteRelationalDataResponse result = apiInstance.batchDeleteWithholdingTaxDeMinimisCutOffs(scope, code, requestBody, successMode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#batchDeleteWithholdingTaxDeMinimisCutOffs");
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
| **scope** | **String**| The Scope of the cut-off dataset&#39;s relational dataset definition. | |
| **code** | **String**| The Code of the cut-off dataset&#39;s relational dataset definition. | |
| **requestBody** | [**Map&lt;String, DeleteWithholdingTaxDeMinimisCutOffRequest&gt;**](DeleteWithholdingTaxDeMinimisCutOffRequest.md)| The cut-offs to delete, keyed by a correlation id echoed back in the response. A   cut-off is named by its portfolio, its tax market, its instrument type, its base currency and its   effectiveAt. | |
| **successMode** | **String**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status. | [optional] [default to Atomic] |

### Return type

[**BatchDeleteRelationalDataResponse**](BatchDeleteRelationalDataResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The asAt datetime of each Withholding Tax de minimis cut-off that was deleted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## batchDeleteWithholdingTaxRates

> BatchDeleteRelationalDataResponse batchDeleteWithholdingTaxRates(scope, code, requestBody, successMode, ruleSource)

[EARLY ACCESS] BatchDeleteWithholdingTaxRates: Batch delete Withholding Tax rate rows from a rate dataset.

Also how a rate with no replacement is expired, there being no effectiveTo field. Deletes are  bitemporal, so rows stay readable at a prior asAt.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The Scope of the rate dataset's relational dataset definition.
        String code = "code_example"; // String | The Code of the rate dataset's relational dataset definition.
        Map<String, DeleteWithholdingTaxRateRequest> requestBody = new HashMap(); // Map<String, DeleteWithholdingTaxRateRequest> | The rate rows to delete, keyed by a correlation id echoed back in the response.
        String successMode = "Atomic"; // String | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status.
        String ruleSource = "ruleSource_example"; // String | The source of the rows to delete, since it is part of each row's identity. Omit it   to delete rows that apply at every source; a source's rows are only deleted when it is given. A row may not   carry ruleSource in its own series identifiers.
        try {
            // uncomment the below to set overrides at the request level
            // BatchDeleteRelationalDataResponse result = apiInstance.batchDeleteWithholdingTaxRates(scope, code, requestBody, successMode, ruleSource).execute(opts);

            BatchDeleteRelationalDataResponse result = apiInstance.batchDeleteWithholdingTaxRates(scope, code, requestBody, successMode, ruleSource).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#batchDeleteWithholdingTaxRates");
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
| **scope** | **String**| The Scope of the rate dataset&#39;s relational dataset definition. | |
| **code** | **String**| The Code of the rate dataset&#39;s relational dataset definition. | |
| **requestBody** | [**Map&lt;String, DeleteWithholdingTaxRateRequest&gt;**](DeleteWithholdingTaxRateRequest.md)| The rate rows to delete, keyed by a correlation id echoed back in the response. | |
| **successMode** | **String**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status. | [optional] [default to Atomic] |
| **ruleSource** | **String**| The source of the rows to delete, since it is part of each row&#39;s identity. Omit it   to delete rows that apply at every source; a source&#39;s rows are only deleted when it is given. A row may not   carry ruleSource in its own series identifiers. | [optional] |

### Return type

[**BatchDeleteRelationalDataResponse**](BatchDeleteRelationalDataResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The deleted rate row metadata. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## batchUpsertWithholdingTaxClaimDeadlines

> BatchUpsertWithholdingTaxClaimDeadlinesResponse batchUpsertWithholdingTaxClaimDeadlines(scope, code, requestBody, successMode)

[EARLY ACCESS] BatchUpsertWithholdingTaxClaimDeadlines: Batch upsert Withholding Tax claim deadlines.

Upsert rows of a claim deadline dataset. A row holds the whole number of months after which a Withholding Tax  reclaim claim expires, and the date the months count from: the pay date of the claim, or the end of the  calendar year of the pay date. Every row names a tax market. A row with no fund applies to every fund.     Row identity is the fund and the tax market plus effectiveAt; a deadline is superseded by loading a row with a  later effectiveAt for the same fund and tax market. The dataset must have been created as a claim deadline  dataset, and its fields must be unchanged since. A batch holds at most 5,000 rows. To read the rows, query the  relational dataset.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The Scope of the claim deadline dataset's relational dataset definition.
        String code = "code_example"; // String | The Code of the claim deadline dataset's relational dataset definition.
        Map<String, UpsertWithholdingTaxClaimDeadlineRequest> requestBody = new HashMap(); // Map<String, UpsertWithholdingTaxClaimDeadlineRequest> | The claim deadlines to upsert, keyed by a correlation id echoed back in the response.
        String successMode = "Atomic"; // String | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status.
        try {
            // uncomment the below to set overrides at the request level
            // BatchUpsertWithholdingTaxClaimDeadlinesResponse result = apiInstance.batchUpsertWithholdingTaxClaimDeadlines(scope, code, requestBody, successMode).execute(opts);

            BatchUpsertWithholdingTaxClaimDeadlinesResponse result = apiInstance.batchUpsertWithholdingTaxClaimDeadlines(scope, code, requestBody, successMode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#batchUpsertWithholdingTaxClaimDeadlines");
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
| **scope** | **String**| The Scope of the claim deadline dataset&#39;s relational dataset definition. | |
| **code** | **String**| The Code of the claim deadline dataset&#39;s relational dataset definition. | |
| **requestBody** | [**Map&lt;String, UpsertWithholdingTaxClaimDeadlineRequest&gt;**](UpsertWithholdingTaxClaimDeadlineRequest.md)| The claim deadlines to upsert, keyed by a correlation id echoed back in the response. | |
| **successMode** | **String**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status. | [optional] [default to Atomic] |

### Return type

[**BatchUpsertWithholdingTaxClaimDeadlinesResponse**](BatchUpsertWithholdingTaxClaimDeadlinesResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Withholding Tax claim deadlines that were upserted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## batchUpsertWithholdingTaxDeMinimisCutOffs

> BatchUpsertWithholdingTaxDeMinimisCutOffsResponse batchUpsertWithholdingTaxDeMinimisCutOffs(scope, code, requestBody, successMode)

[EARLY ACCESS] BatchUpsertWithholdingTaxDeMinimisCutOffs: Batch upsert Withholding Tax de minimis cut-offs.

Upsert rows of a de minimis cut-off dataset. A row holds the cut-off amount and its base currency. It applies  only to portfolios with that base currency, and the amount is never converted. A Withholding Tax reclaim claim  is de minimis when its outstanding amount, in base currency at the trade-date rate, is at or below it. A row  with no portfolio applies to every portfolio with the row&#39;s base currency. A row with no tax market applies to  every tax market, and a row with no instrument type applies to every instrument type.     Row identity is the portfolio, the tax market, the instrument type and the base currency plus effectiveAt; a  cut-off is superseded by loading a row with a later effectiveAt for the same portfolio, tax market, instrument  type and base currency. Two rows with the same identity in one request are both refused. The dataset must have  been created as a de minimis cut-off dataset, and its fields must be unchanged since. A batch holds at most  5,000 rows. To read the rows, query the relational dataset.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The Scope of the cut-off dataset's relational dataset definition.
        String code = "code_example"; // String | The Code of the cut-off dataset's relational dataset definition.
        Map<String, UpsertWithholdingTaxDeMinimisCutOffRequest> requestBody = new HashMap(); // Map<String, UpsertWithholdingTaxDeMinimisCutOffRequest> | The cut-offs to upsert, keyed by a correlation id echoed back in the response.
        String successMode = "Atomic"; // String | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status.
        try {
            // uncomment the below to set overrides at the request level
            // BatchUpsertWithholdingTaxDeMinimisCutOffsResponse result = apiInstance.batchUpsertWithholdingTaxDeMinimisCutOffs(scope, code, requestBody, successMode).execute(opts);

            BatchUpsertWithholdingTaxDeMinimisCutOffsResponse result = apiInstance.batchUpsertWithholdingTaxDeMinimisCutOffs(scope, code, requestBody, successMode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#batchUpsertWithholdingTaxDeMinimisCutOffs");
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
| **scope** | **String**| The Scope of the cut-off dataset&#39;s relational dataset definition. | |
| **code** | **String**| The Code of the cut-off dataset&#39;s relational dataset definition. | |
| **requestBody** | [**Map&lt;String, UpsertWithholdingTaxDeMinimisCutOffRequest&gt;**](UpsertWithholdingTaxDeMinimisCutOffRequest.md)| The cut-offs to upsert, keyed by a correlation id echoed back in the response. | |
| **successMode** | **String**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned   in the response body with a 200 status. | [optional] [default to Atomic] |

### Return type

[**BatchUpsertWithholdingTaxDeMinimisCutOffsResponse**](BatchUpsertWithholdingTaxDeMinimisCutOffsResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Withholding Tax de minimis cut-offs that were upserted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## batchUpsertWithholdingTaxRates

> BatchUpsertWithholdingTaxRatesResponse batchUpsertWithholdingTaxRates(scope, code, requestBody, successMode, ruleSource)

[EARLY ACCESS] BatchUpsertWithholdingTaxRates: Batch upsert Withholding Tax rate rows, applying the write-time gates before any row lands.

Row identity is the series identifiers plus effectiveAt; a rate is superseded by loading a row with a  later effectiveAt for the same series identifiers. One batch carries one rule source, so a feed mixing rows  from a source with rows that apply at every source is loaded in two calls. Rate tiers are fractions between 0  and 1 inclusive (0.30 is 30%); a row with a tier above 1 is rejected.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The Scope of the rate dataset's relational dataset definition.
        String code = "code_example"; // String | The Code of the rate dataset's relational dataset definition.
        Map<String, UpsertWithholdingTaxRateRequest> requestBody = new HashMap(); // Map<String, UpsertWithholdingTaxRateRequest> | The rate rows to upsert, keyed by a correlation id echoed back in the response.
        String successMode = "Atomic"; // String | Atomic or Partial; defaults to Atomic, because a partly loaded feed silently   under-withholds. In Partial mode failures are returned in the response body with a 200 status.
        String ruleSource = "ruleSource_example"; // String | The source every row in the batch is attributed to, compared against the   configuration's source priority. Omit it for rows that apply at every source. A row may not carry ruleSource   in its own series identifiers.
        try {
            // uncomment the below to set overrides at the request level
            // BatchUpsertWithholdingTaxRatesResponse result = apiInstance.batchUpsertWithholdingTaxRates(scope, code, requestBody, successMode, ruleSource).execute(opts);

            BatchUpsertWithholdingTaxRatesResponse result = apiInstance.batchUpsertWithholdingTaxRates(scope, code, requestBody, successMode, ruleSource).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#batchUpsertWithholdingTaxRates");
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
| **scope** | **String**| The Scope of the rate dataset&#39;s relational dataset definition. | |
| **code** | **String**| The Code of the rate dataset&#39;s relational dataset definition. | |
| **requestBody** | [**Map&lt;String, UpsertWithholdingTaxRateRequest&gt;**](UpsertWithholdingTaxRateRequest.md)| The rate rows to upsert, keyed by a correlation id echoed back in the response. | |
| **successMode** | **String**| Atomic or Partial; defaults to Atomic, because a partly loaded feed silently   under-withholds. In Partial mode failures are returned in the response body with a 200 status. | [optional] [default to Atomic] |
| **ruleSource** | **String**| The source every row in the batch is attributed to, compared against the   configuration&#39;s source priority. Omit it for rows that apply at every source. A row may not carry ruleSource   in its own series identifiers. | [optional] |

### Return type

[**BatchUpsertWithholdingTaxRatesResponse**](BatchUpsertWithholdingTaxRatesResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Withholding Tax rate rows that were upserted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createWithholdingTaxClaimDeadlineDatasetDefinition

> WithholdingTaxDataset createWithholdingTaxClaimDeadlineDatasetDefinition(createWithholdingTaxClaimDeadlineDatasetRequest)

[EARLY ACCESS] CreateWithholdingTaxClaimDeadlineDatasetDefinition: Create a Withholding Tax claim deadline dataset definition.

Create one relational dataset definition that holds claim deadlines: the number of months after which a  Withholding Tax reclaim claim expires, by tax market and fund. The months count from the claim&#39;s pay date, or  from the end of the calendar year of its pay date.     The definition is constructed rather than accepted as given, and it has no customer-defined dimensions. LUSID  adds its fields: taxMarket as a required series identifier, fundScope and fundCode as optional series  identifiers, and deadlineMonths and deadlineBasis as required value fields. A row that leaves out fundScope  and fundCode applies to every fund. The tax market of a claim is the country of the instrument that paid the  income, not the tax country of the holder.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        CreateWithholdingTaxClaimDeadlineDatasetRequest createWithholdingTaxClaimDeadlineDatasetRequest = new CreateWithholdingTaxClaimDeadlineDatasetRequest(); // CreateWithholdingTaxClaimDeadlineDatasetRequest | The scope and code of the claim deadline dataset to create.
        try {
            // uncomment the below to set overrides at the request level
            // WithholdingTaxDataset result = apiInstance.createWithholdingTaxClaimDeadlineDatasetDefinition(createWithholdingTaxClaimDeadlineDatasetRequest).execute(opts);

            WithholdingTaxDataset result = apiInstance.createWithholdingTaxClaimDeadlineDatasetDefinition(createWithholdingTaxClaimDeadlineDatasetRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#createWithholdingTaxClaimDeadlineDatasetDefinition");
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
| **createWithholdingTaxClaimDeadlineDatasetRequest** | [**CreateWithholdingTaxClaimDeadlineDatasetRequest**](CreateWithholdingTaxClaimDeadlineDatasetRequest.md)| The scope and code of the claim deadline dataset to create. | |

### Return type

[**WithholdingTaxDataset**](WithholdingTaxDataset.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The created claim deadline dataset definition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createWithholdingTaxDatasetDefinitions

> WithholdingTaxDatasetDefinitions createWithholdingTaxDatasetDefinitions(createWithholdingTaxDatasetDefinitionsRequest)

[EARLY ACCESS] CreateWithholdingTaxDatasetDefinitions: Create the Withholding Tax dataset definitions.

Create the anomaly and the main relational dataset definition for a customer domain, in a single call.     The definitions are constructed rather than accepted as given, so the fields the engine reads by name cannot  be absent, misspelled or created in the wrong field category. LUSID adds the mandatory core to both: taxCountry,  profileType and ruleSource as series identifiers (ruleSource optional), countryRate, treatyRate, betterRate and  enhancedRate as value fields, treatyRAS, betterRAS and enhancedRAS as value fields, and rank as a value field on  the anomaly definition only.     The caller supplies only their own matching dimensions, given per dataset. The two schemas need not be  identical: a dimension present on only one dataset is simply not matched on when the other is queried, an ISIN  dimension on the anomaly dataset alone being the usual case. The request is rejected if it names a dimension  that collides with a mandatory core field, or if it omits a scope or a code.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        CreateWithholdingTaxDatasetDefinitionsRequest createWithholdingTaxDatasetDefinitionsRequest = new CreateWithholdingTaxDatasetDefinitionsRequest(); // CreateWithholdingTaxDatasetDefinitionsRequest | The scope, code and matching dimensions of each of the two datasets to create.
        try {
            // uncomment the below to set overrides at the request level
            // WithholdingTaxDatasetDefinitions result = apiInstance.createWithholdingTaxDatasetDefinitions(createWithholdingTaxDatasetDefinitionsRequest).execute(opts);

            WithholdingTaxDatasetDefinitions result = apiInstance.createWithholdingTaxDatasetDefinitions(createWithholdingTaxDatasetDefinitionsRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#createWithholdingTaxDatasetDefinitions");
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
| **createWithholdingTaxDatasetDefinitionsRequest** | [**CreateWithholdingTaxDatasetDefinitionsRequest**](CreateWithholdingTaxDatasetDefinitionsRequest.md)| The scope, code and matching dimensions of each of the two datasets to create. | |

### Return type

[**WithholdingTaxDatasetDefinitions**](WithholdingTaxDatasetDefinitions.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The created anomaly and main relational dataset definitions. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createWithholdingTaxDeMinimisCutOffDatasetDefinition

> WithholdingTaxDataset createWithholdingTaxDeMinimisCutOffDatasetDefinition(createWithholdingTaxDeMinimisCutOffDatasetRequest)

[EARLY ACCESS] CreateWithholdingTaxDeMinimisCutOffDatasetDefinition: Create a Withholding Tax de minimis cut-off dataset definition.

Create one relational dataset definition that holds de minimis cut-offs: the amounts at or below which a  Withholding Tax reclaim claim is de minimis, by portfolio, tax market, instrument type and portfolio base  currency. A cut-off is in its own base currency, and it applies only to portfolios with that base currency. It  is compared with the claim&#39;s outstanding amount in base currency at the trade-date rate, and it is never  converted.     The definition is constructed rather than accepted as given, and it has no customer-defined dimensions. LUSID  adds its fields: portfolioScope, portfolioCode, taxMarket and instrumentType as optional series identifiers,  baseCurrency as a required series identifier, and cutOffAmount as a required value field. A row that leaves out  portfolioScope and portfolioCode applies to every portfolio, a row that leaves out taxMarket applies to every  tax market, and a row that leaves out instrumentType applies to every instrument type. The tax market of a  claim is the country of the instrument that paid the income, not the tax country of the holder. Its instrument  type is your own class of that instrument, the same value as in your withholding tax rate datasets.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        CreateWithholdingTaxDeMinimisCutOffDatasetRequest createWithholdingTaxDeMinimisCutOffDatasetRequest = new CreateWithholdingTaxDeMinimisCutOffDatasetRequest(); // CreateWithholdingTaxDeMinimisCutOffDatasetRequest | The scope and code of the de minimis cut-off dataset to create.
        try {
            // uncomment the below to set overrides at the request level
            // WithholdingTaxDataset result = apiInstance.createWithholdingTaxDeMinimisCutOffDatasetDefinition(createWithholdingTaxDeMinimisCutOffDatasetRequest).execute(opts);

            WithholdingTaxDataset result = apiInstance.createWithholdingTaxDeMinimisCutOffDatasetDefinition(createWithholdingTaxDeMinimisCutOffDatasetRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#createWithholdingTaxDeMinimisCutOffDatasetDefinition");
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
| **createWithholdingTaxDeMinimisCutOffDatasetRequest** | [**CreateWithholdingTaxDeMinimisCutOffDatasetRequest**](CreateWithholdingTaxDeMinimisCutOffDatasetRequest.md)| The scope and code of the de minimis cut-off dataset to create. | |

### Return type

[**WithholdingTaxDataset**](WithholdingTaxDataset.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The created de minimis cut-off dataset definition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteWithholdingTaxConfiguration

> DeletedEntityResponse deleteWithholdingTaxConfiguration(scope, code)

[EARLY ACCESS] DeleteWithholdingTaxConfiguration: Delete a Withholding Tax Configuration.

Delete the Withholding Tax Configuration at the given scope and code. Rejected if a portfolio, fund or share  class still references the configuration, rather than orphaning those references.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The scope of the Withholding Tax Configuration to be deleted.
        String code = "code_example"; // String | The code of the Withholding Tax Configuration to be deleted. Together with the scope this uniquely identifies the configuration.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteWithholdingTaxConfiguration(scope, code).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteWithholdingTaxConfiguration(scope, code).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#deleteWithholdingTaxConfiguration");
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
| **scope** | **String**| The scope of the Withholding Tax Configuration to be deleted. | |
| **code** | **String**| The code of the Withholding Tax Configuration to be deleted. Together with the scope this uniquely identifies the configuration. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Withholding Tax Configuration was deleted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteWithholdingTaxDatasetDefinition

> DeletedEntityResponse deleteWithholdingTaxDatasetDefinition(scope, code)

[EARLY ACCESS] DeleteWithholdingTaxDatasetDefinition: Delete a Withholding Tax dataset definition.

Delete one Withholding Tax relational dataset definition of any kind, subject to the platform&#39;s own rules on  what may be changed on a populated dataset.     The delete is rejected while a Withholding Tax Configuration names the dataset as its anomaly, main, claim  deadline or de minimis cut-off dataset.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The scope of the dataset definition to be deleted.
        String code = "code_example"; // String | The code of the dataset definition to be deleted. Together with the scope this uniquely identifies the definition.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteWithholdingTaxDatasetDefinition(scope, code).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteWithholdingTaxDatasetDefinition(scope, code).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#deleteWithholdingTaxDatasetDefinition");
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
| **scope** | **String**| The scope of the dataset definition to be deleted. | |
| **code** | **String**| The code of the dataset definition to be deleted. Together with the scope this uniquely identifies the definition. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the relational dataset definition was deleted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getWithholdingTaxConfiguration

> WithholdingTaxConfiguration getWithholdingTaxConfiguration(scope, code, asAt)

[EARLY ACCESS] GetWithholdingTaxConfiguration: Get a Withholding Tax Configuration.

Retrieve a single Withholding Tax Configuration by scope and code.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The scope of the Withholding Tax Configuration.
        String code = "code_example"; // String | The code of the Withholding Tax Configuration. Together with the scope this uniquely identifies the configuration.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the Withholding Tax Configuration. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // WithholdingTaxConfiguration result = apiInstance.getWithholdingTaxConfiguration(scope, code, asAt).execute(opts);

            WithholdingTaxConfiguration result = apiInstance.getWithholdingTaxConfiguration(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#getWithholdingTaxConfiguration");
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
| **scope** | **String**| The scope of the Withholding Tax Configuration. | |
| **code** | **String**| The code of the Withholding Tax Configuration. Together with the scope this uniquely identifies the configuration. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the Withholding Tax Configuration. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**WithholdingTaxConfiguration**](WithholdingTaxConfiguration.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Withholding Tax Configuration. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getWithholdingTaxDatasetDefinition

> WithholdingTaxDataset getWithholdingTaxDatasetDefinition(scope, code, asAt)

[EARLY ACCESS] GetWithholdingTaxDatasetDefinition: Get a Withholding Tax dataset definition.

Retrieve one Withholding Tax dataset definition of any kind by scope and code, in the same shape its create  returns: the dataset type and the matching dimensions the caller supplied. A de minimis cut-off dataset and a  claim deadline dataset have fixed fields, so they return no dimensions. The fields LUSID adds are not returned  here; read the full field schema from the relational dataset definition at the returned href.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The scope of the dataset definition.
        String code = "code_example"; // String | The code of the dataset definition. Together with the scope this uniquely identifies the definition.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to retrieve the dataset definition. Defaults to returning the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // WithholdingTaxDataset result = apiInstance.getWithholdingTaxDatasetDefinition(scope, code, asAt).execute(opts);

            WithholdingTaxDataset result = apiInstance.getWithholdingTaxDatasetDefinition(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#getWithholdingTaxDatasetDefinition");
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
| **scope** | **String**| The scope of the dataset definition. | |
| **code** | **String**| The code of the dataset definition. Together with the scope this uniquely identifies the definition. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to retrieve the dataset definition. Defaults to returning the latest version if not specified. | [optional] |

### Return type

[**WithholdingTaxDataset**](WithholdingTaxDataset.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Withholding Tax dataset definition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listWithholdingTaxConfigurations

> PagedResourceListOfWithholdingTaxConfiguration listWithholdingTaxConfigurations(asAt, page, limit, filter, sortBy)

[EARLY ACCESS] ListWithholdingTaxConfigurations: List Withholding Tax Configurations.

List the Withholding Tax Configurations across every scope the caller is entitled to. To list the  configurations of a single scope, filter on the scope.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Withholding Tax Configurations. Defaults to returning the latest version of each configuration if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing Withholding Tax Configurations; this value is   returned from the previous call. If a pagination token is provided, the filter and asAt fields must not have   changed since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results. For example, to filter on the scope, specify   \"id.Scope eq 'WithholdingTax'\", and to filter on the code, specify \"id.Code eq 'UK-LIFE-BLAGAB'\". For more   information about filtering results, see   https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\".
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfWithholdingTaxConfiguration result = apiInstance.listWithholdingTaxConfigurations(asAt, page, limit, filter, sortBy).execute(opts);

            PagedResourceListOfWithholdingTaxConfiguration result = apiInstance.listWithholdingTaxConfigurations(asAt, page, limit, filter, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#listWithholdingTaxConfigurations");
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
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Withholding Tax Configurations. Defaults to returning the latest version of each configuration if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing Withholding Tax Configurations; this value is   returned from the previous call. If a pagination token is provided, the filter and asAt fields must not have   changed since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results. For example, to filter on the scope, specify   \&quot;id.Scope eq &#39;WithholdingTax&#39;\&quot;, and to filter on the code, specify \&quot;id.Code eq &#39;UK-LIFE-BLAGAB&#39;\&quot;. For more   information about filtering results, see   https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] |

### Return type

[**PagedResourceListOfWithholdingTaxConfiguration**](PagedResourceListOfWithholdingTaxConfiguration.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Withholding Tax Configurations. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listWithholdingTaxDatasetDefinitions

> PagedResourceListOfWithholdingTaxDataset listWithholdingTaxDatasetDefinitions(asAt, page, limit, filter, sortBy)

[EARLY ACCESS] ListWithholdingTaxDatasetDefinitions: List Withholding Tax dataset definitions.

List the Withholding Tax dataset definitions of every kind across every scope the caller is entitled to, each  in the same shape its create returns. To list the definitions of a single scope, filter on the scope; to list  those of a single kind, filter on the dataset type.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the dataset definitions. Defaults to returning the latest version of each definition if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing dataset definitions; this value is returned   from the previous call. If a pagination token is provided, the filter and asAt fields must not have changed   since the original request.
        Integer limit = 56; // Integer | When paginating, limit the results to this number. Defaults to 100 if not specified.
        String filter = "filter_example"; // String | Expression to filter the results. For example, to filter on the scope, specify   \"scope eq 'WithholdingTax'\", to filter on the code, specify \"code eq 'wht-main-rates'\", and to filter on the   dataset type, specify \"datasetType eq 'Anomaly'\". For more information about filtering results, see   https://support.lusid.com/docs/filtering-information-retrieved-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\".
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfWithholdingTaxDataset result = apiInstance.listWithholdingTaxDatasetDefinitions(asAt, page, limit, filter, sortBy).execute(opts);

            PagedResourceListOfWithholdingTaxDataset result = apiInstance.listWithholdingTaxDatasetDefinitions(asAt, page, limit, filter, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#listWithholdingTaxDatasetDefinitions");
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
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the dataset definitions. Defaults to returning the latest version of each definition if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing dataset definitions; this value is returned   from the previous call. If a pagination token is provided, the filter and asAt fields must not have changed   since the original request. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] |
| **filter** | **String**| Expression to filter the results. For example, to filter on the scope, specify   \&quot;scope eq &#39;WithholdingTax&#39;\&quot;, to filter on the code, specify \&quot;code eq &#39;wht-main-rates&#39;\&quot;, and to filter on the   dataset type, specify \&quot;datasetType eq &#39;Anomaly&#39;\&quot;. For more information about filtering results, see   https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] |

### Return type

[**PagedResourceListOfWithholdingTaxDataset**](PagedResourceListOfWithholdingTaxDataset.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Withholding Tax dataset definitions. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## patchWithholdingTaxDatasetDefinition

> WithholdingTaxDataset patchWithholdingTaxDatasetDefinition(scope, code, operation)

[EARLY ACCESS] PatchWithholdingTaxDatasetDefinition: Patch a Withholding Tax dataset definition.

Amend one Withholding Tax rate dataset definition, anomaly or main, adding a matching dimension being the  common case. Subject to the platform&#39;s own rules on what may be changed on a populated dataset. A de minimis  cut-off dataset and a claim deadline dataset have fixed fields and no matching dimensions, so a patch of one  is rejected.     Only the matching dimensions the document addresses are affected; a dimension it does not address is left as  it is. Append a dimension with an add on \&quot;/dimensions/-\&quot;, insert one at a position with an add on its index,  and remove one with a remove on its index. To amend a dimension, remove it and add it again.     A dimension whose name collides with a mandatory core field is rejected, as is any attempt to add a rate tier:  the tier set is fixed at four and cannot be extended by schema evolution, because the engine could never read  a tier it does not know by name. The mandatory core is not addressable by this endpoint at all.     The amended dataset is returned in the same shape the get and the list return: the matching dimensions alone.  Read the full field schema from the relational dataset definition at the returned href.  The behaviour is defined by the JSON Patch specification.    Currently supported fields are: Dimensions.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The scope of the dataset definition to amend.
        String code = "code_example"; // String | The code of the dataset definition to amend. Together with the scope this uniquely identifies the definition.
        List<Operation> operation = Arrays.asList(); // List<Operation> | The json patch document. For more information see: https://datatracker.ietf.org/doc/html/rfc6902.
        try {
            // uncomment the below to set overrides at the request level
            // WithholdingTaxDataset result = apiInstance.patchWithholdingTaxDatasetDefinition(scope, code, operation).execute(opts);

            WithholdingTaxDataset result = apiInstance.patchWithholdingTaxDatasetDefinition(scope, code, operation).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#patchWithholdingTaxDatasetDefinition");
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
| **scope** | **String**| The scope of the dataset definition to amend. | |
| **code** | **String**| The code of the dataset definition to amend. Together with the scope this uniquely identifies the definition. | |
| **operation** | [**List&lt;Operation&gt;**](Operation.md)| The json patch document. For more information see: https://datatracker.ietf.org/doc/html/rfc6902. | |

### Return type

[**WithholdingTaxDataset**](WithholdingTaxDataset.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The amended Withholding Tax dataset. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## queryWithholdingTaxClaimCorrections

> ResourceListOfWithholdingTaxClaimCorrections queryWithholdingTaxClaimCorrections(queryWithholdingTaxClaimCorrectionsRequest, asAt)

[EARLY ACCESS] QueryWithholdingTaxClaimCorrections: Query the corrections of the instructions of a Withholding Tax reclaim claim.

Lists what later writes changed on the receipts, write-offs and confirmations of held cash of one claim: a  change of the amount, of the actual settlement datetime or of the kind, a cancellation, a reactivation, a deletion  and a rebooking, each with the asAt datetime at which it was entered. A change to anything else, such as a reason  code, is not a correction. The instructions are those that the claims query lists for the claim at the  effective datetime, and the deleted instructions that it would list. A correction that was entered after the  asAt datetime of the request is not listed. With includeYearEnd, a booking that is late for the last year-end  of the portfolio&#39;s fund is listed too, and each correction says if it is since that year-end.     The claims of one instrument event that differ in custodian account, currency, pay date or direction have the  same id, so the response has one item for each claim with the id. It is empty when the portfolio has no claim  with the id. The request is refused when the claims query refuses the caller for the portfolio.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        QueryWithholdingTaxClaimCorrectionsRequest queryWithholdingTaxClaimCorrectionsRequest = new QueryWithholdingTaxClaimCorrectionsRequest(); // QueryWithholdingTaxClaimCorrectionsRequest | The portfolio, the id of the claim, and the effective datetime at which to read the claim.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the claim and its corrections. Defaults to the latest version if not specified.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfWithholdingTaxClaimCorrections result = apiInstance.queryWithholdingTaxClaimCorrections(queryWithholdingTaxClaimCorrectionsRequest, asAt).execute(opts);

            ResourceListOfWithholdingTaxClaimCorrections result = apiInstance.queryWithholdingTaxClaimCorrections(queryWithholdingTaxClaimCorrectionsRequest, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#queryWithholdingTaxClaimCorrections");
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
| **queryWithholdingTaxClaimCorrectionsRequest** | [**QueryWithholdingTaxClaimCorrectionsRequest**](QueryWithholdingTaxClaimCorrectionsRequest.md)| The portfolio, the id of the claim, and the effective datetime at which to read the claim. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the claim and its corrections. Defaults to the latest version if not specified. | [optional] |

### Return type

[**ResourceListOfWithholdingTaxClaimCorrections**](ResourceListOfWithholdingTaxClaimCorrections.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The corrections of the instructions of the claims with the id. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## queryWithholdingTaxClaims

> ResourceListOfWithholdingTaxClaim queryWithholdingTaxClaims(queryWithholdingTaxClaimsRequest, asAt, limit, page)

[EARLY ACCESS] QueryWithholdingTaxClaims: Query the Withholding Tax reclaim claims of portfolios.

Lists the reclaim claims of the dividends that trade in the given portfolios and portfolio groups. A claim is  all the dividends of one instrument event in one portfolio at one custodian account, and a dividend that is  not from an event is a claim by itself. A dividend has a claim only when it booked while its portfolio handled  deferred cash receipt differences by WhtReclaimLifecycle. Each claim shows the amount to reclaim, what was received and written  off, what is still owed, its status and age, and its parts: one for each dividend and sub-holding key. Each  claim also shows its tax market, its deadline, and why it has no deadline when it still owes money. Each claim  is shown as it stands at the effective datetime, with the bookings that are dated after it. Each claim also  lists the receipts, write-offs and confirmations of held cash that name it, dated up to the effective datetime,  each with what LUSID did with it. A claim that still owes money or holds cash is listed even when its trade  date is before tradeDateFrom. The claims are in the order of the portfolios in the request, then by trade date  and claim id.     The request is refused if the caller may not read one of the portfolios, the withholding tax configuration of  a portfolio, the claim deadline dataset that the configuration names, one of the withholding tax properties  that the list reads from a dividend or a settlement instruction, or the alternative matching property of a  portfolio. To read the next page, send the same  request body with the page token of the previous response. The token keeps the effective datetime and the asAt  datetime of the first page, so every page reads the same claims.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        QueryWithholdingTaxClaimsRequest queryWithholdingTaxClaimsRequest = new QueryWithholdingTaxClaimsRequest(); // QueryWithholdingTaxClaimsRequest | The portfolios and portfolio groups, the trade dates of the dividends, and the effective datetime of the list.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the claims. Defaults to the latest version if not specified.
        Integer limit = 56; // Integer | When paginating, limit the number of returned claims to this many. Defaults to 100 if not specified.
        String page = "page_example"; // String | The pagination token to use to continue listing claims; this value is returned from the   previous call. If a pagination token is provided, the request body, limit and asAt fields must not have changed   since the original request.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfWithholdingTaxClaim result = apiInstance.queryWithholdingTaxClaims(queryWithholdingTaxClaimsRequest, asAt, limit, page).execute(opts);

            ResourceListOfWithholdingTaxClaim result = apiInstance.queryWithholdingTaxClaims(queryWithholdingTaxClaimsRequest, asAt, limit, page).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#queryWithholdingTaxClaims");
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
| **queryWithholdingTaxClaimsRequest** | [**QueryWithholdingTaxClaimsRequest**](QueryWithholdingTaxClaimsRequest.md)| The portfolios and portfolio groups, the trade dates of the dividends, and the effective datetime of the list. | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the claims. Defaults to the latest version if not specified. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned claims to this many. Defaults to 100 if not specified. | [optional] |
| **page** | **String**| The pagination token to use to continue listing claims; this value is returned from the   previous call. If a pagination token is provided, the request body, limit and asAt fields must not have changed   since the original request. | [optional] |

### Return type

[**ResourceListOfWithholdingTaxClaim**](ResourceListOfWithholdingTaxClaim.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Withholding Tax reclaim claims of the portfolios. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## resolveWithholdingTax

> WithholdingTaxResolution resolveWithholdingTax(resolveWithholdingTaxRequest, effectiveAt, asAt, limit)

[EARLY ACCESS] ResolveWithholdingTax: Resolve the Withholding Tax rate that booking would apply.

A read-only lookup that runs the same resolution as booking, without a transaction: it works down the source  priority and, at each source, checks the anomaly dataset before the main dataset. Nothing is booked, and only  rates are returned. Supply a Withholding Tax Configuration to predict what booking will post; replace its  datasets or source priority to ask what would resolve instead. Supply the dimension values directly, or name an  instrument so that the configuration&#39;s value sources read them from it, as booking reads a transaction&#39;s instrument.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        ResolveWithholdingTaxRequest resolveWithholdingTaxRequest = new ResolveWithholdingTaxRequest(); // ResolveWithholdingTaxRequest | The tax identity, the dimension values or the instrument, and the configuration or datasets to resolve against.
        String effectiveAt = "effectiveAt_example"; // String | The effective datetime or cut label at which to resolve, in place of the transaction's trade   date. Defaults to the current LUSID system datetime if not specified.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to read the configuration and the rates. Defaults to the latest version   if not specified.
        Integer limit = 100; // Integer | The most combinations of values that couldAlsoMatch tries, fewest values first.
        try {
            // uncomment the below to set overrides at the request level
            // WithholdingTaxResolution result = apiInstance.resolveWithholdingTax(resolveWithholdingTaxRequest, effectiveAt, asAt, limit).execute(opts);

            WithholdingTaxResolution result = apiInstance.resolveWithholdingTax(resolveWithholdingTaxRequest, effectiveAt, asAt, limit).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#resolveWithholdingTax");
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
| **resolveWithholdingTaxRequest** | [**ResolveWithholdingTaxRequest**](ResolveWithholdingTaxRequest.md)| The tax identity, the dimension values or the instrument, and the configuration or datasets to resolve against. | |
| **effectiveAt** | **String**| The effective datetime or cut label at which to resolve, in place of the transaction&#39;s trade   date. Defaults to the current LUSID system datetime if not specified. | [optional] |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to read the configuration and the rates. Defaults to the latest version   if not specified. | [optional] |
| **limit** | **Integer**| The most combinations of values that couldAlsoMatch tries, fewest values first. | [optional] [default to 100] |

### Return type

[**WithholdingTaxResolution**](WithholdingTaxResolution.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Withholding Tax rate that booking would apply. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertWithholdingTaxConfiguration

> WithholdingTaxConfiguration upsertWithholdingTaxConfiguration(scope, code, upsertWithholdingTaxConfigurationRequest)

[EARLY ACCESS] UpsertWithholdingTaxConfiguration: Upsert a Withholding Tax Configuration.

Create or replace the Withholding Tax Configuration at the given scope and code. The write is a full replace  on the object rather than a partial update, so the request must carry the complete configuration.     The write is rejected if either referenced dataset does not exist, if either is missing a mandatory core field  or has one in the wrong field category, if any customer-defined dimension in either dataset has no value source  declaration, or if a declaration names a dimension neither dataset has. Errors name the specific field.     A claim deadline dataset is optional. When one is given, the write is rejected if it does not exist or was not  created as a claim deadline dataset. A request that leaves it out clears it.     A de minimis cut-off dataset is optional. When one is given, the write is rejected if it does not exist or was  not created as a de minimis cut-off dataset, and, when the link is new or changed, if it no longer has exactly  the fields of one. A request that leaves it out clears it.     The reclaim review teams are optional, and a request that leaves them out clears them. A team name is stored  as it is given and is not trimmed. The write is rejected if a team name breaks a naming rule, if a team  appears twice, or if there are other teams and no default team.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.WithholdingTaxApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class WithholdingTaxApiExample {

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
        // WithholdingTaxApi apiInstance = apiFactory.build(WithholdingTaxApi.class);

        WithholdingTaxApi apiInstance = ApiFactoryBuilder.build(fileName).build(WithholdingTaxApi.class);
        String scope = "scope_example"; // String | The scope of the Withholding Tax Configuration.
        String code = "code_example"; // String | The code of the Withholding Tax Configuration. Together with the scope this uniquely identifies the configuration.
        UpsertWithholdingTaxConfigurationRequest upsertWithholdingTaxConfigurationRequest = new UpsertWithholdingTaxConfigurationRequest(); // UpsertWithholdingTaxConfigurationRequest | The complete Withholding Tax Configuration to create or replace.
        try {
            // uncomment the below to set overrides at the request level
            // WithholdingTaxConfiguration result = apiInstance.upsertWithholdingTaxConfiguration(scope, code, upsertWithholdingTaxConfigurationRequest).execute(opts);

            WithholdingTaxConfiguration result = apiInstance.upsertWithholdingTaxConfiguration(scope, code, upsertWithholdingTaxConfigurationRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithholdingTaxApi#upsertWithholdingTaxConfiguration");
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
| **scope** | **String**| The scope of the Withholding Tax Configuration. | |
| **code** | **String**| The code of the Withholding Tax Configuration. Together with the scope this uniquely identifies the configuration. | |
| **upsertWithholdingTaxConfigurationRequest** | [**UpsertWithholdingTaxConfigurationRequest**](UpsertWithholdingTaxConfigurationRequest.md)| The complete Withholding Tax Configuration to create or replace. | |

### Return type

[**WithholdingTaxConfiguration**](WithholdingTaxConfiguration.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The created or replaced Withholding Tax Configuration. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

