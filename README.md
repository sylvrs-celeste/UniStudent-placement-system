# Student Placement System

A web platform that replaces a university's manual, email-driven process for placing final-year students into project groups. Unit coordinators run application rounds, students apply and rank projects, the system generates balanced groups, and admins manage coordinators with a full audit trail.

Built by a team of 6 (Moniniet Pory Ang, Riddhi Aghera, Angela Htun, Zacc Lee, Rebecca Massey and me). The source code belongs to the team and the client, so this repository documents the system and my part in it with diagrams and screenshots rather than code.

## My role

I led the **cloud infrastructure** and built the **Statistics** and **Group** components.

- Designed and ran the production deployment on AWS: a five-container Docker Compose stack on EC2 behind CloudFront HTTPS, with a managed RDS MySQL database over TLS.
- Locked the system down with CloudFront-only security groups, per-person SSH rules and a least-privilege IAM policy that gives the client browser-based server access through AWS Session Manager.
- Made releases recoverable with a build-check-swap deployment process, an RDS snapshot before every database migration and a rollback copy, all documented in a client-facing runbook.
- Built the Statistics REST API and React dashboard (group CWA balance, extreme-CWA flags, project allotment) and the Group model's finalisation lock, covered by 111 unit tests.
- Fixed production issues, including migrations broken by a merge, Nginx 502 errors after container restarts and endpoints missing login checks, and audited the system end to end against its requirements, including role-based access control.

## Architecture

```mermaid
flowchart LR
    U[Students, UCs, admins] -->|HTTPS| CF[CloudFront]
    CF -->|HTTP, CloudFront-only security group| N

    subgraph EC2["AWS EC2 · Docker Compose"]
        N[Nginx<br/>3 React apps + reverse proxy] --> W[Django + DRF<br/>Gunicorn]
        W --> R[(Redis)]
        CW[Celery worker] --> R
        CB[Celery Beat<br/>round email schedule] --> R
    end

    W -->|TLS| DB[(RDS MySQL<br/>audit logging)]
    CW -->|TLS| DB
    CW -->|SMTP| M[Email]
    A[Client admin] -->|AWS Session Manager| EC2
```

| Layer | Technology |
|---|---|
| Frontend | React (separate student, UC and admin apps), built into the Nginx image |
| Backend | Django, Django REST Framework, JWT authentication with role-based permissions |
| Background jobs | Celery worker and Celery Beat with Redis, for scheduled round emails |
| Database | AWS RDS MySQL, TLS-verified connections, audit logging, snapshots before migrations |
| Hosting | AWS EC2 with Docker Compose, CloudFront for HTTPS |
| Access | Security groups admitting only CloudFront, IAM least-privilege policy, AWS Session Manager |
| CI | Bitbucket Pipelines builds the image and runs Django's checks on every pull request |

## Features

- **Unit coordinators:** upload class lists, manage projects, create and edit dated rounds, generate groups, move students (a reason is required and logged), export groups to CSV, and view round statistics.
- **Statistics:** per-group CWA averages and spread, flags for groups whose average hides an extreme CWA gap, project allotment and duplicate-allocation checks.
- **Admins:** create and manage unit coordinators and units, and search, filter and export a read-only activity log with sensitive actions flagged.
- **Security:** every request is checked by role, sessions expire, failed logins are logged and repeated failures are flagged.

## Screenshots

_Screenshots use test data. Email domains, unit codes and all AWS identifiers (account, resource IDs, IP addresses, endpoints) are redacted._

### Unit coordinator app

**Round statistics:** group count, students allocated, average CWA and flags for groups whose average hides an extreme CWA gap.

![Round statistics](screenshots/app-01-statistics.jpg)

**Per-group breakdown:** each group's average CWA and CWA range, with its students on expand.

![Statistics per group](screenshots/app-02-statistics-groups.jpg)

**Generated groups:** six students per group following the major mix, with manual moves that require a logged reason, CSV export and the allocation log.

![Groups](screenshots/app-03-groups.jpg)

**Application rounds** with start and end dates, preference settings and status.

![Rounds](screenshots/app-04-rounds.jpg)

### Admin app

**Activity log:** who did what, when and why, searchable and filterable by role, category, date and flagged actions, and exportable to CSV.

![Activity log](screenshots/admin-01-activity-log.jpg)

**Unit coordinator management:** admins create, edit and remove unit coordinators.

![Unit coordinators](screenshots/admin-02-unit-coordinators.jpg)

### AWS infrastructure

**CloudFront** serves the whole system over HTTPS and redirects HTTP to HTTPS.

![CloudFront](screenshots/aws-01-cloudfront-https.jpg)

**EC2** runs the Docker Compose stack, with an IAM role for Session Manager and IMDSv2 required.

![EC2 instance](screenshots/aws-02-ec2-instance.jpg)

**Security group:** web traffic is accepted only from CloudFront's managed prefix list, and SSH only from specific addresses.

![Security group](screenshots/aws-03-security-group.jpg)

**RDS MySQL** with encrypted storage, an audit-logging option group and logs published to CloudWatch.

![RDS database](screenshots/aws-04-rds-database.jpg)

**Least-privilege client access:** the client can start sessions on this one instance only, and can end only their own sessions.

![IAM policy](screenshots/aws-05-iam-least-privilege.jpg)

## Deployment and operations

- **Releases:** the new version is built and checked against the live database beside the running one, database migrations run only after an RDS snapshot, and the switch-over takes seconds with the previous version kept for rollback.
- **Access:** the team used SSH with per-person IP rules; the client gets AWS Session Manager, a browser terminal with no keys to manage, revocable per person and logged by AWS.
- **Incident example:** recreating only the Django container gave it a new internal IP while Nginx kept the old one, causing 502 errors on every API call. I fixed it by making Nginx re-resolve the container through Docker's DNS on each request.
