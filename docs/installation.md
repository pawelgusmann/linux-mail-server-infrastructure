# Installation and Configuration

## 1. Environment

Two Ubuntu Server virtual machines running in Oracle VirtualBox.

Each machine uses a NAT adapter and an internal network adapter.

## 2. Hostname Configuration

Headquarters:

```bash
sudo hostnamectl set-hostname mail-firma.firma.test
```

Branch:

```bash
sudo hostnamectl set-hostname mail-oddzial.firma.test
```

## 3. Package Installation

On both servers:

```bash
sudo apt update
sudo apt install postfix dovecot-imapd telnet
```

Postfix installation mode: Internet Site.

## 4. Postfix Configuration

Configuration files:

- Headquarters: `config/headquarters/main.cf`
- Branch: `config/branch/main.cf`

Both servers use Maildir storage:

```ini
home_mailbox = Maildir/
```

The headquarters server uses a transport map:

```ini
transport_maps = hash:/etc/postfix/transport
```

Transport map entry:

```text
oddzial.firma.test smtp:[10.10.10.20]
```

Database generation:

```bash
sudo postmap /etc/postfix/transport
```

The branch server forwards non-local messages through headquarters:

```ini
relayhost = [10.10.10.10]
```

## 5. Dovecot Configuration

Mail storage settings for Dovecot 2.4:

```ini
mail_driver = maildir
mail_home = /home/%{user | username}
mail_path = %{home}/Maildir
```

IPv4 listening configuration:

```ini
listen = 0.0.0.0
```

The separate mbox inbox path is disabled.

## 6. User Management

```bash
sudo adduser user1
sudo adduser user2
```

Authentication test:

```bash
sudo doveadm auth test user1
```

## 7. Configuration Validation

```bash
sudo postfix check
sudo doveconf -n
sudo systemctl restart postfix
sudo systemctl restart dovecot
sudo systemctl status postfix dovecot
```

## 8. Listening Ports

```bash
sudo ss -tlnp | grep :25
sudo ss -tlnp | grep :143
```

The configuration files included in this repository serve as references for reproducing the laboratory environment.
