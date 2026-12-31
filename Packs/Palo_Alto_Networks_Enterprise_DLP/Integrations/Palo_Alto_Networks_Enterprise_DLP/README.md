This connector is currently in Preview, providing early access to integrations built for
emerging use cases. Preview content has not yet reached General Availability (GA) quality
standards and differs from standard releases in the following ways:

- **Support:** Assistance is limited; bug fixes are deprioritized compared to GA content and are
  not covered under standard SLAs.
- **Stability:** Functionality has been validated in a limited capacity and may be incomplete.
  Breaking changes may occur without notice (for example, due to underlying API updates).
- **Environment:** Validation in a non-production environment is recommended prior to
  production deployment.

Palo Alto Networks Enterprise DLP discovers and protects company data across every data channel and repository. Integrated Enterprise DLP enables data protection and compliance everywhere without complexity.
This integration was integrated and tested with version 2.0 of Palo Alto Networks Enterprise DLP.

**Note**:
Incidents are fetched from every control point the tenant can see. Use the *DLP Channels* parameter to narrow the fetch to specific control points.

**Note**:
Starting from version 2.4.0, incidents are fetched from the Enterprise DLP v4 incident inventory API (`/v4/api/incidents`). This API returns a summary of each incident, so fetched incidents contain fewer attributes than the previous incident notifications API returned:

- The *PAN DLP Tenant ID* and *File SHA256* incident fields are no longer populated. The file SHA-256 is still available from the Enterprise DLP incident details API as `asset_hash`.
- The *PAN DLP Previous Feedback* incident field now holds the feedback status of the fetched incident itself, as an enum value such as `PENDING_RESPONSE`, instead of the feedback given on an earlier incident with the same report and user. The conditions that check this field in the *DLP Incident Feedback Loop* and *DLP - Get User Feedback* playbooks no longer match.
- The *PAN DLP Incident Region* incident field holds the region where the incident was created. `SG`, `FR` and `CH` replace the previous `AP`, `PAR` and `SUI` values.
- The `tenantId`, `checksum`, `appId`, `scanDate`, `updatedAt`, `committedAt`, `resolutionStatus`, `direction`, `url`, `confidenceLevel`, policy, `fileSize`, `priority`, `incidentNotes`, `reasonForAction` and peripheral keys are no longer included in the incident raw JSON. `incidentDetails` contains only the severity header and the application name, so the file, device and content decoder details, and the username, URL, destination IP and firewall version headers, are no longer included.
- `source` holds the control point in upper case, `createdAt` is in ISO 8601 format, `dataProfileId` is a string and `userId` is `N/A` when the user is unknown.

If you use any of these attributes in a custom mapper, layout or playbook, update it. You can still view these attributes in the incident details in Strata Cloud Manager.

### Setup

Go to the `Settings` tab on the DLP web interface.
Choose `Alerts` on the left menu. Follow all the steps under `Setup Instructions`.
Make sure the toggle at the bottom is switched on.

### Permissions

To use `pan-dlp-get-incident`, give the service account the **Superuser** or **DLP Incident Administrator** role, with access to Enterprise DLP. For details, see the [Data Loss Prevention APIs overview](https://pan.dev/dlp/api/).

## Configure Palo Alto Networks Enterprise DLP in Cortex

| **Parameter** | **Description** | **Required** |
| --- | --- | --- |
| Server URL | Default value is https://api.dlp.paloaltonetworks.com/v1/ | False |
| Authentication URL | Default value is https://auth.apps.paloaltonetworks.com/auth/v1/oauth2/access_token | False |
| Access Token | Access token generated in the Enterprise DLP UI | True |
| Refresh Token | Refresh token generated in the Enterprise DLP UI | True |
| Trust any certificate (not secure) |  | False |
| Use system proxy settings |  | False |
| Fetch incidents |  | False |
| Maximum number of incidents per fetch | Default value is 50. | False |
| First fetch timestamp | First fetch timestamp (&lt;number&gt; &lt;time unit&gt;, e.g., 12 hours, 7 days). Default value is 60 minutes. | False |
| Fetch Lookback Window (minutes) | The number of minutes to look back during each fetch to capture late-indexed incidents. Default value is 0. | False |
| DLP Regions | The regions to fetch incidents from. When empty, incidents are fetched from every region the tenant can see. Possible values: `US` (United States), `EU` (European Union), `SG` (Singapore), `UK` (United Kingdom), `CA` (Canada), `AU` (Australia), `IN` (India), `JP` (Japan), `BR` (Brazil), `FR` (France), `CH` (Switzerland), `SA` (Saudi Arabia). | False |
| DLP Channels | The control points to fetch incidents from. Possible values: `NGFW`, `PRISMA_ACCESS`, `PRISMA_ACCESS_BROWSER`, `ENDPOINT_DLP`, `SAAS_API`, `EMAIL_DLP`. When empty, incidents are fetched from every channel. | False |
| DLP Severities | The severities to fetch. Possible values: `Critical`, `High`, `Medium`, `Low`, `Informational`. The severity is stored as a number, so the selected value is translated before the query is sent - `Critical` becomes `5` and `Informational` becomes `1`. When empty, incidents of every severity are fetched. | False |
| DLP Incident Statuses | The incident statuses to fetch. Possible values: `New`, `open`, `under_investigation`, `closed`. When empty, incidents of every status are fetched. | False |
| DLP Priorities | The priorities to fetch. Possible values: `P1`, `P2`, `P3`, `P4`, `P5`. When empty, incidents of every priority are fetched. | False |
| DLP Data Profile IDs | A comma-separated list of data profile IDs to fetch incidents for. These are numeric IDs, not profile names - a profile name matches nothing. When empty, incidents for every data profile are fetched. | False |
| DLP Data Pattern IDs | A comma-separated list of data pattern IDs to fetch incidents for. These are numeric IDs, not pattern names - a pattern name matches nothing. When empty, incidents for every data pattern are fetched. | False |
| DLP Incident Tags | A comma-separated list of incident tags to fetch. When empty, incidents are fetched regardless of their tags. | False |
| DLP Report IDs | A comma-separated list of report IDs to fetch incidents for. When empty, incidents are fetched regardless of their report ID. | False |
| DLP URL Domains | A comma-separated list of URL domains to fetch incidents for, for example "drive.google.com". When empty, incidents are fetched regardless of their URL. | False |
| DLP Assets | A comma-separated list of asset names to fetch incidents for, for example a file name. When empty, incidents are fetched regardless of their asset name. | False |
| DLP Actions | The actions taken on the incident to fetch. Possible values: `alert`, `block`, `allow`. When empty, incidents are fetched regardless of the action taken. | False |
| DLP Policy Types | The policy types to fetch. Possible values: `Data in Motion`, `Data at Rest`, `Peripheral Control`. When empty, incidents of every policy type are fetched. | False |
| DLP Sub Policy Types | A comma-separated list of sub policy types to fetch. When empty, incidents are fetched regardless of their sub policy type. | False |
| Data profiles to allow exemption | A comma-separated list of data profile names to request an exemption. Use "\*" to allow everything. | False |
| Bot Message | The message to send to the user to ask for feedback. | False |

## Commands

You can execute these commands from the CLI, as part of an automation, or in a playbook.
After you successfully execute a command, a DBot message appears in the War Room with the command details.

### pan-dlp-get-report

***
Fetches DLP reports associated with a report ID.

#### Base Command

`pan-dlp-get-report`

#### Input

| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| report_id | DLP report ID. | Required |
| fetch_snippets | If True, includes snippets with the reports. Possible values are: true, false. Default is false. | Optional |
| service_name | The DLP service that the report belongs to. Determines which backend the report is retrieved from. When empty, the request does not specify a service and the server retrieves the report from Prisma Access. Possible values are: ngfw, prisma-access, prisma-saas, prisma-access-browser, endpoint-dlp. | Optional |

#### Context Output

| **Path** | **Type** | **Description** |
| --- | --- | --- |
| DLP.Report.DataProfile | unknown | The data profile name. |
| DLP.Report.DataPatternMatches.DataPatternName | unknown | The DLP data pattern name. |
| DLP.Report.DataPatternMatches.Detections | unknown | The DLP detection snippets. |
| DLP.Report.DataPatternMatches.HighConfidenceFrequency | unknown | The number of high confidence occurrences. |
| DLP.Report.DataPatternMatches.MediumConfidenceFrequency | unknown | The number of medium confidence occurrences. |
| DLP.Report.DataPatternMatches.LowConfidenceFrequency | unknown | The number of low confidence occurrences. |
| DLP.Report.DataPatternMatches.MatchedConfidenceLevel | String | The matched confidence level of the data pattern \(e.g., "high", "medium", "low"\). Only present for patterns that matched. |
| DLP.Report.DataProfiles.Name | String | The name of the data profile. |
| DLP.Report.DataProfiles.Id | Number | The ID of the data profile. |
| DLP.Report.DataProfiles.Version | Number | The version of the data profile. |
| DLP.Report.DataProfiles.IsTriggered | Boolean | Whether the data profile was triggered. |
| DLP.Report.DataProfiles.DataPatterns.Id | String | The data pattern ID within the profile. |
| DLP.Report.DataProfiles.DataPatterns.IsMatched | Boolean | Whether the data pattern matched. |
| DLP.Report.DataProfiles.DataPatterns.ConfidenceLevel | String | The confidence level configured for the pattern. |
| DLP.Report.DataProfiles.DataPatterns.OccurrenceCount | Number | The number of occurrences detected. |
| DLP.Report.DataProfiles.DataPatterns.OccurrenceOperatorType | String | The occurrence operator type \(e.g., "more_than_equal_to", "between"\). |
| DLP.Report.DataProfiles.DataPatterns.OccurrenceLow | Number | The low bound for "between" operator type. |
| DLP.Report.DataProfiles.DataPatterns.OccurrenceHigh | Number | The high bound for "between" operator type. |

#### Command example

```!pan-dlp-get-report report_id=3165792284 service_name=prisma-saas```

#### Human Readable Output

>### DLP Report for profile: Sample-Data-Profile
>
>|DataPatternName|ConfidenceFrequency|MatchedConfidenceLevel|
>|---|---|---|
>| National Id - US Social Security Number - SSN | Low: 30<br>Medium: 0<br>High: 30 | high |
>| Credit Card Number | Low: 30<br>Medium: 30<br>High: 30 | high |

### pan-dlp-update-incident

***
Updates a DLP incident with user feedback.

#### Base Command

`pan-dlp-update-incident`

#### Input

| **Argument Name** | **Description**                                                                                                                                                                                                           | **Required** |
| --- |---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| --- |
| incident_id | The ID of the incident to update.                                                                                                                                                                                         | Required |
| feedback | The user feedback. Possible values are: PENDING_RESPONSE, CONFIRMED_SENSITIVE, CONFIRMED_FALSE_POSITIVE, EXCEPTION_REQUESTED, EXCEPTION_GRANTED, EXCEPTION_NOT_REQUESTED, OPERATIONAL_ERROR, SEND_NOTIFICATION_FAILURE, EXCEPTION_DENIED. | Required |
| user_id | The ID of the user the feedback is collected from.                                                                                                                                                                        | Required |
| region | The region where the incident originated (the PAN DLP Incident Region incident field). | Optional |
| report_id | The DLP report ID, needed only for granting exemptions.                                                                                                                                                                   | Optional |
| dlp_channel | The DLP channel of the incident (the PAN DLP Channel incident field), for example ngfw. When not provided, the channel of the incident the command runs in is used. | Optional |
| error_details | Error details if status is SEND_NOTIFICATION_FAILURE.                                                                                                                                                                     | Optional |

#### Context Output

| **Path** | **Type** | **Description** |
| --- | --- | --- |
| IncidentUpdate.feedback | String | The feedback that was saved. Not available for "EXCEPTION_GRANTED". |
| IncidentUpdate.success | boolean | Whether the update was successful. Not available for "EXCEPTION_GRANTED". |
| Exemption.feedback | string | The feedback that was saved, only available for "EXCEPTION_GRANTED". |
| Exemption.success | boolean | Whether the exemption was granted, only available for "EXCEPTION_GRANTED". |
| Exemption.duration | string | The exemption duration, for example "30 minutes" or "2.0 hours", only available for "EXCEPTION_GRANTED". |

### pan-dlp-exemption-eligible

***
Determines whether exemption can be granted on incidents from a certain data profile.

#### Base Command

`pan-dlp-exemption-eligible`

#### Input

| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| data_profile | The name of the data profile. | Required |

#### Context Output

| **Path** | **Type** | **Description** |
| --- | --- | --- |
| DLP.exemption.eligible | boolean | Whether the data profile is eligible for exemption. |

### pan-dlp-slack-message

***
Gets the Slack bot message to send to the user for gathering feedback.

#### Base Command

`pan-dlp-slack-message`

#### Input

| **Argument Name** | **Description**                                          | **Required** |
| --- |----------------------------------------------------------| --- |
| user | The name of the user that receives this message.         | Required |
| file_name | The name of the file that triggered the incident.        | Required |
| data_profile_name | The data profile name associated with the incident.      | Required |
| snippets | The snippets of the violation.                           | Optional |
| app_name | The name of the application that performed the activity. | Required |

#### Context Output

| **Path** | **Type** | **Description** |
| --- | --- | --- |
| DLP.slack_message | string | The Slack bot message. |

### pan-dlp-reset-last-run

***
Deprecated.  Reset the "last run" timestamp via the integration instance configuration window.

#### Base Command

`pan-dlp-reset-last-run`

#### Input

There are no input arguments for this command.

#### Context Output

There is no context output for this command.

### pan-dlp-get-incident

***
Gets the details of a single DLP incident by its ID. Waits until the result is ready.

#### Base Command

`pan-dlp-get-incident`

#### Input

| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| incident_id | The ID of the incident. | Required |

#### Context Output

| **Path** | **Type** | **Description** |
| --- | --- | --- |
| DLP.Incident.id | String | The ID of the incident. |
| DLP.Incident.tsg_id | String | The tenant service group ID of the incident. |
| DLP.Incident.control_point | String | The control point \(channel\) of the incident. |
| DLP.Incident.created_date | Date | The creation date of the incident in ISO 8601 format \(for example, 2026-01-01T00:00:00Z\). |
| DLP.Incident.modified_date | Date | The last modification date of the incident in ISO 8601 format \(for example, 2026-01-01T00:00:00Z\). |
| DLP.Incident.status | String | The status of the incident. |
| DLP.Incident.notes | String | The notes of the incident. |
| DLP.Incident.severity | String | The severity of the incident. |
| DLP.Incident.category | String | The category of the incident. |
| DLP.Incident.direction | String | The direction of the incident. |
| DLP.Incident.report_id | String | The report ID of the incident. |
| DLP.Incident.report_date | Date | The report date of the incident in ISO 8601 format \(for example, 2026-01-01T00:00:00Z\). |
| DLP.Incident.resolved_by | String | The value of the resolved_by field of the incident. |
| DLP.Incident.source | String | The source of the incident. |
| DLP.Incident.destination | String | The destination of the incident. |
| DLP.Incident.url | String | The URL of the incident. |
| DLP.Incident.priority | Number | The priority of the incident. |
| DLP.Incident.action | String | The action of the incident. |
| DLP.Incident.asset_id | String | The asset ID. |
| DLP.Incident.asset_name | String | The asset name, such as the file name. |
| DLP.Incident.asset_hash | String | The asset hash. |
| DLP.Incident.asset_size | String | The asset size. |
| DLP.Incident.tag | String | The tag of the incident. |
| DLP.Incident.asset_risk | Number | The asset risk. |
| DLP.Incident.assigned_to | String | The value of the assigned_to field of the incident. |
| DLP.Incident.assignee_name | String | The name of the assignee. |
| DLP.Incident.assignee_email | String | The email address of the assignee. |
| DLP.Incident.app_id | String | The application ID. |
| DLP.Incident.app_type | String | The application type. |
| DLP.Incident.app_name | String | The application name. |
| DLP.Incident.app_instance_id | String | The application instance ID. |
| DLP.Incident.app_tags | String | The application tags. |
| DLP.Incident.data_profiles.id | String | The data profile ID. |
| DLP.Incident.data_profiles.name | String | The data profile name. |
| DLP.Incident.data_profiles.version | String | The data profile version. |
| DLP.Incident.data_patterns.id | String | The data pattern ID. |
| DLP.Incident.data_patterns.name | String | The data pattern name. |
| DLP.Incident.data_patterns.type | String | The data pattern type. |
| DLP.Incident.data_patterns.technique | String | The data pattern technique. |
| DLP.Incident.data_patterns.language | String | The data pattern language. |
| DLP.Incident.data_patterns.category_score | Number | The category score of the data pattern. |
| DLP.Incident.data_patterns.high_confidence_frequency | Number | The high confidence frequency of the data pattern. |
| DLP.Incident.data_patterns.medium_confidence_frequency | Number | The medium confidence frequency of the data pattern. |
| DLP.Incident.data_patterns.low_confidence_frequency | Number | The low confidence frequency of the data pattern. |
| DLP.Incident.data_patterns.sub_category_score | Number | The sub category score of the data pattern. |
| DLP.Incident.data_patterns.total_detection_frequency | Number | The total detection frequency of the data pattern. |
| DLP.Incident.data_patterns.total_strict_detection_frequency | Number | The total strict detection frequency of the data pattern. |
| DLP.Incident.data_patterns.strict_detection_frequency | Number | The strict detection frequency of the data pattern. |
| DLP.Incident.data_patterns.detection_frequency | Number | The detection frequency of the data pattern. |
| DLP.Incident.data_patterns.weighted_frequency | Number | The weighted frequency of the data pattern. |
| DLP.Incident.data_patterns.version | Number | The version of the data pattern. |
| DLP.Incident.peripheral_info.group_id | String | The peripheral group ID. |
| DLP.Incident.peripheral_info.group_name | String | The peripheral group name. |
| DLP.Incident.peripheral_info.id | String | The peripheral ID. |
| DLP.Incident.peripheral_info.manufacturer_name | String | The peripheral manufacturer name. |
| DLP.Incident.peripheral_info.name | String | The peripheral name. |
| DLP.Incident.peripheral_info.product_id | String | The peripheral product ID. |
| DLP.Incident.peripheral_info.product_name | String | The peripheral product name. |
| DLP.Incident.peripheral_info.serial_number | String | The peripheral serial number. |
| DLP.Incident.peripheral_info.type | String | The peripheral type. |
| DLP.Incident.peripheral_info.vendor_id | String | The peripheral vendor ID. |
| DLP.Incident.peripheral_info.is_known | Boolean | Whether the peripheral is known. |
| DLP.Incident.policy.policy_id | String | The policy ID. |
| DLP.Incident.policy.policy_type | String | The policy type. |
| DLP.Incident.policy.policy_version | String | The policy version. |
| DLP.Incident.device_info.id | String | The device ID. |
| DLP.Incident.device_info.name | String | The device name. |
| DLP.Incident.device_info.ip | String | The device IP address. |
| DLP.Incident.device_info.serial_number | String | The device serial number. |
| DLP.Incident.device_info.loggedin_users | String | The users logged in to the device. |
| DLP.Incident.reason_for_action | String | The reason for the action. |
| DLP.Incident.endpoint_os_info.dlp_client_version | String | The DLP client version of the endpoint. |
| DLP.Incident.endpoint_os_info.gp_version | String | The GlobalProtect version of the endpoint. |
| DLP.Incident.endpoint_os_info.os_type | String | The OS type of the endpoint. |
| DLP.Incident.endpoint_os_info.os_version | String | The OS version of the endpoint. |
| DLP.Incident.user_id | String | The ID of the user. |
| DLP.Incident.user_email | String | The email address of the user. |
| DLP.Incident.user_name | String | The name of the user. |
| DLP.Incident.user_location | String | The location of the user. |
| DLP.Incident.user_department | String | The department of the user. |
| DLP.Incident.user_manager | String | The manager of the user. |
| DLP.Incident.exposure | String | The exposure of the incident. |
| DLP.Incident.exposure_details.is_exposed_by_parent_folder | Boolean | Whether the asset is exposed by its parent folder. |
| DLP.Incident.exposure_details.is_public_url | Boolean | Whether the URL is public. |
| DLP.Incident.exposure_details.is_shared_url | Boolean | Whether the URL is shared. |
| DLP.Incident.exposure_details.is_sign_in_required | Boolean | Whether sign-in is required. |
| DLP.Incident.exposure_details.cloud_url | String | The cloud URL. |
| DLP.Incident.exposure_details.public_url | String | The public URL. |
| DLP.Incident.exception_rule_results.id | String | The ID of the exception rule result. |
| DLP.Incident.exception_rule_results.data_profile_id | String | The data profile ID of the exception rule result. |
| DLP.Incident.exception_rule_results.source_user | String | The source user of the exception rule result. |
| DLP.Incident.exception_rule_results.source_group | String | The source group of the exception rule result. |
| DLP.Incident.exception_rule_results.destination_app | String | The destination app of the exception rule result. |
| DLP.Incident.exception_rule_results.destination_url | String | The destination url of the exception rule result. |
| DLP.Incident.exception_rule_results.log_severity | String | The log severity of the exception rule result. |
| DLP.Incident.exception_rule_results.action | String | The action of the exception rule result. |
| DLP.Incident.exception_rule_results.version | Number | The version of the exception rule result. |

#### Command example

```!pan-dlp-get-incident incident_id=test-id-001```

## Troubleshooting

In case specific DLP incidents are not appearing on the Cortex tenant, verify the following:

1. **Incident Filter Configuration**
   - Every configured *DLP* filter parameter narrows the fetch, and the filters are combined with AND. An incident is fetched only if it matches all of them.
   - Leave a filter empty to stop it narrowing the fetch. Clearing every filter fetches all incidents the tenant can see.
   - Check the Strata Cloud Manager incident details to confirm the values the incidents actually carry, and make sure each configured filter includes them.
   - The free-text filters are matched exactly and are case-sensitive. *DLP Data Profile IDs* and *DLP Data Pattern IDs* take numeric IDs - a profile or pattern name matches nothing.

2. **DLP Regions Configuration**
   - Check the Strata Cloud Manager to confirm which regions generated the incidents.
   - **Note**: The *DLP Regions* dropdown menu shows all currently-supported regions.
   - Ensure all regions where incidents originated are selected from the dropdown menu.
