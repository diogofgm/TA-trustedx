---
layout: default
title: Configuration
nav_order: 5
---

# Configuration

## Splunk

- Configure a new index (e.g. trustedx) for the new logs

### Receiving syslog on Splunk

{: .important }
> It's recommended to use a separate and dedicated syslog solution (e.g. rsyslog, syslog-ng, etc).

- Configure a new network input (e.g. port 514) pointing to the new index using the `trustedx:syslog` sourcetype

### Monitoring log files

- Configure a new file monitor input pointing to the new index using the `trustedx:syslog` sourcetype

{: .note }
> For JSON formatted logs use the `trustedx:syslog:json` sourcetype instead.

## TrustedX

- Configure syslog outputs

For more information please refer to the product documentation.
