# Exporting CloudWatch Logs to S3

**Goal:** Export CloudWatch logs to an S3 bucket for **long-term storage and analysis**.

- Maintain an **audit trail** and run **historical analysis** of system events
- S3 is a **cost-effective** place to keep logs for long periods
- Logs in S3 can be **integrated with other analytics tools** (for example Athena, EMR, or third-party tools)

---

## Step 1: Open CloudWatch

**Navigate to:** AWS Console → **CloudWatch** → **Logs** → **Log groups**

<img width="247" height="257" alt="image" src="https://github.com/user-attachments/assets/0277e047-0a92-4f56-858b-0ee849b78c05" />

---

## Step 2: Create a Log Group

<img width="1235" height="286" alt="image" src="https://github.com/user-attachments/assets/289e416b-9c26-460b-94d1-60a4d509dbe3" />
<img width="835" height="435" alt="image" src="https://github.com/user-attachments/assets/2b1c68f8-c5c1-410e-8100-dd5ce80b1740" />

| Setting | Value |
|---|---|
| Log group name | |
| Retention setting | **1 day** |

> **Note:** Retention controls how long CloudWatch keeps the logs. Exporting to S3 lets you keep the data long after the CloudWatch retention expires, so a short retention here saves CloudWatch storage costs.

<img width="657" height="372" alt="image" src="https://github.com/user-attachments/assets/c76dccb9-2390-4d85-ac93-9909d1c972ae" />

---

## Step 3: Export the Log Group to S3

1. Select the **log group**
2. Click **Actions** → **Export data to Amazon S3**

<img width="842" height="452" alt="image" src="https://github.com/user-attachments/assets/34b46513-3393-4e72-8587-3c07901730d8" />

3. Configure the export:

| Setting | Value |
|---|---|
| Time range | From / To |
| Log stream prefix (optional) | |
| S3 bucket | The bucket chosen for the export |
| S3 bucket prefix (optional) | |

<img width="727" height="252" alt="image" src="https://github.com/user-attachments/assets/0ff069ea-256f-4998-9a2d-d2a859c5e9b0" />

> **Gotcha:** The S3 bucket must allow CloudWatch Logs to write to it through a **bucket policy** (permission `s3:PutObject`, plus `s3:GetBucketAcl`) for the `logs.<region>.amazonaws.com` service principal. The bucket must be in the **same Region** as the log group, and it can't use SSE-KMS encryption for exports.

---

## Step 4: Validate the Export

Checked the S3 bucket and confirmed the exported log files are there.

> **Note:** Exports are **not instant**. The export runs as a task and can take a while. Exported files are compressed (`.gz`).

---

## Key Takeaways
- CloudWatch Logs = **real-time monitoring**; S3 = **cheap long-term archive**
- A manual export is a **one-time task** for a chosen time range
- The S3 bucket policy must grant CloudWatch Logs permission to write

## Exam Tips (SAA-C03)
- For **continuous, near-real-time** delivery to S3, use a **subscription filter** with **Kinesis Data Firehose** instead of the export task
- Query exported logs in S3 with **Amazon Athena**
- Use **S3 lifecycle rules** (for example transition to Glacier) to cut archive costs further
- Set **log retention** on log groups. The default is **never expire**, which can grow costs

## Cleanup
- Delete the log group and exported objects when finished
- Remove the bucket policy if you no longer need it
