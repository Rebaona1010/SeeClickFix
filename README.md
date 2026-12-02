# SeeClickFix: Cognitive UX Redesign

A Human Computer Interaction (HCI) case study that critiques a Django-based service-delivery reporting app (SeeClickFix) using cognitive principles, then redesigns it as a Figma prototype and validates the redesign with a cognitive walkthrough.

**Type:** Academic coursework (HCI, Assignment 2)
**Tools:** Figma (prototype), Django app (original system under review)

---

## About the Project

SeeClickFix lets citizens report service-delivery problems (such as potholes or faults) and track them until they are resolved. This project evaluates the original Django interface, identifies where it makes users think harder than necessary, and proposes a redesign that fixes those problems.

The work is split into four parts:

| Part | Focus |
|------|-------|
| **A** | Cognitive critique of the original Django app |
| **B** | Redesign in Figma |
| **C** | Comparison against a real user's mental model |
| **D** | Cognitive walkthrough of the redesigned flow |

---

## Part A: Cognitive Critique of the Original App

Issues were grouped by cognitive principle.

**Attention**
- The location field has no icon or border highlight, so users may skip it and submit incomplete reports.
- The navigation bar has no active-page indicator, so users lose track of where they are.
- Too many fields are crowded onto one screen, which makes the form hard to scan.

**Memory**
- Users must remember an 8-digit ticket ID (recall instead of recognition).
- There is no saved or recent issues list.
- Status indicators are visually weak, so progress is hard to see at a glance.

**Feedback and Learning**
- No loading spinner during submission.
- No confirmation message after submitting.
- No guidance for first-time users.

**Gulfs of Execution and Evaluation**
- *Execution:* users may not notice the location field, and the small, low-contrast Cancel button is easy to miss.
- *Evaluation:* with no confirmation or progress indicator, users cannot tell whether their report went through.

---

## Part B: The Redesign

The Figma prototype addresses the issues above.

**Report flow** (Report screen, Loading screen, Success screen)

| Problem in original | Fix in redesign |
|---------------------|-----------------|
| Location field easy to miss | Location icon placed next to the text box |
| Cancel button too small and low contrast | Larger, more visible button |
| No loading feedback | Loading screen after submission |
| No confirmation | Success screen showing the ticket ID and "Saved to My Reports" |
| User had to remember the ticket ID | Ticket is saved automatically |

**Dashboard**

| Problem in original | Fix in redesign |
|---------------------|-----------------|
| Weak status indicators | Clear badges: In Progress, Resolved, Pending |
| No saved or recent issues list | Recent Activity list of tickets |
| Ticket IDs had to be remembered | All ticket IDs listed and clickable for tracking |
| No overview of activity | Summary counts for total, In Progress, Resolved and Pending |

<!-- Add screenshots here, for example:
![Report flow](screenshots/report-flow.png)
![Dashboard](screenshots/dashboard.png)
-->

---

## Part C: Mental Model Comparison

A peer described how they expect such an app to work: report a problem in a few steps by choosing an issue type, adding a photo and a location; receive a ticket number or confirmation; see all past reports in one place; click any report to check its status; and never have to remember a long number.

| Mental model expectation | Original (Django) | Redesign (Figma) |
|--------------------------|-------------------|------------------|
| Report in few steps | Yes, but crowded | Yes, cleaner layout |
| Pick issue type, add photo, location | Yes | Yes |
| Get a ticket number after submitting | Yes, no confirmation message | Yes, with success screen |
| See all past reports in one place | No dashboard | Yes, dashboard |
| Click any report to track it | No | Yes, ticket IDs are clickable |
| No need to remember a long number | No, 8 digits to remember | Yes, saved to My Reports |

**Result:** the redesign matches the user's mental model more closely, mainly by adding a dashboard, clear submission confirmation, and trackable tickets.

---

## Part D: Cognitive Walkthrough

Each step of the redesigned flow was checked for: *Does the user know what to do? Is the action visible? Is feedback given? Does it rely on memory or recognition?*

| Step | Outcome |
|------|---------|
| 1. Select issue type | Clearly labelled dropdown; recognition |
| 2. Enter location | Labelled field with icon; recognition |
| 3. Submit report | Large, high-contrast button; loading screen gives feedback |
| 4. View success screen | Ticket ID and "Saved to My Reports" confirm success |
| 5. Track on Dashboard | Clickable tickets with status badges; recognition |

**Summary:** the journey relies on recognition throughout (dropdowns, icons, clickable tickets, status badges). No step requires the user to recall information from memory, and the loading and success screens give clear feedback at every stage.

---

## What I Learned

- How to evaluate an interface against cognitive principles (attention, memory, feedback, cognitive load).
- Applying Norman's gulfs of execution and evaluation to a real system.
- Turning critique findings into concrete design changes in Figma.
- Validating a design with a mental-model comparison and a cognitive walkthrough.

---

## Author

**Rebaona Makhafola**
GitHub: [Rebaona1010](https://github.com/Rebaona1010)

*This project was completed as coursework for the Human Computer Interaction module.*
