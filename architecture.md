\# FSQA Architecture



\## High-Level Design



FSQA follows an agent-server model.



QA machines run a lightweight CLI agent. The agent periodically checks a central API server for pending jobs. When a job is available, the agent executes the task locally and reports the result back to the server.



\## Components



\### CLI Agent



The CLI agent runs on a target QA machine and is responsible for:



\- Polling the server for pending jobs

\- Executing supported job types

\- Handling process control

\- Collecting logs

\- Running software update workflows

\- Sending completion results back to the server



\### API Server



The API server is responsible for:



\- Receiving reports from machines

\- Managing queued jobs

\- Providing the next available job to agents

\- Tracking job status

\- Storing results



\### Database



SQLite was used for lightweight local persistence during early development.



Stored data included:



\- Reports

\- Jobs

\- Job status

\- Completion results

\- Error messages



\## Example API Endpoints



```text

POST /api/reports

GET  /api/dashboard

POST /api/jobs

GET  /api/jobs/next

POST /api/jobs/{id}/complete

