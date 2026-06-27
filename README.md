# FTCS — Financial Transaction Convergence System

FTCS is a backend system designed to tackle one of the hardest problems in distributed financial engineering:

> **How do you guarantee correct financial state when every component involved in processing money can fail, retry, crash, or disagree on what actually happened?**

---

## Problem Statement

In real payment systems, financial transactions are not linear or reliable. A single operation can:

- Succeed at an external payment gateway but fail internally  
- Be retried multiple times due to timeouts or network issues  
- Be partially processed due to system crashes  
- Arrive out of order or duplicated via retries/webhooks  
- Diverge between internal system state and external provider state  

This leads to one critical problem:

> **The system no longer knows the true state of money movement.**

---

## What FTCS Solves

FTCS is built to solve **financial state divergence under failure conditions**, ensuring that:

> Every transaction eventually converges to a correct, verifiable, and auditable final state — even when failures, retries, and inconsistencies occur.

---

## Core Principles

FTCS is built on strict correctness invariants:

- **Idempotent operations** — safe retries without duplicate financial impact  
- **Immutable ledger** — append-only source of truth for all financial events  
- **Strict state machine** — only valid transaction transitions allowed  
- **Failure-first design** — every step assumes partial failure is possible  
- **Reconciliation engine** — continuously resolves internal vs external mismatches  
- **Recovery workflows** — actively repair inconsistent or unknown states  
- **Full audit trail** — every decision is traceable and reconstructable  

---

## System Philosophy

FTCS does not assume success.

It assumes:

- Systems will crash mid-operation  
- External payment providers will be inconsistent  
- Requests will be duplicated  
- Timeouts will create ambiguity  
- Truth will be temporarily unknown  

Instead of trying to prevent these conditions, FTCS is designed to **converge toward correctness after failure has already occurred**.

---

## Key Objective

> Build a backend system that maintains financial correctness under real-world distributed failure scenarios by continuously reconciling, recovering, and reconstructing truth from immutable history.

---

## Why This Matters

This project models the core challenges behind real-world financial infrastructure systems such as:

- Payment processors  
- Banking transaction systems  
- Subscription billing platforms  
- Merchant settlement systems  

These systems all face the same fundamental problem:

> **Multiple conflicting sources of truth about money movement must eventually be reconciled into one correct state.**

---

## Architecture (High Level)

- Transaction Intake Layer  
- Idempotency Control Layer  
- State Machine Engine  
- Immutable Ledger  
- Payment Execution Module  
- Reconciliation Engine  
- Recovery Engine  
- Background Processing Workers  
- Observability & Audit Layer  

---

## Goal of This Project

FTCS is not a CRUD payment API.

It is an attempt to build a **financial correctness engine** that operates reliably under uncertainty, failure, and distributed inconsistency.

---

## Key Invariant

> The system never assumes correctness at execution time.  
> It guarantees correctness through eventual convergence driven by reconciliation and immutable history.

---
