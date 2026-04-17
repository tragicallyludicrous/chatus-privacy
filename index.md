# Chatus Privacy Policy

**Last updated: April 17, 2026**

## Overview

Chatus is a social availability app that lets you share your status with friends and see when they're available to chat. This policy explains what data we collect, how we use it, and your rights.

## What We Collect

- **Phone number**: Used during sign-up to verify your identity via a one-time SMS code. Your phone number is not stored on our servers. Instead, we store a one-way cryptographic hash (HMAC) of your number, which allows us to match you with contacts without ever knowing or storing your actual phone number.
- **Display name**: The name you choose to show to other users.
- **Status and away messages**: Your availability status (chatty, away, or do not disturb) and any optional message you set.
- **Contact list data**: With your permission, we access your device's contacts to find people you know who also use Chatus. Phone numbers from your contacts are hashed on your device before being compared against our database. We do not store your full contact list on our servers.
- **Visibility lists**: The groups you create and the hashed identifiers of contacts you add to them.

## How We Use Your Data

- To verify your identity during sign-up and login via SMS
- To show your availability status to people you have chosen to be visible to
- To match your contacts with existing Chatus users using hashed identifiers
- To facilitate phone calls between mutually available users

## SMS Messaging

When you enter your phone number and tap "Send Code," you consent to receive a one-time SMS verification code from Chatus. This is the only SMS message Chatus will send. Standard messaging rates may apply. You will never receive marketing messages, promotional content, or recurring texts from Chatus.

## Data Sharing

We do not sell, rent, or share your personal data with third parties for marketing purposes. Your data is shared only in the following ways:

- **With other Chatus users**: Your name, status, and away message are visible only to users you have explicitly added to your visibility lists, and only when mutual visibility exists.
- **Service providers**: We use Supabase for database hosting and Twilio for SMS verification. Twilio receives your phone number solely for the purpose of delivering the verification code. Supabase stores only hashed identifiers, not raw phone numbers.

## Data Storage and Security

Your data is stored securely on Supabase's cloud infrastructure. Phone numbers are never stored in plain text — only irreversible cryptographic hashes (HMAC) are kept in our database. This means that even in the event of a data breach, your phone number cannot be recovered from our servers. We use row-level security policies to ensure users can only access data they are authorized to see.

## Your Rights

- You can delete your account at any time, which removes your data from our servers.
- You can change your display name, status, and away message at any time.
- You can modify your visibility lists at any time to control who sees your status.
- You can deny or revoke contact access in your device settings.

## Children's Privacy

Chatus is not intended for children under 13. We do not knowingly collect data from children under 13.

## Changes to This Policy

We may update this policy from time to time. Changes will be posted on this page with an updated date.

## Contact

If you have questions about this privacy policy, contact us at zack@zackdezon.com.
