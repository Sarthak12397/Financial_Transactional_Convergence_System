# Financial Transaction Convergence System (FTCS)

## Overview

Financial Transaction Convergence System (FTCS) is a .NET modular monolith that explores one of the hardest problems in backend engineering:

> **How do you guarantee that every financial transaction eventually reaches the correct, auditable state despite failures, retries, crashes, duplicate requests, and inconsistencies between internal and external systems?**

Unlike a traditional payment processing application that focuses on the happy path, FTCS is built around **correctness under failure**. Every transaction is treated as a state machine operating under uncertainty, with the system continuously working toward a correct final state through reconciliation and recovery.

## Problem Statement

Distributed financial systems cannot assume immediate correctness.

Payment gateways may timeout after successfully charging a customer. Requests may be retried multiple times. Services may crash mid-transaction. Events may arrive out of order, and internal records can temporarily disagree with external payment providers.

FTCS is designed to model and handle these scenarios while preserving financial correctness and auditability.

## Core Objectives

* Prevent duplicate financial operations through idempotency.
* Maintain an immutable ledger as the financial source of truth.
* Enforce valid transaction lifecycle transitions using a state machine.
* Execute payment operations safely despite unreliable external systems.
* Detect inconsistencies through reconciliation.
* Recover transactions that enter uncertain or inconsistent states.
* Provide a complete audit trail for every financial decision and state transition.
* Achieve eventual transaction correctness through deterministic recovery workflows.

## Architecture

FTCS is implemented as a **.NET Modular Monolith** with clearly separated backend modules, including:

* Transaction Intake
* Transaction State Machine
* Ledger
* Payment Execution
* Idempotency
* Reconciliation
* Recovery
* Background Processing
* Observability

## Guiding Principle

> **The system never assumes correctness at execution time. It achieves correctness through immutable history, deterministic state transitions, reconciliation, and recovery until every modeled transaction reaches a correct, auditable outcome.**

## Project Purpose

This project is an engineering exercise focused on backend reliability, distributed systems thinking, and financial correctness. It is intended to demonstrate production-oriented concepts such as idempotency, reconciliation, recovery workflows, immutable ledgers, state machines, and failure-oriented system design within a modular .NET architecture.

It is **not** intended to be a production-ready payment processor or banking platform, but rather a representative implementation of the architectural patterns used to build resilient financial systems.
