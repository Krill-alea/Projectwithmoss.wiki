TUESDAY
we're currently deciding how our program would function
we're planning to make a massive database consisting of all the classrooms.
We're planning to implement a feature for teachers to upload clasroom layouts to the database
we're planning to make a login system so that each teacher has their own account and login, but everyone has access to the database.
this program will be optimised for laptop use.

Seating Arrangement Program – Requirements Document



1. Overview

This program is designed to help staff manage seating arrangements via an intuitive drag-and-drop interface. Since all users are trusted staff, there are minimal access restrictions, and the system prioritizes usability over strict security controls.

2. Functional Requirements (What the System Does)

2.1 User Management (Minimal Authentication)

• The system does not require public registration.

• Staff members can log in using a shared internal passcode.

2.2 Seating Arrangement Management

• Staff can drag and drop seating elements onto a virtual floor plan.

• Seats can be labeled with occupant names.

• Users can save multiple seating arrangements.

• A simple undo/redo function allows quick corrections.

• Auto-save ensures changes are not lost.

• Staff can upload classroom layouts to the database



2.3 Collaboration & Data Handling

• Multiple staff members can access and edit the same seating chart.

• Changes are applied in real-time or refreshed upon reopening (depending on the final design).

• A basic notification (e.g., “Last edited by [User] at [Time]”) can show who last modified the seating chart.


2.4 Exporting & Sharing

• Users can export seating arrangements

• A print-friendly version of the seating plan will be available.

3. Non-Functional Requirements (How the System Performs)

3.1 Performance & Scalability

• The drag-and-drop interaction must be smooth and responsive.


3.2 Security (Minimalist Approach)

• Since staff are trusted, no role-based permissions are needed.

• internal passcodes are stored securely and kept by trusted staff.

• The system runs internally.



3.3 Reliability & Availability

• The system should have 99.9% uptime when deployed.

• Seating arrangements should auto-save and be recoverable in case of crashes.



3.4 Usability & Simplicity

• The UI must be easy to use with minimal training.

• The program should be easily accessible with laptop


4. What We Are NOT Doing (Explicit Exclusions)

❌ No complex access control (all staff have equal permissions).

❌ No detailed audit logs (only basic last-edited information).

❌ No external sharing options (staff-only, internal use).

❌ No multi-factor authentication (MFA) or advanced security protocols.
