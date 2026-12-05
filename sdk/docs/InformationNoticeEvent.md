# com.finbourne.lusid.model.InformationNoticeEvent
An Information notice (INFO) corporate action. Information provided by the issuer about a corporate action that  has no accounting or financial impact on the holder: no cash moves, no security moves and the holding is  unchanged. The notice is recorded on the instrument's timeline. NoticeEventType is the ISO 15022 CAEV code of  the event the notice is about (for example DRIP), or INFO for a generic issuer notice. Mandatory participation  only, no elections, and it generates no transactions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**noticeEventType** | **String** | The ISO 15022 CAEV code of the corporate action the notice is about, for example DRIP, or INFO for a generic  issuer notice. Exactly four uppercase letters A to Z. Required. | [optional] [default to String]
**effectiveDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the notice applies from on the instrument&#39;s timeline.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] [default to OffsetDateTime]
**announcementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the notice was published. Optional. When populated, must be on or before EffectiveDate. | [optional] [default to OffsetDateTime]
**informationText** | **String** | The notice text, 1 to 8,000 characters. Required. | [optional] [default to String]

```java
import com.finbourne.lusid.model.InformationNoticeEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

@jakarta.annotation.Nullable String NoticeEventType = "example NoticeEventType";
OffsetDateTime EffectiveDate = OffsetDateTime.now();
@jakarta.annotation.Nullable OffsetDateTime AnnouncementDate = OffsetDateTime.now();
@jakarta.annotation.Nullable String InformationText = "example InformationText";


InformationNoticeEvent informationNoticeEventInstance = new InformationNoticeEvent()
    .NoticeEventType(NoticeEventType)
    .EffectiveDate(EffectiveDate)
    .AnnouncementDate(AnnouncementDate)
    .InformationText(InformationText);
```


[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)
