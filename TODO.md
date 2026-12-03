# Smart Canteen development backlog

Each row is one micro-version. The goal defines the issue scope and the acceptance check describes the evidence to collect before release. Use the [issue-to-tag workflow](AGENTS.md#issue-to-tag-workflow). Open an issue when its version is authorized. Actual delivery is recorded by the merged PR and verified tag.

**First submission.** Through v0.0.90, demonstrate registration, login, JWT and role checks, category and menu search and filters, administrator CRUD and availability, PostgreSQL migrations with Flyway, and a responsive React/Spring Boot demo from a clean checkout. The college rubric is unconfirmed. Cart and checkout begin after submission.

**Payment and kitchen sequencing.** Until payment verification is implemented, exercise kitchen behavior with verified-paid test fixtures. A real order may enter the kitchen only after verified payment. For cash, staff confirm receipt with the correct, unexpired, order-bound OTP. Consumption and settlement happen once. Preserve the agreed recipient and delivery channel.

**Release evidence.** [v0.0.1](https://github.com/SmartCanteenSystem/SmartCanteenSystem/tree/v0.0.1) established the contributor instructions. [Issue #3](https://github.com/SmartCanteenSystem/SmartCanteenSystem/issues/3) tracks this backlog and its release evidence. Later rows describe planned work.

## 1–15 · Repository and engineering foundation

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.1 | Establish contributor instructions | Compare AGENTS.md with the approved scope and verify the docs check passed on the tagged PR. |
| v0.0.2 | Publish the version backlog | Verify exactly 300 consecutive rows, each with a distinct goal and a check, and review the submission cutoff. |
| v0.0.3 | Establish a resumable progress record | A contributor can find the last verified tag, current issue, open decisions, and next action in PROGRESS.md. |
| v0.0.4 | Start the changelog | Each released entry identifies the delivered change and links to its issue or PR. |
| v0.0.5 | Introduce the project in the README | A reviewer can locate the scope, current capabilities, and planning documents from the repository landing page. |
| v0.0.6 | Add the micro-version issue form | A draft submission requires a version, goal, acceptance criterion, and test plan. |
| v0.0.7 | Add the bug issue form | The rendered form collects steps, expected and actual results, impact, and regression evidence. |
| v0.0.8 | Configure backlog labels and the submission milestone | Verify that the approved labels exist once and a submission issue can be filtered by milestone. |
| v0.0.9 | Add a PR verification checklist | A new PR prompts for the issue reference, test evidence, and progress update. |
| v0.0.10 | Automate roadmap integrity checks | CI accepts the roadmap and rejects fixtures with a duplicate ID, missing ID, or empty check. |
| v0.0.11 | Bootstrap Spring Boot on Java 21 | The committed Maven Wrapper builds the backend from a clean checkout. |
| v0.0.12 | Establish modular-monolith boundaries | A module dependency check accepts the initial package structure and detects a sample cycle. |
| v0.0.13 | Bootstrap the React application | A locked dependency install followed by a production build succeeds. |
| v0.0.14 | Integrate Tailwind CSS | A production build renders the application shell with its compiled Tailwind styles. |
| v0.0.15 | Document local configuration | A clean environment can resolve the documented settings using examples that contain no credentials. |

## 16–30 · Database, first connection, and customer identity

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.16 | Connect Spring Boot to PostgreSQL | The documented local configuration opens a connection and invalid settings yield a clear startup error. |
| v0.0.17 | Establish Flyway migrations | Startup migrates an empty database and a second startup leaves its migration history unchanged. |
| v0.0.18 | Expose backend readiness | The readiness endpoint reflects database availability and omits connection details. |
| v0.0.19 | Connect React to backend readiness | Stopping and restarting the backend changes the browser status and permits recovery. |
| v0.0.20 | Add backend CI | GitHub Actions builds on Java 21 and runs the JUnit suite using the Maven Wrapper. |
| v0.0.21 | Add frontend CI | A clean CI job installs locked dependencies, runs frontend tests, and builds React. |
| v0.0.22 | Add PostgreSQL integration CI | A fresh CI database runs Flyway and passes a real persistence test. |
| v0.0.23 | Create the users schema | PostgreSQL rejects a duplicate normalized email and enforces required identity fields. |
| v0.0.24 | Model the five roles | Tests enumerate the approved roles and confirm identical customer permissions. |
| v0.0.25 | Implement user persistence | A saved user can be retrieved by normalized email without exposing the stored hash through the API model. |
| v0.0.26 | Validate registration input | Accepted customer input and invalid email, password, and role examples match the approved contract. |
| v0.0.27 | Hash passwords with BCrypt | The stored value differs from the password and passes BCrypt verification. |
| v0.0.28 | Expose customer registration | One valid request creates one customer and returns the documented safe response. |
| v0.0.29 | Reject privileged public registration | Direct staff and administrator signup requests create no account. |
| v0.0.30 | Handle concurrent duplicate signups | Two simultaneous requests for one normalized email leave one row and controlled responses. |

## 31–45 · Authentication, authorization, and catalog schema

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.31 | Provide private initial administrator setup | An authorized operator provisions one administrator using external credentials and can safely rerun setup. |
| v0.0.32 | Authenticate email and password | Valid credentials succeed and invalid email and password cases yield the same public error. |
| v0.0.33 | Issue access JWTs | A test verifies the signature, subject, expiry, and expected claims using test-only keys. |
| v0.0.34 | Validate access JWTs | Valid tokens pass and expired, malformed, or incorrectly signed tokens fail. |
| v0.0.35 | Expose the current-user endpoint | Authenticated callers see only their own safe profile fields. |
| v0.0.36 | Enforce server-side role authorization | Direct requests distinguish anonymous, customer, staff, and administrator permissions. |
| v0.0.37 | Standardize submission API errors | Validation, authentication, and authorization failures follow the documented shape without stack traces. |
| v0.0.38 | Build customer registration UI | Each customer role can register and invalid fields have accessible messages. |
| v0.0.39 | Build the login screen | A registered customer signs in successfully and receives useful feedback for a rejected attempt. |
| v0.0.40 | Handle browser session lifecycle | Sign-in, expiry, and sign-out leave protected screens in the expected state. |
| v0.0.41 | Add role-aware navigation | Customer and administrator sessions see appropriate destinations, including on direct navigation. |
| v0.0.42 | Create the categories schema | Migration tests exercise required fields and the approved category uniqueness rule. |
| v0.0.43 | Create the menu_items schema | PostgreSQL rejects invalid prices, missing required data, and unknown category references. |
| v0.0.44 | Implement catalog persistence | Integration tests round-trip category, price, and availability without precision loss. |
| v0.0.45 | Seed a reproducible demo catalog | Running the explicit demo seed twice yields the same representative catalog. |

## 46–60 · Catalog reads and administrator changes

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.46 | List categories | The API returns the seeded categories in stable order. |
| v0.0.47 | List menu items | The API returns customer-facing item fields from PostgreSQL. |
| v0.0.48 | Retrieve menu item details | An existing ID returns the correct item and an unknown ID returns 404. |
| v0.0.49 | Render the customer menu | The browser displays live item names, prices, categories, and availability. |
| v0.0.50 | Render menu item details | A customer can open an item and return to the menu. |
| v0.0.51 | Create categories as administrator | A valid admin request succeeds and the equivalent customer request is denied. |
| v0.0.52 | Edit categories as administrator | Renaming a category updates catalog responses without changing its ID. |
| v0.0.53 | Remove categories safely | Empty and referenced categories follow the approved removal policy without orphaned items. |
| v0.0.54 | Create menu items as administrator | A valid item persists and an invalid price or category creates no item. |
| v0.0.55 | Edit menu items as administrator | An edited item retains its ID and the customer API shows the new value. |
| v0.0.56 | Remove menu items as administrator | A removed item disappears from browsing under the approved catalog policy. |
| v0.0.57 | Update food availability | An authorized toggle changes the item state on the next customer read. |
| v0.0.58 | Build administrator category controls | Create, rename, and remove work in the browser and conflicts have actionable messages. |
| v0.0.59 | Build the administrator item editor | A browser user with admin access can create and edit a persisted item. |
| v0.0.60 | Implement text search | Tests cover matching, mixed-case, blank, and no-match queries. |

## 61–75 · Menu discovery and responsive submission UI

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.61 | Filter by category | Selecting a category restricts results and clearing it restores the full result set. |
| v0.0.62 | Filter by availability | Available and unavailable fixtures match each supported filter state. |
| v0.0.63 | Combine search and filters | All selected conditions apply together, including when the intersection is empty. |
| v0.0.64 | Paginate catalog results | Stable paging traverses a seeded dataset without duplicates or omissions. |
| v0.0.65 | Build the search control | A customer can type and clear a search and stale responses cannot replace newer results. |
| v0.0.66 | Build category and availability controls | Filters preserve the query and reset returns the unfiltered menu. |
| v0.0.67 | Build customer paging controls | Changing criteria resets an invalid page and boundary controls behave correctly. |
| v0.0.68 | Add administrator removal confirmation | Cancel preserves the selected item and confirm removes the intended item. |
| v0.0.69 | Build availability toggles | A successful toggle persists and a rejected change reconciles with server state. |
| v0.0.70 | Adapt customer screens to phones | Registration, login, menu, and filters fit the agreed phone viewport without horizontal scrolling. |
| v0.0.71 | Support keyboard navigation | A tester can sign in, search, filter, and open an item using visible keyboard focus. |
| v0.0.72 | Handle menu loading, empty, and failure states | Each state is distinct and retry recovers after a transient API failure. |
| v0.0.73 | Preserve menu filters on detail navigation | Opening an item and using Back restores the prior query, filters, and page. |
| v0.0.74 | Make administrator forms accessible | Each required field has a label, and validation errors can be reached and understood by keyboard. |
| v0.0.75 | Handle stale administrator edits | In a two-session catalog edit, the second editor sees the documented conflict outcome without silent data loss. |

## 76–90 · Submission verification and v0.0.90 release

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.76 | Handle a removed item during browsing | Opening an outdated item link offers a clear route back to the live catalog. |
| v0.0.77 | Document submission API contracts | OpenAPI describes registration, login, catalog reads, and admin writes including errors and authorization. |
| v0.0.78 | Test the customer submission journey | An integration test registers a customer, signs in, and retrieves filtered menu data. |
| v0.0.79 | Test the administrator catalog journey | Create, update, availability toggle, and removal pass against PostgreSQL. |
| v0.0.80 | Verify the submission role matrix | Parameterized tests cover each privileged catalog operation across all five roles. |
| v0.0.81 | Test catalog rendering | Frontend fixtures verify availability labels and displayed prices. |
| v0.0.82 | Test frontend authentication recovery | Expiry, protected navigation, and successful reauthentication pass automated tests. |
| v0.0.83 | Test administrator form errors | Rejected edits preserve input and identify the failed operation. |
| v0.0.84 | Configure browser origin policy | The approved frontend origin works and an unapproved origin receives no cross-origin permission. |
| v0.0.85 | Add a full-stack submission smoke test | A running browser and backend pass the customer browse and administrator update scenario. |
| v0.0.86 | Verify migration reproducibility | CI exercises both fresh startup and restart against the already migrated schema. |
| v0.0.87 | Document clean-checkout setup | An evaluator can build, migrate, seed, and start both services using the README. |
| v0.0.88 | Write the academic demo walkthrough | A timed rehearsal covers registration, login, search, filters, admin CRUD, and availability. |
| v0.0.89 | Rehearse the candidate submission | Record the exact commit, environment, demo outcome, CI results, and any unconfirmed rubric items. |
| v0.0.90 | Release the working full-stack submission | From a clean checkout demonstrate JWT-backed access, persisted menu changes, search and filters. Link passing CI and the verified release tag. |

## 91–105 · Cart

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.91 | Define the cart contract | Approval examples cover ownership, quantity limits, unavailable items, and price changes. |
| v0.0.92 | Create the carts schema | PostgreSQL enforces ownership and the agreed active-cart uniqueness rule. |
| v0.0.93 | Create the cart_items schema | Constraints enforce valid quantity, existing references, and one line per cart and item. |
| v0.0.94 | Retrieve the customer's cart | An empty cart has a stable shape and another customer's contents are inaccessible. |
| v0.0.95 | Add an available item | An authenticated addition creates a line in the caller's cart. |
| v0.0.96 | Handle repeated additions | Adding the same item updates the single existing line according to the quantity rule. |
| v0.0.97 | Change cart quantity | Valid values persist and invalid input preserves the prior quantity. |
| v0.0.98 | Remove a cart line | Removing one owned line leaves other customers and lines unaffected. |
| v0.0.99 | Calculate server-side cart totals | Decimal fixture totals match expected values despite a changed client-supplied amount. |
| v0.0.100 | Handle concurrent cart edits | Concurrent requests preserve uniqueness and the specified quantity outcome. |
| v0.0.101 | Add menu-to-cart controls | Customers can add an available menu item and see confirmation. |
| v0.0.102 | Build the cart screen | Displayed lines, quantities, amounts, and total match the server response. |
| v0.0.103 | Build cart edit controls | Quantity changes and removals persist and rejected changes recover visibly. |
| v0.0.104 | Flag newly unavailable cart items | A change after addition is visible and blocks invalid checkout. |
| v0.0.105 | Verify cart persistence | A returning customer sees the saved cart and another account sees its own. |

## 106–120 · Checkout and order placement

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.106 | Define the order lifecycle | The approved transition table identifies source, destination, actor, and verified payment as a prerequisite for kitchen entry. |
| v0.0.107 | Create the orders schema | Migration tests verify owner, identifier, totals, and initial state. |
| v0.0.108 | Create the order_items schema | Purchased item name, quantity, and unit price persist with their order. |
| v0.0.109 | Create order_status_history | A transition records order, previous and new state, time, and actor. |
| v0.0.110 | Produce a checkout preview | The server returns recalculated line amounts and blocking cart changes. |
| v0.0.111 | Build checkout review | The customer sees the server-calculated lines and final amount before submitting. |
| v0.0.112 | Validate placement preconditions | Empty carts, invalid quantities, and unavailable items produce no order. |
| v0.0.113 | Place the order atomically | Header, lines, and initial history commit or roll back together; an unpaid order stays outside the kitchen. |
| v0.0.114 | Preserve historical prices | Later menu name and price changes leave the purchased lines and totals unchanged. |
| v0.0.115 | Deduplicate placement retries | Repeated submission of the same request yields one logical order and changed input is handled explicitly. |
| v0.0.116 | Clear purchased cart contents | Success clears purchased lines and failure preserves the cart. |
| v0.0.117 | Resolve changed checkout prices | A changed price triggers the approved customer reconfirmation before placement. |
| v0.0.118 | Expose customer order details | An owner can retrieve an order and a second customer cannot retrieve it by ID. |
| v0.0.119 | Build order confirmation | The assigned reference and persisted total remain visible after refresh. |
| v0.0.120 | Test cart-to-order checkout | A browser adds items, reviews, places once, and retrieves the confirmed order awaiting payment. |

## 121–135 · Kitchen eligibility and order tracking

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.121 | Provision staff privately | The approved administrator procedure creates staff access without public role escalation. |
| v0.0.122 | Expose the paid kitchen queue | Staff can list orders with verified payment; unpaid, pending, and failed payments are excluded server-side. |
| v0.0.123 | Build the staff queue screen | A verified-paid fixture appears with its reference, age, status, and preparation items. |
| v0.0.124 | Accept a paid order | Only an authorized staff member can accept an eligible order once; unpaid fixtures are rejected by the API. |
| v0.0.125 | Start preparation | The server rechecks verified payment and the allowed predecessor before recording preparation. |
| v0.0.126 | Mark a prepared order ready | Staff can mark an eligible order ready and its customer sees the update. |
| v0.0.127 | Resolve concurrent transitions | Competing updates produce one valid transition and a controlled stale-state response. |
| v0.0.128 | Expose tracking history | Owners receive their order's transitions in stable chronological order. |
| v0.0.129 | Build the tracking timeline | Displayed milestones and current state match persisted history after refresh. |
| v0.0.130 | Refresh active tracking | Updates appear on an active order and polling stops at a terminal state. |
| v0.0.131 | Filter the staff queue | Staff can isolate actionable statuses without exposing unverified payments. |
| v0.0.132 | Build staff transition controls | Eligible actions work and a stale request refreshes the displayed server state. |
| v0.0.133 | Show kitchen quantities clearly | A multi-line paid order displays the correct preparation quantities on a narrow staff screen. |
| v0.0.134 | Verify payment gating by method | Tests using fixtures cover Razorpay, staff-verified UPI, and OTP-confirmed cash. Pending orders cannot enter or start kitchen work. |
| v0.0.135 | Verify the kitchen handoff | A fixture moves from pending to verified payment before appearing for staff, then its transitions appear to the customer. |

## 136–150 · Payment foundation and Razorpay Test Mode

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.136 | Define payment states | Approved examples distinguish attempted, confirmed, failed, and refunded payments from order state. |
| v0.0.137 | Create the payments schema | References, amount, currency, method, and provider identifiers obey the agreed integrity constraints. |
| v0.0.138 | Record payment attempts | Stored order ownership and amount determine the attempt despite edited client input. |
| v0.0.139 | Select a payment method | Checkout presents approved methods and persists the selected method. |
| v0.0.140 | Introduce the Razorpay adapter | Adapter tests run without credentials and external integration requires explicit Test Mode settings. |
| v0.0.141 | Create provider test orders | A Razorpay test order links to the correct internal payment, amount, and currency. |
| v0.0.142 | Launch test checkout | The owner can open the Razorpay test UI using only public frontend settings. |
| v0.0.143 | Verify checkout signatures | A valid fixture passes and altered signatures cannot confirm a payment. |
| v0.0.144 | Verify provider payment facts | A mismatched order, amount, currency, or ineligible provider state prevents settlement. |
| v0.0.145 | Authenticate incoming webhooks | An authentic fixture is accepted and altering its signed payload is rejected. |
| v0.0.146 | Deduplicate payment events | Repeated delivery produces one settlement and one kitchen eligibility change. |
| v0.0.147 | Reconcile callback and webhook ordering | Either arrival order leads to one verified financial outcome. |
| v0.0.148 | Handle abandoned payments | The UI offers recovery while the order remains unpaid and outside the kitchen. |
| v0.0.149 | Retry eligible payments | A failed attempt can be retried and a settled order cannot be confirmed twice. |
| v0.0.150 | Verify the Razorpay Test Mode journey | Record redacted success, failure, and retry evidence and confirm kitchen entry only after settlement. |

## 151–165 · Staff-verified UPI and cash OTP

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.151 | Document UPI review evidence | The owner-approved procedure identifies independent staff checks and rejection reasons. |
| v0.0.152 | Submit a UPI reference | Only the owner can submit and the order stays pending outside the kitchen. |
| v0.0.153 | Prevent UPI reference reuse | A repeated reference cannot credit two payments. |
| v0.0.154 | List pending UPI reviews | Authorized staff see pending entries and customers cannot enumerate the queue. |
| v0.0.155 | Approve a verified UPI payment | Staff verification records the actor and time and settles an eligible payment once. |
| v0.0.156 | Reject a UPI submission | A rejection records the reason and preserves unpaid status. |
| v0.0.157 | Build UPI review controls | Staff can inspect evidence and save an approval or rejection. |
| v0.0.158 | Show UPI review status | Customers see their own pending, approved, or rejected result and next action. |
| v0.0.159 | Record the agreed cash OTP procedure | Confirm the existing recipient, delivery channel, lifetime, and staff cash-receipt step with the owner before implementing delivery. |
| v0.0.160 | Issue an order-bound cash OTP | A Flyway migration for `verification_otps` stores a protected challenge bound to one order and cash purpose with enforced expiry. |
| v0.0.161 | Deliver the cash OTP | Only the agreed recipient receives it through the agreed channel. The staff queue omits the value. |
| v0.0.162 | Verify cash receipt with the OTP | Authorized staff confirming cash receipt must present the correct unexpired OTP. Consumption and settlement occur once together. |
| v0.0.163 | Limit cash OTP attempts and resends | Wrong, expired, superseded, and reused codes cannot settle a payment or admit it to the kitchen. |
| v0.0.164 | Build cash verification controls | Staff can confirm receipt through the approved flow and the customer sees the persisted outcome. |
| v0.0.165 | Test concurrent offline-method confirmations | Concurrent UPI approvals or cash verifications yield one settlement and one eligible kitchen order. |

## 166–180 · Cancellations and refunds

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.166 | Define cancellation eligibility | Approved examples specify actor, order state, payment state, cutoff, and refund entitlement. |
| v0.0.167 | Expose cancellation eligibility | Owners see whether their order can be canceled and the applicable reason. |
| v0.0.168 | Cancel an eligible unpaid order | Order and history changes commit together and the order stays outside the kitchen. |
| v0.0.169 | Build cancellation confirmation | Confirm identifies the order and consequences and dismiss preserves its state. |
| v0.0.170 | Resolve cancellation and preparation races | Concurrent actions produce one policy-valid outcome and matching history. |
| v0.0.171 | Create the refunds schema | Constraints preserve payment, order, amount, status, identifier, and timestamps. |
| v0.0.172 | Calculate refundable balance | Prior refunds are accounted for and total refundable funds cannot exceed settlement. |
| v0.0.173 | Record a paid cancellation obligation | An eligible paid cancellation records one refund obligation despite retries. |
| v0.0.174 | Submit a Razorpay test refund | The external test refund reference links to the correct internal payment. |
| v0.0.175 | Reconcile provider refund status | Pending, failed, and successful test responses yield the documented internal states. |
| v0.0.176 | Record manual refunds | Authorized personnel record the approved evidence and actor for cash or UPI refunds. |
| v0.0.177 | Deduplicate refund execution | Concurrent approvals and retries cannot refund the same obligation twice. |
| v0.0.178 | Display refund tracking | The owner sees their refund amount, status, and timestamps. |
| v0.0.179 | Build the refund exception queue | Authorized reviewers can locate pending or failed refunds and identify the permitted next action. |
| v0.0.180 | Verify a paid cancellation | Order history, refund result, and remaining balance agree end to end. |

## 181–195 · Pickup, digital receipts, and order history

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.181 | Define pickup eligibility | Approved examples cover readiness, verified payment, expiry, cancellation, and prior pickup. |
| v0.0.182 | Create the pickup_qr schema | Protected token data belongs to one order with expiry and consumption state. |
| v0.0.183 | Issue a pickup credential | Only an eligible order receives a credential and repeated issuance follows the agreed rule. |
| v0.0.184 | Display the pickup QR | The owner can present a scannable code whose payload omits personal and financial data. |
| v0.0.185 | Validate pickup on the server | Staff checks enforce credential, eligibility, expiry, and verified payment. |
| v0.0.186 | Consume pickup credentials atomically | Simultaneous scans create one completed pickup and one history entry. |
| v0.0.187 | Build the staff scanner | Sample scans return clear success, expired, and previously used outcomes. |
| v0.0.188 | Recover from camera failure | Denied or unavailable camera access displays the owner-approved recovery procedure. |
| v0.0.189 | Invalidate ineligible pickup credentials | A disqualifying order change prevents pickup with an earlier credential. |
| v0.0.190 | Expose a digital receipt | The owner receives the order reference, historical prices, itemized totals, and payment state. |
| v0.0.191 | Render printable receipts | Print preview includes identifiers, itemization, and totals without clipping. |
| v0.0.192 | Expose paginated order history | Only owned orders appear in stable newest-first order. |
| v0.0.193 | Build the order history screen | Paging and opening an order lead to the correct details and receipt. |
| v0.0.194 | Reflect refunds on receipts | Original paid amount, refunded amount, and balance reconcile. |
| v0.0.195 | Verify pickup through receipt | A verified-paid ready order proceeds through staff pickup to a completed receipt. |

## 196–210 · Email verification, account recovery, Google, and sessions

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.196 | Deliver registration verification email | A local inbox receives an expiring single-use challenge and routine logs omit its value. |
| v0.0.197 | Complete email verification | A valid challenge verifies the account once. Expired, replayed, and superseded challenges fail. |
| v0.0.198 | Request password recovery | Known and unknown emails get equivalent public responses and only an eligible user receives a message. |
| v0.0.199 | Complete password recovery | A user resets via the inbox and browser; wrong-purpose and reused challenges fail and the old password stops working. |
| v0.0.200 | Configure Google OpenID Connect | The approved callback and scopes work with externally supplied test credentials. |
| v0.0.201 | Validate Google identity responses | Tests cover request correlation, issuer, audience, and expiry before identity is accepted. |
| v0.0.202 | Map Google signups to customers | A new identity can receive only an approved customer role. |
| v0.0.203 | Link existing identities safely | A matching email requires the agreed proof of ownership and cannot grant privileged access. |
| v0.0.204 | Build Google sign-in UI | Success, cancellation, and provider failure all return to usable screens. |
| v0.0.205 | Create the refresh_tokens schema | Protected identifiers, owner, expiry, revocation, and token rotation relationships persist. |
| v0.0.206 | Issue refresh sessions | Approved login creates a refresh session under the selected browser storage policy. |
| v0.0.207 | Rotate refresh tokens | Renewal atomically replaces the old token and returns a usable access token. |
| v0.0.208 | Detect reuse of a rotated token | Reuse produces the documented session-family response in a controlled test. |
| v0.0.209 | Revoke sessions | Logout prevents refresh and recovery revokes the sessions required by policy. |
| v0.0.210 | Coordinate browser renewal | Concurrent expired requests use one renewal and recover predictably when it fails. |

## 211–225 · Notifications, feedback, and ratings

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.211 | Create the notifications schema | Recipient, event, creation time, and read state persist with valid references. |
| v0.0.212 | Notify on order transitions | A qualifying committed transition produces one notification for the correct customer. |
| v0.0.213 | Notify on payment and refund outcomes | Replayed financial events produce one appropriate outcome message. |
| v0.0.214 | Expose the notification inbox | Users retrieve only their own paginated messages. |
| v0.0.215 | Mark notifications read | The operation is idempotent and cannot update another recipient's record. |
| v0.0.216 | Build the notification inbox | Messages link to the correct authorized order and display read state. |
| v0.0.217 | Display unread counts | Counts match inbox state after reading and refreshing. |
| v0.0.218 | Define rating eligibility and visibility | Approved examples identify the eligible purchaser, rated target, scale, and visibility. |
| v0.0.219 | Create the feedback schema | Constraints enforce the rating range and one submission per eligible target. |
| v0.0.220 | Submit feedback | Only the purchaser can submit after the approved order state. |
| v0.0.221 | Build the feedback form | Eligible users see the form and can confirm the persisted result. |
| v0.0.222 | Provide administrator feedback review | Authorized administrators can inspect feedback and its order reference. |
| v0.0.223 | Calculate rating summaries | A known dataset produces the expected average and count, including the empty case. |
| v0.0.224 | Display rating summaries | Approved screens show the average and count or an understandable empty state. |
| v0.0.225 | Verify feedback privacy and rendering | Ownership and visibility tests pass and user text renders as text in customer and admin views. |

## 226–240 · Administration, analytics, and CSV export

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.226 | Define sales reporting rules | Approved examples state timezone, reporting date, gross, net, refunds, and exclusions. |
| v0.0.227 | Expose administrator dashboard totals | Seeded order, payment, and refund counts match expected totals. |
| v0.0.228 | Build the admin dashboard | Administrators can see the totals and other roles cannot retrieve the data. |
| v0.0.229 | Filter reports by period | Transactions at both approved date boundaries are counted correctly. |
| v0.0.230 | Calculate daily sales | Grouped daily gross, refund, and net figures match deterministic fixtures. |
| v0.0.231 | Break down sales by method | Method subtotals reconcile to the same period's total. |
| v0.0.232 | Report item sales | Historical quantities and line values remain accurate after catalog changes. |
| v0.0.233 | Render sales trends | Administrators can read each daily figure from the chart or accompanying table. |
| v0.0.234 | Surface operational exceptions | Dashboard links open the matching pending verification, refund, or order queue. |
| v0.0.235 | Export sales CSV | Exported figures match the dashboard for the selected period. |
| v0.0.236 | Handle spreadsheet-safe CSV values | Fixtures cover quoting, delimiters, newlines, and formula-like text in exported cells. |
| v0.0.237 | Build export controls | An administrator downloads the selected report with an identifiable date range and filename. |
| v0.0.238 | Bound report queries | Documented date or size limits yield actionable validation errors. |
| v0.0.239 | Reconcile cross-period refunds | A later-period refund follows the approved rule in both dashboard and CSV. |
| v0.0.240 | Verify reporting end to end | An order-to-refund fixture reconciles underlying records, dashboard metrics, and export rows. |

## 241–255 · Audit and security verification

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.241 | Define the audit event catalog | Each covered action has an actor, target, result, allowed fields, and authorized viewers. |
| v0.0.242 | Create the audit_logs schema | The migration supports actor, action, target, time, result, and indexed retrieval. |
| v0.0.243 | Audit catalog changes | Privileged catalog changes are attributable to the administrator and affected record. |
| v0.0.244 | Audit financial decisions | UPI reviews, cash confirmations, and refunds are traceable without OTPs or sensitive payment data. |
| v0.0.245 | Audit staff order and pickup actions | A tested staff transition records actor, order, and outcome. |
| v0.0.246 | Audit sensitive account operations | Provisioning, recovery, and revocation create entries without credentials or tokens. |
| v0.0.247 | Expose restricted audit search | Only authorized administrators can query events using bounded filters. |
| v0.0.248 | Build an audit viewer | An administrator can locate the event trail of a known order. |
| v0.0.249 | Verify customer ownership across resources | Two-account tests cover carts, orders, receipts, payments, notifications, and feedback. |
| v0.0.250 | Verify the operational role matrix | Tests exercise protected endpoints for customer, staff, and administrator access. |
| v0.0.251 | Limit authentication requests | Controlled tests demonstrate throttling and recovery for login and recovery requests. |
| v0.0.252 | Verify browser session protections | Credential-bearing requests pass the documented cookie, origin, and CSRF checks. |
| v0.0.253 | Check routine logs for sensitive data | Auth, OTP, payment, and Google test flows omit seeded secret values from captured logs. |
| v0.0.254 | Validate deployment settings at startup | Missing required secrets and unsafe demo settings cause clear startup failures. |
| v0.0.255 | Implement approved retention rules | A controlled cleanup expires eligible records while preserving active data and required history. |

## 256–270 · Reliability, PostgreSQL behavior, and performance

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.256 | Verify the database baseline | Map each of the 16 proposed tables to migrations, owning module, and purpose and explain approved deviations. |
| v0.0.257 | Test upgrades from the submission schema | A populated v0.0.90 database migrates forward while retaining users and catalog entries. |
| v0.0.258 | Verify placement rollback | A controlled failure leaves the cart, order, lines, and history mutually consistent. |
| v0.0.259 | Recover from provider timeouts | An ambiguous payment response can be reconciled without a second settlement. |
| v0.0.260 | Recover missed payment events | A repeatable reconciliation updates an eligible stale test payment and records the outcome. |
| v0.0.261 | Recover interrupted refunds | Reconciliation resumes without a second external refund submission. |
| v0.0.262 | Clean up verification challenges | Expired challenges are removed under policy while active challenges remain usable. |
| v0.0.263 | Build a performance fixture | A documented local procedure creates representative catalog, order, and payment volumes without personal data. |
| v0.0.264 | Tune catalog searches | Compare PostgreSQL plans on the fixture and verify result correctness after the justified change. |
| v0.0.265 | Tune staff queue reads | Compare measured queue reads before and after the change and verify filters and ordering. |
| v0.0.266 | Bound order-history query cost | Query counts or plans demonstrate work consistent with the requested page size. |
| v0.0.267 | Tune the main analytics query | Record before-and-after plans and reproduce the expected reporting fixture totals. |
| v0.0.268 | Test simultaneous checkout | Concurrent placement and availability changes yield consistent orders without duplicate placement. |
| v0.0.269 | Rehearse PostgreSQL restore | Restore a local backup into an empty database and check representative data and Flyway history. |
| v0.0.270 | Verify restart recovery | After a service restart, pending payments, persisted orders, and customer history remain usable. |

## 271–285 · Accessibility, packaging, and deployment readiness

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.271 | Verify keyboard checkout | A keyboard user can edit the cart, resolve errors, review totals, and place an order. |
| v0.0.272 | Verify keyboard staff operations | Staff can find an order and perform eligible transitions with visible focus and labeled controls. |
| v0.0.273 | Announce asynchronous status changes | Assistive technology receives meaningful payment, order, and verification updates without repeated announcements. |
| v0.0.274 | Adapt financial screens to phones | Payment, refund, and receipt screens remain usable at the agreed narrow viewport. |
| v0.0.275 | Adapt administrator reports to small screens | Filters, totals, table data, and export controls stay readable and accessible. |
| v0.0.276 | Recover interrupted transactional screens | Reload during checkout, payment, or pickup restores server-confirmed state and a valid next action. |
| v0.0.277 | Verify the supported browser matrix | Record customer checkout and staff processing results for each agreed browser. |
| v0.0.278 | Package the backend | The documented Maven command produces a runnable Java 21 release artifact from the release commit. |
| v0.0.279 | Package the frontend | A locked production build produces static assets with the intended API origin. |
| v0.0.280 | Document environment configurations | Local, CI, demo, and deployment settings identify owners and variable names without secret values. |
| v0.0.281 | Select the deployment topology | Record the owner's choice after comparing cost, runtime, persistence, and evaluator needs. |
| v0.0.282 | Rehearse the deployment database connection | In the approved environment or equivalent rehearsal, the backend connects securely and migrations apply once. |
| v0.0.283 | Verify hosted frontend routing | Direct links, refresh, API requests, and static assets work in the target configuration or rehearsal. |
| v0.0.284 | Verify callback configuration | Test the intended callback URLs and identify any integration still awaiting external approval. |
| v0.0.285 | Rehearse release recovery | Demonstrate the documented backup, migration handling, and recovery path for a known release. |

## 286–300 · Academic evidence, placement demo, and final release

| Version | Goal | Acceptance check |
| --- | --- | --- |
| v0.0.286 | Publish the architecture diagram | Modules, frontend, database, and external trust boundaries match the implemented system. |
| v0.0.287 | Publish the database diagram | Tables, keys, historical prices, and financial relationships match the migrations. |
| v0.0.288 | Document the order lifecycle | The diagram matches actual transitions, actors, and the verified-payment kitchen gate. |
| v0.0.289 | Document payment verification and refunds | Sequence diagrams match implemented Razorpay test, UPI, cash OTP, and refund paths. |
| v0.0.290 | Complete OpenAPI coverage | A route inventory maps each implemented public and privileged API to a usable contract. |
| v0.0.291 | Prepare deterministic demonstration data | A repeatable procedure provides safe role-specific scenarios covering the main order lifecycle. |
| v0.0.292 | Publish the evaluator runbook | An evaluator can start, exercise core role journeys, and reset the demo using the instructions. |
| v0.0.293 | Prepare a placement demonstration | A timed rehearsal covers the problem, design choices, security controls, and observable results. |
| v0.0.294 | Map academic requirements to evidence | Link each supplied rubric item to evidence or a gap and mark the rubric unconfirmed if unavailable. |
| v0.0.295 | Index release test evidence | Reproducible commands and results cover UI, backend, PostgreSQL, payments, and authorization. |
| v0.0.296 | Verify the full release candidate | A clean checkout completes the documented customer, staff, and administrator journeys. |
| v0.0.297 | Check release materials for credentials | Review artifacts, examples, and demo material and record redacted results. |
| v0.0.298 | Publish operating limitations | Each known limitation identifies impact, affected workflow, and any approved workaround. |
| v0.0.299 | Reconcile release traceability | Verify delivered issues, PRs, CI checks, and tags and resolve or disclose discrepancies. |
| v0.0.300 | Publish the verified final release | Verify the remote tag on the passing merge commit and link the runbook, evidence index, and completed issue. |
