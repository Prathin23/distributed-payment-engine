# Distributed payment processing & reconciliation

[![Payment ledger](https://github.com/Prathin23/distributed-payment-engine/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Prathin23/distributed-payment-engine/actions/workflows/ci.yml)

A Java 21 and Spring Boot sandbox for answering a deceptively hard question. If the network drops after a payment, did the customer pay twice?

![A $42.50 payment with a $42.49 settlement highlighted for review](docs/payments.png)

## Run it

With Docker Compose v2 installed, run the following commands.

```sh
git clone https://github.com/Prathin23/distributed-payment-engine.git
cd distributed-payment-engine
docker compose up --build -d --wait
```

Open the [settlement desk](http://localhost:8090) and the provisioned [Grafana dashboard](http://localhost:3090). All balances are simulated USD. Only the web ports bind to localhost.

1. Send $42.50 with **One cent short**. Open the reference to see the debit and credit. Kafka delivers the instruction to the simulated processor. The statement reports $42.49.
2. Open **Exceptions** and select **Correct report**. Only the statement changes. The ledger stays intact.
3. Try two partial refunds. Then select **Timeout & retry** for a new payment. It remains in RETRY for five seconds before the worker posts it. A missing settlement becomes an exception ten seconds after publication.

## How a payment moves

```mermaid
flowchart TD
  A[Request and idempotency key] --> B[PostgreSQL transaction]
  B --> C[Accounts and journal]
  B --> D[Outbox]
  D --> E[Kafka posted topic]
  E --> F[Simulated settlement worker]
  F --> G[Signed statement]
  G --> H[Reconciliation view]
  C --> H
```

A transaction-scoped advisory lock serializes identical request keys. Reusing a key with a changed body returns 409. Balances move in integer cents under ordered account locks. One journal row encodes both sides and the entries view expands it into two signed postings. Refunds lock the same accounts and check the remaining payment value. A declined instruction creates no journal row.

The publisher locks unsent rows with SKIP LOCKED, waits for Kafka acknowledgments and marks them sent. A process crash can replay a message. The statement key deduplicates deliveries. An independent PUT can submit a signed statement even for an unknown ID. The full outer join classifies unmatched and inconsistent records whenever queried. Redis caches immutable journal lookups for 15 minutes. PostgreSQL remains authoritative.

## API

```sh
curl -X POST http://localhost:8090/api/transfers -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: order-17' -d '{"cents":4250,"scenario":"NORMAL"}'
```

Repeat the command for the same ID. Use a fresh key and supply `original` with the payment UUID to refund. Scenarios are NORMAL, MISSING, TIMEOUT and SHORT. GET `/api/history?offset=0`, `/api/summary` or `/api/entries/{id}`. PUT a JSON integer to `/api/settlements/{id}` to simulate a corrected processor statement. Refund statements use negative cents.

## Verification

- `mvn verify` runs PostgreSQL Testcontainers tests with 24 competing requests per race. Requires JDK 21, Maven and Docker.
- `python smoke.py` exercises a running stack including exception correction. Run it before the load test on an idle instance.
- `docker compose run --rm load` runs k6 for 20 seconds with eight clients. Every payment is replayed and both receipts must match. Inspect Grafana while it runs.
- For a broker outage, run `docker compose stop broker`, post a payment, then `docker compose start broker`. Watch the backlog drain.
- `docker compose down` stops the stack. Add `-v` only to erase local demo history.

This is a local training system with two shared accounts, one broker and a simulated processor. The accounts deliberately serialize postings. The retry model covers a transient pre-post timeout. A real processor with an ambiguous external outcome would require a status inquiry before retry. There is no authentication, real card processing or bank connectivity.

## Investigate a settlement discrepancy

Run the [AI incident investigator](https://github.com/Prathin23/ai-incident-investigator) alongside this stack. From the investigator directory, run `python demo.py` on an idle sandbox. Five simulated payments each clear one cent short. The investigator groups those discrepancies into a single incident and cites a transaction ID. Both applications can also run independently.

## Recorded verification

The [standalone GitHub Actions run](https://github.com/Prathin23/distributed-payment-engine/actions/runs/49031449168) passed all four PostgreSQL tests and the browser checks. It stopped Kafka, accepted a payment, then confirmed that the queued payment matched its statement after Kafka restarted.

| Measure | Result |
| --- | ---: |
| Matching original and replay receipts | 1,506 of 1,506 pairs |
| HTTP failures | 0 of 3,012 requests |
| 95th percentile HTTP response time | 6.84 ms |

The k6 test ran on one GitHub-hosted runner for 20 seconds with eight virtual users and a 100 ms pause between pairs. The timing combines new payments and faster idempotent replays. It measures API response time before asynchronous settlement.
