# Testing and Troubleshooting

## 1. SMTP Message Delivery

Connection to the local SMTP server:

```bash
telnet 127.0.0.1 25
```

Test message from headquarters to branch:

```text
EHLO localhost
MAIL FROM:<user2@firma.test>
RCPT TO:<user1@oddzial.firma.test>
DATA
Subject: Inter-server communication test

Test message from headquarters to branch.
.
QUIT
```

## 2. IMAP Mailbox Access

```bash
telnet 127.0.0.1 143
```

```text
a1 LOGIN user1 <password>
a2 LIST "" "*"
a3 SELECT INBOX
a4 FETCH 1 BODY[]
a5 LOGOUT
```

Expected results:

- Successful authentication.
- Mailbox selection.
- Message retrieval.

## 3. Message Status

```text
a6 FETCH 1 FLAGS
a7 STORE 1 +FLAGS (\Seen)
a8 STORE 1 -FLAGS (\Seen)
```

## 4. SMTP Relay Verification

Send a message from the branch domain to the headquarters domain and inspect the Postfix logs to verify routing through the configured relayhost.

## 5. Service Logs

```bash
sudo journalctl -u postfix -n 50 --no-pager
sudo journalctl -u dovecot -n 50 --no-pager
mailq
```

Successful delivery is indicated by `status=sent`.

## 6. Troubleshooting

### Relay access denied

Error:

```text
554 5.7.1 Relay access denied
```

During testing, the branch server rejected messages addressed to its domain.

The issue was resolved by correcting the Postfix destination configuration.

Diagnostic command:

```bash
postconf myhostname mydomain mydestination
```

After correcting the configuration:

```bash
sudo postfix check
sudo systemctl reload postfix
```

### Incorrect file ownership

Error:

```text
warning: not owned by root
```

The affected Postfix resolver configuration file required an ownership correction:

```bash
sudo chown root:root /var/spool/postfix/etc/resolv.conf
sudo postfix check
```

## 7. Security Limitations

Telnet is used exclusively for laboratory protocol testing. It does not provide encrypted authentication and should not be used for remote production mailbox access.
