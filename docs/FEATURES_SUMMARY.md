# AdvoLens Service Feature Summary

This document summarizes the core features currently implemented in the AdvoLens service across the citizen app, admin app, backend APIs, and ML pipeline.

## 1. Citizen Experience

### 1.1 Issue Reporting
- Submit civic issues with image upload and GPS coordinates.
- Optional manual latitude/longitude entry when browser geolocation is unavailable.
- Anonymous tracking token generated per report and saved in browser storage.
- Report submission response includes issue ID, AI caption, tags, and assigned department.

### 1.2 Community Feed
- View reported issues in list mode.
- View issues on an interactive map (Leaflet + OpenStreetMap).
- Status badges for issue lifecycle states.
- Hotspot overlays in map view.
- Quick issue refresh from UI.

### 1.3 Issue Detail View
- View full issue details (image, status, tags, coordinates, timestamp, department).
- Upvote issues to increase visibility and urgency.
- Read and add community comments on each issue.
- Priority indicator displayed for high-priority issues.

### 1.4 Citizen Notifications
- View personal updates using tracking token.
- Notification states include creation, duplicate detection, status updates, and resolution.
- Mark notifications as read.
- Copy tracking token for use on another device.

## 2. AI and ML Features

### 2.1 AI Image Analysis
- CLIP image embeddings for visual similarity analysis.
- Gemini vision-based caption and multi-tag generation.
- AI tags include both issue category and likely handling department.

### 2.2 Duplicate Detection
- Visual similarity search using Faiss and CLIP embeddings.
- Spatial proximity check using PostGIS distance queries.
- Combined duplicate logic to classify stronger duplicate candidates.

### 2.3 Smart Department Routing
- Automatic department assignment from AI tags.
- Supported departments: municipality, water_authority, kseb, pwd, other.

### 2.4 Geospatial Clustering
- DBSCAN-based hotspot detection from issue coordinates.
- Cluster center, issue count, issue IDs, and department mix returned for analytics.

## 3. Engagement Features

### 3.1 Voting
- Upvote or downvote per issue with one active vote per citizen token.
- Vote updates recalculate issue upvote count and priority score.
- Vote status endpoint returns aggregate count and current citizen vote.

### 3.2 Comments
- Add comments to issues using citizen token.
- List comments per issue with newest-first ordering.
- Delete comment support for comment author via token verification.

### 3.3 Priority Scoring
- Priority score combines votes, status weighting, and issue age.
- Used to rank high-impact issues in admin workflows.

## 4. Admin and Official Features

### 4.1 Authentication and Session
- OAuth2-style login flow.
- JWT-based authenticated access for protected endpoints.
- Role-aware behavior in admin APIs.

### 4.2 Role-Based Operations
- Super Admin:
  - View all issues.
  - Reassign issue departments.
  - Delete issues.
  - Access broader department statistics.
- Official:
  - View issues scoped to their assigned department.
  - Update issue statuses through dashboard workflows.

### 4.3 Dashboard Operations
- Issue listing with status filters.
- Resolve and reopen actions.
- Department reassignment control (super admin).
- Issue deletion control (super admin).
- High-priority issue widget from analytics API.
- CSV export for issue reporting.

### 4.4 Analytics Dashboard
- Status distribution visualization.
- Category/tag distribution visualization.
- Last 7 days reporting trend.
- Hotspot map with cluster summaries.

## 5. Notification and Communication Pipeline

### 5.1 In-App Notifications
- Notification records created on issue submission and status changes.
- Unread count endpoint available for badge/UI indicators.
- Mark single notification or all notifications as read.

### 5.2 Department Email Alerts
- Email notification on new issue submission with summary details, image link, and map link.
- Status-change email template support.

## 6. Platform and Integration Features

### 6.1 Storage and Media
- Cloudinary integration for image hosting.
- Local temporary file handling for upload processing.

### 6.2 Data and Geospatial Stack
- PostgreSQL + PostGIS for persistent issue and location data.
- GeoAlchemy geometry fields for issue location.

### 6.3 API Topology
- FastAPI backend service for business logic and data access.
- Next.js API routes used as frontend proxy layer for backend endpoints.

### 6.4 PWA-Oriented Client Setup
- Web manifest metadata configured.
- Mobile-friendly UI flows for report, feed, and updates.

## 7. Core API Areas (High-Level)

- `issues`: create/list/detail/status updates/duplicate search.
- `engagement`: votes and comments.
- `notifications`: list/count/read/read-all.
- `auth`: login, current-user profile, admin user registration.
- `admin`: role-scoped issue management, reassignment, deletion, stats.
- `analytics`: hotspots, summaries, heatmap data, priority issues, CSV export.

## 8. Operational Behavior

- ML services are warmed during backend startup lifecycle.
- Faiss index metadata is persisted and reloaded across runs.
- Health endpoints are available for service monitoring.

---

Last updated: 2026-03-06