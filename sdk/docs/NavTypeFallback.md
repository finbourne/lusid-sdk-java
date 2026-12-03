# com.finbourne.lusid.model.NavTypeFallback
What a fund list's NAV type codes hint resolves to for a fund that defines none of the hinted codes:  the fund's primary NAV type (the default), or nothing, leaving the fund out of the list's members.  Only applies when the hint is non-empty.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NavTypeFallback** | [**String**](.md) | **What a fund list&#39;s NAV type codes hint resolves to for a fund that defines none of the hinted codes:  the fund&#39;s primary NAV type (the default), or nothing, leaving the fund out of the list&#39;s members.  Only applies when the hint is non-empty.** | [default to String]

```java
import com.finbourne.lusid.model.NavTypeFallback;
import java.util.*;
import java.lang.System;
import java.net.URI;

// Example usage of NavTypeFallback:
NavTypeFallback method = NavTypeFallback.PRIMARY;
NavTypeFallback method = NavTypeFallback.EXCLUDE;
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
