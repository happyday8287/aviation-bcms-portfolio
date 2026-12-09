# 3. Business Impact Analysis (BIA)

## 3.1 Purpose

The purpose of the Business Impact Analysis (BIA) is to identify critical business activities and understand the consequences of their disruption.

The BIA helps establish recovery priorities and preliminary recovery objectives.

## 3.2 BIA Assessment Process

The assessment follows these steps:

1. Identify key business activities.
2. Identify the outputs of each activity.
3. Assess the impact of disruption.
4. Identify essential resources and dependencies.
5. Determine MTPD, RTO and RPO where applicable.
6. Establish minimum service requirements.

## 3.3 Recovery Terminology

**MTPD — Maximum Tolerable Period of Disruption**

The maximum period an activity can remain disrupted before the resulting impact becomes unacceptable.

**RTO — Recovery Time Objective**

The target time within which an activity should be resumed or recovered.

**RPO — Recovery Point Objective**

The point in time to which information must be restored following a disruption.

**MBCO — Minimum Business Continuity Objective**

The minimum acceptable level of service during a disruption.

## 3.4 BIA Summary

| Business Activity | MTPD | RTO | RPO | Priority |
|---|---:|---:|---:|---|
| New-Hire Security Onboarding | 48 hours | 24 hours | N/A | 1 |
| Compliance and Training Records | 48 hours | 24 hours | 4 hours | 1 |
| Annual Online Recurrent Training | 120 hours | 48 hours | 24 hours | 2 |
| Courseware and Administration | 336 hours | 168 hours | 24 hours | 3 |

All recovery targets are hypothetical planning assumptions.

## 3.5 Minimum Service Requirements

**New-Hire Onboarding**

Scheduled training should be delivered through an approved standby instructor or alternative arrangement.

**Compliance Records**

The organization should maintain access to recoverable records and reconcile temporary records following restoration.

**Annual Recurrent Training**

Learners with approaching completion deadlines should receive priority.

**Courseware Administration**

The latest approved version of training materials should remain accessible.

## 3.6 Dependency Analysis

| Business Activity | Critical Dependencies |
|---|---|
| New-Hire Onboarding | Qualified instructors, standby specialist, training facility, approved courseware |
| Compliance Records | LMS, IT support, secure backups, GRC Lead |
| Online Recurrent Training | LMS, cloud provider, internet access, IT support |
| Courseware Administration | GRC Lead, instructors, document repository |

## 3.7 Important RPO Clarification

An RPO of four hours does not mean zero data loss.

It means that the recovered information may be up to four hours older than the disruption point.

A separate reconciliation process should be used to identify and resolve discrepancies in temporary training records following recovery.

## 3.8 Assumptions and Limitations

The MTPD, RTO and RPO values are illustrative assumptions.

In an actual BIA, these values should be validated with process owners, the client and relevant stakeholders.
