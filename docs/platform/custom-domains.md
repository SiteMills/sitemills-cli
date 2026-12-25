# Multiple domains for one project

Open the project's **Domains** tab. The tab opens on the **Simple** view: enter a domain you own and click **Connect**. When your domain's DNS provider supports one-click setup (Domain Connect), SiteMills offers **Connect with \<provider\>** first so you can sign in at your provider and approve the two records for `www.<domain>` while keeping email and other records as they are (or choose **Change nameservers instead**). Otherwise, confirm that existing records such as email are kept and DNSSEC is off, then switch the two nameservers at your registrar — SiteMills names your registrar and links to its nameserver instructions; registrars that do not allow custom nameservers use DNS records in **Advanced** instead. Switch to the **Advanced** view for external DNS records, additional domains, subdomains, and primary-domain switching (the tab remembers your last choice).

To connect another address under your domain as the site's first one, such as
`shop.example.com`, enter it in full in either view. SiteMills shows the TXT and
CNAME records to add for it at your DNS provider; the rest of the domain, email
included, stays as it is. One-click setup, SiteMills nameservers, and buying are
for a whole domain and its `www` address.

In the **Advanced** view, with an existing primary domain, choose **Add domain**:

- **Buy a new domain** opens search and checkout above the workspace. Search
  does not charge your account. Review availability and price before paying.
  Registration depends on the environment's registrar and billing configuration.
- **Connect a domain I own → Keep my DNS provider** attaches an additional
  hostname such as `www.example.com`. Add the displayed TXT and CNAME records
  at your current DNS provider, then use **Check** to verify ownership, HTTPS,
  and website routing. Once both are in place, the HTTPS certificate is issued
  without further records, usually within a few minutes. Manual root-domain
  attachment is not supported.
- **Connect a domain I own → Let SiteMills manage DNS** accepts your registered
  domain, attaches `www`, and opens the existing managed DNS review. Compare the
  discovered records against your old provider, including email and subdomains;
  add anything missing. Review DNSSEC before confirming. Only then use the
  supplied nameservers at your registrar. This changes DNS hosting, not domain
  registration. The root redirects to that domain's `www` address. Disconnecting
  the domain before your registrar uses those nameservers removes SiteMills' copy
  of its DNS, so it can be set up again later, by this site or another; once the
  domain uses them, SiteMills keeps hosting its DNS (email included) after a
  disconnect. Deleting a project disconnects its custom domains the same way: a
  setup that never went live (or an unpaid checkout reservation) is freed for
  any site to set up, pending domain moves for the deleted project are removed,
  and a domain already using SiteMills nameservers keeps its DNS records (email
  included) until pointed elsewhere at the registrar. To keep a domain on
  another of your sites, move it first with **Move to another site** or
  `POST /domains/move`.

Each additional domain offers **DNS settings**, when managed DNS supports its
hostname, and the manual verification records. Existing managed DNS records can
be viewed, added, or deleted through that domain's panel, with provider-managed
website records protected by the provisioning service.

Every connected domain is served over HTTPS. A visitor who opens an `http://`
address is sent to the same page over `https://` (a `301`).

## Changing the preferred address

Use **Make primary** on a fully verified, routed additional domain. The change
preserves both domains, their verification tokens, provider identifiers,
certificates, purchase references, and managed DNS bindings. The former primary
becomes an additional domain. No new purchase or nameserver change is needed.

All connected domains continue serving the same published project. Making a
domain primary does not add automatic redirects or rewrite the site's canonical
URLs, links, cookies, or third-party callback registrations. Those are separate
site/application settings. Before disconnecting a primary that has additional
domains, promote another domain first. This prevents orphaning the other domains.

## Moving a domain to another of your sites

When a domain is connected to the wrong site, move it instead of disconnecting
and adding it again: **Move to another site** (under the main domain) or **Move**
(on an additional domain) in the Advanced view of the **Domains** tab, or
`POST /domains/move` with `{ "domain": "www.example.com", "targetProjectId": "..." }`.

- Both sites must have the same owner, and you need developer or owner access to
  both. To use a domain on someone else's site, add it there and prove DNS
  control (see the next section).
- The domain keeps its ownership record, HTTPS certificate and, when SiteMills
  hosts its DNS, its DNS zone and records. Nothing changes at the registrar or DNS
  provider and nothing is verified again. The other site starts serving it within
  a few minutes, once routing picks it up.
- It becomes the other site's main domain if that site has none, otherwise an
  additional domain. Moving a main domain makes one of this site's additional
  domains (a connected one first) the main domain; with none, this site is left
  without a custom domain.
- A domain being bought or disconnected doesn't move, and neither does one to a
  site that is buying a domain. If the other site's domains change during the
  move, nothing moves (`409`); try again.
- If the other site was itself waiting to take the domain over, that move ends:
  the domain is already there. No "moved away" notice is shown, since the same
  owner moved it.

## Moving a domain held by another SiteMills site

Each custom hostname (primary or additional) belongs to one SiteMills project at
a time. Adding a hostname already attached to another SiteMills site answers
`409` with `errorType` `HOSTNAME_CLAIMED`.

To move it, prove DNS control in either view of the **Domains** tab (**Move it
here with \<provider\>** when your DNS provider supports one-click setup,
**Use SiteMills nameservers** for `www.<domain>`, or **Move it here** to add the
record yourself) or via the takeover endpoints:

1. Start a transfer via one-click setup (`GET` / `POST /domain-connect/takeover`)
   so your DNS provider adds the proving record after you approve there (returning
   to SiteMills checks automatically), or manually (`POST /takeover` with
   `{ "domain": "www.example.com" }`) to get a verification TXT record
   (`txtHost`, `txtValue`). The same challenge stays valid for 7 days.
2. Publish that TXT record at the domain's DNS provider (if adding manually) and
   verify (`POST /takeover/verify`). `state` is `WAITING` until visible in public
   DNS, then `MOVED`: the hostname leaves the other site and attaches to this
   project (as its primary domain, or as an additional domain if a primary is
   already set). SiteMills also checks waiting moves every few minutes, so the
   move finishes once the record (or nameserver change) shows up even if nobody
   checks; `POST /takeover/verify` then answers `MOVED`. `DELETE /takeover/{hostname}`
   cancels a move that hasn't finished.
3. The project that lost the hostname shows a dismissible notice in its
   **Domains** tab for 30 days (`GET /notices`, `DELETE /notices/{hostname}`).
   If that project had started SiteMills-managed DNS for the domain and the domain
   never switched to the SiteMills nameservers, that unused setup is removed, so
   the new project can use SiteMills nameservers for it.

With SiteMills nameservers (`www.<domain>` only), SiteMills hosts the domain's
DNS with the verification record already in it, and manages the domain's DNS
after the move: `POST /takeover/{hostname}/managed` starts (or resumes) the
same DNS review as a new managed domain, `POST /takeover/{hostname}/managed/confirm`
confirms the reviewed records and shows the two nameservers, and
`GET /takeover/{hostname}/managed` reads the setup. Once the domain uses those
nameservers and SiteMills' DNS provider has activated the zone (or the record is
visible in the domain's own DNS), the move finishes (or `POST /takeover/verify`
finishes it). While the domain already uses them but the zone isn't active yet, the
move waits. SiteMills refuses this path when it already hosts the domain's DNS,
or when the domain already uses the zone's nameservers before the review is
confirmed; ask support in those cases.

Every SiteMills domain uses the same two nameservers, so the change itself doesn't
say which site it's for. SiteMills decides when the move starts instead:

- Only one site at a time can wait on a domain's nameservers. That site gets the
  domain once they change; others are refused until its wait ends.
- A site waits on one domain at a time (`409` `NAMESERVER_MOVE_IN_PROGRESS`, with
  the other `hostname`); cancel that move first, or add a DNS record instead.
- A site holds the domain for 48 hours at a time (`holdEndsAt` in the setup).
  When the hold ends, SiteMills stops checking the nameservers for it, another
  site may start, and `GET /takeover/{hostname}/managed` answers stage
  `HOLD_ENDED`; starting the move again (`POST /takeover/{hostname}/managed`)
  checks at once and holds it for another 48 hours if no other site has.
- A wait also ends when the site cancels it, or when another site proves
  control with its own record (TXT or one-click), which then gets the domain.
  Canceling is refused once the domain already points at SiteMills nameservers,
  because the move is then finishing.

## API and lifecycle

All routes below are beneath `/api/v1/dashboard/projects/{projectId}/domains`:

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/primary` | Promote an existing verified alias; body `{ "domain": "www.example.com" }` |
| POST | `/move` | Move a main or additional domain to another site with the same owner (write access to both); body `{ "domain": "www.example.com", "targetProjectId": "..." }` |
| POST | `/aliases` | Attach an existing hostname |
| POST | `/aliases/{domain}/verify` | Check domain readiness |
| DELETE | `/aliases/{domain}` | Disconnect an additional hostname |
| GET / POST | `/domain-connect` | Check one-click setup availability (`?domain=...`) or start Domain Connect setup for `www.<domain>` (`{ "domain": "example.com" }`) |
| GET / POST | `/domain-connect/takeover` | Check one-click move availability (`?domain=...`) or start moving a claimed hostname via Domain Connect (`{ "domain": "www.example.com" }`) |
| POST | `/takeover` | Start moving a hostname held by another SiteMills site; returns a 7-day TXT challenge (`txtHost`, `txtValue`). Ends this project's nameserver move of the hostname, if any (`409` once the domain uses the SiteMills nameservers) |
| POST | `/takeover/verify` | Check DNS for the takeover TXT record (or, with SiteMills nameservers, the delegation); moves the hostname once visible (`WAITING` or `MOVED`). SiteMills manages the domain's DNS afterwards only when the domain points at its nameservers |
| POST | `/takeover/{hostname}/managed` | Start or resume moving `www.<domain>` with SiteMills nameservers; returns the DNS review |
| GET | `/takeover/{hostname}/managed` | Read that move's DNS review/delegation status |
| POST | `/takeover/{hostname}/managed/confirm` | Confirm that move's reviewed records and DNSSEC; shows the nameservers |
| DELETE | `/takeover/{hostname}` | Cancel this project's unfinished move of the hostname (`204`); refused (`409`) once the domain points at SiteMills nameservers |
| GET | `/notices` | List hostnames moved away from this project by their DNS owner in the last 30 days |
| DELETE | `/notices/{hostname}` | Dismiss a domain release notice |
| POST | `/aliases/{domain}/managed` | Prepare this domain's DNS review |
| GET | `/aliases/{domain}/managed` | Read DNS review/delegation status |
| POST | `/aliases/{domain}/managed/confirm` | Confirm reviewed records and DNSSEC |
| GET / POST | `/aliases/{domain}/managed/records` | List or add DNS records |
| DELETE | `/aliases/{domain}/managed/records/{recordId}` | Delete an unprotected DNS record |

Existing primary-domain managed DNS routes remain unchanged. Mutations require
project write permission; status and record reads require project read access,
except the takeover routes: every `/takeover` route, including
`GET /takeover/{hostname}/managed`, requires project write permission, and only
`GET /notices` needs just read access.
Provider bindings come from project metadata, not caller-supplied identifiers.
Primary promotion and DNS mutations use the existing project operation lease.
Aliases retain independent managed DNS and payment fields. Missing managed DNS
fields in older records default to false.

Background reconciliation refreshes primary and additional domain verification
independently. One failed primary check must not suppress a healthy alias route.
A route is returned only with recent ownership, DNS, and HTTPS readiness and is
marked active after the infrastructure controller acknowledges it.

## Purchase failure handling

New domain checkout may be temporarily paused in an environment when registrar
billing is disabled (the buy button displays "Purchases paused"). Connecting an
already-owned domain remains available while purchases are paused.

If checkout can't start the payment, no payment is created and the project is
left as it was: a domain the checkout had just added to the project is taken off
again. A domain the project already had stays.

Domain checkout verifies payment server-side (project, domain, purchase metadata,
successful full payment, and no refund/dispute) before completing registration
and DNS provisioning. Pending registration is polled for a bounded window; if
registration fails or remains unresolved, do not pay again — check the domain
status or contact support for reconciliation or a refund.

## CLI Integration for Managed DNS

Developers and site owners can manage their project's custom domains and DNS records
directly from the terminal using `sitemills-cli`.

### Prerequisites
Log in to the target SiteMills platform:
```bash
sitemills-cli login
```

### 1. View Connected Domains
Inspect primary domain, aliases, routing status, and whether Managed DNS is active:
```bash
sitemills-cli domain PROJECT_ID
```
While a domain's ownership isn't proven yet, it also shows the TXT record to add at
your DNS provider:
```text
Verification:      TXT _sitemills-challenge.www.example.com -> <value>
```
Where SiteMills manages the domain's DNS, it adds that record itself, so none is shown.

### 2. List DNS Records
View all current DNS records (both system-locked routing records and customer records):
```bash
sitemills-cli domain dns list PROJECT_ID [--domain <aliasDomain>]
```
Example output:
```text
RECORD ID                           TYPE    NAME                           CONTENT                             TTL     PRIORITY  SYSTEM
----------------------------------------------------------------------------------------------------------------------------------------
rec_sys_cname_01                    CNAME   www.example.com                customers.sitemills.com             300     -         LOCKED (System)
rec_sys_apex_02                     A       example.com                    192.0.2.1                           Auto    -         LOCKED (System)
rec_sys_challenge_03                TXT     _sitemills-challenge.exampl... 8f3d8a1...                          300     -         LOCKED (System)
```

### 3. Adding Third-Party DNS Records (e.g., Hostinger Setup)
When a domain is managed by SiteMills, third-party services such as **Hostinger Email**
or **Hostinger Web Hosting** can be attached by adding their DNS records:

```bash
# Add Hostinger Primary and Secondary MX Records
sitemills-cli domain dns add PROJECT_ID --type MX --name @ --content mx1.hostinger.com --priority 5
sitemills-cli domain dns add PROJECT_ID --type MX --name @ --content mx2.hostinger.com --priority 10

# Add Hostinger SPF Verification Record
sitemills-cli domain dns add PROJECT_ID --type TXT --name @ --content "v=spf1 include:_spf.hostinger.com ~all"

# Add Hostinger DKIM / Domain Key Record
sitemills-cli domain dns add PROJECT_ID --type TXT --name hostingermail-a._domainkey --content "v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQ..."

# Point a subdomain (e.g., blog or mail) to Hostinger
sitemills-cli domain dns add PROJECT_ID --type CNAME --name blog --content connect.hostinger.com
```

### 4. Updating an Existing DNS Record
Update an existing record's content, TTL, or priority by ID or name/type:
```bash
# Update by Record ID
sitemills-cli domain dns update PROJECT_ID rec_12345 --content "v=spf1 include:_spf.hostinger.com include:sendgrid.net ~all"

# Update with custom TTL or Priority
sitemills-cli domain dns update PROJECT_ID rec_12345 --content mx1.hostinger.com --priority 10 --ttl 600
```

### 5. Deleting a DNS Record
Delete an obsolete or replaced record:
```bash
sitemills-cli domain dns delete PROJECT_ID rec_12345
```

### Security & Guardrails
- **System Record Protection**: Records essential for SiteMills platform routing (the `www` website CNAME to `customers.sitemills.com`, root apex HTTPS redirect, and `_sitemills-challenge` tokens) are marked `isSystem: true`. The CLI and backend explicitly reject attempts to modify or delete these records.
- **Type Whitelisting**: Supported record types are strictly validated: `A`, `AAAA`, `CNAME`, `TXT`, `MX`, `CAA`, `SRV`.
- **Reserved Name Filtering**: Challenge records (`_sitemills-challenge*`, `_acme-challenge*`, and `_cf-custom-hostname` for the website's own address) and website root targets cannot be added, overwritten or deleted.
- **Project Authorization**: All mutations require project write permissions and use Bearer tokens stored securely in `~/.sitemills/token-https%3A%2F%2Fsitemills.com` (file permission `0o600`). Tokens are never disclosed in command logs or error outputs.
- **Input Sanitization**: All URL parameters (`projectId`, `aliasDomain`, `recordId`) are strictly sanitized via URL encoding to prevent path traversal.
