Privacy Policy for MedLens Analyzer

Last updated: 05 February 2026

MedLens Analyzer is designed from the ground up with privacy as a core architectural principle. The application enables users to organize, understand, and manage their medical information while ensuring that sensitive data remains under the user’s control at all times.

1. Overview

MedLens Analyzer is an offline-first medical information application. Most features function entirely on the user’s device. Cloud services are used only when the user explicitly requests AI-powered analysis, and even then, processing is strictly ephemeral.

We do not operate a medical data backend, user data store, or cloud vault.

2. Information We Collect

MedLens Analyzer collects only the minimum information required for authentication and access control.

The app may collect:

Email address, provided through Google Sign-In via Firebase Authentication, used solely to authenticate the user and associate usage limits

The app does not collect:

Names, phone numbers, or addresses

Medical data as account information

Device identifiers for tracking

Advertising identifiers

Medical reports, prescription images, and health-related information selected by the user are not collected as account data and remain under user control.

3. How Medical Data Is Used

Medical data is used only to provide the app’s core functionality:

Organizing and viewing medical documents locally

Generating explanations and summaries using AI when requested by the user

Managing medicine schedules, reminders, and history entirely on the device

MedLens Analyzer does not sell, share, or monetize medical data.

4. AI and Image Processing

When a user requests analysis:

Selected medical images are sent securely to an AI processing service (Google Gemini Vision models)

Images are transmitted only for the duration of the analysis request

No images, extracted text, or analysis results are stored on backend servers

Data is not reused, logged, or used for model training by MedLens Analyzer

Once the request completes, all medical data is discarded from backend memory.

5. Backend and Cloud Infrastructure

Backend services act only as a stateless orchestration layer:

Verify authentication tokens

Enforce usage limits and rate controls

Forward requests to AI services and return results

The backend:

Does not store medical documents

Does not store analysis results

Does not maintain medical history

Does not provide cloud synchronization

All long-term medical data remains exclusively on the user’s device.

6. Local Storage and User Control

MedLens Analyzer uses on-device storage for:

Medical records vault

Medicine schedules and reminders

Medication history

Saved analysis results (optional, user-initiated)

Users may export their data for personal backup or sharing with healthcare providers. No automatic cloud backups are performed.

7. Authentication

Authentication is handled using Firebase Authentication with Google Sign-In:

Used only to verify identity and enforce usage limits

Email address is used solely for authentication purposes

No medical data is stored in authentication systems

No backend sessions or cookies are maintained

Authentication tokens are short-lived and verified per request.

8. Children’s Privacy

MedLens Analyzer is not designed for children under the age of 13 and does not knowingly collect data from children.

9. Medical Disclaimer

MedLens Analyzer does not provide medical advice, diagnosis, or treatment.

All information is provided for educational and organizational purposes only. Users should always consult a qualified healthcare professional for medical decisions.

10. Data Security

Security measures include:

HTTPS/TLS encryption for all network communication

Token-based authentication

Strict request validation and rate limiting

No backend databases capable of storing medical data

Privacy protection is enforced through system design, not reliance on policy alone.

11. Changes to This Policy

This privacy policy may be updated to reflect changes in features or regulations. Updates will be published on this page.

12. Contact

If you have questions about this privacy policy, you may contact the developer at:

medlensanalyzer@gmail.com
