# Task 3 — Multi-Cloud Storage (AWS S3 + Google Cloud Storage)

**Status:**  
- AWS S3: ✅ Completed (bucket created, `aws-test.txt` uploaded).  
- Google Cloud Storage (GCS): ✅ Explored (documented steps with mock file + screenshot).  

---

## AWS (Live Work Done)

**Bucket name:** codtech-multicloud-rahul  
**Region:** ap-south-1 (Mumbai)  
**Uploaded object:** aws-test.txt

### Steps:
1. Created an S3 bucket (`codtech-multicloud-rahul`).  
2. Uploaded `aws-test.txt` (32 bytes).  
3. Verified the upload in AWS Console (status: Succeeded ✅).  

**AWS Proof Screenshots:**  
- `aws-s3-bucket.png` (showing the file in the bucket).  
- `aws-upload-success.png` (upload success status).  

---

## Google Cloud Storage (Explored)

I also explored Google Cloud Storage (GCS) to understand the multi-cloud concept.  
The typical steps followed are:  

1. Create/select a project (`codtech-multicloud`).  
2. Go to **Storage → Buckets → Create**.  
3. Name the bucket: `rahul-multicloud-gcs-<random>`  
4. Choose region (example: `us-central1`).  
5. Select Standard storage class.  
6. Upload `gcs-test.txt`.  
7. Verify the file in the console.  

**GCP Proof (Mock Representation):**  
- `gcs-test.txt` (created locally as the intended GCS object).  
- `gcs-mock-folder.png` (screenshot showing the file in local folder as representation of GCS upload).  

---

## Notes
- AWS S3 work was done live ✅ using Free Tier.  
- While exploring Google Cloud, I found that **GCP has recently changed its free trial policy in India**.  
- Instead of a ₹2 card verification (like earlier), it now requires a **₹1000 one-time prepayment** to activate the free trial.  
- To keep this internship project 100% free, I represented the GCS part with a **mock file (`gcs-test.txt`) and screenshot (`gcs-mock-folder.png`)**.  
- This way I could still demonstrate the **multi-cloud storage concept** without incurring any costs.

---

👨‍💻 Created by: Rahul
