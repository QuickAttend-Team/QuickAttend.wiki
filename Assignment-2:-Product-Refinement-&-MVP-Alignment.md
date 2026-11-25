## 1. Product Overview & Problem Statement
**QuickAttend** is a one-tap mobile attendance and session delegation application designed for university classrooms (HCMUT - CO3043).

From our Milestone 1 discovery & user survey ($N=8$), we identified three core bottlenecks in existing solutions (paper sheets, static QR codes, Google Forms, LMS plugins):
1. **Slow Setup:** Lecturers spend 1–5 minutes configuring attendance every session.
2. **Rigid Handover:** When changing rooms unexpectedly or assigning a substitute lecturer/TA, LMS permission management is slow and risky.
3. **Proxy Attendance Fraud:** Static QR codes and form links can be photographed and shared remotely.

## 2. Target Users & Unique Value Proposition (UVP)
- **Host (Lecturer / TA):** Verified via university `.edu` / `.edu.vn` email. Needs < 5 seconds (1 tap) to launch attendance from saved templates and delegate sessions temporarily without admin intervention.
- **Guest (Student):** Bound to a single personal smartphone via Hardware UUID. Needs < 3 seconds (1 tap) to verify attendance inside the classroom geofence (`20m / 50m / 100m`) without camera scanning or form typing.
- **Privacy-First Guarantee:** The system evaluates distance via the Haversine formula and stores only the boolean verification outcome (`is_inside_geofence`), never tracking or storing students' personal GPS history.

## 3. Refined MVP Scope (US01–US08)
- **Group A — Authentication & Onboarding:**
  - **US01:** Lecturer registration via `.edu` / `.edu.vn` email with automatic `ROLE_HOST` verification.
  - **US02:** Student registration with automatic Hardware Device UUID binding to prevent proxy attendance.
- **Group B — Host Features:**
  - **US03:** Pre-saved Attendance Templates (Course name, room name, GPS center, configurable radius `20m / 50m / 100m`).
  - **US04:** 1-Tap Session Launch with real-time countdown timer.
  - **US05:** Temporary Session Delegation via colleague `.edu.vn` email (auto-expires after session/duration).
  - **US06:** Real-time Attendance Monitoring dashboard (valid vs. out-of-bounds/flagged counts).
- **Group C — Guest Features:**
  - **US07:** 1-Tap GPS Check-in (`ĐIỂM DANH NGAY`) in under 3 seconds.
  - **US08:** Multi-factor Verification & Instant Feedback Bottom Sheet (Green checkmark with timestamp, Red out-of-bounds distance alert, Orange device mismatch warning).

## 4. Justification of Significant Changes Since Assignment 1
1. **Privacy-First Geofencing:** Shifted from saving raw GPS coordinates to storing only `is_inside_geofence: boolean` and calculated distance status to eliminate student privacy concerns raised in Milestone 1 feedback.
2. **Offline Attendance Queue & Emergency Heartbeat:** Added local encrypted offline queueing for weak classroom Wi-Fi/4G environments (resolving ~50% of connectivity drop complaints identified in Milestone 1) so students do not lose attendance checks when signal fluctuates.
3. **Configurable Geofence Radii (`20m / 50m / 100m`):** Replaced a fixed radius with 3 preset classroom sizes to handle multi-story indoor GPS drift in campus buildings.