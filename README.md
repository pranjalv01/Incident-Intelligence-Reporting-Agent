# Incident-Intelligence-Reporting-Agent-by-Inspira

Building a custom Microsoft Security Copilot agent to perform autonomous incident investigation and intelligence reporting across Microsoft Sentinel and Microsoft Defender XDR environments.

## Overview

The Incident Intelligence Reporting Agent is a deterministic, read-only Microsoft Security Copilot custom agent designed to investigate incidents, correlate evidence, reconstruct attack timelines, enrich indicators with threat intelligence, and generate analyst-grade reports.

The agent automatically analyzes alerts, entities, users, devices, files, processes, URLs, and cloud resources to uncover attack progression, determine root cause, and provide actionable recommendations.

## Key Capabilities

- Microsoft Sentinel incident investigation
- Microsoft Defender XDR incident investigation
- Cross-entity telemetry correlation
- Threat intelligence enrichment
- MITRE ATT&CK mapping
- Attack timeline reconstruction
- Root cause analysis
- IOC and malware intelligence analysis
- Executive and SOC reporting
- Remediation recommendations

## Integrated Microsoft Security Platforms

- Microsoft Security Copilot
- Microsoft Sentinel
- Microsoft Defender XDR
- Microsoft Defender for Endpoint
- Microsoft Defender for Identity
- Microsoft Defender for Office 365
- Microsoft Defender for Cloud Apps
- Microsoft Entra ID
- Microsoft Defender Threat Intelligence (MDTI)

## Prerequisites

### Required Products

- Microsoft Security Copilot
- Microsoft Sentinel
- Microsoft Defender XDR

### Required Skillsets

- Generic
- Fusion
- Sentinel
- M365
- Threat Intelligence

### Required Permissions

- Read permissions to Microsoft Sentinel resources
- Read permissions to Microsoft Defender XDR resources
- Security Copilot workspace access

## Installation

### Step 1

Sign in to Microsoft Security Copilot.

### Step 2

Open the Microsoft Security Store.

### Step 3

Search for:

Incident Intelligence Reporting Agent by Inspira

### Step 4

Select **Set up**.

### Step 5

Grant the required permissions.

### Step 6

Complete configuration.

## Running the Agent

### Inputs

Supported inputs:

- Microsoft Sentinel Incident ID
- Microsoft Defender XDR Incident ID

The agent automatically determines the source platform and performs evidence-driven investigation.

## Investigation Workflow

The agent performs:

- Incident retrieval
- Entity correlation
- Threat intelligence enrichment
- Timeline reconstruction
- Attack chain analysis
- MITRE ATT&CK mapping
- Root cause analysis
- Recommendation generation

## Output Structure

Every execution generates:

- Executive Summary
- Incident Snapshot
- Entity Investigation Summary
- Threat Intelligence Insights
- MITRE ATT&CK Mapping
- Attack Timeline
- Root Cause Analysis
- Critical Evidence
- Recommendations
- Executive Investigation Report

## Security and Architecture Guardrails

- Read-only enforcement
- No containment actions
- No incident modifications
- No fabricated evidence
- Evidence-based reasoning only
- Automatic source detection
- Production-safe architecture

## Supported Use Cases

- Incident investigations
- Malware investigations
- IOC analysis
- Threat intelligence analysis
- Root cause determination
- Executive security reporting
- SOC analyst support workflows

## Intended Outcome

The Incident Intelligence Reporting Agent enables organizations to accelerate investigations, improve analyst productivity, and generate comprehensive, evidence-driven incident reports across Microsoft security environments.
