# Project "Vantage" — Raw Requirements Dump

These are unstructured, unfiltered requirements gathered from stakeholder interviews, email threads, Slack messages, whiteboard sessions, and random sticky notes found on desks. Nothing is prioritized. Duplicates exist. Contradictions exist. Good luck.

---

## From CEO (verbal, hallway conversation)

We need a dashboard. Like Salesforce but not ugly. Users should be able to log in with their company email — support SSO obviously. I want real-time analytics. Not "refresh to see updates" real-time, I mean WebSocket push real-time. Oh and it needs to work on mobile. Not "technically works on mobile" — actually good on mobile. iPad too. The board wants AI somewhere in the product so figure that out. Maybe predictive analytics? Also we need to launch in Q2 but that's flexible (it's not flexible).

## From Head of Product (Slack thread, 47 messages deep)

- User roles: Admin, Manager, Viewer, and also maybe "Auditor" which is read-only but can export? Actually can all roles export? No wait, only Admin and Manager can export. Auditor can export but only their own data. Actually let's make export permissions configurable per role.
- Need a notification system — in-app, email, and push (mobile). Users should be able to configure which notifications they get. Managers get alerts when KPIs drop below threshold. What's the threshold? Configurable per KPI per team.
- Dark mode is a must. Not optional. Our biggest enterprise client specifically asked for it.
- Multi-tenancy — each customer org is completely isolated. Data cannot leak between tenants. Period. But also admins at the parent company level can see aggregate data across all their child orgs? So it's hierarchical multi-tenancy. 
- Need audit logging for everything. Who changed what, when. Immutable audit trail. SOC 2 compliance is a hard requirement.
- The app should support 10,000+ concurrent users per tenant without degradation.
- i18n support for English, Spanish, French, German, Japanese, and Mandarin at launch. RTL support for Arabic and Hebrew in v1.1.
- Users can create custom dashboards by dragging and dropping widgets. Widgets include: line charts, bar charts, pie charts, tables, KPI cards, maps, funnels, heatmaps, Gantt charts, and "freeform text blocks." Dashboards can be shared with teams or made org-wide. Shared dashboards should show the same data but filtered to the viewer's permission level.

## From Engineering Lead (design doc fragment, half-finished)

Backend should be microservices. Auth service, analytics service, notification service, data ingestion service, export service, search service. Communication via async message queue (RabbitMQ or Kafka — need to decide). API gateway in front of everything. Rate limiting per tenant, per user, per endpoint. Circuit breakers on all inter-service calls.

Database: PostgreSQL for transactional data. ClickHouse or TimescaleDB for analytics/time-series. Redis for caching and session store. S3-compatible object storage for file uploads and exports.

The data ingestion pipeline needs to handle:
- CSV uploads (up to 500MB per file)
- REST API push (JSON payloads, batched)
- Webhook receivers (configurable per tenant)
- Direct database connectors (Snowflake, BigQuery, Redshift, MySQL, PostgreSQL)
- Streaming ingestion via Kafka topics
- Scheduled pulls from external APIs (configurable cron)

All ingested data goes through a validation pipeline. Schema validation, data type coercion, deduplication, and anomaly detection. Failed records go to a dead letter queue with detailed error info. Users can review and retry failed records from the UI.

Need a query builder in the frontend. Not SQL — visual. Drag fields, apply filters, group by, aggregate. Should generate efficient queries against the analytics DB. Support saved queries, scheduled queries (run daily/weekly and email results), and query sharing.

## From Design Lead (Figma comment, slightly passive-aggressive)

The current wireframes assume a left sidebar navigation with collapsible sections. Top bar has search (global, searches across everything — dashboards, datasets, users, settings), user avatar menu, notification bell, and a "quick actions" button (create dashboard, upload data, invite user). 

Please do NOT build another app where the settings page is a wall of text inputs. Settings should be organized into logical sections with clear descriptions. Use toggles not checkboxes. Group related settings. Preview changes before saving where possible.

Onboarding flow: first-time users see a guided tour. Not a video — an interactive walkthrough. Steps: connect first data source → preview data → create first dashboard → invite a team member. Can be dismissed and resumed later. Progress is saved.

Accessibility is non-negotiable. WCAG 2.1 AA minimum. Keyboard navigation everywhere. Screen reader support. Color contrast ratios must pass. No information conveyed by color alone. Focus indicators on all interactive elements. Skip-to-content links. Proper heading hierarchy. ARIA labels on all icons and non-text elements.

## From Sales Team (forwarded email from prospect)

"We need to be able to embed dashboards in our own product via iframe. White-labeled — no 'Powered by Vantage' branding. Our users should be able to interact with the embedded dashboard (filter, drill down) but not navigate away to the full Vantage app. We'd need a separate embed API key, and we need to control which dashboards are embeddable."

Also from sales: "Three separate prospects have asked about a public API. They want to build custom integrations. Need REST and GraphQL. Full CRUD on all resources. Pagination, filtering, sorting. Webhook subscriptions for events. API versioning — they don't want breaking changes. Rate limits should be transparent (return headers). API docs should be interactive (like Swagger/Redoc). Client SDKs for Python, JavaScript, Go, and Java would be nice but not blocking."

## From Security Team (Jira ticket, marked Critical)

- All data at rest must be encrypted (AES-256). All data in transit must use TLS 1.3.
- PII fields must support field-level encryption with customer-managed keys (BYOK).
- Session management: configurable timeout, concurrent session limits, forced logout capability.
- Password policy: minimum 12 chars, complexity requirements, breached password detection (HaveIBeenPwned API integration), password history (prevent reuse of last 10).
- MFA required for all admin accounts. Support TOTP, WebAuthn/FIDO2, and SMS (even though SMS is insecure, enterprise clients demand it).
- IP allowlisting per tenant. Geo-blocking capability.
- Vulnerability scanning in CI/CD pipeline. SAST, DAST, SCA. No critical/high vulnerabilities in production. Dependency updates within 48 hours of CVE publication for critical vulns.
- Data retention policies configurable per tenant. Auto-purge after retention period. Right to deletion (GDPR Article 17) must be supported — full data erasure across all systems including backups within 30 days of request.
- CSP headers, CORS configuration, CSRF protection, XSS prevention. All the OWASP Top 10.

## From Customer Success (support ticket themes)

- Users keep asking for a "recycle bin" / "trash" for deleted dashboards and datasets. 30-day recovery window.
- People want to duplicate dashboards. Clone an existing one and modify it.
- Teams want "dashboard templates" — pre-built dashboards for common use cases (sales pipeline, marketing funnel, product analytics, financial overview). Templates should be customizable.
- Need a changelog/activity feed on each dashboard showing who made what changes and when. Ability to revert to a previous version.
- Users want to schedule dashboard snapshots (PDF/PNG) and have them emailed daily/weekly/monthly. Include specific date range in the snapshot.
- Data refresh indicators — users want to see when data was last updated and what the refresh schedule is. Stale data warnings if refresh fails.
- Commenting on dashboards — users want to leave comments/annotations on specific charts. Tag team members. Thread replies.

## From Finance / Billing (Confluence page, last updated 6 months ago)

Billing model is subscription-based. Three tiers:
- **Starter**: Up to 5 users, 3 data sources, 10 dashboards, 1GB storage, community support.
- **Professional**: Up to 50 users, unlimited data sources, unlimited dashboards, 50GB storage, email support, SSO.
- **Enterprise**: Unlimited users, unlimited everything, dedicated support, SLA, custom contracts, on-prem deployment option.

Need usage-based billing for overages (additional storage, API calls beyond quota, additional users). Stripe integration for self-serve billing. Invoice generation for enterprise (NET 30/60/90). Usage dashboard for admins showing current consumption vs. plan limits.

Trial period: 14 days, full Professional features. Credit card not required to start trial. Convert to paid with in-app upgrade flow. Promo codes and discount support.

## From DevOps (Slack DM)

- Need infrastructure-as-code. Terraform or Pulumi for cloud resources. Helm charts for Kubernetes. 
- Multi-region deployment — at minimum US-East, EU-West, AP-Southeast. Data residency compliance (EU data stays in EU).
- Blue/green deployments. Feature flags for gradual rollouts. Canary releases.
- Observability stack: structured logging (JSON), distributed tracing (OpenTelemetry), metrics (Prometheus/Grafana). Custom dashboards for SRE team.
- Uptime SLA: 99.95%. Automated failover. Disaster recovery with RPO < 1 hour, RTO < 4 hours.
- Automated backups every 6 hours. Cross-region backup replication. Tested restore procedures (quarterly).
- CI/CD pipeline: GitHub Actions. Build, test, lint, security scan, deploy to staging, integration tests, deploy to production. Rollback capability within 5 minutes.

## From Legal (email, cc'd everyone)

- Terms of Service and Privacy Policy pages. Configurable per tenant for white-label.
- Cookie consent banner. Granular cookie categories (necessary, analytics, marketing). Remember preferences. Comply with ePrivacy Directive.
- Data Processing Agreement (DPA) management. Digital signature workflow.
- Export all user data in machine-readable format (GDPR Article 20 — data portability).
- Comply with CCPA, LGPD, POPIA, and any future privacy regulations. Build the consent framework to be extensible.
- Content moderation for user-generated content (comments, dashboard names, etc.) — no hate speech, no illegal content.

## From PM (random Google Doc with "DRAFT" watermark)

### Collaboration Features
- Real-time collaborative editing of dashboards (think Google Docs but for dashboards). See other users' cursors. Conflict resolution. Presence indicators.
- Team workspaces. Projects within workspaces. Dashboards within projects. Folder-based organization with drag-and-drop.
- Mentions (@user) in comments and annotations. Triggers notification.
- Shareable links to specific dashboard states (filters, date range, drill-down path all preserved in URL).

### AI/ML Features (the CEO thing)
- Natural language querying: "Show me revenue by region for Q3" → generates a chart.
- Anomaly detection on all time-series metrics. Configurable sensitivity. Alert when anomaly detected.
- Predictive forecasting. Trend lines with confidence intervals. Multiple models (linear, exponential, seasonal decomposition).
- Smart data suggestions: when a user uploads data, suggest relevant chart types and dashboard layouts.
- Auto-generated insights: "Revenue in APAC grew 23% MoM, driven primarily by the enterprise segment."
- LLM-powered dashboard summarizer: "Summarize this dashboard in plain English for my CEO."

### Mobile App (not the responsive web thing)
- Native iOS and Android apps. Not a PWA wrapped in a WebView.
- Offline mode for previously viewed dashboards. Sync when back online.
- Push notifications with deep links to relevant dashboard/alert.
- Biometric authentication (Face ID, Touch ID, fingerprint).
- Widget for home screen showing KPI summary.

## Random Requirements From Various Sources (sticky notes, whiteboard photos, hallway conversations)

- Keyboard shortcuts for power users. Customizable. Command palette (Cmd+K).
- Full-text search across all data with typo tolerance and faceted results.
- CSV, Excel, PDF, and PNG export for any chart or table. Bulk export for dashboards.
- Undo/redo for all dashboard editing operations. At least 50 levels of undo.
- Auto-save with manual save option. Save indicators (saved/unsaved changes).
- User preferences: timezone, date format, number format (1,000 vs 1.000), default dashboard.
- API request playground in the docs — try API calls directly from the documentation.
- Changelog page showing product updates. In-app notification for new features.
- Status page (public) showing system health. Incident communication.
- Load testing must prove the system handles 100K dashboard loads per hour with p99 latency under 500ms.
- The color palette for charts must be accessible to colorblind users (deuteranopia, protanopia, tritanopia).
- Drag-and-drop file upload. Progress indicator. Resume interrupted uploads.
- Two-way sync with Google Sheets and Excel Online.
- Scheduled data pipeline orchestration (like a mini Airflow inside the app???). Users can chain transformations: ingest → clean → join → aggregate → materialize.
- Version control for dashboard configurations. Git-like diff view for changes.
- Tenant-level feature flags. Enable/disable features per customer.
- Custom branding per tenant: logo, colors, favicon, email templates, login page.
- SSO support: SAML 2.0, OIDC, Active Directory, Okta, Auth0, Google Workspace, Azure AD.
- SCIM provisioning for user management.
- Webhook retry logic with exponential backoff and dead letter queue.
- Graceful degradation — if the analytics DB is slow, show cached data with a warning. Don't show a blank page.
- Migration tooling for customers coming from Tableau, Looker, Power BI, Metabase. Import their dashboards and data connections.
- Plugin/extension system for custom widgets and data transformations. Marketplace eventually.

---

*Last updated: whenever someone thought of something new*  
*Priority: everything is P0 according to whoever requested it*  
*Timeline: yesterday*
