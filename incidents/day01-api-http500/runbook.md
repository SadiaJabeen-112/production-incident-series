# API Returning HTTP 500

## What I saw

Users started reporting errors. The application process was running. No crash, no restart, no obvious infrastructure failure. Just 500s on every request that touched the database.

## How I investigated

Checked application logs first, not infrastructure. 500 is almost always an application-level failure.

    journalctl -u appservice -n 100 --no-pager

Saw repeated unhandled exceptions — database connection refused. The process was up but could not reach the database.

Checked if the database was actually down:

    nc -zv db-host 5432

Port was open. Database was running. The application could not connect even though the database was reachable.

Checked environment variables:

    printenv | grep -i db

DATABASE_URL was not set. It was present in the previous deployment. A config change in the new deployment had dropped it.

## What it was

Missing environment variable after deployment. Every request that needed a database connection failed with an unhandled exception. The process stayed up. The logs told the full story in under 2 minutes.

## Fix

    export DATABASE_URL=postgresql://user:pass@db-host:5432/dbname
    systemctl restart appservice

Error rate dropped to zero immediately.

## What this taught me

Application logs before infrastructure. A running process does not mean a working application. Health checks should test what the application actually depends on, not just whether the process is alive.