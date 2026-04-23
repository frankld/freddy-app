# Project Brief: Freddy Scheduling App

## 1. Research & Problem Definition
**The Problem:** 
Currently, small teams (like improv and theater groups) are forced to use a fragmented "Frankenstein" workflow to schedule recurring rehearsals. This usually involves:
1. Using **WhenIsGood** to find a general date range.
2. Manually transferring those dates into a **WhatsApp Poll**.
3. Losing the "source of truth" once the poll is finished, making it difficult for members to update their status (e.g., "can no longer make it") or refer back to event details.

**The Opportunity:** 
There is a gap for a single-platform solution that handles the transition from "Macro" (when are we generally free?) to "Micro" (which specific dates are we booking?) without forcing users to switch apps or create accounts.

## 2. Audience & Product Description
**Primary Audience:** 
Small, highly collaborative groups (approx. 8 people) needing to coordinate complex, often recurring, schedules. 
*   **Persona:** The "Organizer" who needs to find alignment quickly.
*   **Persona:** The "Team Member" who wants to provide availability with zero friction.

**Product Summary:** 
A team-focused scheduling web app designed for minimal back-and-forth. It provides a seamless transition from date discovery to a solidified, live-updated rehearsal schedule.

**Primary Features:**
*   **The 3-Step Workflow:**
    1.  **Timeline:** Define the macro date range (e.g., the next 2 months).
    2.  **Proposal Dates:** A polling stage to narrow down specific dates that work for everyone.
    3.  **Solidified Schedule:** A final, live link that serves as the event dashboard.
*   **No-Signup Access:** Users can participate and view progress via a shared link without creating accounts.
*   **Live Status Updates:** Team members can update their status (Going, Not Going, Can't Make It) directly on the solidified schedule page.

## 3. Design, Constraints & Competition
**Design Expectations:**
*   **Utility-First:** Clean, fast, and mobile-responsive to ensure cross-platform usability.
*   **Transparency:** All members should be able to see the progress of the scheduling process in real-time.

**Technical Constraints:**
*   **Web-based** for maximum compatibility.
*   Must support internal **"Live Links"** that remain editable/updatable post-scheduling.

**Competition:**
*   **WhenIsGood / Doodle:** Good for discovery, but bad for the "final schedule" and status updates.
*   **WhatsApp/Slack Polls:** Good for quick alignment, but difficult to track over long date ranges and lacks a central reference point.

## 4. Timeline & Roadmap
*   **Phase 1 (MVP):** Build the core 3-step engine with anonymous link sharing.
*   **Phase 2 (Testing):** Test drive with the user's primary team to identify UX friction.
*   **Phase 3 (Refinement):** Add persistent details to the "Solidified" page (location, notes, etc.).

## 5. Success Metrics
*   **Consolidation:** The team can complete a full scheduling cycle (Timeline to Solidified) without leaving the app.
*   **Adoption:** 100% of the team (8 members) can provide availability and check the final schedule without needing technical support or account creation.
*   **Efficiency:** Reduction in the "back-and-forth" chatter in the WhatsApp group regarding "Who can make it on X date?"
