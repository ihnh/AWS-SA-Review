# Creating and Managing a Secret in AWS Secrets Manager

**Goal:** Set up a new secret in **AWS Secrets Manager** and make sure it can be viewed and managed effectively.

It stores sensitive values (database credentials, API keys, tokens) securely, encrypts them with AWS KMS, controls access with IAM, and can **rotate** them automatically. This avoids hardcoding secrets in application code or config files.

---

## Step 1: Open Secrets Manager

**Navigate to:** AWS Console → search **Secrets Manager** → **Store a new secret**

<img width="1353" height="296" alt="image" src="https://github.com/user-attachments/assets/b10db887-2792-4fd8-a6d3-e3f6627f43f8" />

---

## Step 2: Choose the Secret Type

<img width="1493" height="555" alt="image" src="https://github.com/user-attachments/assets/49c55a25-7aa3-41be-9966-5f93116ccb2b" />

Select **Other type of secret**, which is used for a generic **key-value pair** (as opposed to credentials for RDS, DocumentDB, Redshift, and so on).

| Setting | Value |
|---|---|
| Secret type | Other type of secret |
| Key | |
| Value | |
| Encryption key | `aws/secretsmanager` (default) |

> **Tip:** You can add several key-value pairs to a single secret, or switch to the **Plaintext** tab to store raw JSON or text.

---

## Step 3: Name the Secret

<img width="1468" height="177" alt="image" src="https://github.com/user-attachments/assets/0bceae05-e760-408c-a63f-e4a4fb5aca3e" />

| Setting | Value |
|---|---|
| Secret name | |
| Description (optional) | |
| Rotation | Not configured (optional) |

> **Tip:** Use a path-style name such as `prod/app/db-password`. It keeps secrets organized and makes IAM policies easier to scope.

---

## Step 4: View and Manage the Secret

After storing it, open the secret from the **Secrets** list to:

- **Retrieve secret value** to view the key-value pairs (this is a deliberate click, so values aren't exposed by default)
- **Edit** the value (creates a new version)
- **Configure rotation** to change the secret automatically on a schedule
- **Edit permissions** with a resource policy
- **Replicate** the secret to other Regions
- **Delete** the secret (see the note below)

> **Note:** Deleting a secret has a mandatory **recovery window of 7 to 30 days** (default 30). It isn't removed immediately, and you pay for the secret until it is deleted.

---

## Key Takeaways
- **Other type of secret** = generic key-value pair
- Secrets are **encrypted at rest** with KMS
- Applications retrieve secrets through the **API or SDK** at runtime, with access controlled by **IAM**
- Secrets Manager supports **automatic rotation**

- **Secrets Manager vs Systems Manager Parameter Store:** Secrets Manager has built-in **rotation** (for example with Lambda) and cross-Region replication, but costs more per secret. Parameter Store is cheaper and fine for simple config values
- Native rotation is supported for **RDS, Aurora, Redshift, and DocumentDB**
- Use **resource policies** for cross-account access to a secret
- Never hardcode credentials. Use an **IAM role** that is allowed to call `secretsmanager:GetSecretValue`
- Schedule the secret for deletion when finished to avoid the monthly per-secret charge
