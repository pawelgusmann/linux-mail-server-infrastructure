# Linux Mail Server Infrastructure

A two-server email infrastructure built on Ubuntu Server using Postfix and Dovecot in a virtualized environment.

## Project Overview

The project simulates a corporate email infrastructure consisting of a headquarters mail server and a branch office mail server. The headquarters server acts as an SMTP relay gateway for the branch office.

## Technologies

- Ubuntu Server
- Postfix
- Dovecot
- SMTP and IMAP
- Maildir
- Oracle VirtualBox
- Netplan
- SSH and SCP

## Network Architecture

| Parameter | Headquarters | Branch |
|---|---|---|
| Hostname | mail-firma.firma.test | mail-oddzial.firma.test |
| IP address | 10.10.10.10 | 10.10.10.20 |
| Mail domain | firma.test | oddzial.firma.test |
| SMTP port | 25 | 25 |
| IMAP port | 143 | 143 |

## Architecture Diagram

```mermaid
flowchart TD
    A["Headquarters<br/>10.10.10.10<br/>Postfix + Dovecot"]
    B["Branch Office<br/>10.10.10.20<br/>Postfix + Dovecot"]
    A -->|SMTP transport maps| B
    B -->|SMTP relayhost| A
```

## Key Features

- Independent mail servers for two domains.
- Centralized SMTP relay configuration.
- Local user authentication through Dovecot.
- Maildir-based message storage.
- Email delivery between separate domains.
- IMAP mailbox access.
- Service monitoring and troubleshooting using system logs.

## Documentation

- [Installation and configuration](docs/installation.md)
- [Network configuration](docs/network.md)
- [Testing and troubleshooting](docs/testing.md)

## Project Scope

This project was developed as a university laboratory project focused on Linux system administration, networking and email protocols.

The infrastructure operates within a private virtual network and is not intended for production deployment. SMTP authentication and production-grade TLS configuration are outside the current project scope.
