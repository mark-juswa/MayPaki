# MayPaki

A municipal services app where residents hold two-way, accountable conversations with the office responsible for their request, with every request tracked against a legal deadline.

## People and places

**Resident**:
A citizen of the municipality who uses the app to submit requests and receive announcements.
_Avoid_: Citizen, customer, user (when a resident is meant)

**Staff**:
An employee of an office who handles that office's requests and replies on the office's behalf.
_Avoid_: Agent, employee, officer

**Admin**:
The system administrator, who also handles escalations, reassignment and announcement verification.
_Avoid_: Superuser, moderator

**Office**:
A municipal department responsible for a set of services and the requests routed to it, for example MSWDO or the engineering office.
_Avoid_: Department, agency, page

**Barangay**:
The smallest local government unit within the municipality. Residents belong to one, and announcements can target them.
_Avoid_: District, zone

## Requests

**Module**:
A resident-facing entry point (assistance, community concerns, announcements and verification, office directory) that is a category of request, not a separate system.
_Avoid_: Feature, app, subsystem

**Service**:
Something an office provides, with its requirements and legal deadline in working days.
_Avoid_: Transaction, offering

**Request**:
A resident's submission to an office through a module, with a tracking number, a status, a deadline and exactly one conversation.
_Avoid_: Ticket, case, complaint, report

**Verification request**:
A special request type in which a resident asks the admin whether an outside announcement is official.
_Avoid_: Fact-check, report

**Status**:
Where a request stands: Received, In progress, Needs info, Resolved or Closed.
_Avoid_: State, stage

**Overdue**:
A request still unresolved past its deadline.
_Avoid_: Late, expired

**Claim**:
A staff member taking ownership of an unassigned request in their office's queue, so that no one else answers it.
_Avoid_: Assign (that is an admin action), pick up

**Transfer**:
Moving a request to a different office, along with its conversation, with the conversation's members updated.
_Avoid_: Forward, reroute

**Accountability clock**:
The countdown from a request's submission to its legal deadline, counted in working days (Monday to Friday), which alerts the admin near the deadline and marks the request overdue after it.
_Avoid_: Timer, SLA

## Communication

**Conversation**:
The live chat thread belonging to one request, between the resident and the office.
_Avoid_: Chat, thread, inbox

**Message**:
A single entry in a conversation. Staff messages are sent as the office.
_Avoid_: Reply, comment

**Attachment**:
A photo attached to a message, stored in the photo store and visible only to the conversation's members. Documents are not attachments.
_Avoid_: File, upload, media

**Post**:
An official announcement published by staff or the admin on an office page, targeted to everyone or to specific barangays.
_Avoid_: Announcement (when the stored item is meant), status update, news

**Notification**:
An in-app record telling a user about a reply, status change or post. It may also be delivered as a push.
_Avoid_: Alert, push (a push is one delivery of a notification)
