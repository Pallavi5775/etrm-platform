# Feature Specification: Trade Capture Service

**Feature Branch**: `001-trade-capture-service`

**Created**: 2026-05-22

**Status**: Draft

**Input**: Trade Capture Service

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Record incoming trade submissions (Priority: P1)

A trade operations specialist submits a new trade into the system and expects the trade to be captured reliably for downstream processing.

**Why this priority**: Capturing trade data is the core entry point for the ETRM platform; without it, pricing, risk, and settlement cannot operate.

**Independent Test**: Submit a representative trade message and verify that the system records the trade, returns a confirmation, and makes the trade available for later retrieval.

**Acceptance Scenarios**:

1. **Given** a valid trade payload, **when** the user submits the trade, **then** the system stores the trade and returns a success acknowledgement with a unique trade reference.
2. **Given** a duplicate trade reference for the same market date and counterparty, **when** the user submits the trade, **then** the system rejects the submission and returns a clear duplicate-trade error.

---

### User Story 2 - Validate trade data before persistence (Priority: P2)

A risk analyst submits a trade and expects the system to verify required trade attributes, rejecting trades with missing or invalid critical fields.

**Why this priority**: Preventing bad trade data early protects downstream pricing, settlement, and compliance processes.

**Independent Test**: Submit trades with missing or invalid mandatory fields and verify that each invalid trade is rejected with a descriptive validation result.

**Acceptance Scenarios**:

1. **Given** a trade with missing mandatory fields such as trade date, instrument, or quantity, **when** the trade is submitted, **then** the system rejects it with validation errors explaining each missing field.
2. **Given** a trade with invalid business data such as negative quantity or unsupported instrument type, **when** the trade is submitted, **then** the system rejects it and identifies the invalid field.

---

### User Story 3 - Retrieve captured trades by reference (Priority: P3)

A back-office user searches for a captured trade by trade reference and expects to retrieve the trade record and its capture status.

**Why this priority**: Trade retrieval supports reconciliation, audit, and exceptions handling after capture.

**Independent Test**: Query the service for an existing trade reference and verify the returned record matches the submitted trade details.

**Acceptance Scenarios**:

1. **Given** a previously captured trade reference, **when** the user requests the trade, **then** the system returns the trade details and capture metadata.
2. **Given** a non-existent trade reference, **when** the user requests the trade, **then** the system returns a not-found response with a clear explanation.

---

### Edge Cases

- Submissions with the same trade reference but different counterparty or instrument should be identified as duplicates or versioned according to platform policy.
- The system must handle intermittent duplicate submissions from upstream sources without creating duplicate records.
- The system must reject incomplete trades while keeping a clear audit trail of the rejection reason.
- Trade retrieval should handle legacy or archived trade references by returning either the stored record or a clear not-found result.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST accept new trade capture requests and assign or confirm a unique trade reference.
- **FR-002**: System MUST persist trade details including trade date, counterparties, instrument, quantity, price, currency, and settlement terms.
- **FR-003**: System MUST validate mandatory trade fields and reject trades with missing or invalid values.
- **FR-004**: System MUST detect duplicate trade submissions and prevent duplicate records from being created.
- **FR-005**: System MUST provide a way to retrieve a captured trade by trade reference.
- **FR-006**: System MUST return clear results for both successful captures and rejected submissions, including validation or duplicate reasons.
- **FR-007**: System MUST preserve captured trade metadata such as capture timestamp, source channel, and capture status.

### Key Entities *(include if feature involves data)*

- **Trade**: Represents a captured energy or commodity transaction, including reference, trade date, instrument, quantity, price, counterparties, currency, settlement terms, and status.
- **Counterparty**: Represents the trading party on each side of the trade and is used for validation, duplicate detection, and downstream risk calculations.
- **Instrument**: Represents the traded product or contract type and is used to validate supported trade entries.
- **Capture Event**: Represents the act of ingesting a trade, including timestamp, source channel, validation result, and any rejection reason.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 95% of valid trades are accepted and stored successfully on the first submission.
- **SC-002**: Trade submissions with missing or invalid mandatory data are rejected with explicit validation feedback in 100% of cases.
- **SC-003**: Duplicate trade submissions do not create duplicate stored records in 100% of observed duplicate attempts.
- **SC-004**: Users can retrieve captured trades by reference with successful lookups for 99% of valid existing references.
- **SC-005**: Primary trade capture flows are completed without requiring manual intervention in at least 90% of test cases.

## Assumptions

- Trade capture users are internal operations, risk, and back-office staff who use trusted ETRM interfaces.
- This feature focuses on capture, validation, duplicate detection, and retrieval; downstream pricing, settlement, and exposure processing are out of scope.
- Existing user authentication and authorization frameworks will be reused rather than built as part of this feature.
- The service will operate against existing master data for counterparties, instruments, and currencies.
- Real-time persistence and query access are required for post-capture retrieval and audit.
