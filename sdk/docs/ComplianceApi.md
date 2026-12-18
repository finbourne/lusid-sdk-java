# ComplianceApi

All URIs are relative to *https://fbn-prd.lusid.com/api*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**closeComplianceBreachesV3**](ComplianceApi.md#closeComplianceBreachesV3) | **POST** /api/compliance/v3/breaches/$close | [EXPERIMENTAL] CloseComplianceBreachesV3: [EXPERIMENTAL] Close V3 compliance breaches. |
| [**createComplianceTemplate**](ComplianceApi.md#createComplianceTemplate) | **POST** /api/compliance/templates/{scope} | [EARLY ACCESS] CreateComplianceTemplate: Create a Compliance Rule Template |
| [**deleteComplianceRule**](ComplianceApi.md#deleteComplianceRule) | **DELETE** /api/compliance/rules/{scope}/{code} | [EARLY ACCESS] DeleteComplianceRule: Delete compliance rule. |
| [**deleteComplianceRuleGroupV3**](ComplianceApi.md#deleteComplianceRuleGroupV3) | **DELETE** /api/compliance/v3/rulegroups/{scope}/{code} | [EXPERIMENTAL] DeleteComplianceRuleGroupV3: [EXPERIMENTAL] Delete a V3 compliance rule group. |
| [**deleteComplianceRuleV3**](ComplianceApi.md#deleteComplianceRuleV3) | **DELETE** /api/compliance/v3/rules/{scope}/{code} | [EXPERIMENTAL] DeleteComplianceRuleV3: [EXPERIMENTAL] Delete a V3 compliance rule. |
| [**deleteComplianceTemplate**](ComplianceApi.md#deleteComplianceTemplate) | **DELETE** /api/compliance/templates/{scope}/{code} | [EARLY ACCESS] DeleteComplianceTemplate: Delete a ComplianceRuleTemplate |
| [**describeComplianceRuleV3**](ComplianceApi.md#describeComplianceRuleV3) | **GET** /api/compliance/v3/rules/{scope}/{code}/$describe | [EXPERIMENTAL] DescribeComplianceRuleV3: [EXPERIMENTAL] Describe a V3 compliance rule in plain English. |
| [**getComplianceBreachV3**](ComplianceApi.md#getComplianceBreachV3) | **GET** /api/compliance/v3/breaches/{scope}/{code} | [EXPERIMENTAL] GetComplianceBreachV3: [EXPERIMENTAL] Get a V3 compliance breach. |
| [**getComplianceRule**](ComplianceApi.md#getComplianceRule) | **GET** /api/compliance/rules/{scope}/{code} | [EARLY ACCESS] GetComplianceRule: Get compliance rule. |
| [**getComplianceRuleBreakdown**](ComplianceApi.md#getComplianceRuleBreakdown) | **GET** /api/compliance/runs/breakdown/{runScope}/{runCode}/{ruleScope}/{ruleCode} | [EARLY ACCESS] GetComplianceRuleBreakdown: Get the position-level breakdown for a single rule of a compliance run. |
| [**getComplianceRuleGroupV3**](ComplianceApi.md#getComplianceRuleGroupV3) | **GET** /api/compliance/v3/rulegroups/{scope}/{code} | [EXPERIMENTAL] GetComplianceRuleGroupV3: [EXPERIMENTAL] Get a V3 compliance rule group. |
| [**getComplianceRuleResult**](ComplianceApi.md#getComplianceRuleResult) | **GET** /api/compliance/runs/summary/{runScope}/{runCode}/{ruleScope}/{ruleCode} | [EARLY ACCESS] GetComplianceRuleResult: Get detailed results for a specific rule within a compliance run. |
| [**getComplianceRuleV3**](ComplianceApi.md#getComplianceRuleV3) | **GET** /api/compliance/v3/rules/{scope}/{code} | [EXPERIMENTAL] GetComplianceRuleV3: [EXPERIMENTAL] Get a V3 compliance rule. |
| [**getComplianceRunV3**](ComplianceApi.md#getComplianceRunV3) | **GET** /api/compliance/v3/runs/{scope}/{code} | [EXPERIMENTAL] GetComplianceRunV3: [EXPERIMENTAL] Get a saved V3 compliance run. |
| [**getComplianceRunV3RuleBreakdown**](ComplianceApi.md#getComplianceRunV3RuleBreakdown) | **GET** /api/compliance/v3/runs/{runScope}/{runCode}/portfolioresults/{portfolioScope}/{portfolioCode}/rules/{ruleScope}/{ruleCode}/breakdown | [EXPERIMENTAL] GetComplianceRunV3RuleBreakdown: [EXPERIMENTAL] Get the breakdown of a V3 compliance rule for a portfolio in a run. |
| [**getComplianceTemplate**](ComplianceApi.md#getComplianceTemplate) | **GET** /api/compliance/templates/{scope}/{code} | [EARLY ACCESS] GetComplianceTemplate: Get the requested compliance template. |
| [**getComplianceV3PortfolioAssignment**](ComplianceApi.md#getComplianceV3PortfolioAssignment) | **GET** /api/compliance/v3/portfolioassignments/{portfolioScope}/{portfolioCode} | [EXPERIMENTAL] GetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Get the V3 compliance rules attached to a portfolio. |
| [**getDecoratedComplianceRunSummary**](ComplianceApi.md#getDecoratedComplianceRunSummary) | **GET** /api/compliance/runs/summary/{scope}/{code}/$decorate | [EARLY ACCESS] GetDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run. |
| [**getFilteredDecoratedComplianceRunSummary**](ComplianceApi.md#getFilteredDecoratedComplianceRunSummary) | **POST** /api/compliance/runs/summary/$decorate | [EARLY ACCESS] GetFilteredDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run, optionally restricted to a set of portfolios or portfolio groups. |
| [**getLatestComplianceRunV3PortfolioResult**](ComplianceApi.md#getLatestComplianceRunV3PortfolioResult) | **GET** /api/compliance/v3/runs/portfolioresults/{portfolioScope}/{portfolioCode}/$latest | [EXPERIMENTAL] GetLatestComplianceRunV3PortfolioResult: [EXPERIMENTAL] Get the latest Standard pre-trade V3 compliance result for a portfolio. |
| [**listComplianceBreachesV3**](ComplianceApi.md#listComplianceBreachesV3) | **GET** /api/compliance/v3/breaches | [EXPERIMENTAL] ListComplianceBreachesV3: [EXPERIMENTAL] List V3 compliance breaches. |
| [**listComplianceRules**](ComplianceApi.md#listComplianceRules) | **GET** /api/compliance/rules | [EARLY ACCESS] ListComplianceRules: List compliance rules. |
| [**listComplianceRulesV3**](ComplianceApi.md#listComplianceRulesV3) | **GET** /api/compliance/v3/rules | [EXPERIMENTAL] ListComplianceRulesV3: [EXPERIMENTAL] List V3 compliance rules. |
| [**listComplianceRunV3PortfolioResults**](ComplianceApi.md#listComplianceRunV3PortfolioResults) | **GET** /api/compliance/v3/runs/portfolioresults | [EXPERIMENTAL] ListComplianceRunV3PortfolioResults: [EXPERIMENTAL] List saved V3 compliance run portfolio results. |
| [**listComplianceRuns**](ComplianceApi.md#listComplianceRuns) | **GET** /api/compliance/runs | [EARLY ACCESS] ListComplianceRuns: List historical compliance run identifiers. |
| [**listComplianceRunsV3**](ComplianceApi.md#listComplianceRunsV3) | **GET** /api/compliance/v3/runs | [EXPERIMENTAL] ListComplianceRunsV3: [EXPERIMENTAL] List saved V3 compliance runs. |
| [**listComplianceTemplates**](ComplianceApi.md#listComplianceTemplates) | **GET** /api/compliance/templates | [EARLY ACCESS] ListComplianceTemplates: List compliance templates. |
| [**listOrderBreachHistory**](ComplianceApi.md#listOrderBreachHistory) | **GET** /api/compliance/runs/breaches | [EARLY ACCESS] ListOrderBreachHistory: List Historical Order Breaches. |
| [**markComplianceRunV3Incomplete**](ComplianceApi.md#markComplianceRunV3Incomplete) | **POST** /api/compliance/v3/runs/{scope}/{code}/$markincomplete | [EXPERIMENTAL] MarkComplianceRunV3Incomplete: [EXPERIMENTAL] Mark a stalled V3 compliance run Incomplete. |
| [**resolveComplianceV3PortfolioRules**](ComplianceApi.md#resolveComplianceV3PortfolioRules) | **GET** /api/compliance/v3/portfolioassignments/{portfolioScope}/{portfolioCode}/$resolve | [EXPERIMENTAL] ResolveComplianceV3PortfolioRules: [EXPERIMENTAL] Resolve the V3 compliance rules that apply to a portfolio. |
| [**runCompliance**](ComplianceApi.md#runCompliance) | **POST** /api/compliance/runs | [EARLY ACCESS] RunCompliance: Run a compliance check. |
| [**runCompliancePreview**](ComplianceApi.md#runCompliancePreview) | **POST** /api/compliance/preview/runs | [EARLY ACCESS] RunCompliancePreview: Run a compliance check. |
| [**runComplianceV3Standard**](ComplianceApi.md#runComplianceV3Standard) | **POST** /api/compliance/v3/runs/$standard | [EXPERIMENTAL] RunComplianceV3Standard: [EXPERIMENTAL] Start a Standard run of one or more individual portfolios against the V3 compliance rules  attached to each. |
| [**runComplianceV3Test**](ComplianceApi.md#runComplianceV3Test) | **POST** /api/compliance/v3/runs/$test | [EXPERIMENTAL] RunComplianceV3Test: [EXPERIMENTAL] Start a Test run of V3 compliance rules against one or more individual portfolios. |
| [**setComplianceV3PortfolioAssignment**](ComplianceApi.md#setComplianceV3PortfolioAssignment) | **PUT** /api/compliance/v3/portfolioassignments/{portfolioScope}/{portfolioCode} | [EXPERIMENTAL] SetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Set the V3 compliance rules attached to a portfolio. |
| [**updateComplianceTemplate**](ComplianceApi.md#updateComplianceTemplate) | **PUT** /api/compliance/templates/{scope}/{code} | [EARLY ACCESS] UpdateComplianceTemplate: Update a ComplianceRuleTemplate |
| [**upsertComplianceRule**](ComplianceApi.md#upsertComplianceRule) | **POST** /api/compliance/rules | [EARLY ACCESS] UpsertComplianceRule: Upsert a compliance rule. |
| [**upsertComplianceRuleGroupV3**](ComplianceApi.md#upsertComplianceRuleGroupV3) | **POST** /api/compliance/v3/rulegroups | [EXPERIMENTAL] UpsertComplianceRuleGroupV3: [EXPERIMENTAL] Upsert a V3 compliance rule group. |
| [**upsertComplianceRuleV3**](ComplianceApi.md#upsertComplianceRuleV3) | **POST** /api/compliance/v3/rules | [EXPERIMENTAL] UpsertComplianceRuleV3: [EXPERIMENTAL] Upsert a V3 compliance rule. |
| [**upsertComplianceRunSummary**](ComplianceApi.md#upsertComplianceRunSummary) | **POST** /api/compliance/runs/summary | [EARLY ACCESS] UpsertComplianceRunSummary: Upsert a compliance run summary. |
| [**validateComplianceRuleV3**](ComplianceApi.md#validateComplianceRuleV3) | **POST** /api/compliance/v3/rules/$validate | [EXPERIMENTAL] ValidateComplianceRuleV3: [EXPERIMENTAL] Validate a V3 compliance rule definition. |



## closeComplianceBreachesV3

> CloseComplianceBreachesV3Response closeComplianceBreachesV3(closeComplianceBreachesV3Request)

[EXPERIMENTAL] CloseComplianceBreachesV3: [EXPERIMENTAL] Close V3 compliance breaches.

Use this endpoint to close up to 500 post-trade compliance breaches, whatever their status, with an optional  reason recorded on each. A breach that is already closed is returned as it is, with its original reason. A  breach that cannot be closed is reported in the response and does not stop the others.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        CloseComplianceBreachesV3Request closeComplianceBreachesV3Request = new CloseComplianceBreachesV3Request(); // CloseComplianceBreachesV3Request | The breaches to close.
        try {
            // uncomment the below to set overrides at the request level
            // CloseComplianceBreachesV3Response result = apiInstance.closeComplianceBreachesV3(closeComplianceBreachesV3Request).execute(opts);

            CloseComplianceBreachesV3Response result = apiInstance.closeComplianceBreachesV3(closeComplianceBreachesV3Request).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#closeComplianceBreachesV3");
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
| **closeComplianceBreachesV3Request** | [**CloseComplianceBreachesV3Request**](CloseComplianceBreachesV3Request.md)| The breaches to close. | |

### Return type

[**CloseComplianceBreachesV3Response**](CloseComplianceBreachesV3Response.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The breaches closed, and those that could not be. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## createComplianceTemplate

> ComplianceRuleTemplate createComplianceTemplate(scope, createComplianceTemplateRequest)

[EARLY ACCESS] CreateComplianceTemplate: Create a Compliance Rule Template

Use this endpoint to create a compliance template.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The scope of the Compliance Rule Template.
        CreateComplianceTemplateRequest createComplianceTemplateRequest = new CreateComplianceTemplateRequest(); // CreateComplianceTemplateRequest | Request to create a compliance rule template.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleTemplate result = apiInstance.createComplianceTemplate(scope, createComplianceTemplateRequest).execute(opts);

            ComplianceRuleTemplate result = apiInstance.createComplianceTemplate(scope, createComplianceTemplateRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#createComplianceTemplate");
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
| **scope** | **String**| The scope of the Compliance Rule Template. | |
| **createComplianceTemplateRequest** | [**CreateComplianceTemplateRequest**](CreateComplianceTemplateRequest.md)| Request to create a compliance rule template. | |

### Return type

[**ComplianceRuleTemplate**](ComplianceRuleTemplate.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The newly created compliance rule template |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteComplianceRule

> DeletedEntityResponse deleteComplianceRule(scope, code)

[EARLY ACCESS] DeleteComplianceRule: Delete compliance rule.

Use this endpoint to delete a compliance rule. The rule will be recoverable for asat times earlier than the  delete time, but will otherwise appear to have never existed.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The compliance rule's scope.
        String code = "code_example"; // String | The compliance rule's code.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteComplianceRule(scope, code).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteComplianceRule(scope, code).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#deleteComplianceRule");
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
| **scope** | **String**| The compliance rule&#39;s scope. | |
| **code** | **String**| The compliance rule&#39;s code. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteComplianceRuleGroupV3

> DeletedEntityResponse deleteComplianceRuleGroupV3(scope, code)

[EXPERIMENTAL] DeleteComplianceRuleGroupV3: [EXPERIMENTAL] Delete a V3 compliance rule group.

Use this endpoint to delete a V3 compliance rule group.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The rule group's scope.
        String code = "code_example"; // String | The rule group's code.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteComplianceRuleGroupV3(scope, code).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteComplianceRuleGroupV3(scope, code).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#deleteComplianceRuleGroupV3");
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
| **scope** | **String**| The rule group&#39;s scope. | |
| **code** | **String**| The rule group&#39;s code. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The response from deleting a V3 compliance rule group. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteComplianceRuleV3

> DeletedEntityResponse deleteComplianceRuleV3(scope, code)

[EXPERIMENTAL] DeleteComplianceRuleV3: [EXPERIMENTAL] Delete a V3 compliance rule.

Use this endpoint to delete a V3 compliance rule.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The compliance rule's scope.
        String code = "code_example"; // String | The compliance rule's code.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteComplianceRuleV3(scope, code).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteComplianceRuleV3(scope, code).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#deleteComplianceRuleV3");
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
| **scope** | **String**| The compliance rule&#39;s scope. | |
| **code** | **String**| The compliance rule&#39;s code. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The response from deleting a V3 compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## deleteComplianceTemplate

> DeletedEntityResponse deleteComplianceTemplate(scope, code)

[EARLY ACCESS] DeleteComplianceTemplate: Delete a ComplianceRuleTemplate

Delete the compliance rule template uniquely defined by the scope and code.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The scope of the template to be deleted.
        String code = "code_example"; // String | The code of the template to be deleted.
        try {
            // uncomment the below to set overrides at the request level
            // DeletedEntityResponse result = apiInstance.deleteComplianceTemplate(scope, code).execute(opts);

            DeletedEntityResponse result = apiInstance.deleteComplianceTemplate(scope, code).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#deleteComplianceTemplate");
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
| **scope** | **String**| The scope of the template to be deleted. | |
| **code** | **String**| The code of the template to be deleted. | |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The response from deleting a compliance rule template. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## describeComplianceRuleV3

> ComplianceRuleV3DescribeResponse describeComplianceRuleV3(scope, code, asAt)

[EXPERIMENTAL] DescribeComplianceRuleV3: [EXPERIMENTAL] Describe a V3 compliance rule in plain English.

Use this endpoint to retrieve a plain-English description of a V3 compliance rule as a single  sentence. The sentence is empty for a rule the generator cannot fully express.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The compliance rule's scope.
        String code = "code_example"; // String | The compliance rule's code.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to retrieve the rule. Default: latest.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleV3DescribeResponse result = apiInstance.describeComplianceRuleV3(scope, code, asAt).execute(opts);

            ComplianceRuleV3DescribeResponse result = apiInstance.describeComplianceRuleV3(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#describeComplianceRuleV3");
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
| **scope** | **String**| The compliance rule&#39;s scope. | |
| **code** | **String**| The compliance rule&#39;s code. | |
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to retrieve the rule. Default: latest. | [optional] |

### Return type

[**ComplianceRuleV3DescribeResponse**](ComplianceRuleV3DescribeResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The plain-English description of the V3 compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceBreachV3

> ComplianceBreachV3Response getComplianceBreachV3(scope, code, asAt, propertyKeys)

[EXPERIMENTAL] GetComplianceBreachV3: [EXPERIMENTAL] Get a V3 compliance breach.

Use this endpoint to retrieve a single post-trade compliance breach, with every run that has seen it.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The breach's scope.
        String code = "code_example"; // String | The breach's code.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to retrieve the breach. Default: latest.
        List<String> propertyKeys = Arrays.asList(); // List<String> | Optional. A list of property keys from the 'ComplianceBreachV3' domain to decorate   onto the breach, in the format {domain}/{scope}/{code}.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceBreachV3Response result = apiInstance.getComplianceBreachV3(scope, code, asAt, propertyKeys).execute(opts);

            ComplianceBreachV3Response result = apiInstance.getComplianceBreachV3(scope, code, asAt, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceBreachV3");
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
| **scope** | **String**| The breach&#39;s scope. | |
| **code** | **String**| The breach&#39;s code. | |
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to retrieve the breach. Default: latest. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| Optional. A list of property keys from the &#39;ComplianceBreachV3&#39; domain to decorate   onto the breach, in the format {domain}/{scope}/{code}. | [optional] |

### Return type

[**ComplianceBreachV3Response**](ComplianceBreachV3Response.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested V3 compliance breach. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceRule

> ComplianceRuleResponse getComplianceRule(scope, code, asAt, propertyKeys)

[EARLY ACCESS] GetComplianceRule: Get compliance rule.

Use this endpoint to retrieve a single compliance rule.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The compliance rule's scope.
        String code = "code_example"; // String | The compliance rule's code.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. Asat time for query.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Compliance' domain to decorate onto the rule.   These must take the format {domain}/{scope}/{code}, for example 'Compliance/live/UCITS'.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleResponse result = apiInstance.getComplianceRule(scope, code, asAt, propertyKeys).execute(opts);

            ComplianceRuleResponse result = apiInstance.getComplianceRule(scope, code, asAt, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceRule");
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
| **scope** | **String**| The compliance rule&#39;s scope. | |
| **code** | **String**| The compliance rule&#39;s code. | |
| **asAt** | **OffsetDateTime**| Optional. Asat time for query. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Compliance&#39; domain to decorate onto the rule.   These must take the format {domain}/{scope}/{code}, for example &#39;Compliance/live/UCITS&#39;. | [optional] |

### Return type

[**ComplianceRuleResponse**](ComplianceRuleResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceRuleBreakdown

> ComplianceRuleResultV2WithContributions getComplianceRuleBreakdown(runScope, runCode, ruleScope, ruleCode)

[EARLY ACCESS] GetComplianceRuleBreakdown: Get the position-level breakdown for a single rule of a compliance run.

Specify a run scope and code from a previously run compliance check, and the scope and code of a rule within that run, to get the per-position contributions behind that rule&#39;s breakdown groups.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String runScope = "runScope_example"; // String | Required: Run Scope.
        String runCode = "runCode_example"; // String | Required: Run Code.
        String ruleScope = "ruleScope_example"; // String | Required: Rule Scope.
        String ruleCode = "ruleCode_example"; // String | Required: Rule Code.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleResultV2WithContributions result = apiInstance.getComplianceRuleBreakdown(runScope, runCode, ruleScope, ruleCode).execute(opts);

            ComplianceRuleResultV2WithContributions result = apiInstance.getComplianceRuleBreakdown(runScope, runCode, ruleScope, ruleCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceRuleBreakdown");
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
| **runScope** | **String**| Required: Run Scope. | |
| **runCode** | **String**| Required: Run Code. | |
| **ruleScope** | **String**| Required: Rule Scope. | |
| **ruleCode** | **String**| Required: Rule Code. | |

### Return type

[**ComplianceRuleResultV2WithContributions**](ComplianceRuleResultV2WithContributions.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The position-level breakdown for the requested rule of a compliance run. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceRuleGroupV3

> ComplianceRuleGroupV3Response getComplianceRuleGroupV3(scope, code, asAt)

[EXPERIMENTAL] GetComplianceRuleGroupV3: [EXPERIMENTAL] Get a V3 compliance rule group.

Use this endpoint to retrieve a single V3 compliance rule group.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The rule group's scope.
        String code = "code_example"; // String | The rule group's code.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to retrieve the rule group. Default: latest.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleGroupV3Response result = apiInstance.getComplianceRuleGroupV3(scope, code, asAt).execute(opts);

            ComplianceRuleGroupV3Response result = apiInstance.getComplianceRuleGroupV3(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceRuleGroupV3");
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
| **scope** | **String**| The rule group&#39;s scope. | |
| **code** | **String**| The rule group&#39;s code. | |
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to retrieve the rule group. Default: latest. | [optional] |

### Return type

[**ComplianceRuleGroupV3Response**](ComplianceRuleGroupV3Response.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested V3 compliance rule group. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceRuleResult

> ComplianceRuleResultV2 getComplianceRuleResult(runScope, runCode, ruleScope, ruleCode)

[EARLY ACCESS] GetComplianceRuleResult: Get detailed results for a specific rule within a compliance run.

Specify a run scope and code from a previously run compliance check, and the scope and code of a rule within that run, to get detailed results for that rule.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String runScope = "runScope_example"; // String | Required: Run Scope.
        String runCode = "runCode_example"; // String | Required: Run Code.
        String ruleScope = "ruleScope_example"; // String | Required: Rule Scope.
        String ruleCode = "ruleCode_example"; // String | Required: Rule Code.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleResultV2 result = apiInstance.getComplianceRuleResult(runScope, runCode, ruleScope, ruleCode).execute(opts);

            ComplianceRuleResultV2 result = apiInstance.getComplianceRuleResult(runScope, runCode, ruleScope, ruleCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceRuleResult");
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
| **runScope** | **String**| Required: Run Scope. | |
| **runCode** | **String**| Required: Run Code. | |
| **ruleScope** | **String**| Required: Rule Scope. | |
| **ruleCode** | **String**| Required: Rule Code. | |

### Return type

[**ComplianceRuleResultV2**](ComplianceRuleResultV2.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance run summary details for a specific rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceRuleV3

> ComplianceRuleV3Response getComplianceRuleV3(scope, code, asAt)

[EXPERIMENTAL] GetComplianceRuleV3: [EXPERIMENTAL] Get a V3 compliance rule.

Use this endpoint to retrieve a single V3 compliance rule.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The compliance rule's scope.
        String code = "code_example"; // String | The compliance rule's code.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to retrieve the rule. Default: latest.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleV3Response result = apiInstance.getComplianceRuleV3(scope, code, asAt).execute(opts);

            ComplianceRuleV3Response result = apiInstance.getComplianceRuleV3(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceRuleV3");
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
| **scope** | **String**| The compliance rule&#39;s scope. | |
| **code** | **String**| The compliance rule&#39;s code. | |
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to retrieve the rule. Default: latest. | [optional] |

### Return type

[**ComplianceRuleV3Response**](ComplianceRuleV3Response.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested V3 compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceRunV3

> ComplianceRunV3Info getComplianceRunV3(scope, code, asAt)

[EXPERIMENTAL] GetComplianceRunV3: [EXPERIMENTAL] Get a saved V3 compliance run.

Use this endpoint to retrieve a saved V3 compliance run. A Running run returns the portfolio outcomes saved so  far. Only the portfolios, and their outcomes, that the caller is entitled to read are returned. List the run&#39;s  portfolio results with ListComplianceRunV3PortfolioResults, filtering on its RunId.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The run's scope.
        String code = "code_example"; // String | The run's code.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to retrieve the run. Default: latest.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRunV3Info result = apiInstance.getComplianceRunV3(scope, code, asAt).execute(opts);

            ComplianceRunV3Info result = apiInstance.getComplianceRunV3(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceRunV3");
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
| **scope** | **String**| The run&#39;s scope. | |
| **code** | **String**| The run&#39;s code. | |
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to retrieve the run. Default: latest. | [optional] |

### Return type

[**ComplianceRunV3Info**](ComplianceRunV3Info.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The saved V3 compliance run. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceRunV3RuleBreakdown

> ComplianceRunV3RuleBreakdown getComplianceRunV3RuleBreakdown(runScope, runCode, portfolioScope, portfolioCode, ruleScope, ruleCode, groupKey, includeExcluded)

[EXPERIMENTAL] GetComplianceRunV3RuleBreakdown: [EXPERIMENTAL] Get the breakdown of a V3 compliance rule for a portfolio in a run.

Use this endpoint to see what one rule did for one portfolio in a run: each group with its value, its limits and  the items in it, what each item contributed, and each item the rule left out and why. Every group and item has a  plain-English sentence explaining it. Supply groupKey to see one group only, and includeExcluded&#x3D;false to leave  out the excluded items. A run saved before breakdowns were recorded, or a portfolio that errored, has no  breakdown. The caller must be entitled to read the portfolio, its result, the rule and the properties the rule read.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String runScope = "runScope_example"; // String | The run's scope.
        String runCode = "runCode_example"; // String | The run's code.
        String portfolioScope = "portfolioScope_example"; // String | The portfolio's scope.
        String portfolioCode = "portfolioCode_example"; // String | The portfolio's code.
        String ruleScope = "ruleScope_example"; // String | The rule's scope.
        String ruleCode = "ruleCode_example"; // String | The rule's code.
        String groupKey = "groupKey_example"; // String | Optional. Only this group, as the portfolio result's groupKey names it. Excluded items are then left out.
        Boolean includeExcluded = true; // Boolean | Optional. Whether to include the items the rule left out. Default: true.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRunV3RuleBreakdown result = apiInstance.getComplianceRunV3RuleBreakdown(runScope, runCode, portfolioScope, portfolioCode, ruleScope, ruleCode, groupKey, includeExcluded).execute(opts);

            ComplianceRunV3RuleBreakdown result = apiInstance.getComplianceRunV3RuleBreakdown(runScope, runCode, portfolioScope, portfolioCode, ruleScope, ruleCode, groupKey, includeExcluded).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceRunV3RuleBreakdown");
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
| **runScope** | **String**| The run&#39;s scope. | |
| **runCode** | **String**| The run&#39;s code. | |
| **portfolioScope** | **String**| The portfolio&#39;s scope. | |
| **portfolioCode** | **String**| The portfolio&#39;s code. | |
| **ruleScope** | **String**| The rule&#39;s scope. | |
| **ruleCode** | **String**| The rule&#39;s code. | |
| **groupKey** | **String**| Optional. Only this group, as the portfolio result&#39;s groupKey names it. Excluded items are then left out. | [optional] |
| **includeExcluded** | **Boolean**| Optional. Whether to include the items the rule left out. Default: true. | [optional] |

### Return type

[**ComplianceRunV3RuleBreakdown**](ComplianceRunV3RuleBreakdown.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The breakdown of the rule for the portfolio in the run. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceTemplate

> ComplianceTemplate getComplianceTemplate(scope, code, asAt)

[EARLY ACCESS] GetComplianceTemplate: Get the requested compliance template.

Use this endpoint to fetch a specific compliance template.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | Scope of TemplateID
        String code = "code_example"; // String | Code of TemplateID
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The time at which to get results from. Default : latest
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceTemplate result = apiInstance.getComplianceTemplate(scope, code, asAt).execute(opts);

            ComplianceTemplate result = apiInstance.getComplianceTemplate(scope, code, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceTemplate");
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
| **scope** | **String**| Scope of TemplateID | |
| **code** | **String**| Code of TemplateID | |
| **asAt** | **OffsetDateTime**| Optional. The time at which to get results from. Default : latest | [optional] |

### Return type

[**ComplianceTemplate**](ComplianceTemplate.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance template. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getComplianceV3PortfolioAssignment

> ComplianceV3PortfolioAssignmentResponse getComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, asAt)

[EXPERIMENTAL] GetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Get the V3 compliance rules attached to a portfolio.

Use this endpoint to retrieve the ids of the V3 compliance rules attached to a portfolio. The caller must be  entitled to read the portfolio.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String portfolioScope = "portfolioScope_example"; // String | The portfolio's scope.
        String portfolioCode = "portfolioCode_example"; // String | The portfolio's code.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to retrieve the attached rules. Default: latest.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceV3PortfolioAssignmentResponse result = apiInstance.getComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, asAt).execute(opts);

            ComplianceV3PortfolioAssignmentResponse result = apiInstance.getComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getComplianceV3PortfolioAssignment");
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
| **portfolioScope** | **String**| The portfolio&#39;s scope. | |
| **portfolioCode** | **String**| The portfolio&#39;s code. | |
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to retrieve the attached rules. Default: latest. | [optional] |

### Return type

[**ComplianceV3PortfolioAssignmentResponse**](ComplianceV3PortfolioAssignmentResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The V3 compliance rules attached to the portfolio. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getDecoratedComplianceRunSummary

> DecoratedComplianceRunSummary getDecoratedComplianceRunSummary(scope, code, propertyKeys)

[EARLY ACCESS] GetDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run.

Specify a run scope and code from a previously run compliance check to get an overview of result details.  portfolioResultsAvailable says whether the run recorded per-portfolio results; to get them, use  GetFilteredDecoratedComplianceRunSummary with includePortfolioResults.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | Required: Run Scope.
        String code = "code_example"; // String | Required: Run Code.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Compliance' domain to decorate onto each rule result.   These must take the format {domain}/{scope}/{code}, for example 'Compliance/live/UCITS'.
        try {
            // uncomment the below to set overrides at the request level
            // DecoratedComplianceRunSummary result = apiInstance.getDecoratedComplianceRunSummary(scope, code, propertyKeys).execute(opts);

            DecoratedComplianceRunSummary result = apiInstance.getDecoratedComplianceRunSummary(scope, code, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getDecoratedComplianceRunSummary");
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
| **scope** | **String**| Required: Run Scope. | |
| **code** | **String**| Required: Run Code. | |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Compliance&#39; domain to decorate onto each rule result.   These must take the format {domain}/{scope}/{code}, for example &#39;Compliance/live/UCITS&#39;. | [optional] |

### Return type

[**DecoratedComplianceRunSummary**](DecoratedComplianceRunSummary.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance run details. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getFilteredDecoratedComplianceRunSummary

> DecoratedComplianceRunSummary getFilteredDecoratedComplianceRunSummary(decoratedComplianceRunSummaryRequest)

[EARLY ACCESS] GetFilteredDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run, optionally restricted to a set of portfolios or portfolio groups.

Specify a run scope and code from a previously run compliance check to get an overview of result details.  Supply an optional list of portfolios and/or portfolio groups to return only the rule results for them;  portfolio groups are expanded to their member portfolios (including nested groups). An empty or omitted list  returns the full, unfiltered summary.  For a run that records per-portfolio results (portfolioResultsAvailable is true), a rule is kept when it was  assigned to or measured on a filtered portfolio, whatever its status. For an earlier run, a rule is kept when a  filtered portfolio is among its affected portfolios.  Set includePortfolioResults to return each rule&#39;s status for every portfolio it was assigned to in  portfolioResults, limited to the filtered portfolios when the request filters. It is left out otherwise, as it  grows with the number of rules and portfolios.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        DecoratedComplianceRunSummaryRequest decoratedComplianceRunSummaryRequest = new DecoratedComplianceRunSummaryRequest(); // DecoratedComplianceRunSummaryRequest | The run to summarise, the optional portfolio/portfolio-group filter, and the property keys to decorate.
        try {
            // uncomment the below to set overrides at the request level
            // DecoratedComplianceRunSummary result = apiInstance.getFilteredDecoratedComplianceRunSummary(decoratedComplianceRunSummaryRequest).execute(opts);

            DecoratedComplianceRunSummary result = apiInstance.getFilteredDecoratedComplianceRunSummary(decoratedComplianceRunSummaryRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getFilteredDecoratedComplianceRunSummary");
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
| **decoratedComplianceRunSummaryRequest** | [**DecoratedComplianceRunSummaryRequest**](DecoratedComplianceRunSummaryRequest.md)| The run to summarise, the optional portfolio/portfolio-group filter, and the property keys to decorate. | [optional] |

### Return type

[**DecoratedComplianceRunSummary**](DecoratedComplianceRunSummary.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance run details. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## getLatestComplianceRunV3PortfolioResult

> ComplianceRunV3PortfolioResultInfo getLatestComplianceRunV3PortfolioResult(portfolioScope, portfolioCode, asAt, instigatedFrom, instigatedTo)

[EXPERIMENTAL] GetLatestComplianceRunV3PortfolioResult: [EXPERIMENTAL] Get the latest Standard pre-trade V3 compliance result for a portfolio.

Use this endpoint to retrieve a portfolio&#39;s most recently instigated saved result of a Standard pre-trade run.  Test and post-trade runs are ignored. Supply instigatedFrom and instigatedTo to bound when the run was started.  The caller must be entitled to read both the portfolio and its results.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String portfolioScope = "portfolioScope_example"; // String | The portfolio's scope.
        String portfolioCode = "portfolioCode_example"; // String | The portfolio's code.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to retrieve the result. Default: latest.
        OffsetDateTime instigatedFrom = OffsetDateTime.now(); // OffsetDateTime | Optional. Only consider runs started at or after this datetime.
        OffsetDateTime instigatedTo = OffsetDateTime.now(); // OffsetDateTime | Optional. Only consider runs started at or before this datetime.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRunV3PortfolioResultInfo result = apiInstance.getLatestComplianceRunV3PortfolioResult(portfolioScope, portfolioCode, asAt, instigatedFrom, instigatedTo).execute(opts);

            ComplianceRunV3PortfolioResultInfo result = apiInstance.getLatestComplianceRunV3PortfolioResult(portfolioScope, portfolioCode, asAt, instigatedFrom, instigatedTo).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#getLatestComplianceRunV3PortfolioResult");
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
| **portfolioScope** | **String**| The portfolio&#39;s scope. | |
| **portfolioCode** | **String**| The portfolio&#39;s code. | |
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to retrieve the result. Default: latest. | [optional] |
| **instigatedFrom** | **OffsetDateTime**| Optional. Only consider runs started at or after this datetime. | [optional] |
| **instigatedTo** | **OffsetDateTime**| Optional. Only consider runs started at or before this datetime. | [optional] |

### Return type

[**ComplianceRunV3PortfolioResultInfo**](ComplianceRunV3PortfolioResultInfo.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The portfolio&#39;s latest Standard pre-trade V3 compliance result. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listComplianceBreachesV3

> PagedResourceListOfComplianceBreachV3Response listComplianceBreachesV3(asAt, includeClosed, fromEffectiveAt, toEffectiveAt, page, sortBy, limit, filter, propertyKeys)

[EXPERIMENTAL] ListComplianceBreachesV3: [EXPERIMENTAL] List V3 compliance breaches.

Use this endpoint to list the post-trade compliance breaches in the client&#39;s scopes, with every run that has  seen each one. Closed breaches are left out unless includeClosed is true. Supports pagination.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to list the breaches. Default: latest.
        Boolean includeClosed = false; // Boolean | Optional. Whether to include closed breaches. Default: false.
        OffsetDateTime fromEffectiveAt = OffsetDateTime.now(); // OffsetDateTime | Optional. Only breaches first raised at or after this datetime.
        OffsetDateTime toEffectiveAt = OffsetDateTime.now(); // OffsetDateTime | Optional. Only breaches first raised at or before this datetime.
        String page = "page_example"; // String | Optional. The pagination token from a previous call. If supplied, asAt, includeClosed,   fromEffectiveAt, toEffectiveAt, filter and sortBy must be the same as on the original request.
        List<String> sortBy = Arrays.asList(); // List<String> | Optional. A list of field names to sort by, each suffixed by \" ASC\" or \" DESC\".
        Integer limit = 56; // Integer | Optional. When paginating, limit the number of returned results to this many.
        String filter = "filter_example"; // String | Optional. Expression to filter the result set, for example on portfolioId, ruleId,   status or type. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        List<String> propertyKeys = Arrays.asList(); // List<String> | Optional. A list of property keys from the 'ComplianceBreachV3' domain to decorate   onto each breach, in the format {domain}/{scope}/{code}. They are not carried in the pagination token, so must   be supplied again with each page.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfComplianceBreachV3Response result = apiInstance.listComplianceBreachesV3(asAt, includeClosed, fromEffectiveAt, toEffectiveAt, page, sortBy, limit, filter, propertyKeys).execute(opts);

            PagedResourceListOfComplianceBreachV3Response result = apiInstance.listComplianceBreachesV3(asAt, includeClosed, fromEffectiveAt, toEffectiveAt, page, sortBy, limit, filter, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#listComplianceBreachesV3");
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
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to list the breaches. Default: latest. | [optional] |
| **includeClosed** | **Boolean**| Optional. Whether to include closed breaches. Default: false. | [optional] [default to false] |
| **fromEffectiveAt** | **OffsetDateTime**| Optional. Only breaches first raised at or after this datetime. | [optional] |
| **toEffectiveAt** | **OffsetDateTime**| Optional. Only breaches first raised at or before this datetime. | [optional] |
| **page** | **String**| Optional. The pagination token from a previous call. If supplied, asAt, includeClosed,   fromEffectiveAt, toEffectiveAt, filter and sortBy must be the same as on the original request. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| Optional. A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] |
| **limit** | **Integer**| Optional. When paginating, limit the number of returned results to this many. | [optional] |
| **filter** | **String**| Optional. Expression to filter the result set, for example on portfolioId, ruleId,   status or type. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| Optional. A list of property keys from the &#39;ComplianceBreachV3&#39; domain to decorate   onto each breach, in the format {domain}/{scope}/{code}. They are not carried in the pagination token, so must   be supplied again with each page. | [optional] |

### Return type

[**PagedResourceListOfComplianceBreachV3Response**](PagedResourceListOfComplianceBreachV3Response.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of V3 compliance breaches. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listComplianceRules

> PagedResourceListOfComplianceRuleResponse listComplianceRules(asAt, page, limit, filter, propertyKeys)

[EARLY ACCESS] ListComplianceRules: List compliance rules.

Use this endpoint to retrieve all compliance rules, or a subset defined by an optional filter.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. Asat time.
        String page = "page_example"; // String | Optional. Pagination token.
        Integer limit = 56; // Integer | Optional. Entries per page.
        String filter = "filter_example"; // String | Optional. Filter.
        List<String> propertyKeys = Arrays.asList(); // List<String> | A list of property keys from the 'Compliance' domain to decorate onto each rule.   These must take the format {domain}/{scope}/{code}, for example 'Compliance/live/UCITS'. If not provided will return all the entitled properties for each rule.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfComplianceRuleResponse result = apiInstance.listComplianceRules(asAt, page, limit, filter, propertyKeys).execute(opts);

            PagedResourceListOfComplianceRuleResponse result = apiInstance.listComplianceRules(asAt, page, limit, filter, propertyKeys).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#listComplianceRules");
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
| **asAt** | **OffsetDateTime**| Optional. Asat time. | [optional] |
| **page** | **String**| Optional. Pagination token. | [optional] |
| **limit** | **Integer**| Optional. Entries per page. | [optional] |
| **filter** | **String**| Optional. Filter. | [optional] |
| **propertyKeys** | [**List&lt;String&gt;**](String.md)| A list of property keys from the &#39;Compliance&#39; domain to decorate onto each rule.   These must take the format {domain}/{scope}/{code}, for example &#39;Compliance/live/UCITS&#39;. If not provided will return all the entitled properties for each rule. | [optional] |

### Return type

[**PagedResourceListOfComplianceRuleResponse**](PagedResourceListOfComplianceRuleResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of compliance rules. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listComplianceRulesV3

> PagedResourceListOfComplianceRuleV3Response listComplianceRulesV3(asAt, page, limit, filter, sortBy)

[EXPERIMENTAL] ListComplianceRulesV3: [EXPERIMENTAL] List V3 compliance rules.

Use this endpoint to retrieve the V3 compliance rules in the client&#39;s scopes.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to list rules. Default: latest.
        String page = "page_example"; // String | Optional. The pagination token from a previous call.
        Integer limit = 56; // Integer | Optional. When paginating, limit the number of returned results to this many.
        String filter = "filter_example"; // String | Not yet supported on this experimental endpoint; supplying a filter returns a 400.
        List<String> sortBy = Arrays.asList(); // List<String> | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\".
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfComplianceRuleV3Response result = apiInstance.listComplianceRulesV3(asAt, page, limit, filter, sortBy).execute(opts);

            PagedResourceListOfComplianceRuleV3Response result = apiInstance.listComplianceRulesV3(asAt, page, limit, filter, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#listComplianceRulesV3");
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
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to list rules. Default: latest. | [optional] |
| **page** | **String**| Optional. The pagination token from a previous call. | [optional] |
| **limit** | **Integer**| Optional. When paginating, limit the number of returned results to this many. | [optional] |
| **filter** | **String**| Not yet supported on this experimental endpoint; supplying a filter returns a 400. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot;. | [optional] |

### Return type

[**PagedResourceListOfComplianceRuleV3Response**](PagedResourceListOfComplianceRuleV3Response.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of V3 compliance rules. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listComplianceRunV3PortfolioResults

> PagedResourceListOfComplianceRunV3PortfolioResultInfo listComplianceRunV3PortfolioResults(asAt, page, limit, filter, sortBy)

[EXPERIMENTAL] ListComplianceRunV3PortfolioResults: [EXPERIMENTAL] List saved V3 compliance run portfolio results.

Use this endpoint to list saved V3 compliance run portfolio results across runs, newest first by default. Only  the results the caller is entitled to read, of portfolios the caller is entitled to read, are returned.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to list the results. Default: latest.
        String page = "page_example"; // String | Optional. The pagination token from a previous call.
        Integer limit = 56; // Integer | Optional. When paginating, limit the number of returned results to this many.
        String filter = "filter_example"; // String | Optional. Expression to filter the results on RunId, PortfolioId, RunType, Schedule, Outcome,   EvaluationEffectiveAt, EvaluationAsAt, InstigatedAt or Id.
        List<String> sortBy = Arrays.asList(); // List<String> | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\". Default: InstigatedAt DESC.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfComplianceRunV3PortfolioResultInfo result = apiInstance.listComplianceRunV3PortfolioResults(asAt, page, limit, filter, sortBy).execute(opts);

            PagedResourceListOfComplianceRunV3PortfolioResultInfo result = apiInstance.listComplianceRunV3PortfolioResults(asAt, page, limit, filter, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#listComplianceRunV3PortfolioResults");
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
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to list the results. Default: latest. | [optional] |
| **page** | **String**| Optional. The pagination token from a previous call. | [optional] |
| **limit** | **Integer**| Optional. When paginating, limit the number of returned results to this many. | [optional] |
| **filter** | **String**| Optional. Expression to filter the results on RunId, PortfolioId, RunType, Schedule, Outcome,   EvaluationEffectiveAt, EvaluationAsAt, InstigatedAt or Id. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot;. Default: InstigatedAt DESC. | [optional] |

### Return type

[**PagedResourceListOfComplianceRunV3PortfolioResultInfo**](PagedResourceListOfComplianceRunV3PortfolioResultInfo.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of saved V3 compliance run portfolio results. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listComplianceRuns

> PagedResourceListOfComplianceRunInfoV2 listComplianceRuns(asAt, page, limit, filter, sortBy)

[EARLY ACCESS] ListComplianceRuns: List historical compliance run identifiers.

Lists RunIds of prior compliance runs, or a subset with a filter.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The time at which to get results from. Default : latest
        String page = "page_example"; // String | Optional. The pagination token to use to continue listing compliance runs from a previous call to list compliance runs.   This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields   must not have changed since the original request.
        Integer limit = 56; // Integer | Optional. When paginating, limit the number of returned results to this many.
        String filter = "filter_example"; // String | Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\"
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfComplianceRunInfoV2 result = apiInstance.listComplianceRuns(asAt, page, limit, filter, sortBy).execute(opts);

            PagedResourceListOfComplianceRunInfoV2 result = apiInstance.listComplianceRuns(asAt, page, limit, filter, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#listComplianceRuns");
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
| **asAt** | **OffsetDateTime**| Optional. The time at which to get results from. Default : latest | [optional] |
| **page** | **String**| Optional. The pagination token to use to continue listing compliance runs from a previous call to list compliance runs.   This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields   must not have changed since the original request. | [optional] |
| **limit** | **Integer**| Optional. When paginating, limit the number of returned results to this many. | [optional] |
| **filter** | **String**| Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot; | [optional] |

### Return type

[**PagedResourceListOfComplianceRunInfoV2**](PagedResourceListOfComplianceRunInfoV2.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of previous compliance RunIds |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listComplianceRunsV3

> PagedResourceListOfComplianceRunV3Info listComplianceRunsV3(asAt, page, limit, filter, sortBy, portfolioScope, portfolioCode)

[EXPERIMENTAL] ListComplianceRunsV3: [EXPERIMENTAL] List saved V3 compliance runs.

Use this endpoint to list saved V3 compliance runs, newest first by default. Each run shows only the portfolios,  and their outcomes, that the caller is entitled to read. Supply both portfolioScope and portfolioCode to list  only the runs that cover that portfolio, which returns none if the caller is not entitled to read the portfolio;  filter on Status as well to find its in-progress runs.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to list the runs. Default: latest.
        String page = "page_example"; // String | Optional. The pagination token from a previous call.
        Integer limit = 56; // Integer | Optional. When paginating, limit the number of returned results to this many.
        String filter = "filter_example"; // String | Optional. Expression to filter the runs on RunType, Schedule, Status, InstigatedBy,   EvaluationEffectiveAt, EvaluationAsAt, InstigatedAt, CompletedAt or Id.
        List<String> sortBy = Arrays.asList(); // List<String> | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\". Default: InstigatedAt DESC.
        String portfolioScope = "portfolioScope_example"; // String | Optional. With portfolioCode, list only the runs that cover this portfolio.
        String portfolioCode = "portfolioCode_example"; // String | Optional. With portfolioScope, list only the runs that cover this portfolio.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfComplianceRunV3Info result = apiInstance.listComplianceRunsV3(asAt, page, limit, filter, sortBy, portfolioScope, portfolioCode).execute(opts);

            PagedResourceListOfComplianceRunV3Info result = apiInstance.listComplianceRunsV3(asAt, page, limit, filter, sortBy, portfolioScope, portfolioCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#listComplianceRunsV3");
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
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to list the runs. Default: latest. | [optional] |
| **page** | **String**| Optional. The pagination token from a previous call. | [optional] |
| **limit** | **Integer**| Optional. When paginating, limit the number of returned results to this many. | [optional] |
| **filter** | **String**| Optional. Expression to filter the runs on RunType, Schedule, Status, InstigatedBy,   EvaluationEffectiveAt, EvaluationAsAt, InstigatedAt, CompletedAt or Id. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot;. Default: InstigatedAt DESC. | [optional] |
| **portfolioScope** | **String**| Optional. With portfolioCode, list only the runs that cover this portfolio. | [optional] |
| **portfolioCode** | **String**| Optional. With portfolioScope, list only the runs that cover this portfolio. | [optional] |

### Return type

[**PagedResourceListOfComplianceRunV3Info**](PagedResourceListOfComplianceRunV3Info.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of saved V3 compliance runs. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listComplianceTemplates

> PagedResourceListOfComplianceTemplate listComplianceTemplates(asAt, page, limit, filter)

[EARLY ACCESS] ListComplianceTemplates: List compliance templates.

Use this endpoint to fetch a list of all available compliance template ids, or a subset using a filter.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The time at which to get results from. Default : latest
        String page = "page_example"; // String | Optional. The pagination token to use to continue listing compliance runs from a previous call to list compliance runs.   This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields   must not have changed since the original request.
        Integer limit = 56; // Integer | Optional. When paginating, limit the number of returned results to this many.
        String filter = "filter_example"; // String | Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfComplianceTemplate result = apiInstance.listComplianceTemplates(asAt, page, limit, filter).execute(opts);

            PagedResourceListOfComplianceTemplate result = apiInstance.listComplianceTemplates(asAt, page, limit, filter).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#listComplianceTemplates");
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
| **asAt** | **OffsetDateTime**| Optional. The time at which to get results from. Default : latest | [optional] |
| **page** | **String**| Optional. The pagination token to use to continue listing compliance runs from a previous call to list compliance runs.   This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields   must not have changed since the original request. | [optional] |
| **limit** | **Integer**| Optional. When paginating, limit the number of returned results to this many. | [optional] |
| **filter** | **String**| Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |

### Return type

[**PagedResourceListOfComplianceTemplate**](PagedResourceListOfComplianceTemplate.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of compliance templates available. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## listOrderBreachHistory

> PagedResourceListOfOrderBreachHistory listOrderBreachHistory(asAt, page, limit, filter, sortBy)

[EARLY ACCESS] ListOrderBreachHistory: List Historical Order Breaches.

Lists Order Ids and Run Ids of prior compliance runs, with the breached Rules Ids specified, or a subset with a filter.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The time at which to get results from. Default : latest
        String page = "page_example"; // String | Optional. The pagination token to use to continue listing historical order breaches from a previous call to list historical order breaches.   This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields   must not have changed since the original request.
        Integer limit = 56; // Integer | Optional. When paginating, limit the number of returned results to this many.
        String filter = "filter_example"; // String | Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid.
        List<String> sortBy = Arrays.asList(); // List<String> | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\"
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfOrderBreachHistory result = apiInstance.listOrderBreachHistory(asAt, page, limit, filter, sortBy).execute(opts);

            PagedResourceListOfOrderBreachHistory result = apiInstance.listOrderBreachHistory(asAt, page, limit, filter, sortBy).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#listOrderBreachHistory");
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
| **asAt** | **OffsetDateTime**| Optional. The time at which to get results from. Default : latest | [optional] |
| **page** | **String**| Optional. The pagination token to use to continue listing historical order breaches from a previous call to list historical order breaches.   This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields   must not have changed since the original request. | [optional] |
| **limit** | **Integer**| Optional. When paginating, limit the number of returned results to this many. | [optional] |
| **filter** | **String**| Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](String.md)| Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot; | [optional] |

### Return type

[**PagedResourceListOfOrderBreachHistory**](PagedResourceListOfOrderBreachHistory.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of previous order breaches |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## markComplianceRunV3Incomplete

> ComplianceRunV3Info markComplianceRunV3Incomplete(scope, code, markComplianceRunV3IncompleteRequest)

[EXPERIMENTAL] MarkComplianceRunV3Incomplete: [EXPERIMENTAL] Mark a stalled V3 compliance run Incomplete.

Use this endpoint to end a Pending or Running run that is no longer being evaluated, recording why. The results  saved for it are kept, and its portfolio outcomes show which portfolios finished. A run that has already ended  is refused.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The run's scope.
        String code = "code_example"; // String | The run's code.
        MarkComplianceRunV3IncompleteRequest markComplianceRunV3IncompleteRequest = new MarkComplianceRunV3IncompleteRequest(); // MarkComplianceRunV3IncompleteRequest | Why the run is marked Incomplete.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRunV3Info result = apiInstance.markComplianceRunV3Incomplete(scope, code, markComplianceRunV3IncompleteRequest).execute(opts);

            ComplianceRunV3Info result = apiInstance.markComplianceRunV3Incomplete(scope, code, markComplianceRunV3IncompleteRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#markComplianceRunV3Incomplete");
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
| **scope** | **String**| The run&#39;s scope. | |
| **code** | **String**| The run&#39;s code. | |
| **markComplianceRunV3IncompleteRequest** | [**MarkComplianceRunV3IncompleteRequest**](MarkComplianceRunV3IncompleteRequest.md)| Why the run is marked Incomplete. | |

### Return type

[**ComplianceRunV3Info**](ComplianceRunV3Info.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The run, marked Incomplete. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## resolveComplianceV3PortfolioRules

> ComplianceV3ResolvedPortfolioRulesResponse resolveComplianceV3PortfolioRules(portfolioScope, portfolioCode, asAt)

[EXPERIMENTAL] ResolveComplianceV3PortfolioRules: [EXPERIMENTAL] Resolve the V3 compliance rules that apply to a portfolio.

Use this endpoint to retrieve each V3 compliance rule that applies to a portfolio, once, with its definition and  how it came to apply. A rule attached to the portfolio that no longer exists is left out. The caller must be  entitled to read the portfolio.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String portfolioScope = "portfolioScope_example"; // String | The portfolio's scope.
        String portfolioCode = "portfolioCode_example"; // String | The portfolio's code.
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | Optional. The asAt datetime at which to resolve the rules. Default: latest.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceV3ResolvedPortfolioRulesResponse result = apiInstance.resolveComplianceV3PortfolioRules(portfolioScope, portfolioCode, asAt).execute(opts);

            ComplianceV3ResolvedPortfolioRulesResponse result = apiInstance.resolveComplianceV3PortfolioRules(portfolioScope, portfolioCode, asAt).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#resolveComplianceV3PortfolioRules");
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
| **portfolioScope** | **String**| The portfolio&#39;s scope. | |
| **portfolioCode** | **String**| The portfolio&#39;s code. | |
| **asAt** | **OffsetDateTime**| Optional. The asAt datetime at which to resolve the rules. Default: latest. | [optional] |

### Return type

[**ComplianceV3ResolvedPortfolioRulesResponse**](ComplianceV3ResolvedPortfolioRulesResponse.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The V3 compliance rules that apply to the portfolio. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## runCompliance

> ComplianceRunInfoV2 runCompliance(runScope, ruleScope, isPreTrade, recipeIdScope, recipeIdCode)

[EARLY ACCESS] RunCompliance: Run a compliance check.

Use this endpoint to run a compliance check using rules from a specific scope.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String runScope = "runScope_example"; // String | Required: Scope to save the run results in.
        String ruleScope = "ruleScope_example"; // String | Required: Scope from which to select rules to be run.
        Boolean isPreTrade = true; // Boolean | Required: Boolean flag indicating if a run should be PreTrade (Including orders). For post-trade only, set to false
        String recipeIdScope = "recipeIdScope_example"; // String | Required: the scope of the recipe to be used
        String recipeIdCode = "recipeIdCode_example"; // String | Required: The code of the recipe to be used. If left blank, the default recipe will be used.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRunInfoV2 result = apiInstance.runCompliance(runScope, ruleScope, isPreTrade, recipeIdScope, recipeIdCode).execute(opts);

            ComplianceRunInfoV2 result = apiInstance.runCompliance(runScope, ruleScope, isPreTrade, recipeIdScope, recipeIdCode).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#runCompliance");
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
| **runScope** | **String**| Required: Scope to save the run results in. | |
| **ruleScope** | **String**| Required: Scope from which to select rules to be run. | |
| **isPreTrade** | **Boolean**| Required: Boolean flag indicating if a run should be PreTrade (Including orders). For post-trade only, set to false | |
| **recipeIdScope** | **String**| Required: the scope of the recipe to be used | |
| **recipeIdCode** | **String**| Required: The code of the recipe to be used. If left blank, the default recipe will be used. | |

### Return type

[**ComplianceRunInfoV2**](ComplianceRunInfoV2.md)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The identifying information of a compliance run |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## runCompliancePreview

> ComplianceRunInfoV2 runCompliancePreview(runScope, ruleScope, recipeIdScope, recipeIdCode, complianceRunConfiguration)

[EARLY ACCESS] RunCompliancePreview: Run a compliance check.

Use this endpoint to run a compliance check using rules from a specific scope.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String runScope = "runScope_example"; // String | Required: Scope to save the run results in.
        String ruleScope = "ruleScope_example"; // String | Required: Scope from which to select rules to be run.
        String recipeIdScope = "recipeIdScope_example"; // String | Required: the scope of the recipe to be used
        String recipeIdCode = "recipeIdCode_example"; // String | Required: The code of the recipe to be used. If left blank, the default recipe will be used.
        ComplianceRunConfiguration complianceRunConfiguration = new ComplianceRunConfiguration(); // ComplianceRunConfiguration | Configuration options for the compliance run.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRunInfoV2 result = apiInstance.runCompliancePreview(runScope, ruleScope, recipeIdScope, recipeIdCode, complianceRunConfiguration).execute(opts);

            ComplianceRunInfoV2 result = apiInstance.runCompliancePreview(runScope, ruleScope, recipeIdScope, recipeIdCode, complianceRunConfiguration).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#runCompliancePreview");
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
| **runScope** | **String**| Required: Scope to save the run results in. | |
| **ruleScope** | **String**| Required: Scope from which to select rules to be run. | |
| **recipeIdScope** | **String**| Required: the scope of the recipe to be used | |
| **recipeIdCode** | **String**| Required: The code of the recipe to be used. If left blank, the default recipe will be used. | |
| **complianceRunConfiguration** | [**ComplianceRunConfiguration**](ComplianceRunConfiguration.md)| Configuration options for the compliance run. | [optional] |

### Return type

[**ComplianceRunInfoV2**](ComplianceRunInfoV2.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The identifying information of a compliance run |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## runComplianceV3Standard

> ComplianceRunV3Info runComplianceV3Standard(runStandardComplianceV3Request)

[EXPERIMENTAL] RunComplianceV3Standard: [EXPERIMENTAL] Start a Standard run of one or more individual portfolios against the V3 compliance rules  attached to each.

Use this endpoint to evaluate each of one or more individual portfolios on its own against the V3 compliance  rules attached to it at the evaluation asAt, valuing holdings with the supplied recipe. The Schedule picks a  pre-trade run, which includes each portfolio&#39;s live order flow, or a post-trade run, and only the rules whose  schedule includes it are evaluated. An attached rule that is not active is skipped. A portfolio with no rules  attached gets a Success result with no rule results. The run is saved Pending and evaluated in the background:  poll GetComplianceRunV3 for its progress, and list each portfolio&#39;s result with  ListComplianceRunV3PortfolioResults as it is saved. A portfolio whose attached rules cannot be read gets an  Errored result and the others carry on. A post-trade run with neither EvaluationEffectiveAt nor EvaluationAsAt  given raises and updates the portfolios&#39; breaches; any other run leaves them as they are.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        RunStandardComplianceV3Request runStandardComplianceV3Request = new RunStandardComplianceV3Request(); // RunStandardComplianceV3Request | The portfolios to run, the recipe, the schedule, and optionally the run's scope and the   datetimes to evaluate at.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRunV3Info result = apiInstance.runComplianceV3Standard(runStandardComplianceV3Request).execute(opts);

            ComplianceRunV3Info result = apiInstance.runComplianceV3Standard(runStandardComplianceV3Request).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#runComplianceV3Standard");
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
| **runStandardComplianceV3Request** | [**RunStandardComplianceV3Request**](RunStandardComplianceV3Request.md)| The portfolios to run, the recipe, the schedule, and optionally the run&#39;s scope and the   datetimes to evaluate at. | |

### Return type

[**ComplianceRunV3Info**](ComplianceRunV3Info.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | The run as created, Pending. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## runComplianceV3Test

> ComplianceRunV3Info runComplianceV3Test(runComplianceV3Request)

[EXPERIMENTAL] RunComplianceV3Test: [EXPERIMENTAL] Start a Test run of V3 compliance rules against one or more individual portfolios.

Use this endpoint to evaluate one or more V3 compliance rules against one or more individual portfolios, each  evaluated on its own, valuing holdings with the supplied recipe. The Schedule picks a pre-trade run, which  includes each portfolio&#39;s live order flow, or a post-trade run, and only the rules whose schedule includes it are  evaluated. The run is saved Pending and evaluated in the background: poll GetComplianceRunV3 for its progress,  and list each portfolio&#39;s result with ListComplianceRunV3PortfolioResults as it is saved. A Test run never reads  the portfolios&#39; attached rules, raises no breach and affects no order.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        RunComplianceV3Request runComplianceV3Request = new RunComplianceV3Request(); // RunComplianceV3Request | The rules and portfolios to run, the recipe, the schedule, and optionally the run's scope   and the datetimes to evaluate at.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRunV3Info result = apiInstance.runComplianceV3Test(runComplianceV3Request).execute(opts);

            ComplianceRunV3Info result = apiInstance.runComplianceV3Test(runComplianceV3Request).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#runComplianceV3Test");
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
| **runComplianceV3Request** | [**RunComplianceV3Request**](RunComplianceV3Request.md)| The rules and portfolios to run, the recipe, the schedule, and optionally the run&#39;s scope   and the datetimes to evaluate at. | |

### Return type

[**ComplianceRunV3Info**](ComplianceRunV3Info.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | The run as created, Pending. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## setComplianceV3PortfolioAssignment

> ComplianceV3PortfolioAssignmentResponse setComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, setComplianceV3PortfolioAssignmentRequest)

[EXPERIMENTAL] SetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Set the V3 compliance rules attached to a portfolio.

Use this endpoint to replace the V3 compliance rules attached to a portfolio with the rules given. An empty list  detaches them all. Every rule must exist. The caller must be entitled to update the portfolio.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String portfolioScope = "portfolioScope_example"; // String | The portfolio's scope.
        String portfolioCode = "portfolioCode_example"; // String | The portfolio's code.
        SetComplianceV3PortfolioAssignmentRequest setComplianceV3PortfolioAssignmentRequest = new SetComplianceV3PortfolioAssignmentRequest(); // SetComplianceV3PortfolioAssignmentRequest | The rules to attach to the portfolio.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceV3PortfolioAssignmentResponse result = apiInstance.setComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, setComplianceV3PortfolioAssignmentRequest).execute(opts);

            ComplianceV3PortfolioAssignmentResponse result = apiInstance.setComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, setComplianceV3PortfolioAssignmentRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#setComplianceV3PortfolioAssignment");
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
| **portfolioScope** | **String**| The portfolio&#39;s scope. | |
| **portfolioCode** | **String**| The portfolio&#39;s code. | |
| **setComplianceV3PortfolioAssignmentRequest** | [**SetComplianceV3PortfolioAssignmentRequest**](SetComplianceV3PortfolioAssignmentRequest.md)| The rules to attach to the portfolio. | |

### Return type

[**ComplianceV3PortfolioAssignmentResponse**](ComplianceV3PortfolioAssignmentResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The V3 compliance rules now attached to the portfolio. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## updateComplianceTemplate

> ComplianceRuleTemplate updateComplianceTemplate(scope, code, updateComplianceTemplateRequest)

[EARLY ACCESS] UpdateComplianceTemplate: Update a ComplianceRuleTemplate

Use this endpoint to update a specified compliance template.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        String scope = "scope_example"; // String | The scope of the Compliance Rule Template.
        String code = "code_example"; // String | The code of the Compliance Rule Template.
        UpdateComplianceTemplateRequest updateComplianceTemplateRequest = new UpdateComplianceTemplateRequest(); // UpdateComplianceTemplateRequest | Request to update a compliance rule template.
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleTemplate result = apiInstance.updateComplianceTemplate(scope, code, updateComplianceTemplateRequest).execute(opts);

            ComplianceRuleTemplate result = apiInstance.updateComplianceTemplate(scope, code, updateComplianceTemplateRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#updateComplianceTemplate");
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
| **scope** | **String**| The scope of the Compliance Rule Template. | |
| **code** | **String**| The code of the Compliance Rule Template. | |
| **updateComplianceTemplateRequest** | [**UpdateComplianceTemplateRequest**](UpdateComplianceTemplateRequest.md)| Request to update a compliance rule template. | |

### Return type

[**ComplianceRuleTemplate**](ComplianceRuleTemplate.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated compliance rule template |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertComplianceRule

> ComplianceRuleResponse upsertComplianceRule(upsertComplianceRuleRequest)

[EARLY ACCESS] UpsertComplianceRule: Upsert a compliance rule.

Use this endpoint to upsert a single compliance rule. The template and variation specified must already  exist, as must the portfolio group. The parameters passed must match those required by the template variation.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        UpsertComplianceRuleRequest upsertComplianceRuleRequest = new UpsertComplianceRuleRequest(); // UpsertComplianceRuleRequest | 
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleResponse result = apiInstance.upsertComplianceRule(upsertComplianceRuleRequest).execute(opts);

            ComplianceRuleResponse result = apiInstance.upsertComplianceRule(upsertComplianceRuleRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#upsertComplianceRule");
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
| **upsertComplianceRuleRequest** | [**UpsertComplianceRuleRequest**](UpsertComplianceRuleRequest.md)|  | [optional] |

### Return type

[**ComplianceRuleResponse**](ComplianceRuleResponse.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The upserted compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertComplianceRuleGroupV3

> ComplianceRuleGroupV3Response upsertComplianceRuleGroupV3(upsertComplianceRuleGroupV3Request)

[EXPERIMENTAL] UpsertComplianceRuleGroupV3: [EXPERIMENTAL] Upsert a V3 compliance rule group.

Use this endpoint to create or update a single V3 compliance rule group.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        UpsertComplianceRuleGroupV3Request upsertComplianceRuleGroupV3Request = new UpsertComplianceRuleGroupV3Request(); // UpsertComplianceRuleGroupV3Request | 
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleGroupV3Response result = apiInstance.upsertComplianceRuleGroupV3(upsertComplianceRuleGroupV3Request).execute(opts);

            ComplianceRuleGroupV3Response result = apiInstance.upsertComplianceRuleGroupV3(upsertComplianceRuleGroupV3Request).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#upsertComplianceRuleGroupV3");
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
| **upsertComplianceRuleGroupV3Request** | [**UpsertComplianceRuleGroupV3Request**](UpsertComplianceRuleGroupV3Request.md)|  | [optional] |

### Return type

[**ComplianceRuleGroupV3Response**](ComplianceRuleGroupV3Response.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The upserted V3 compliance rule group. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertComplianceRuleV3

> ComplianceRuleV3Response upsertComplianceRuleV3(upsertComplianceRuleV3Request)

[EXPERIMENTAL] UpsertComplianceRuleV3: [EXPERIMENTAL] Upsert a V3 compliance rule.

Use this endpoint to create or update a single V3 compliance rule. The rule&#39;s own record fully  describes what it checks.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        UpsertComplianceRuleV3Request upsertComplianceRuleV3Request = new UpsertComplianceRuleV3Request(); // UpsertComplianceRuleV3Request | 
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleV3Response result = apiInstance.upsertComplianceRuleV3(upsertComplianceRuleV3Request).execute(opts);

            ComplianceRuleV3Response result = apiInstance.upsertComplianceRuleV3(upsertComplianceRuleV3Request).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#upsertComplianceRuleV3");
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
| **upsertComplianceRuleV3Request** | [**UpsertComplianceRuleV3Request**](UpsertComplianceRuleV3Request.md)|  | [optional] |

### Return type

[**ComplianceRuleV3Response**](ComplianceRuleV3Response.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The upserted V3 compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## upsertComplianceRunSummary

> UpsertComplianceRunSummaryResult upsertComplianceRunSummary(upsertComplianceRunSummaryRequest)

[EARLY ACCESS] UpsertComplianceRunSummary: Upsert a compliance run summary.

Use this endpoint to upsert a compliance run result summary.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        UpsertComplianceRunSummaryRequest upsertComplianceRunSummaryRequest = new UpsertComplianceRunSummaryRequest(); // UpsertComplianceRunSummaryRequest | 
        try {
            // uncomment the below to set overrides at the request level
            // UpsertComplianceRunSummaryResult result = apiInstance.upsertComplianceRunSummary(upsertComplianceRunSummaryRequest).execute(opts);

            UpsertComplianceRunSummaryResult result = apiInstance.upsertComplianceRunSummary(upsertComplianceRunSummaryRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#upsertComplianceRunSummary");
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
| **upsertComplianceRunSummaryRequest** | [**UpsertComplianceRunSummaryRequest**](UpsertComplianceRunSummaryRequest.md)|  | [optional] |

### Return type

[**UpsertComplianceRunSummaryResult**](UpsertComplianceRunSummaryResult.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The upserted compliance run summary. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


## validateComplianceRuleV3

> ComplianceRuleV3Response validateComplianceRuleV3(upsertComplianceRuleV3Request)

[EXPERIMENTAL] ValidateComplianceRuleV3: [EXPERIMENTAL] Validate a V3 compliance rule definition.

Use this endpoint to validate a V3 compliance rule definition against the vocabulary and its  referenced reference lists without persisting it. A validation failure returns a 400.

### Example

```java
import com.finbourne.lusid.model.*;
import com.finbourne.lusid.api.ComplianceApi;
import com.finbourne.lusid.extensions.ApiConfigurationException;
import com.finbourne.lusid.extensions.ApiFactoryBuilder;
import com.finbourne.lusid.extensions.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ComplianceApiExample {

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
        // ComplianceApi apiInstance = apiFactory.build(ComplianceApi.class);

        ComplianceApi apiInstance = ApiFactoryBuilder.build(fileName).build(ComplianceApi.class);
        UpsertComplianceRuleV3Request upsertComplianceRuleV3Request = new UpsertComplianceRuleV3Request(); // UpsertComplianceRuleV3Request | 
        try {
            // uncomment the below to set overrides at the request level
            // ComplianceRuleV3Response result = apiInstance.validateComplianceRuleV3(upsertComplianceRuleV3Request).execute(opts);

            ComplianceRuleV3Response result = apiInstance.validateComplianceRuleV3(upsertComplianceRuleV3Request).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ComplianceApi#validateComplianceRuleV3");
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
| **upsertComplianceRuleV3Request** | [**UpsertComplianceRuleV3Request**](UpsertComplianceRuleV3Request.md)|  | [optional] |

### Return type

[**ComplianceRuleV3Response**](ComplianceRuleV3Response.md)

### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The validated V3 compliance rule definition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

