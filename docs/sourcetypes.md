---
layout: default
title: Sourcetypes
nav_order: 6
---

# Sourcetypes

Use `trustedx:syslog` for key="value" syslog data and `trustedx:syslog:json` for JSON data.

## trustedx:syslog

TrustedX Syslog data.

Events are routed to a more specific sourcetype at index time:

| Sourcetype | Matches |
| ---------- | ------- |
| `trustedx:aa` | <code>&#40;&#63;:category=&#34;AA&#34;&#41;&#124;tws-aa</code> |
| `trustedx:ep` | <code>&#40;&#63;:category=&#34;EP&#34;&#41;&#124;tws-ep</code> |
| `trustedx:tx` | <code>&#40;&#63;:category=&#34;TX&#34;&#41;&#124;tws-tx</code> |
| `trustedx:ds` | <code>&#40;&#63;:category=&#34;DS&#34;&#41;&#124;tws-ds</code> |
| `trustedx:system` | <code>&#40;&#63;:category=&#34;SYSTEM&#34;&#41;&#124;tws-monitor&#124;&#40;&#63;:&#34;component&#34;:&#92;&#91;&#34;shell&#34;&#92;&#93;&#41;</code> |

```conf
TIME_PREFIX = timestamp="
TIME_FORMAT = %Y-%m-%dT%H:%M:%S.%3NZ
TZ = UTC
SHOULD_LINEMERGE = false
```

## trustedx:syslog:json

TrustedX Syslog data in JSON.

Events are routed to a more specific sourcetype at index time:

| Sourcetype | Matches |
| ---------- | ------- |
| `trustedx:json:aa` | <code>&#40;&#63;:&#34;component&#34;:&#92;&#91;&#34;tws-aa&#34;&#92;&#93;&#41;&#124;tws-aa</code> |
| `trustedx:json:ep` | <code>&#40;&#63;:&#34;component&#34;:&#92;&#91;&#34;tws-ep&#34;&#92;&#93;&#41;&#124;tws-ep</code> |
| `trustedx:json:tx` | <code>&#40;&#63;:&#34;component&#34;:&#92;&#91;&#34;tws-tx&#34;&#92;&#93;&#41;&#124;tws-tx</code> |
| `trustedx:json:ds` | <code>&#40;&#63;:&#34;component&#34;:&#92;&#91;&#34;tws-ds&#34;&#92;&#93;&#41;&#124;tws-ds</code> |
| `trustedx:json:system` | <code>&#40;&#63;:&#34;component&#34;:&#92;&#91;&#34;tws-monitor&#34;&#92;&#93;&#41;&#124;tws-monitor&#124;&#40;&#63;:&#34;component&#34;:&#92;&#91;&#34;shell&#34;&#92;&#93;&#41;</code> |
| `trustedx:json:secpolicy` | `(?:"component":\["tws-secpolicy"\])` |

```conf
TIME_PREFIX = timestamp":"
TIME_FORMAT = %Y-%m-%dT%H:%M:%S.%3NZ
SHOULD_LINEMERGE = false
```

## trustedx

| Fields | Source |
| ------ | ------ |
| `affected_end_entity` | Extraction `trustedx_affected_end_entity` |
| `app` | Extraction `trustedx_app` |
| `authn_entity` | Extraction `trustedx_authn_entity` |
| `authn_method` | Extraction `trustedx_authn_method` |
| `authn_policy` | Extraction `trustedx_authn_policy` |
| `category` | Extraction `trustedx_category` |
| `dest_ip` | Extraction `trustedx_dest_ip` |
| `dss_profile` | Extraction `trustedx_dss_profile` |
| `end_entity` | Extraction `trustedx_end_entity` |
| `event_id` | Extraction `trustedx_event_id` |
| `execution_id` | Extraction `trustedx_execution_id` |
| `generation_policy` | Extraction `trustedx_generation_policy` |
| `generation_rule` | Extraction `trustedx_generation_rule` |
| `http_content_type` | Extraction `trustedx_http_content_type` |
| `log_level` | Extraction `trustedx_log_level` |
| `operation` | Extraction `trustedx_operation` |
| `operation_duration` | Extraction `trustedx_operation_duration` |
| `product` | Extraction `trustedx_product` |
| `saml_identifier` | Extraction `trustedx_saml_identifier` |
| `session_id` | Extraction `trustedx_session_id` |
| `signed_data_hash` | Extraction `trustedx_signed_data_hash` |
| `signed_data_hash_algorithm` | Extraction `trustedx_signed_data_hash_algorithm` |
| `signer_cert_id` | Extraction `trustedx_signer_cert_id` |
| `signer_validated` | Extraction `trustedx_signer_validated` |
| `src_ip` | Extraction `trustedx_src_ip` |
| `timestamp` | Extraction `trustedx_timestamp` |
| `timestamp_requested` | Extraction `trustedx_timestamp_requested` |
| `transaction_id` | Extraction `trustedx_transaction_id` |
| `transport` | Extraction `trustedx_transport` |
| `url` | Extraction `trustedx_url` |
| `vendor` | Extraction `trustedx_vendor` |
| `major_error` | Extraction `trustedx_major_error` |
| `minor_error` | Extraction `trustedx_minor_error` |
| `user` | Extraction `trustedx_user` |
| `action` | Calculated: `case(major_error="AuthenticationError","failure")` |
| `dest` | Calculated: `coalesce(dest_host,dest_ip)` |
| `src` | Calculated: `coalesce(src_host,src_ip)` |
| `reason` | Calculated: `case(minor_error="IncorrectCredentials","Incorrect Credentials")` |
| `signature_id` | Calculated: `event_id` |
| `src_user` | Calculated: `authn_entity` |
| `duration` | Calculated: `operation_duration` |

## trustedx:json:* (all matching sourcetypes)

| Fields | Source |
| ------ | ------ |
| `component` | Alias of `component{}` |
| `log_level` | Alias of `level` |
| `src_ip` | Alias of `request.ip` |
| `agent_id` | Alias of `tws_details.agentId` |
| `authentication_method` | Alias of `tws_details.authMethod` |
| `dss_profile` | Alias of `tws_details.dss_profile` |
| `operation` | Alias of `tws_details.operation` |
| `resource` | Alias of `tws_details.resource` |
| `rule_id` | Alias of `tws_details.RuleID` |
| `user` | Alias of `tws_details.Username` |
| `password_type` | Alias of `tws_details.passwordType` |
| `generation_policy` | Alias of `tws_details.generationPolicy` |
| `generation_rule` | Alias of `tws_details.generationRule` |
| `src_ip` | Alias of `tws_details.ipAddr` |
| `session_id` | Alias of `tws_session_id` |
| `user_id` | Alias of `user.id` |
| `user_domain` | Alias of `user.domain` |
| `command` | Alias of `params.command{}` |

## trustedx:json:ds

| Fields | Source |
| ------ | ------ |
| `component` | Alias of `component{}` |
| `log_level` | Alias of `level` |
| `src_ip` | Alias of `request.ip` |
| `agent_id` | Alias of `tws_details.agentId` |
| `authentication_method` | Alias of `tws_details.authMethod` |
| `dss_profile` | Alias of `tws_details.dss_profile` |
| `operation` | Alias of `tws_details.operation` |
| `resource` | Alias of `tws_details.resource` |
| `rule_id` | Alias of `tws_details.RuleID` |
| `user` | Alias of `tws_details.Username` |
| `password_type` | Alias of `tws_details.passwordType` |
| `generation_policy` | Alias of `tws_details.generationPolicy` |
| `generation_rule` | Alias of `tws_details.generationRule` |
| `src_ip` | Alias of `tws_details.ipAddr` |

## trustedx:json:aa

| Fields | Source |
| ------ | ------ |
| `client_id` | Alias of `client.id` |
| `client_type` | Alias of `client.type` |
| `component` | Alias of `component{}` |
| `log_level` | Alias of `level` |
| `src_ip` | Alias of `request.ip` |
| `agent_id` | Alias of `tws_details.agentId` |
| `authentication_method` | Alias of `tws_details.authMethod` |
| `dss_profile` | Alias of `tws_details.dss_profile` |
| `operation` | Alias of `tws_details.operation` |
| `resource` | Alias of `tws_details.resource` |
| `rule_id` | Alias of `tws_details.RuleID` |
| `user` | Alias of `tws_details.Username` |
| `password_type` | Alias of `tws_details.passwordType` |
| `generation_policy` | Alias of `tws_details.generationPolicy` |
| `generation_rule` | Alias of `tws_details.generationRule` |
| `src_ip` | Alias of `tws_details.ipAddr` |

## trustedx:json:system

| Fields | Source |
| ------ | ------ |
| `component` | Alias of `component{}` |
| `log_level` | Alias of `level` |
| `session_id` | Alias of `tws_session_id` |
| `command` | Alias of `params.command{}` |

## Event types and tags

| Event type | Search | Tags |
| ---------- | ------ | ---- |
| `trustedx_default_admin` | `"CN=First System Administrator"` | `authentication`, `default`, `privileged` |
| `trustedx_authentication` | `category="AA"` | `authentication` |
| `trustedx_authentication_failure` | `category="AA" major_error="AuthenticationError"` | `authentication` |
| `trustedx_signature` | `category="DS"` | - |
| `trustedx_system` | `category="SYSTEM"` | - |
