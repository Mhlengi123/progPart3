# PROG Part 3 — Salary Claim Management

An ASP.NET Web Forms coursework application for lecturer salary claims and coordinator review.

## Features present in the source

- Claim form and supporting page workflows.
- Coordinator dashboard for listing submitted claims.
- Approve/reject status updates.
- SQL Server LocalDB access using ADO.NET.

## Technology

- C#
- ASP.NET Web Forms
- .NET Framework
- ADO.NET / SQL Server LocalDB
- Visual Studio

## Run locally

1. Install Visual Studio with the ASP.NET and web development workload.
2. Open `progPart3.sln`.
3. Ensure SQL Server LocalDB is installed.
4. Create/configure the `ClaimApp` database and required `Claims` table.
5. Review and replace local database connection settings with your own local configuration.
6. Build and run using IIS Express.

## Important implementation notes

The inspected coordinator code contains repeated hard-coded LocalDB connection strings. Move database configuration into a protected configuration source and use one shared connection-string setting. The application should also use authenticated lecturer identities rather than fixed example IDs, validate claim inputs, and protect approval actions with coordinator authorization.

Do not expose real database credentials or personal claim documents in source control.

## Suggested improvements

- Add secure authentication and role-based authorization.
- Validate numeric claim values and use explicit SQL parameter types.
- Add file upload size/type checks and safe generated filenames.
- Add audit history for approval/rejection decisions.
- Add tests for claim submission and status transitions.

This README describes the source reviewed; it does not claim the app has been built or deployed in this update.
