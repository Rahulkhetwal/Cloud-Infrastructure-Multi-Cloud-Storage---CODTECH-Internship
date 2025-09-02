# Task 2 — Monitoring & Alerts with CloudWatch

**Function name:** hello-codtech  
**Dashboard name:** codtech-dashboard  
**Alarm name:** LambdaErrorAlarm  
**SNS Topic:** codtech-alerts  

---

## ✅ Steps Done

1. **Created Lambda function**
   - Name: `hello-codtech`
   - Runtime: Python 3.12
   - Code:
     ```python
     def lambda_handler(event, context):
         return {
             "statusCode": 200,
             "body": "Hello from Rahul's CodTech Internship Task-2!"
         }
     ```
   - Tested successfully with custom test event.

2. **Generated CloudWatch metrics**
   - Invoked Lambda multiple times.
   - Metrics `Invocations`, `Errors`, and `Duration` appeared in CloudWatch.

3. **Built CloudWatch dashboard**
   - Dashboard name: `codtech-dashboard`
   - Added widgets for:
     - Invocations (line graph)
     - Errors (line graph)
     - Duration (average)

4. **Created CloudWatch alarm**
   - Metric: Errors (for `hello-codtech`)
   - Condition: ≥ 1 error in 1 minute
   - Notification action: SNS topic `codtech-alerts`
   - Subscribed Gmail to topic.

5. **Tested alarm**
   - Deployed error code:
     ```python
     def lambda_handler(event, context):
         raise Exception("Forced error for testing CloudWatch Alarm")
     ```
   - Alarm switched to **ALARM (red)** state.
   - SNS attempted to send email notifications (faced Gmail auto-unsubscribe issue, but setup process was correct).
   - Restored original code → Alarm returned to **OK (green)**.

---

## 📸 Screenshots
- Lambda function success test output (`lambda-output.png`)
- CloudWatch dashboard with metrics (`dashboard.png`)
- Alarm in OK state (`alarm-ok.png`)
- Alarm in ALARM state (`alarm-alarm.png`)
- (Optional) Email alert attempt (`email-alert.png`)

---

## 📝 Notes
- All resources were created under **AWS Free Tier** (S3, Lambda, CloudWatch, SNS).  
- SNS Gmail subscription showed repeated auto-unsubscribe issue — tested workaround by publishing manual messages to topic.  
- Core monitoring & alerting functionality (Lambda → CloudWatch metrics → Alarm) was successfully implemented.  

---
👨‍💻 **Created by:** Rahul
