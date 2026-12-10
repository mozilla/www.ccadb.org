# Submitting a Root or Trust Bit Removal Request

CA Owners use a **Root or Trust Bit Removal** case in the CCADB to ask a participating Root Store Operator (**Apple**, **Google Chrome**, **Microsoft**, or **Mozilla**) to remove one or more Root CA Certificates, turn off specific trust bits, apply a distrust-after constraint, or end Extended Validation (EV) treatment.

Each **Root or Trust Bit Removal** case targets **one** Root Store Program. You can include multiple Root CA Certificates in the same case (requested actions and outcomes are tracked per certificate), and use **Clone Request** to copy the request into a separate case for another Root Store Program.

> **Removal Requests vs. Other Case Types:** Use a **Root or Trust Bit Removal** case only to request removal, trust bit changes, distrust-after constraints, or EV removal from a Root Store Program. Continue using an [Add/Update Root Request](updates) case for routine updates to CA Owner details, audits, policy documents, and test websites, or [Submitting a Root Inclusion Request](inclusion) to apply for trust. Filing a removal request does not modify a Root CA Certificate record or pause applicable Root Store Program obligations until the Root Store Operator acts and syncs the outcome.

## Table of Contents

1. [Creating a Root or Trust Bit Removal Case](#1-creating-a-root-or-trust-bit-removal-case)
2. [Selecting Certificates and Completing Request Details](#2-selecting-certificates-and-completing-request-details)
   - [Adding or Removing Root Certificates](#adding-or-removing-root-certificates)
   - [Entering Case and Per-Certificate Request Fields](#entering-case-and-per-certificate-request-fields)
   - [Adding Constraint Entries](#adding-constraint-entries)
3. [Fields by Root Store Program](#3-fields-by-root-store-program)
   - [Apple](#apple)
   - [Google Chrome](#google-chrome)
   - [Microsoft](#microsoft)
   - [Mozilla](#mozilla)
   - [Date Formats](#date-formats)
4. [Submitting, Managing, and Tracking Your Request](#4-submitting-managing-and-tracking-your-request)
   - [Submitting to the Root Store Operator](#submitting-to-the-root-store-operator)
   - [Cloning a Request for Another Root Store](#cloning-a-request-for-another-root-store)
   - [Withdrawing a Request (Apple Only)](#withdrawing-a-request-apple-only)
   - [Closing a Case](#closing-a-case)
   - [Tracking Status and Comments (CASE PROGRESS)](#tracking-status-and-comments-case-progress)

---

## 1. Creating a Root or Trust Bit Removal Case

1. [Log in to the CCADB](https://ccadb.my.site.com/CustomLogin) (see [Getting Started](getting-started) if needed).
2. Click the **My CA** tab in the top navigation bar.
3. Click the **CASES** sub-tab under your CA Owner's name near the upper-left corner.
4. Click the **New** button on the right side of the page (below **Get URLs**).
5. Select **Root or Trust Bit Removal** and click **Next**.
6. In **Root Stores Applying To**, select the single Root Store Program (`Apple`, `Google Chrome`, `Microsoft`, or `Mozilla`) for this request and click **Save**.

The case opens with two tabs: the selected Root Store tab and **CASE PROGRESS**. A second Root Store Program cannot be added to the same case; submit one case per store using [Clone Request](#cloning-a-request-for-another-root-store).

---

## 2. Selecting Certificates and Completing Request Details

You can edit case fields, add or remove certificates, and modify request details while `Case Request Status` is `Initial Request Created` or `CA Providing Data`.

### Adding or Removing Root Certificates

1. In the **Root CA Certificates on this case** section, click **Add/Select Root Certificates**.
2. Select the Root CA Certificate(s) covered by your request and click **Save**.

Adding the first certificate moves `Case Request Status` to `CA Providing Data` and adds one expandable row per certificate (each backed by a `Root Case` record). Each row summarizes the certificate's current trust bits, requested action, request completion status (`Complete` or `N missing`), outcome, and sync status (`No change yet`, `N to sync`, or `Synced`). Reopen **Add/Select Root Certificates** to add or remove certificates before submission.

### Entering Case and Per-Certificate Request Fields

1. On the `Case Number [########]` card, click the **pencil icon**, enter the case-level fields for that Root Store Program, and click **Save**.
2. Expand a certificate row to view its five cards:
   - **CERTIFICATE:** Read-only summary of the Root CA Certificate.
   - **REQUEST:** Editable fields for your requested action and supporting details.
   - **CONSTRAINTS:** Constraint entries (displayed for actions that accept them).
   - **ROOT STORE:** Read-only review status, notes, outcome, and implementation details entered by the Root Store Operator.
   - **RECORD:** Read-only view of fields pending or synced to the live Root CA Certificate record.
3. Click the **pencil icon** on the **REQUEST** card and choose a **Requested Action**. CCADB only displays actions that apply to the certificate's current state (trust bit removal options for trust bits currently enabled, and EV removal only when EV treatment is currently active).
4. Complete the required fields for that action and click **Save**. Repeat for each certificate on the case.

All URL fields must contain a full web address starting with `https://` or `http://`.

### Adding Constraint Entries

The **CONSTRAINTS** card appears for `Constraint` requests on **Apple**, and for both `Constraint` and `Full removal` requests on **Google Chrome** and **Microsoft**. (**Mozilla** uses dedicated `Distrust After` actions with a proposed date field instead of constraint entries.)

1. Click **`+`** on the **CONSTRAINTS** card.
2. On **Google Chrome** and **Microsoft** cases, select the trust bits (EKUs) affected by the constraint. On **Apple** cases, no trust bits are selected because the constraint applies to all purposes.
3. Enter the constraint date (`Effective Date (from 00:00 UTC)` for Apple, `SCTNotAfter Date` for Google Chrome, or `Not Before Date` for Microsoft) and optional notes, then click **Save**.

A certificate may hold multiple constraint entries. At least one constraint entry is required to submit a `Constraint` request. Once the Root Store Operator records a `Date Applied` on an entry, that entry displays as `Applied` and is locked for the CA Owner.

---

## 3. Fields by Root Store Program

Only CA Owner-editable fields are listed below. Review each program's specific removal requirements on [Useful Resources: Root Store Information](../resources#root-store-information).

### Apple

Complete these fields in accordance with the [Apple Root Certificate Program Policy](https://github.com/apple/apple-root-program/blob/main/policy.md):

| Section | Field | Required to Submit | Notes |
|---|---|---|---|
| Case | `Acknowledgment` (Apple Root Program Policy) | Yes | Confirms that filing does not end or pause Apple Root Program Policy obligations |
| Case | `Public URL to Removal Request` | No | Full `https://` or `http://` URL |
| Request | `Requested Action` | Yes | `Full removal`, `Trust bit removal`, `Constraint`, or `EV removal only` |
| Request | `Trust Bit(s) to Remove` | Yes (for `Trust bit removal`) | At least one currently enabled trust bit must be selected |
| Request | `Signing Cessation Date` | Yes | Date signing ceased or will cease |
| Request | `Signing Cessation Attestation` | Yes | Required attestation checkbox |
| Request | `Reason for Request` | Yes | Explanation of the removal or constraint request |
| Constraints | `Effective Date (from 00:00 UTC)`, `Notes` | Yes (at least one entry for `Constraint`) | Applies to all purposes; no trust bit selection |

### Google Chrome

Complete these fields in accordance with the [Chrome Root Program Policy](https://g.co/chrome/root-policy):

| Section | Field | Required to Submit | Notes |
|---|---|---|---|
| Case | `Additional Info for Google Chrome` | No | Supplemental context for the request |
| Request | `Requested Action` | Yes | `Full removal`, `Constraint`, or `EV removal only` (`Trust bit removal` is not offered) |
| Request | `Desired Certificate Removal Date` | Yes (for `Full removal`) | Requested removal date |
| Request | `Desired EV Treatment Removal Date` | Yes (for `EV removal only`) | Requested EV removal date |
| Request | `Public URL to Removal Request` | Yes | Full `https://` or `http://` URL |
| Constraints | `Trust Bit(s) Affected`, `SCTNotAfter Date`, `Notes` | Yes (at least one entry for `Constraint`) | Available for `Constraint` and `Full removal` |

### Microsoft

> **Note:** Microsoft-specific fields and requirements for **Root or Trust Bit Removal** cases are still being finalized. Until published here, refer to the [Microsoft Trusted Root Program Requirements](https://aka.ms/RootCert) and follow the inline field prompts displayed in the CCADB case interface.

### Mozilla

Complete these fields in accordance with the [Mozilla Root Store Policy](https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/policy/):

| Section | Field | Required to Submit | Notes |
|---|---|---|---|
| Case | `Bugzilla Bug URL for Removal Request` | Yes | Full `https://` or `http://` URL to the Mozilla Bugzilla bug |
| Case | `Attestation` (Mozilla Root Store Policy) | Yes | Required attestation checkbox |
| Request | `Requested Mozilla Action` | Yes | `Remove Root Certificate`, `Remove Websites Trust Bit`, `Remove Email Trust Bit`, `Remove EV Treatment`, `Distrust After - Websites (TLS)`, or `Distrust After - Email (S/MIME)` |
| Request | `Proposed Websites / S/MIME Distrust-After Date` | Yes (for `Distrust After` actions) | Proposed distrust-after date |
| Request | `Earliest Acceptable Mozilla Implementation Date` | Yes | Earliest date Mozilla may implement the change |
| Request | `Reason for Request` | No | Explanation of the request |
| Request | `Last Date of Subscriber Certificate Issuance` | No | Date the last subscriber certificate was issued |
| Request | `Last Expiry Date of Issued Certificates` | No | Latest expiration date among issued certificates |
| Request | `Requested Completion Date (Nonbinding)` | No | Nonbinding target completion date |

### Date Formats

Dates are entered with a date picker and shown as `MM/DD/YYYY`. Four dates represent `00:00 UTC` on that calendar day and render read-only in ISO 8601 UTC format (for example, `2026-11-04T00:00:00Z`) so every viewer sees the same timestamp regardless of time zone: Apple constraint `Effective Date`, `Date Applied by Apple`, `Apple Block Date`, and Mozilla `Distrust for TLS After Date`.

---

## 4. Submitting, Managing, and Tracking Your Request

### Submitting to the Root Store Operator

Once the `Request` column shows `Complete` for every certificate and all required case-level fields are populated, click **Submit to Root Store** in the upper-right corner.

If any required item is missing (such as no certificates attached, missing acknowledgments or attestations, invalid URL formatting, or missing constraint entries), submission is blocked and an error message lists each missing item alongside its `Root Case` number.

On successful submission:
- `Case Request Status` changes to `Root Store Processing Data` and all CA Owner fields lock.
- The case-level Root Store Request Status updates to `Request Submitted` (if previously `CA Providing Data`), each certificate without a status updates to `Request Received`, and a confirmation email is sent to the case contact.
- If the Root Store Operator needs corrections or additional details, they return the case to `CA Providing Data` with comments in **CASE PROGRESS**. Update the fields and click **Submit to Root Store** again.

### Cloning a Request for Another Root Store

To submit the same request to another Root Store Program without re-entering every certificate and field:

1. Open the drop-down arrow (**`▼`**) next to **Get URLs** in the upper-right corner and click **Clone Request**.
2. Select the **Target Root Store** and click **Create Cloned Case**.

CCADB creates a new, independent case in `CA Providing Data` with a `Cloned From` link:
- **Copied:** Selected Root CA Certificates, matching requested actions, trust bits to remove, constraint entries with dates (mapped to the target store's names), `Reason for Request`, `Signing Cessation Date`, and requested dates. Mozilla's six actions map to and from the four common actions where a single match exists (otherwise the action stays blank). On an Apple case, `Public URL to Removal Request` also copies to a Google Chrome clone.
- **Not copied:** Policy acknowledgments and attestations, statuses, notes, outcomes, applied dates, and store-specific fields (such as Mozilla's Bugzilla URL or Google Chrome's desired removal dates).

Review the cloned case, complete any store-specific required fields and attestations, and click **Submit to Root Store**.

### Withdrawing a Request (Apple Only)

On **Apple** cases, the **Withdraw Request** button is available (before or after submission) until Apple has taken action: while case-level `Apple Request Status` is empty, `Not Applicable`, `CA Providing Data`, or `Request Submitted`, no certificate has an outcome, and no certificate status has moved past `Request Received`.

1. Click **Withdraw Request**.
2. Enter the reason for withdrawing and confirm.

`Case Request Status` changes to `Request Withdrawn by CA`, `Apple Request Status` updates to `Withdrawn` on the case and each certificate, and your reason is logged as a case comment. The case can then be closed without changing the certificate records.

### Closing a Case

To close a **Root or Trust Bit Removal** case, open the drop-down arrow (**`▼`**) next to **Get URLs** in the upper-right corner and click **Close Now**. Enter a **Reason for Close without Sync** (required) and click **Save**.

Closing sets `Case Request Status` to `Closed` and locks all cards on the case. CCADB blocks closure and lists any remaining blockers if closure requirements are not met (for example, if a certificate still lacks a recorded outcome or pending changes have not been synced, unless the Root Store Request Status is `Withdrawn`).

### Tracking Status and Comments (CASE PROGRESS)

The path bar under the case header shows four stages: `CA Providing Data` → `Root Store Processing Data` → `Sync Certificates` → `Close Case`. (`Sync Certificates` is active while a recorded outcome differs from the live certificate record; `Close Case` is active once all outcomes are synced.)

| Case Request Status | Meaning |
|---|---|
| `Initial Request Created` | Case created; no Root CA Certificates added yet |
| `CA Providing Data` | Editable by the CA Owner (after adding the first certificate, or after the Root Store Operator returns the case) |
| `Root Store Processing Data` | Submitted and locked for the CA Owner while the Root Store Operator reviews, records outcomes, and syncs |
| `Request Withdrawn by CA` | Withdrawn by the CA Owner (Apple cases only) |
| `Closed` | Case closed; all cards locked |

In addition to `Case Request Status`, the Root Store Operator updates two program-specific status fields during review:
- **Case-level `<Root Store> Request Status`:** `Not Applicable`, `CA Providing Data`, `Request Submitted`, `In Process`, `Approved`, `On Hold`, `Withdrawn`, or `Denied`.
- **Per-certificate Request Status:** `Request Received`, `Verification In Process`, `Approved`, `On Hold`, `Withdrawn`, `Denied`, or `Complete`.

> **Approval vs. Live Certificate Record Updates:** Setting a status to `Approved` records the Root Store Operator's decision only and does not modify the Root CA Certificate record. The live certificate record updates only after the Root Store Operator records an outcome of `Complete` or `Constraint applied` and syncs the certificate. Denied and withdrawn requests write no changes.

- **Viewing Pending or Synced Changes (`Show Changes`):** Click **Show Changes** in the `Root CA Certificates on this case` section to inspect a read-only comparison of case values against the live Root CA Certificate records.
- **Adding Comments (`CASE PROGRESS`):** Open the **CASE PROGRESS** tab and click **Add Comment** at any time while the case is open to share updates or respond to the Root Store Operator. Return, withdrawal, and sync events also add comments automatically.
