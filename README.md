# AWS Canary IAM User – Unauthorized Activity Monitoring

## Overview

This project demonstrates AWS security monitoring using a restricted Canary IAM user to test unauthorized API activity detection and email alerting.

The Canary IAM user is intentionally configured without permissions to perform selected AWS operations. When it attempts restricted operations, the activity can be recorded by CloudTrail and evaluated by EventBridge rules to trigger SNS email notifications.

## Architecture

```text
        Canary IAM User
               |
               | Unauthorized API Request
               v
         AWS CloudTrail
               |
               | API Event
               v
        Amazon EventBridge
               |
               | Matching Event Pattern
               v
          Amazon SNS
               |
               v
        Email Notification
```

## AWS Services Used

| Service | Purpose |
|---|---|
| AWS IAM | Creates and manages the restricted Canary user |
| AWS CloudTrail | Records API activity |
| Amazon EventBridge | Detects matching API events |
| Amazon SNS | Sends email alerts |

## Canary IAM User

The Canary user is a restricted IAM identity used for security monitoring and testing.

The user is intentionally not granted permissions for the selected operations. This allows testing whether unauthorized API attempts are detected and whether the notification workflow works correctly.

## Test Scenarios

### 1. EC2 Instance Launch Attempt

**API Operation:** `RunInstances`

Attempt to launch an EC2 instance using the restricted Canary IAM user.

**Expected outcome:**
- The API request is denied due to insufficient permissions.
- CloudTrail records the API activity, if captured.
- EventBridge evaluates the event against the configured rule.
- SNS sends an email notification if the event matches the rule and its target is configured correctly.

### 2. EC2 Instance Modification Attempt

**API Operation:** `ModifyInstanceAttribute`

Attempt to modify an EC2 instance attribute using the restricted Canary IAM user.

**Expected outcome:**
- The operation is denied.
- The API activity is recorded in CloudTrail, if captured.
- A matching EventBridge rule triggers the configured SNS notification.

## Monitoring Workflow

1. The Canary IAM user attempts a restricted AWS operation.
2. AWS evaluates the user's IAM permissions.
3. The API request is denied.
4. CloudTrail records the API event.
5. EventBridge evaluates the event pattern.
6. The matching rule invokes its configured SNS target.
7. SNS sends an email alert to its subscribed recipients.

## Verification

### CloudTrail

Navigate to:

`AWS Console → CloudTrail → Event history`

Verify:

- Event name
- Username / IAM identity
- Event source
- Error code such as `UnauthorizedOperation` or `AccessDenied`
- Event time

### EventBridge

Navigate to:

`AWS Console → Amazon EventBridge → Event buses → Default → Rules`

Verify:

- Rule is enabled
- Event pattern matches the required API operations
- SNS target is configured
- Rule metrics indicate matching events, where available

### SNS

Navigate to:

`AWS Console → Amazon SNS → Topics → Subscriptions`

Verify:

- Correct SNS topic
- Email subscription is confirmed
- Notification is received

## Security Benefits

- Tests unauthorized API activity detection.
- Validates the AWS alerting workflow.
- Helps identify gaps in monitoring configuration.
- Supports security monitoring and incident awareness.
- Demonstrates event-driven AWS security architecture.

## Important Notes

CloudTrail recording an API request does not automatically guarantee an alert.

For notifications to work:

- The API event must be recorded.
- The EventBridge event pattern must match.
- The rule must be enabled.
- The SNS target must be configured.
- The email subscription must be confirmed.

The exact event pattern and target configuration must be verified against the deployed AWS environment.

## Technologies

`AWS IAM` · `AWS CloudTrail` · `Amazon EventBridge` · `Amazon SNS` · `AWS Security`

---

**Purpose:** Demonstrate unauthorized API activity monitoring and email alerting using AWS event-driven services.
