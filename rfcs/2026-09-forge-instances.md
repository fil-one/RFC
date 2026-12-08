# RFC: Forge Instances & Pilot Regions

**Status:** Proposal

> **Update 2026-11-24:**
> [Continuous Deployment to Staging](./2026-11-continuous-deployment-to-staging.md) proposes to
> remove the dev instance (section 2) and to deploy every change to staging. Staging (section 3)
> takes dev's update frequency and stability, and gives up the customer-demo role.

## Authors

- [Miroslav Bajtoš](https://github.com/bajtos)

## Introduction

We want to operate multiple Forge network instances to serve conflicting needs like continuous
deployment vs stability. This document collects different criteria we have for each instance and
proposes a set of instances to stand up and operate.

The term "Forge network instance" means a collection of one or more regions operating FilOne
appliance, all linked to a single deployment of central components.

## Criteria

### Update frequency

At the moment, we support two options:

1. Fully automated continuous deployment - every commit landed in Forge repositories is deployed in
   minutes.

- Pros: latest & greatest features & bugfixes.
- Cons: less stable with potential outages at unexpected times

2. Scheduled upgrades - at regular intervals, we deploy the latest known-good version.

- Pros: maximum stability, predictable maintenance windows.
- Cons: bugfixes & new features arrive with delay, require regular manual engineering work.

### Stability & acceptable outages

A dev instance provides no guarantees at all.

A production instance must minimise outages.

However, we also need instances on the spectrum between those two options - e.g. an instance running
the latest known-good version where we can perform extensive load testing, an instance running the
latest known-good version which we use for customer demos.

### Infrastructure

Where do the appliances run - Tier 1 providers like AWS, Tier 2 providers, bare-metal?

The dev instance does not need to run on as powerful hardware as we use in production.

On the other hand, performance tests must target an instance that's as close to production infra as
feasible.

### Real vs test money

Forge is integrated with Filecoin Pay, nodes report inclusion proofs to the PDP contract, and the
contract automatically credits node operators for utilised storage space.

Each Forge instance is tied to one Filecoin chain (mainnet or calibration). Instances tied to the
mainnet must deal with real funds - periodically top up the wallets paying for storage and for gas,
using real FIL.

On the FilOne side, we use the Stripe sandbox in non-production environments, which gives us "test"
money and test credit card numbers we can use to pay for storage. This makes it easy to test FilOne
& Forge for free, with no real credit card needed.

### Data retention

Non-production instances should have limited data retention period and we should implement regular
resets. This is needed to keep the used storage reasonable and prevent abuse.

However, data resets will break demos and long-term performance tests, therefore the schedule must
be based on other criteria like stability.

### Regions

How many regions and in which geographic location?

## Proposal

Provision the following N+three Forge instances:

- production
- dev
- staging
- N pilot instances

### 1. Production

This is the instance our paying customers use.

- **Update frequency:** Manually triggered updates. Schedule will be determined later (see open
  questions below).
- **Stability & acceptable outages:** Maximum stability, maintenance windows outside of core
  business hours, minimum downtime. Full monitoring with alerts routed to the person on pager duty.
- **Infrastructure:** The central components running on AWS ECS must have enough capacity to handle
  the entire production workload. Regional appliances run in node operators' datacenters and must
  have enough power to administer their storage capacity.
- **FilOne integration**: Available via the production console at https://app.fil.one. Available to
  all users.
- **Real vs test money:** Real money, Filecoin mainnet.
- **Data resets:** none

Note: we need to define the process for shipping hotfixes outside of the regular update schedule.
The longer the interval between regular updates, the higher the chance that we need a hotfix.

### 2. Dev

This is the instance where we continuously ship all changes.

- **Update frequency:** Every change is deployed as soon as feasible.
- **Stability & acceptable outages:** No stability guarantees.
- **Infrastructure:** The Appliance is running on a relatively small AWS EC2 instance. We support
  light testing, but not performance/load testing. Light monitoring if any at all.
- **FilOne integration**: Available via the staging console at https://staging.fil.one as the region
  `us-east-9`. Available to all users.
- **Real vs test money:** Stripe test cards, Filecoin calibnet.
- **Data retention:** Weekly network reset on Sunday morning UTC.
- **Regions:** Single region (`us-east-9`).

### 3. Staging

This is a stable "preview" instance showing the latest & greatest features, suitable for customer
demos. Not used for load/performance testing to avoid degraded performance during demos.

- **Update frequency:** Manually triggered updates. Schedule will be determined later (see open
  questions below).
- **Stability & acceptable outages:** Reasonable stability and minimum unplanned downtime. Full
  monitoring with alerts routed to the person on pager duty, with capped severity (no incident is
  critical).
- **Infrastructure:** The servers.com baremetal box in Amsterdam where Filecoin Foundation operates
  a Calibnet SP.
- **FilOne integration**: Available via the staging console at https://staging.fil.one as the region
  `eu-central-3`. Available to all users.
- **Real vs test money:** Stripe test cards, Filecoin calibnet.
- **Data resets:** TBD. Monthly resets?
- **Regions:** eu-central-3, potentially more in the future.

Important: S3 access keys are scoped to a single Forge instance. It won't be possible to create one
S3 access key with access to both dev & staging regions.

### 4. Pilot instances

We need the ability to quickly stand up new regions to allow potential customers to evaluate FilOne in
pilot/proof-of-concept settings. These regions must be production-grade deployment matching the real
production nodes as much as possible.

Typically, we will need to quickly stand up a new pilot region within 72 hours, keep it running &
meeting SLAs for 90 days, and decommission it after that.

We will _not_ offer data migration from pilot regions to production. Customers who want to keep
their data can use the [credible exit export](2026-08-credible-exit-under-encryption.md): a
key-manifest CAR produced before decommission remains decryptable with the customer's key after the
pilot instance is gone.

- **Update frequency:** Manually triggered updates. Typically once before the pilot starts and then
  when the customer requests new features or we need to fix bugs.
- **Stability & acceptable outages:** Same guarantees as in production. Full monitoring with alerts routed to the person on pager duty.
- **Infrastructure:** Production-like. Nodes will run in Tier-2 infra providers like Vulture, Akamai
  or servers.com.
- **FilOne integration**: Available via the production console at https://app.fil.one, with region
  names suffixed with `-pilot`, e.g. `uk-1-pilot`. Available only to selected users via a feature
  flag. Each pilot region is integrated as a new service orchestrator.
- **Real vs test money:** Real money, Filecoin mainnet. We can apply a discount coupon on Stripe to
  give the customer a free pilot.
- **Data resets:** None during the pilot duration. Data will be removed after the pilot has
  finished.
- **Regions:** Created on demand.

## Open questions

- Update frequency for production and staging environments. Do we upgrade regularly (e.g. every
  week, biweekly on sprint end, monthly), more often or less frequently?
- How often we reset data & state in the staging environment.
- Do we want to run our own Lotus nodes instead of using a hosted RPC API service like Chain.Love?
  How many nodes we want to run (per-region vs one central instance)?

## Alternatives considered

### Short-lived pilot regions in the production Forge instance

Pros:

- A single S3 access key can be scoped to access buckets for both production and pilot regions.
- Different S3 endpoint URL format for production (`s3.{region}.filonecontent.com`) vs pilots (`s3.{region}.{pilot-id}.filonecontent.com`).
- Cheaper to operate (no need to run another set of central services).
- Easier to maintain (no need to update & monitor another set of central services).
- Less changes needed in FilOne Console - adding a region in the existing Forge network is less work
  than adding a new Forge network (service orchestrator)

Cons:

- Requires work to implement region decommissioning, both in FilOne Console and Hilt/Sprue.
- Requires work in Forge to implement region hiding behind a feature flag
- We cannot ship changes to central services for pilot regions only.
- Changes to central services may break production.
- A run-away load test in a pilot region may affect production clients.
