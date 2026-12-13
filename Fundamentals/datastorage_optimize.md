# Optimizing S3 Storage Costs with Intelligent-Tiering

**Goal:** Automatically move objects between access tiers based on how often they are accessed, so costs stay low without hurting performance for frequently used data.

**Scenario:** The company stores data with **unpredictable access patterns**. I configured an S3 bucket with **versioning** and a **lifecycle policy** that transitions objects to **S3 Intelligent-Tiering**, which adapts automatically to usage.

---

## Step 1: Create the S3 Bucket

**Navigate to:** AWS Console → S3 → **Create bucket**

<img width="1091" height="297" alt="image" src="https://github.com/user-attachments/assets/60a9cd22-a032-49f7-85f8-3c9caeb1c885" />
<img width="907" height="342" alt="image" src="https://github.com/user-attachments/assets/536d6ffc-5c91-4ee5-91e7-5775cdba102b" />

| Setting | Value |
|---|---|
| Bucket name | globally unique name |
| Object Ownership | **ACLs disabled** (recommended; access is managed with policies) |
| Bucket Versioning | **Enable** |

---

## Step 2: Enable Versioning

**Versioning** keeps multiple versions of the same object, so you can **retrieve or restore previous versions** after accidental overwrites or deletes.

<img width="1441" height="208" alt="image" src="https://github.com/user-attachments/assets/f05ecefc-a3fe-4c0a-8f19-ab5589999813" />
<img width="566" height="97" alt="image" src="https://github.com/user-attachments/assets/947da046-dc3a-4867-9a08-c39b108fceeb" />

> **Note:** Every version is stored and billed. Without a rule for noncurrent versions, storage costs can grow over time.

---

## Step 3: Create a Lifecycle Rule

A **lifecycle policy** defines actions S3 takes automatically during an object's lifetime (transition to another storage class, or expire).

**Navigate to:** Bucket → **Management** tab → **Lifecycle rules** → **Create lifecycle rule**

<img width="773" height="531" alt="image" src="https://github.com/user-attachments/assets/b692c5a3-3657-408d-b839-2568f336d547" />
<img width="1347" height="287" alt="image" src="https://github.com/user-attachments/assets/1677e889-13b0-4619-9dfb-594683b88307" />

1. Give the rule a **descriptive name**
2. Set the scope to **Apply to all objects in the bucket**
3. **Acknowledge** that the rule applies to all objects
4. Under **Lifecycle rule actions**, select **Move current versions of objects between storage classes**
5. Configure the transition:

| Setting | Value |
|---|---|
| Storage class transition | **Intelligent-Tiering** |
| Days after object creation | **0** |

> **Why 0 days?** Objects move to Intelligent-Tiering immediately after upload, so monitoring starts right away.

---

## How S3 Intelligent-Tiering Works

Objects move between tiers automatically based on access patterns, with **no retrieval fees** and **no performance impact**:

| Tier | Moves here after | Notes |
|---|---|---|
| **Frequent Access** | Default on entry | Standard-like pricing |
| **Infrequent Access** | 30 days without access | Lower cost |
| **Archive Instant Access** | 90 days without access | Lower cost, still millisecond access |
| **Archive Access** (optional) | 90 to 730 days | Must be enabled; retrieval takes minutes to hours |
| **Deep Archive Access** (optional) | 180 to 730 days | Must be enabled; retrieval takes hours |

If an object is accessed again, it moves back to the Frequent Access tier.

> **Cost note:** Intelligent-Tiering charges a small **monthly monitoring and automation fee per object**. Objects **smaller than 128 KB** are not monitored and are always billed at the Frequent Access rate, so it isn't worthwhile for lots of tiny files.

---

## Key Takeaways
- **Intelligent-Tiering** is best for **unknown or changing access patterns**
- **Lifecycle rules** automate transitions and expiration
- **Versioning** protects against accidental deletion or overwrite
- **ACLs disabled** is the recommended modern setting

## Cleanup
- Empty the bucket (including **all versions**) before deleting it
- Delete the lifecycle rule and the bucket when finished

