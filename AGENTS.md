# Smart Canteen Management System

This repository is the source for a solo, Codex-assisted C-DAC PGCP-AC academic project at MET Nashik. Build a secure, responsive canteen application that an evaluator can run from a clean checkout and the student can demonstrate for placements.

## Scope and submission

Plan 300 meaningful micro-versions, from `v0.0.1` through `v0.0.300`. Work only on the authorized version. Prioritize academic readiness, working functionality, security, code quality, responsive UX, reliability, performance, and portfolio presentation, in that order.

**First submission (`v0.0.90`).** Deliver registration, login, JWT authentication and role-based authorization, category and menu browsing with search and filters, and administrator CRUD for categories and menu items, including availability. Use React, Spring Boot, PostgreSQL, and Flyway together. For acceptance, start from a clean checkout, apply migrations, register and sign in as a customer, and search and filter the responsive menu. As an administrator, change an item and its availability, then verify that the customer sees the persisted change. Supply reproducible demo instructions and passing automated checks. The college rubric is unconfirmed. This tag denotes a functional target and carries no percentage-complete claim.

**After submission.** Build cart and checkout, order placement and tracking, verified payments, cancellations and refunds, the kitchen dashboard, pickup QR, digital receipts, order history, in-app notifications, feedback and ratings, administration, sales analytics and CSV export. The full identity scope includes email verification, password recovery, and Google sign-in. Audit privileged and financial actions. Defer recurring orders, advanced inventory, recommendations, and chef availability until the core application is ready.

## Roles and access

| Role | Access boundary |
| --- | --- |
| Student, Teacher, General Customer | The three customer roles initially have identical permissions. Enforce ownership on carts, orders, payments, receipts, and other personal records. |
| Canteen Staff | Use privately provisioned accounts for authorized payment verification, kitchen transitions, and pickup. |
| Administrator | Use privately provisioned accounts for catalog management, administration, and reporting. |

Enforce authorization on the server for every privileged operation. Public registration must reject staff and administrator roles, including roles supplied directly to the API.

## Payment and kitchen rules

An order may enter the kitchen **only after verified payment**, for every payment method. Enforce this on the server when admitting an order to the queue and when starting kitchen work. Keep order status and payment status separate.

- **Razorpay:** Use Test Mode. Verify the provider response on the server against the stored order and amount before confirming payment.
- **UPI:** Keep payment pending until an authorized staff member verifies it. A customer-submitted reference alone cannot settle an order.
- **Cash:** Follow the approved cash OTP flow. Staff confirm cash receipt using the correct, unexpired OTP bound to that order and purpose. Consume it and confirm payment once. A failed, expired, or reused OTP leaves the order ineligible for kitchen entry. Preserve the agreed recipient and delivery channel. If the decision record is unavailable, confirm those details with the owner before implementing delivery.

Make financial confirmation and pickup safe to retry. Preserve purchased quantities and historical prices in order items. Verify ownership and allowed state transitions even when a request bypasses the UI.

## Architecture and tools

- Use a modular monolith with Java 21, Spring Boot, Maven, Spring Data JPA, and Hibernate. Use React and Tailwind CSS for the frontend.
- Manage PostgreSQL schema changes with Flyway. Use foreign keys, explicit constraints, appropriate indexes, and transactions for multi-record changes.
- The proposed table baseline is `users`, `categories`, `menu_items`, `carts`, `cart_items`, `orders`, `order_items`, `payments`, `refunds`, `verification_otps`, `refresh_tokens`, `pickup_qr`, `notifications`, `feedback`, `audit_logs`, and `order_status_history`. Introduce tables with the versions that need them.
- Use Spring Security, JWT, BCrypt, and Google OAuth 2.0/OpenID Connect. Keep credentials, tokens, and OTPs out of Git, logs, and release evidence.
- Document APIs with Swagger/OpenAPI. Use JUnit, Mockito, frontend tests, and GitHub Actions. Exercise migrations and database constraints against PostgreSQL. Document executable commands as the tooling lands.
- Prefer free and open-source tools. Cloudflare Pages, Render, and Supabase are deployment candidates. Obtain authorization for account access, external deployment, or spending.

## Issue-to-tag workflow

1. Open one GitHub issue for the version. State one deliverable, its acceptance criteria, and the verification method. Check for an existing issue first.
2. Branch from verified `main`. Include the version and a short description in the feature branch name. Implement only the issue's scope.
3. Run relevant tests and inspect the complete diff. For documentation, check content against the issue and verify the changed paths. Commit only the accepted changes.
4. Open a pull request targeting `main`, include `Refs #<issue-number>`, and record test evidence. Keep the issue open through tagging.
5. Run applicable CI on the proposed change and verify its passing result before merge. If no check runs, report the missing check and keep the PR open pending a verified check or an explicit owner decision.
6. Merge the verified revision. A GitHub merge updates remote `main`. Verify the merged commit on GitHub and synchronize the local checkout.
7. Create and push the version tag on that merged commit. Verify the remote tag resolves to the same SHA before closing the issue. Record the PR, passing check, merge SHA, and tag as evidence.

Use `TODO.md` for planned work, `CHANGELOG.md` for delivered changes, `PROGRESS.md` for resumable state, and `README.md` for setup and demo instructions as those files are introduced. Until then, keep version evidence on its issue and PR. Record the last verified tag, active work, open decisions, and next action. Distinguish approved business rules from technical proposals. Verify GitHub operations before reporting success, and keep unimplemented features marked as planned. Every version should produce a useful change.
