# Calendar invitations tests

## Category 1: Basic Invitation Creation & Sending

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 1. | Create a simple event with a single invitee | 1. Create a new event with title, time, date. <br>2. Add User B as a participant<br>3. Save/Send the invitation |  - An email with a .ics (iCalendar) attachment is sent to User B <br>- The email subject and body clearly indicate it's a calendar invitation. | - |
| 2. | Create an event with multiple (2) invitees | 1. Create an event<br>2. Add two users (eg: alice@gmail.com, bob@example.com)<br>3. Send the invitation | - All invitees receive the invitation email<br>- The Organizer can see the list of sent invitations | - |
| 3. | Create an event with multiple (so many) invitees | 1. Create an event<br>2. Add users (preferably the mix of different domains) <br>3. Send the invitation | - All invitees receive the invitation email<br>- The Organizer can see the list of sent invitations | - |
| 4. | Verify invitation email content | - | - Email contains: Event Title, Organizer, Date, Time (Start/End), Timezone, Location, Description<br>- Clear buttons/links for Accept, Tentative, Decline. | - |

## Category 2: Attendee Response Management

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 5. | Attendee accepts the invitation | 1. User B receives an invitation.<br>2. Clicks "Accept". | - The event is added to User B's calendar.<br>- Organizer (User A) sees User B's status as "Accepted".<br>- Organizer receives a notification email (if configured). | - |
| 6. | Attendee declines the invitation. | 1. User B receives an invitation.<br>2. Clicks "Decline". | - The event is **NOT** added to User B's calendar (or is marked as declined).<br>- Organizer sees User B's status as "Declined".
| 7. | Attendee marks as Tentative. | 1. User B receives an invitation.<br>2. Clicks "Tentative". | - The event is added to User B's calendar but marked as tentative.<br>- Organizer sees User B's status as "Tentative". | - |

## Category 3: Event Updates & Synchronization

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 8. | Organizer updates the event time. | 1. Organizer changes the time of a sent meeting.<br>2. Saves/Sends the update. | - All attendees (including those who have already accepted) receive an update email.<br>- The event in the attendees' calendars is updated to the new time.<br>- Attendee response statuses are preserved or reset, as designed.(to be checked) | - |
| 9. | Organizer updates the event description. | 1. Organizer modifies description.<br>2. Sends the update. | - All attendees receive an update email.<br>- The event in their calendar reflects the new description. | - |
| 10. | Organizer updates the event location. | 1. Organizer modifies location.<br>2. Sends the update. | - All attendees receive an update email.<br>- The event in their calendar reflects the new location. | - |
| 11. | Organizer adds a new attendee to an existing event. | 1. Organizer adds User C to a meeting that User A and User B are already part of.<br>2. Sends the update. | - User C receives a new invitation email.<br>- Existing attendees (User A, B) receive an update email showing User C has been added.
| 12. | Organizer removes an attendee from an existing event. | 1. Organizer removes User B from the meeting.<br>2. Sends the update. | - User B receives a cancellation email for that specific event.<br>- The event is removed from User B's calendar.<br>- Remaining attendees receive an update email showing User B was removed. | - |
| 13. | Organizer removes many attendees from an existing event. | 1. Organizer removes some users from the meeting.<br>2. Sends the update. | - All the removed Users receive a cancellation email for that specific event.<br>- The event is removed from those Users' calendar.<br>- Remaining attendees receive an update email showing the updated list of attendees. | - |

## Category 4: Event Cancellation

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 14. | Organizer cancels the event. | 1. Organizer deletes/cancels the event.<br>2. Chooses to "Send Cancellation". | - All attendees receive a cancellation email.<br>- The event is removed from all attendees' calendars.<br>- The event is removed from the organizer's calendar (or marked as canceled). | - |

Category 5: Complex & Edge Cases

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 15. | Recurring event invitation. | 1. Create a recurring event (e.g., "Daily at 10 AM for 5 days").<br>2. Add attendees and send. | - Attendees receive a single invitation for the series.<br>- The entire series appears on their calendar.<br>- Accepting/Declining applies to the entire series. | - |
| 16. | Updating a recurring event. | 1. Organizer changes the time, location and description for the recurring event. <br>2. Sends the update. | - Attendees receive an update email for all the instances. <br>- The events in the attendees' calendars are updated to the new details. | - |
| 17. | Updating a single instance of a recurring event. | 1. Organizer changes the time for just one instance of a recurring meeting.<br>2. Sends the update. | - Attendees receive an update for only that specific instance.<br>- Their calendar shows the series with one exception. | - | 
| 18. | Invitation with different time zones. | 1. Organizer creates an event from a timezone.<br>2. Attendee in another timezone receives it. | - The invitation email shows the time in both the organizer's and attendee's local time zones. | - |
| 19. | All-day events. | 1. Create an all-day event with invitees. <br>2. Send the invitation. | - The invitation is sent correctly.<br>- It appears as an all-day event in attendees' calendars. | - |
| 20. | High-volume of attendees (e.g., 100+). | 1. Create an event with a large number of invitees.<br>2. Send the invitation. | - All invitees receive the email (check a sample) and make sure the performance is acceptable. | - |
| 21. | Duplicate email address handling | 1. Create a new event and add the same email twice as invitee<br>Send the invitation | - Should send the invitation once | - |
| 22. | Duplicate invitation handling. | 1. An attendee receives the same invitation twice (e.g., due to a glitch). | - The calendar system should be smart enough not to create a duplicate event. It should update the existing one or ignore the duplicate. | - |
| 23 | Invalid email address handling | 1. Organizer adds invalid-email@domain as an attendee.<br>2. Sends the invitation. | - The system should handle the bounce-back gracefully (e.g., notify the organizer, not crash). | - |

## Category 6: Interoperability & Cross-Platform Testing

For user satisfaction, this is a most critical. We should go through all the previous tests using Tiki calendar vs Other platforms.

| # | Action (Scenario Description) |
|---|---|
| 1. | Tiki Calendar (Organizer) -> Gmail (Attendee) |
| 2. | Tiki Calendar (Organizer) -> Outlook.com (Attendee) |
| 3. | Tiki Calendar (Organizer) -> Kolabnow.com (Attendee) |
| 4. | Gmail (Organizer) -> Tiki Calendar (Attendee) | 
| 5. | Outlook.com (Organizer) -> Tiki Calendar (Attendee) |
| 6. | Kolabnow.com (Organizer) -> Tiki Calendar (Attendee) |



