# Facebook Automotive Integration Library

**Version:** v0.1  
**Language:** Python 3.12+  
**Goal:** A simple Python SDK for dealerships to sync vehicle inventory to Meta and retrieve leads.

---

## Problem

Dealers need two things:

1. **Sync inventory** — push create/update/delete for vehicles from their system to Meta Automotive Catalogs.
2. **Get leads** — fetch leads from Messenger and Lead Forms in a normalized format.

The SDK hides Meta Graph API complexity behind a dealership-centric interface.

---

## Architecture

```text
Dealer System
      |
      v
FacebookAutoSDK
      |
      +----------------+
      |                |
      v                v
Inventory API      Lead API
      |                |
      v                v
Meta Catalog     Meta Graph API
```

---

## Library Structure

```text
facebook_auto_sdk/

├── inventory/
│   ├── client.py
│   ├── models.py
│   └── sync.py
├── leads/
│   ├── client.py
│   └── parser.py
├── auth/
│   └── token.py
└── core/
    ├── api.py
    └── exceptions.py
```

---

## Usage

### Initialize

```python
from facebook_auto_sdk import FacebookAutoClient

client = FacebookAutoClient(
    access_token="xxx",
    catalog_id="12345"
)
```

### Sync inventory

```python
client.inventory.sync(vehicle_list)
```

Single vehicle upsert or delete:

```python
client.inventory.upsert(vehicle)
client.inventory.delete("VIN123")
```

Vehicle model:

```python
Vehicle(
    id="VIN123",
    make="Toyota",
    model="Camry",
    year=2022,
    mileage=18000,
    price=18500,
    exterior_color="White",
    condition="used",
    images=["https://cdn.example.com/car1.jpg"]
)
```

### Get leads

```python
leads = client.leads.list()
```

Filter by time:

```python
leads = client.leads.since(timestamp)
```

Leads are normalized regardless of source:

```python
Lead(
    id="lead_123",
    source="messenger",  # or lead_form
    name="John Doe",
    email="john@example.com",
    phone="+15551234567",
    vehicle_id="VIN123",
    message="Is this available?",
    created_at=datetime
)
```

---

## Example

```python
from facebook_auto_sdk import FacebookAutoClient

client = FacebookAutoClient(
    access_token="token",
    catalog_id="catalog"
)

# Sync inventory
client.inventory.sync(my_inventory)

# Get new leads
for lead in client.leads.since(last_hour):
    crm.create_lead(lead)
```

---

## Notes

- **Auth:** Pass an access token at init. Token refresh via `client.auth.refresh()`.
- **Sync:** Full sync on first run; incremental upserts for individual vehicle changes.
- **Errors:** SDK raises `AuthenticationError`, `CatalogError`, `RateLimitError`, etc. Rate limits use retry with exponential backoff.
- **Async:** All network calls have async variants (`await client.inventory.sync(...)`).

**Design principle:** Dealers think in vehicles and leads, not Graph API endpoints.
