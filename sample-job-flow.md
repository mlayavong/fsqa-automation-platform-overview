User creates job

&#x20;       ↓

Server stores job

&#x20;       ↓

Agent polls server

&#x20;       ↓

Agent receives job

&#x20;       ↓

Agent executes job locally

&#x20;       ↓

Agent reports result

&#x20;       ↓

Server updates job status



\---



\# ⚙️ \*\*sample-job-flow.md\*\*



```md

\# Sample Job Flow



This file shows a simplified example of how a remote automation job works in the FSQA platform.



\## Example: Restart Application Process



\### 1. Job Created



A user creates a job from the web UI or API.



```json

{

&#x20; "type": "restart\_process",

&#x20; "targetMachine": "QA-SIM-01",

&#x20; "payload": {

&#x20;   "processName": "FS Updater",

&#x20;   "executablePath": "C:\\\\FSG\\\\Tools\\\\FS Updater\\\\FS Updater.exe"

&#x20; }

}

The client checks for GET /api/jobs/next

Restart-Service -Name "FSUpdater"

