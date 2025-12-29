# Create Member Without Email Configuration

Create workspace members in Dify without SMTP setup. You create the password and give it directly to the user.

## Steps

### 1. Invite via UI

Go to **Settings → Members → Invite**, enter the email (e.g., `user@example.com`), click invite.

The email will fail to send - **ignore it**. The account is created with `pending` status.

### 2. Set Password via CLI

```bash
docker exec docker-api-1 flask reset-password \
  --email user@example.com \
  --new-password YourPassword123! \
  --password-confirm YourPassword123!
```

### 3. Activate Account

```bash
docker exec docker-db_postgres-1 psql -U postgres -d dify -c \
  "UPDATE accounts SET status = 'active' WHERE email = 'user@example.com';"
```

### 4. Share Credentials

Give the user:
- **URL:** `http://localhost` (or your Dify domain)
- **Email:** `user@example.com`
- **Password:** `YourPassword123!`

They can change their password after logging in via **Settings → Account**.

---

## One-Liner Script

```bash
EMAIL="user@example.com"
PASSWORD="TempPass123!"

# Set password and activate
docker exec docker-api-1 flask reset-password --email $EMAIL --new-password $PASSWORD --password-confirm $PASSWORD
docker exec docker-db_postgres-1 psql -U postgres -d dify -c "UPDATE accounts SET status = 'active' WHERE email = '$EMAIL';"

echo "Credentials: $EMAIL / $PASSWORD"
```

---

## Notes

- Password must be 8+ chars with uppercase, lowercase, number, and special char
- No SMTP/email configuration required
- Works with default Docker Compose setup

