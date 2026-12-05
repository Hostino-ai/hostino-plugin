---
name: domains-and-renewals
description: "Hostino domains: what expires when, availability and prices, nameservers, transfer lock, renewals with the owner's confirmation, invoices and credit. Triggers: when do my domains renew, which domains expire soon, is this domain free, how much is renewal, change my nameservers, renew my domain, pay my invoice from credit."
---

# Domains and renewals

## Look up

- `list_domains`: every domain with `expires_on`, `days_until_expiry`, `auto_renew` and type (`.ir` or international). Sort by `days_until_expiry` when the user asks what expires soon.
- `domain_info`: current nameservers, transfer lock and status of one domain.
- `domain_check`: whether a domain is free, and what it costs to register, renew and transfer. Registering a new domain is done by the user in the Hostino panel.

## Change

- `domain_set_nameservers` changes the nameservers. Confirm first; a wrong value takes the site and email offline.
- `domain_set_lock` turns the transfer lock on or off. Confirm first.

## Renew and pay

Nothing is bought or paid without the owner:

1. **Renew:**
   - `domain_renew` returns the price for 1 to 10 years and a confirmation phrase; nothing happens yet.
   - Show the domain, years and total, and ask the user to **type** the phrase.
   - `domain_renew_confirm` then renews at the registrar immediately and issues an invoice.
   - Pass exactly what the user typed; never write or complete the phrase yourself.
2. **Invoices:**
   - `list_invoices` lists invoices.
   - To pay one from credit, `prepare_invoice_payment` returns the exact amount and a phrase, or a payment link if the credit is short.
   - `pay_invoice_with_credit` then pays with the phrase the user typed.
3. **Renewals in general:** for "what renews this month", combine `list_services` (`next_due_date`) and `list_domains`.
