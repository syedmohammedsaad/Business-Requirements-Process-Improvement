# User Stories & Acceptance Criteria

## US-01 Standard order submission
As a sales representative, I want a standard order form so that order data is captured consistently.
- Mandatory customer, item, quantity and delivery fields are clearly identified.
- Missing fields prevent submission and show actionable messages.
- Valid submissions receive a unique reference.

## US-02 Track order status
As an order-management user, I want to view status and owner so that I can manage pending work.
- Each order shows reference, status, owner and last-updated timestamp.
- Status values use an approved controlled list.
- Changes record actor and timestamp.

## US-03 Manage exceptions
As an operations lead, I want incomplete or held orders routed to an owner.
- Each exception has reason, owner and created date.
- Closure requires a resolution note.
- Open exceptions can be filtered by owner and ageing.

## US-04 Operational reporting
As a process owner, I want a summary of order volume and ageing.
- Report includes counts by status and ageing band.
- Users can filter by date and team.
- Totals reconcile to underlying records.

Maintain traceability from requirement ID to user story, test case, release and approval.
