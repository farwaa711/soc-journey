# Incident: Suspicious Authentication and Privileged Logons

**Status:** Under investigation
**Initial priority:** High — provisional
**Affected hosts:** WIN-SERVER02, WIN-CLIENT01
**Source IP:** 10.10.5.44
**Date observed:** October 13, 2026

## Summary

Splunk logs show 15 failed authentication attempts each for `administrator`, `bob`, and `svc_backup`, followed by successful logon events from the same source IP. Special-privilege events were subsequently recorded for `administrator` on WIN-SERVER02 and `svc_backup` on WIN-CLIENT01.

## Evidence

- Event ID 4625: 15 failed logons per account.
- Event ID 4624: successful logons for all three accounts.
- Event ID 4672: special privileges assigned to logons for `administrator` and `svc_backup`.
- The `administrator` privileged event occurred at 09:17:03.
- The `svc_backup` privileged event occurred at 09:24:02.
- Repeated rows require deduplication and validation.

## Assessment

The sequence is consistent with possible password guessing followed by successful authentication. The privileged events increase concern, but do not independently establish compromise or privilege escalation.

## MITRE ATT&CK — provisional mapping

- T1110 — Brute Force: investigate repeated authentication failures.
- T1078 — Valid Accounts: investigate whether valid credentials were used suspicious2026-10-13 09:17:03

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-13 09:17:03,WIN-SERVER02,administrator,4672,10.10.5.44,SpecialLogon,Success,Special privileges assigned to new logon

  2026-10-13 09:17:03

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-13 09:17:03,WIN-SERVER02,administrator,4672,10.10.5.44,SpecialLogon,Success,Special privileges assigned to new logon

  2026-10-13 09:17:03

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-13 09:17:03,WIN-SERVER02,administrator,4672,10.10.5.44,SpecialLogon,Success,Special privileges assigned to new logon

  2026-10-13 09:24:02

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-13 09:24:02,WIN-CLIENT01,svc_backup,4672,10.10.5.44,SpecialLogon,Success,Special privileges assigned to new logon

  2026-10-13 09:24:02

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-13 09:24:02,WIN-CLIENT01,svc_backup,4672,10.10.5.44,SpecialLogon,Success,Special privileges assigned to new logon

  2026-10-13 09:24:02

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-13 09:24:02,WIN-CLIENT01,svc_backup,4672,10.10.5.44,SpecialLogon,Success,Special privileges assigned to new logon

  2026-10-19 10:02:00

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-19 10:02:00,WIN-DC01,administrator,10.0.0.5,4672,2,PRIVILEGED

  2026-10-19 10:06:05

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-19 10:06:05,WIN-HR01,noah,198.51.100.42,4672,3,PRIVILEGED

  2026-10-19 10:10:02

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-19 10:10:02,WIN-APP01,svc_web,10.0.0.30,4672,5,PRIVILEGED

  2026-10-19 10:16:20

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-19 10:16:20,WIN-DC01,administrator,203.0.113.88,4672,10,PRIVILEGED

  2026-10-19 10:30:02

  si-i-078004ee0d5b1c448.prd-p-ysvfv.splunkcloud.com

  2026-10-19 10:30:02,WIN-DB01,svc_backup,10.0.0.12,4672,5,PRIVILEGEDly.

These are hypotheses to validate, not confirmed techniques.

## Recommended actions

1. Correlate raw 4625, 4624, and 4672 events by timestamp, host, account, and logon ID.
2. Identify the device using 10.10.5.44 and verify whether its activity was authorized.
3. Review account ownership, expected service-account behavior, and administrative access records.
4. If unauthorized access is confirmed, follow the organization's incident response process to contain affected systems and secure credentials.
5. Check for related process execution, remote access, and persistence evidence.

## Current conclusion

**Suspicious activity requiring further investigation.** Compromise is not yet confirmed.
