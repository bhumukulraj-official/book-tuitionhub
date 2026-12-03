# ADR-001 — Next.js full-stack application with notification worker

- **Status:** Accepted
- **Context:** TuitionHub needs staff roster/attendance/fees/marks workflows, restricted student/guardian views and approved parent notifications for one institute.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a bounded notification worker. Use browser-based staff-supervised QR scanning with manual lookup fallback; no biometric hardware, online exams or LMS video.
- **Consequences:** One deployment fits ₹30,500. The client must approve hosting, devices and notification provider. Biometric attendance, online exams or accounting integration requires a new ADR and scope/price review.
