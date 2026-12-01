# odc-helpdesk

A helpdesk ticketing app built on OutSystems Developer Cloud (ODC). Requesters raise support tickets, Reviewers assign them to Agents, and Agents work them to resolution, with a comment thread on every ticket.

## Roles

| Role | What they can do |
|---|---|
| Requester | Creates tickets (title, description, priority, due date). Sees their own tickets. Comments on their tickets. Sends a ticket back to the agent after it was returned. |
| Reviewer | Sees all tickets. Assigns an open ticket to an Agent. Comments on tickets. |
| Agent | Sees all tickets. Works assigned tickets. Returns a ticket to the Requester to ask for information. Resolves tickets assigned to them. Comments on tickets. |
| Admin | Sees all tickets and comments. Can delete any comment. |

## Ticket workflow

```
Open -> Assigned -> Waiting for Requester -> Assigned -> Resolved
```

1. Open: the ticket is created. The server sets status, requester and creation date automatically.
2. Assigned: a Reviewer picks an Agent. The Requester can't be the assignee.
3. Waiting for Requester: the assigned Agent returns the ticket. The Agent must add a comment first. The assignee stays the same.
4. Back to Assigned: the Requester sends the ticket back. The Requester must add a new comment first.
5. Resolved: the assigned Agent resolves the ticket while it is Assigned. The resolved date is set automatically.

Comments are allowed in every status except Resolved.

## Main features

- Ticket list with search, priority filter, status filter and sortable columns.
- Overdue highlight: tickets past their due date that aren't Resolved show the title and due date in red and bold.
- "Overdue only" filter: shows only overdue tickets. It works together with search, priority and status filters.
- Ticket detail screen with a status tracker, ticket information and a comment thread.
- Comments: newest first, with author, role, date and time, and text (required, up to 500 characters). Users delete only their own comments. Admin can delete any.
- Role-based actions: Assign, Return to Requester, Send back to Agent and Resolve show only to the users allowed to run them. The server also checks every rule.
- Sample data loaded on publish in the development stage, including an overdue ticket.

## Data model

### Ticket
Title, Description, PriorityId, StatusId, RequesterId, AssigneeId, CreatedOn, DueOn, ResolvedOn, StatusChangedOn.

### Comment
TicketId, AuthorId, AuthorRole, Text, CreatedOn.

### TicketUserRole
UserId, IsAgent. Marks which users can be assigned tickets as agents.

### Static entities
- Priority: High, Medium, Low.
- Status: Open, Assigned, Waiting for Requester, Resolved.

Users come from the built-in ODC user entity.

## Tech

- OutSystems Developer Cloud (ODC)
- Reactive web app
- OutSystems UI
