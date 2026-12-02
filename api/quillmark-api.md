# Quillmark Partner Ordering Guide and eSignature API

**Quillmark Software, Inc.** · Version 2.3 · Updated 6 November 2026

How partners order Quillmark, change licenses and read their monthly invoice through the partner desk, and the reference of the customer-facing eSignature REST API.

This document has two parts. **Part 1, Partner ordering guide**, is for resellers: the product codes, the Partner Order Form, the license change process, service levels and the partner invoice. **Part 2, eSignature API**, is the REST API that Quillmark customers use to send envelopes and embed signing in their own applications.

> **Note:** Quillmark does not offer a partner or provisioning API. Customer accounts are created, changed and cancelled by the Quillmark partner desk from the Partner Order Form and license change requests. The eSignature API works inside one customer account and cannot create accounts, place orders or change licenses.

| Channel | Address |
| --- | --- |
| Partner desk (orders and changes) | partnerdesk@quillmark.example |
| Partner portal | `https://partners.quillmark.example` |
| Partner billing | partnerbilling@quillmark.example |
| eSignature API, production | `https://api.quillmark.example/esign/v2` |
| eSignature API, sandbox | `https://demo-api.quillmark.example/esign/v2` |

## Contents

1. Part 1: Partner ordering overview
2. Product codes and order rules
3. Partner Order Form
4. License change requests
5. Partner invoice
6. Part 2: eSignature API overview
7. Authentication
8. Envelopes and documents
9. Templates, recipients and embedded signing
10. Webhooks

## 1. Part 1: Partner ordering overview

_How partners order and manage Quillmark, contacts and service levels._

Registered partners buy Quillmark at a discount from list price and resell it to their customers. Quillmark creates and manages each customer account; the partner owns the customer relationship and the customer's invoice. All orders and changes go through the Quillmark partner desk.

| Task | How | Service level |
| --- | --- | --- |
| Order a new customer account | Partner Order Form (PDF by email, or the portal form under Orders → New order) | Provisioned within 2 business days |
| Add or remove seats, change edition, add or remove add-ons | License change request (portal form under Orders → License change, or email) | Processed within 2 business days |
| Cancel a subscription | License change request of type cancellation, at least 30 days before renewal | Confirmed within 2 business days |
| Check an account's subscription | Partner portal, Customers list (read-only), or ask the partner desk | Same business day |
| Billing questions and disputes | partnerbilling@quillmark.example | Answer within 5 business days |

### Partner desk

- Email: partnerdesk@quillmark.example. Put the partner ID and, for an existing customer, the Quillmark account ID in the subject.
- Hours: Monday to Friday, 08:00 to 18:00 in Denver (Americas), Lisbon (EMEA) and Melbourne (APAC), except public holidays at the office that serves you.
- Every request receives an acknowledgement with a case number (`ORD-` for orders, `LCR-` for license changes) within 4 business hours.
- Business days are counted from the acknowledgement. Requests received after 15:00 local time are acknowledged the next business day.

### Partner levels and discounts

| Level | Requirement | Discount off list price |
| --- | --- | --- |
| Registered | Signed partner agreement and one certified seller | 20% |
| Premier | USD 60,000 annual billings and two certified admins | 30% |

Discounts apply to subscriptions and add-ons. Envelope overage is billed to partners at 20% off the list overage rate at both levels.

### What is not available

- There is no partner, ordering or provisioning API, and no billing file or billing API. Invoices are PDF documents.
- Partners cannot create accounts or change licenses themselves in the partner portal; the portal submits forms to the partner desk and shows the status of each request.
- Quillmark does not suspend a customer account at a partner's request. To stop the service, cancel the subscription.

## 2. Product codes and order rules

_SKUs, units, subscriptions, minimums, envelope allowances and the rules the partner desk checks._

Use these product codes on the Partner Order Form, on license change requests and to read the partner invoice. List prices are in USD per month; partner prices are list price less your partner discount.

| SKU | Product | Unit | List, monthly subscription | List, annual subscription | Minimum |
| --- | --- | --- | --- | --- | --- |
| `QM-ES-STR` | Quillmark eSign Starter | User | $15 | $12 | 1 user |
| `QM-ES-BUS` | Quillmark eSign Business | User | $35 | $29 | 3 users |
| `QM-ES-ENT` | Quillmark eSign Enterprise | User | $62 | $52 | 25 users |
| `QM-FRM` | Quillmark Forms | User | $12 | $10 | 1 user, at most the eSign users |
| `QM-CV` | Contract Vault add-on | User | $10 | $8 | Equal to the eSign users |
| `QM-IDV-50` | Identity Verification, 50 checks per month | Pack | $140 | $140 | 1 pack |
| `QM-IDV-250` | Identity Verification, 250 checks per month | Pack | $600 | $600 | 1 pack |
| `QM-OVG-ENV` | Envelope overage | Envelope | Starter $1.50, Business $1.10, Enterprise $0.80 | Same | None |

### Subscriptions and billing

| Subscription | Renewal | Billing options |
| --- | --- | --- |
| Monthly | Every month on the start day | Monthly in advance |
| Annual | Every 12 months on the start date | Upfront for the year, or monthly in advance at the same price |

### Envelope allowance

Each eSign user includes 100 envelopes per month. The allowance is pooled across the customer account (for example 12 users = 1,200 envelopes per month), resets on the first day of each calendar month and does not roll over. Envelopes above the allowance are charged as overage at the edition's rate and appear on the next partner invoice. Envelopes created by Quillmark Forms count against the same allowance.

### Order rules

| Rule | Applies to |
| --- | --- |
| Quantity at or above the edition minimum (Starter 1, Business 3, Enterprise 25 users) | `QM-ES-STR`, `QM-ES-BUS`, `QM-ES-ENT` |
| One eSign edition per account; all users on the same edition | eSign |
| Forms and add-ons require eSign Business or Enterprise on the same account | `QM-FRM`, `QM-CV`, `QM-IDV-50`, `QM-IDV-250` |
| Contract Vault quantity equal to the eSign users; Forms at most the eSign users | `QM-CV`, `QM-FRM` |
| Forms and add-ons follow the eSign subscription's term, billing option and renewal date | `QM-FRM`, `QM-CV`, `QM-IDV-50`, `QM-IDV-250` |
| A primary email domain can belong to one Quillmark account only | New accounts |
| The data region (US, EU or AU) is set at order and cannot be changed | New accounts |
| Orders above 2,000 users need approval by Quillmark (adds up to 3 business days) | eSign |

## 3. Partner Order Form

_Fields of the order form, a completed example, rejection reasons and the provisioning flow._

Use the Partner Order Form for every new customer account. Download the fillable PDF from the partner portal (Resources → Forms, current version `POF-2026-09`) and email it to partnerdesk@quillmark.example, or complete the same fields in the portal under Orders → New order. One form creates one customer account with its subscription.

### Form fields

| Section | Field | Required | Notes |
| --- | --- | --- | --- |
| A. Partner | Partner ID | yes | Format `QP-` followed by 5 digits |
| A. Partner | Partner order reference / PO number | yes | Printed on the invoice line for this customer |
| A. Partner | Order contact name and email | yes | Receives the acknowledgement and confirmation |
| B. Customer | Legal company name | yes | As it should appear in the account |
| B. Customer | Customer reference | no | Your own account ID for the customer, printed on the invoice |
| B. Customer | Address and country | yes | Country as ISO 3166-1 alpha-2 |
| B. Customer | Tax ID | no | VAT, GST or EIN |
| B. Customer | Primary email domain | yes | Must not belong to another Quillmark account |
| B. Customer | Data region | yes | `US`, `EU` or `AU`; cannot be changed later |
| C. Administrator | First name, last name, email, phone | yes | Receives the invite to activate the account |
| D. Products | SKU and quantity per line | yes | Users for eSign, Forms and Contract Vault; packs for Identity Verification |
| D. Products | Subscription | yes | Monthly or Annual |
| D. Products | Billing option | yes for Annual | Upfront or Monthly |
| D. Products | Requested start date | no | Default: the provisioning date. At most 60 days ahead |
| D. Products | Envelope overage | no | Allowed (default) or Blocked at allowance |
| E. Authorisation | Partner signatory name, title, date and signature | yes | Signed electronically in Quillmark or by hand |

### Completed example

```text
PARTNER ORDER FORM  POF-2026-09
A. Partner        QP-40218  Calder Document Solutions Ltd
                  PO: CDS-PO-7731   Contact: Morgan Diaz, orders@calderdocs.example
B. Customer       Brightwater Clinics LLC   Ref: ACC-3000
                  210 Market Street, Boise, ID 83702, US   EIN 84-0000000
                  Domain: brightwaterclinics.example   Data region: US
C. Administrator  Avery Cole, avery.cole@brightwaterclinics.example, +1 208 555 0100
D. Products       Subscription: Annual   Billing: Monthly   Start: 2026-11-02
                  QM-ES-BUS   x 12 users
                  QM-CV       x 12 users
                  QM-IDV-50   x 1 pack
                  Envelope overage: Allowed
E. Authorisation  Morgan Diaz, Sales Director, 2026-10-28, signed
```

### Provisioning flow

1. Submit the form by email or in the portal.
2. The partner desk acknowledges it with a case number (for example `ORD-2026-18452`) within 4 business hours, or returns it with the rejection reasons below within 1 business day.
3. Quillmark creates the account and its subscription within 2 business days of the acknowledgement, on the requested start date if later.
4. The administrator receives an email invite to set a password and activate the account. The invite is valid for 14 days and can be resent by the partner desk.
5. The order contact receives a confirmation with the Quillmark account ID, subscription start and end dates, products and quantities.
6. Charges start on the subscription start date and appear on the next monthly partner invoice.

```text
Subject: [ORD-2026-18452] Account provisioned: Brightwater Clinics LLC

Account ID:     QA-552019
Customer ref:   ACC-3000
Subscription:   Annual, billed monthly
Start date:     2026-11-02    Renewal date: 2027-11-02
Cancel notice:  by 2027-10-03 (30 days before renewal)
Products:       QM-ES-BUS x 12, QM-CV x 12, QM-IDV-50 x 1
Envelopes:      1,200 per month included, overage allowed
Admin invite:   sent to avery.cole@brightwaterclinics.example
```

### Rejection reasons

| Code | Reason | What to do |
| --- | --- | --- |
| `R01` | A required field is missing or unreadable | Complete the field and resubmit with the same case number |
| `R02` | Quantity below the edition minimum | Increase the quantity or choose another edition |
| `R03` | Forms or an add-on ordered without eSign Business or Enterprise | Add or change the eSign line |
| `R04` | Contract Vault quantity differs from the eSign users | Align the quantities |
| `R05` | The domain belongs to an existing Quillmark account | Request a transfer of the account to you (form `ATR-2026`) instead of a new order |
| `R06` | Partner account on credit hold | Contact partnerbilling@quillmark.example |
| `R07` | Form not signed or older than version `POF-2026-01` | Use the current form and sign it |

## 4. License change requests

_Seat, edition, add-on and subscription changes and cancellations, with effective dates and proration._

Every change to an existing customer account is a license change request (LCR). Submit it in the partner portal under Orders → License change, or by email to partnerdesk@quillmark.example with the subject `LCR <account ID> <change type>`. One request can contain several changes for the same account. The partner desk processes it within 2 business days of the acknowledgement.

### Request fields

| Field | Required | Notes |
| --- | --- | --- |
| Partner ID | yes | `QP-` number |
| Quillmark account ID | yes | `QA-` number from the provisioning confirmation |
| Customer name | yes | To double-check the account |
| Change type | yes | See the table below |
| SKU and new quantity | yes for seat, edition and add-on changes | The new total, not the difference |
| Requested effective date | no | Default: as soon as allowed by the rules below |
| Partner PO number | yes for increases and additions | Printed on the invoice |
| Reason | yes for cancellations | Free text |

### Change types

| Change type | Effective | Billing |
| --- | --- | --- |
| Seat increase | On processing | Prorated to the end of the current billing period on the next invoice |
| Seat decrease | At the next renewal (monthly subscriptions: next month) | New quantity billed from the renewal; request at least 30 days before an annual renewal |
| Edition upgrade (Starter → Business → Enterprise) | On processing | Prorated difference on the next invoice; the minimum of the new edition applies |
| Edition downgrade | At the next renewal | New price from the renewal; Forms and add-ons are removed if moving to Starter |
| Add Forms, Contract Vault or an Identity Verification pack | On processing | Prorated for user add-ons; a full pack charge for the month in which a pack is added |
| Remove Forms or an add-on | At the next renewal (monthly subscriptions: end of month) | Billing stops from the renewal |
| Change monthly to annual | On the first day of the next month | New annual term starts that day |
| Change annual to monthly, or billing option | At the next renewal | From the renewal |
| Envelope overage allowed / blocked | On processing | No charge |
| Cancellation | End of the current subscription | Requires 30 days notice before the renewal date; later requests apply at the following renewal |

> **Note:** Seats cannot be reduced during an annual subscription, and fees already invoiced are not refunded. Requests that break an order rule (for example a Business account below 3 users) are returned with the matching rejection code.

### Example request

```text
Subject: LCR QA-552019 Seat increase + add-on

Partner ID:       QP-40218
Account ID:       QA-552019   Brightwater Clinics LLC
Partner PO:       CDS-PO-7802
1. Seat increase  QM-ES-BUS  new total 18 users
2. Seat increase  QM-CV      new total 18 users
3. Add pack       QM-IDV-50  new total 2 packs
Effective:        as soon as possible
```

The confirmation lists each change with its effective date, the prorated amount where there is one and the next renewal date.

## 5. Partner invoice

_The monthly PDF invoice with a line per customer, its columns and an example._

Quillmark invoices each partner once a month for all its customers. The invoice is a PDF, issued on the third business day of the month, sent to the partner's billing contact and available in the partner portal under Billing. It is in the partner's contract currency (USD, EUR or AUD) and due within 30 days.

### What an invoice covers

- Recurring charges for the current month for monthly-billed subscriptions.
- Upfront charges for annual subscriptions billed upfront that start or renew during the month.
- Prorated charges for seat increases, upgrades and add-ons processed during the previous month.
- Envelope overage of the previous calendar month, in arrears.

### Invoice lines

The invoice has **one line per customer account**. A customer schedule on the following pages breaks each line down by SKU.

| Column | Content |
| --- | --- |
| Customer | Customer legal name and your customer reference |
| Account ID | Quillmark account ID (`QA-` number) |
| Partner PO | PO number of the order or of the latest change request |
| Period | Service period of the recurring charges |
| Recurring | Subscription and add-on charges at partner price |
| Prorations | Prorated charges for changes during the previous month |
| Overage | Envelopes above the allowance in the previous month, and their amount |
| Total | Line total before tax |

### Example

```text
QUILLMARK SOFTWARE, INC.            INVOICE QMI-2026-11-0418
Partner: QP-40218 Calder Document Solutions Ltd     Date: 2026-11-04   Due: 2026-12-04   Currency: USD

Customer (ref)                Account    Partner PO   Period                  Recurring  Prorations  Overage            Total
Brightwater Clinics (ACC-3000) QA-552019  CDS-PO-7731  2026-11-02..2026-12-01    467.20        0.00  0 env       0.00    467.20
Kestrel Logistics (ACC-2871)   QA-548811  CDS-PO-7410  2026-11-01..2026-11-30  1,040.00        0.00  212 env  186.56  1,226.56
Fenwick & Lowe (ACC-2650)      QA-540073  CDS-PO-6994  2026-11-01..2026-11-30    115.20        0.00  0 env       0.00    115.20
                                                                                                     Subtotal  1,808.96
                                                                                                     Tax           0.00
                                                                                                     Total     1,808.96

Customer schedule, QA-552019 Brightwater Clinics
  QM-ES-BUS  12 users  Annual, billed monthly  $23.20  278.40
  QM-CV      12 users  Annual, billed monthly   $6.40   76.80
  QM-IDV-50   1 pack   Annual, billed monthly $112.00  112.00
  ...
```

Envelope usage per customer is shown in the Overage column. Customer administrators see their own envelope usage in the admin console under Account → Usage. Quillmark does not provide invoices or usage in a machine-readable file.

### Disputes and credits

Raise disputes with partnerbilling@quillmark.example within 60 days of the invoice date, quoting the invoice number and account ID. Approved credits appear as a separate credit note.

## 6. Part 2: eSignature API overview

_Environments, conventions, rate limits and errors of the customer-facing API._

The eSignature API lets a Quillmark customer, or a software vendor building an app for Quillmark customers, send envelopes, use templates, manage recipients, download signed documents and receive envelope events. Every call acts inside one Quillmark account, as the user who authorised the app.

> **Note:** The eSignature API cannot create Quillmark accounts, add users or seats, change editions or add-ons, place orders or read invoices. Partners use the partner desk for these tasks (Part 1).

| Environment | Base URL | Notes |
| --- | --- | --- |
| Production | `https://api.quillmark.example/esign/v2` | Envelopes count against the account's allowance |
| Sandbox | `https://demo-api.quillmark.example/esign/v2` | Free developer accounts; envelopes are watermarked and never charged |

### Conventions

- JSON over HTTPS, UTF-8. Dates are ISO 8601 in UTC.
- Identifiers are opaque strings prefixed by type: `env_`, `doc_`, `rcp_`, `tpl_`, `whk_`.
- Lists are paginated with `limit` (max 100) and `cursor`; the response holds `next_cursor`.
- Documents are sent as base64 in JSON (up to 25 MB per envelope) or as `multipart/form-data`.
- Rate limit: 1,000 requests per hour per user and app, and 10 envelope creations per second per account. Exceeding it returns `429` with `Retry-After`.

### Errors

```json
{
  "error": {
    "code": "envelope_allowance_reached",
    "message": "The account has used its envelope allowance and overage is blocked by the administrator."
  }
}
```

| Status | Meaning |
| --- | --- |
| 400 | Validation failed; see `code` and `field` |
| 401 | Missing, expired or revoked access token |
| 403 | The user lacks the permission or the scope |
| 404 | Resource not found in this account |
| 409 | Conflict with the envelope status (for example voiding a completed envelope) |
| 422 | Account rule (for example `envelope_allowance_reached`, `feature_not_in_edition`) |
| 429 | Rate limit exceeded |

## 7. Authentication

_OAuth 2.0 authorization code grant for customer apps, tokens and scopes._

Apps use the OAuth 2.0 authorization code grant. Register the app in the Quillmark admin console (Settings → Apps and keys) to get a `client_id` and `client_secret` and to declare its redirect URIs. A user of the account signs in and consents; the app then calls the API on that user's behalf with that user's permissions.

### 1. Send the user to the consent page

```text
GET https://account.quillmark.example/oauth/authorize
    ?response_type=code
    &client_id=YOUR_CLIENT_ID
    &redirect_uri=https://app.example/callback
    &scope=envelopes.write templates.read webhooks.write
    &state=RANDOM_STATE
```

After consent the user is redirected to `redirect_uri` with `code` and `state`. The code is valid for 5 minutes.

### 2. Exchange the code for tokens

`POST /oauth/token`

Served at `https://account.quillmark.example`. Access tokens are valid for 1 hour, refresh tokens for 30 days of inactivity.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| grant_type | string | yes | `authorization_code` or `refresh_token` |
| code | string | for authorization_code | Code from the redirect |
| redirect_uri | string | for authorization_code | Same URI as in the authorize request |
| refresh_token | string | for refresh_token | Refresh token |
| client_id | string | yes | App client ID |
| client_secret | string | yes | App client secret |

**Example request**

```json
{
  "grant_type": "authorization_code",
  "code": "AUTHORIZATION_CODE",
  "redirect_uri": "https://app.example/callback",
  "client_id": "YOUR_CLIENT_ID",
  "client_secret": "YOUR_CLIENT_SECRET"
}
```

**Example response**

```json
{
  "access_token": "YOUR_ACCESS_TOKEN",
  "refresh_token": "YOUR_REFRESH_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "envelopes.write templates.read webhooks.write"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | invalid_grant | Code expired, already used or issued for another redirect URI |
| 401 | invalid_client | Unknown client or wrong secret |

### Read the signed-in user and account

`GET /me`

Returns the user the token acts for and the account's base URL and region. Call it after sign-in.

**Example response**

```json
{
  "user_id": "usr_7PQ2",
  "email": "avery.cole@brightwaterclinics.example",
  "account_id": "QA-552019",
  "account_name": "Brightwater Clinics LLC",
  "region": "us",
  "base_url": "https://api.quillmark.example/esign/v2",
  "permissions": [
    "send",
    "manage_templates"
  ]
}
```

| Scope | Grants |
| --- | --- |
| `envelopes.read` | Read envelopes, recipients and documents |
| `envelopes.write` | Create, send, correct and void envelopes |
| `templates.read` | List and read templates |
| `templates.write` | Create and change templates |
| `signing` | Create embedded signing sessions |
| `webhooks.write` | Register webhook endpoints |

## 8. Envelopes and documents

_Create, send, track and void envelopes, and download signed documents._

An envelope holds one or more documents, the recipients and the fields they complete. It is counted against the account's envelope allowance when it is sent, not when it is created as a draft.

| Status | Meaning |
| --- | --- |
| `draft` | Created, not sent; can be changed |
| `sent` | Sent to the first recipients |
| `delivered` | Opened by at least one recipient |
| `completed` | Every recipient has finished; documents sealed |
| `declined` | A recipient declined to sign |
| `voided` | Cancelled by the sender |
| `expired` | Not completed before the expiry date |

### Create an envelope

`POST /envelopes`

Creates a draft, or sends it immediately with `"status": "sent"`. Fields can be placed by coordinates or by anchor text found in the document.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| subject | string | yes | Email subject |
| message | string | no | Email message |
| documents | array | yes, unless template_id | `name`, `file_base64`, `order` |
| recipients | array | yes | `name`, `email`, `role` (`signer`, `approver`, `cc`), `routing_order`, `fields`, `require_id_verification` |
| template_id | string | no | Create from a template instead of documents |
| status | string | no | `draft` (default) or `sent` |
| expires_in_days | integer | no | 1 to 120; default from the account settings |
| metadata | object | no | Your own keys, returned in webhooks |

**Example request**

```json
{
  "subject": "Lease agreement, Unit 4B",
  "documents": [
    {
      "name": "Lease.pdf",
      "file_base64": "JVBERi0xLjcK...",
      "order": 1
    }
  ],
  "recipients": [
    {
      "name": "Jordan Lee",
      "email": "jordan.lee@mail.example",
      "role": "signer",
      "routing_order": 1,
      "fields": [
        {
          "type": "signature",
          "anchor": "/sig1/"
        },
        {
          "type": "date_signed",
          "anchor": "/date1/"
        }
      ]
    },
    {
      "name": "Renata Szabo",
      "email": "renata@harrowgate.example",
      "role": "signer",
      "routing_order": 2,
      "fields": [
        {
          "type": "signature",
          "anchor": "/sig2/"
        }
      ]
    }
  ],
  "status": "sent",
  "metadata": {
    "crm_deal_id": "D-10442"
  }
}
```

**Example response**

```json
{
  "id": "env_4KD81Q",
  "status": "sent",
  "subject": "Lease agreement, Unit 4B",
  "created_at": "2026-11-05T10:02:11Z",
  "sent_at": "2026-11-05T10:02:12Z",
  "expires_at": "2027-01-04T10:02:12Z",
  "recipients": [
    {
      "id": "rcp_A1",
      "email": "jordan.lee@mail.example",
      "status": "sent"
    },
    {
      "id": "rcp_A2",
      "email": "renata@harrowgate.example",
      "status": "created"
    }
  ]
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 422 | envelope_allowance_reached | Allowance used and overage blocked by the administrator |
| 422 | feature_not_in_edition | For example `require_id_verification` without Identity Verification checks left |
| 400 | document_unreadable | A document could not be converted |

### List envelopes

`GET /envelopes`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| status | query | string | no | Filter by status |
| from_date | query | string | no | Changed on or after this date |
| sender | query | string | no | Sender email; administrators only |

**Example response**

```json
{
  "data": [
    {
      "id": "env_4KD81Q",
      "status": "completed",
      "subject": "Lease agreement, Unit 4B",
      "completed_at": "2026-11-05T14:43:50Z"
    }
  ],
  "next_cursor": null
}
```

### Get an envelope

`GET /envelopes/{id}`

Returns the envelope with documents, recipients, their status and the audit events.

### Send a draft

`POST /envelopes/{id}/send`

**Example response**

```json
{
  "id": "env_4KD81Q",
  "status": "sent"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | not_a_draft | Only drafts can be sent |

### Void an envelope

`POST /envelopes/{id}/void`

Cancels an envelope that is not completed. Recipients are notified. A sent envelope still counts against the allowance.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| reason | string | yes | Shown to recipients |

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | envelope_completed | Completed envelopes cannot be voided |

### Download a document

`GET /envelopes/{id}/documents/{document_id}`

Returns the PDF (`application/pdf`). Use `combined` as `document_id` to get all documents in one PDF, and `certificate` to get the certificate of completion.

## 9. Templates, recipients and embedded signing

_Send from templates, correct recipients and sign inside your own app._

### List templates

`GET /templates`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| folder | query | string | no | Folder ID |
| search | query | string | no | Name contains |

**Example response**

```json
{
  "data": [
    {
      "id": "tpl_LEASE12",
      "name": "Residential lease 12 months",
      "roles": [
        "Tenant",
        "Landlord"
      ],
      "updated_at": "2026-10-14T08:00:00Z"
    }
  ],
  "next_cursor": null
}
```

### Create an envelope from a template

`POST /envelopes`

Map each template role to a recipient and prefill fields by their label.

**Example request**

```json
{
  "template_id": "tpl_LEASE12",
  "subject": "Your lease for Unit 4B",
  "roles": [
    {
      "role": "Tenant",
      "name": "Jordan Lee",
      "email": "jordan.lee@mail.example"
    },
    {
      "role": "Landlord",
      "name": "Renata Szabo",
      "email": "renata@harrowgate.example"
    }
  ],
  "prefill": {
    "monthly_rent": "1,850.00",
    "start_date": "2026-12-01"
  },
  "status": "sent"
}
```

**Example response**

```json
{
  "id": "env_4KD9ZT",
  "status": "sent",
  "template_id": "tpl_LEASE12"
}
```

### List recipients

`GET /envelopes/{id}/recipients`

**Example response**

```json
{
  "data": [
    {
      "id": "rcp_A1",
      "name": "Jordan Lee",
      "email": "jordan.lee@mail.example",
      "role": "signer",
      "routing_order": 1,
      "status": "completed",
      "signed_at": "2026-11-05T12:20:03Z"
    },
    {
      "id": "rcp_A2",
      "name": "Renata Szabo",
      "email": "renata@harrowgate.example",
      "role": "signer",
      "routing_order": 2,
      "status": "delivered"
    }
  ]
}
```

### Correct a recipient

`PATCH /envelopes/{id}/recipients/{recipient_id}`

Changes the name, email or phone of a recipient who has not finished. The recipient receives a new link.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | no | New name |
| email | string | no | New email |

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | recipient_completed | The recipient has already signed |

### Resend the notification

`POST /envelopes/{id}/recipients/{recipient_id}/resend`

### Create an embedded signing session

`POST /envelopes/{id}/recipients/{recipient_id}/signing-session`

Returns a one-time URL to open the signing experience in your app (iframe or new window). The recipient must have been created with `"embedded": true`. Requires the `signing` scope.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| return_url | string | yes | Where the signer is sent afterwards, with `event=signed`, `declined` or `cancelled` |
| frame_ancestors | array | no | Origins allowed to frame the session |

**Example request**

```json
{
  "return_url": "https://app.example/signed",
  "frame_ancestors": [
    "https://app.example"
  ]
}
```

**Example response**

```json
{
  "url": "https://sign.quillmark.example/s/one-time-session",
  "expires_at": "2026-11-05T10:07:12Z"
}
```

## 10. Webhooks

_Envelope and recipient events pushed to your endpoint._

Register an HTTPS endpoint to receive events for the envelopes of the account. Each delivery carries an `X-Quillmark-Signature` header: the HMAC-SHA256 of the raw body with the endpoint secret. Respond with `2xx` within 10 seconds; failed deliveries are retried with exponential backoff for 48 hours.

### Register an endpoint

`POST /webhooks`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| url | string | yes | HTTPS URL |
| events | array | yes | Event types, or `*` |
| include_documents | boolean | no | Attach the signed PDF to `envelope.completed` (base64) |

**Example request**

```json
{
  "url": "https://app.example/hooks/quillmark",
  "events": [
    "envelope.completed",
    "recipient.declined"
  ]
}
```

**Example response**

```json
{
  "id": "whk_19QF",
  "url": "https://app.example/hooks/quillmark",
  "secret": "YOUR_WEBHOOK_SECRET",
  "events": [
    "envelope.completed",
    "recipient.declined"
  ]
}
```

### List endpoints

`GET /webhooks`

### Delete an endpoint

`DELETE /webhooks/{id}`

| Event | Sent when |
| --- | --- |
| `envelope.sent` | The envelope was sent |
| `envelope.delivered` | A recipient opened the envelope |
| `recipient.signed` | A recipient finished signing |
| `recipient.declined` | A recipient declined |
| `recipient.id_verification_failed` | A recipient failed identity verification |
| `envelope.completed` | Every recipient finished; documents sealed |
| `envelope.voided` | The sender voided the envelope |
| `envelope.expired` | The envelope expired |

```json
{
  "id": "evt_0P2M",
  "type": "envelope.completed",
  "created_at": "2026-11-05T14:43:51Z",
  "data": {"envelope_id": "env_4KD81Q", "account_id": "QA-552019", "metadata": {"crm_deal_id": "D-10442"}}
}
```

There are no account, subscription, license or billing events: those are handled by the partner desk and the partner invoice (Part 1).

---

© 2026 Quillmark Software, Inc.. Partner desk: partnerdesk@quillmark.example. eSignature API support: developers@quillmark.example.
