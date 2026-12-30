# General marketplace

**Read when:** building item listings. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## General marketplace
<sub>Source: nexaverse-accommodation-consolidated-architecture.md, lines 679–722</sub>

### 9. General Marketplace

The general marketplace is a separate, low-priority module.

Its purpose is to allow members of the community to list simple products or items.

#### V1 functions

- Create a listing.
- Upload images.
- Enter item name.
- Enter description.
- Enter price.
- Enter location.
- Set availability.
- View listings.
- Filter listings.
- Contact the seller.

#### Listing statuses

- `DRAFT`
- `PENDING_APPROVAL`
- `ACTIVE`
- `SOLD`
- `SUSPENDED`
- `EXPIRED`

#### V1 exclusions

Do not implement:

- Shopping carts.
- Complex checkout.
- Shipping integrations.
- Automatic delivery tracking.
- Multi-vendor settlements.
- Product inventory management.
- Complex order fulfilment.

The marketplace should be a simple directory of items and sellers.

---
