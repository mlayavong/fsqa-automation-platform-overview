\# FSQA Automation Platform Overview



This repository provides a high-level overview of an internal automation platform I designed and developed for QA automation and system reliability work.



The original source code is private and belongs to Full Swing, so this repo does not include company code, credentials, endpoints, or proprietary implementation details.



\## Overview



FSQA is a distributed automation platform designed to allow QA machines to execute automation jobs remotely through a central API server.



The system was built to reduce repetitive manual QA work, improve build deployment consistency, and make troubleshooting easier across multiple machines.



\## Core Concepts



\- CLI agent installed on QA machines

\- ASP.NET Core API server for job orchestration

\- SQLite database for storing jobs, reports, and execution results

\- Job polling model where agents request work from the server

\- Remote job execution for automation tasks

\- Structured reporting after job completion



\## Example Job Types



\- Restart an application process

\- Collect application/system logs

\- Deploy software builds

\- Run diagnostic checks

\- Report machine status



\## Technologies Used



\- C#

\- .NET / ASP.NET Core

\- SQLite

\- REST APIs

\- PowerShell

\- Python

\- Jenkins

\- Windows systems



\## Problems Solved



\- Reduced repetitive manual setup work for QA environments

\- Improved consistency of build deployments

\- Centralized automation job management

\- Helped debug environment issues faster with structured diagnostics

\- Solved process execution issues involving EXE-based applications vs Windows services

\- Improved reliability around network share access and deployment workflows



\## Note



This repository is intentionally a public-safe architecture overview.  

It is meant to demonstrate system design, automation thinking, and engineering ownership without exposing private company code.

