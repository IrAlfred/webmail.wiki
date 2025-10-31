# Test plan for Calendar Invitations by email

Related task: https://avan.tech/item139612

## Category 1: Basic Invitation Creation & Sending

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 1. | Create a simple event with a single invitee | 1. Create a new event with title, description, time, date. <br>2. Add User B as a participant<br>3. Save/Send the invitation |  - An email with a .ics (iCalendar) attachment is sent to User B <br>- The email subject and body clearly indicate it's a calendar invitation. | - |
| 2. | Create an event with multiple (2) invitees | 1. Create an event<br>2. Add two users (eg: alice@example.com, bob@example.com)<br>3. Send the invitation | - All invitees receive the invitation email<br>- The Organizer can see the list of sent invitations | - |
| 3. | Create an event with multiple (so many) invitees | 1. Create an event<br>2. Add users (preferably the mix of different domains) <br>3. Send the invitation | - All invitees receive the invitation email<br>- The Organizer can see the list of sent invitations | - |
| 4. | Verify invitation email content | - | - Email contains: Event Title, Organizer, Date, Time (Start/End), Timezone, Location, Description<br>- Clear buttons/links for Accept, Tentative, Decline. | - |

## Category 2: Internal Tiki User Scenarios

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 5. | Create event with internal Tiki user only | 1. Create a new event.<br>2. Add User B (internal Tiki user) as participant.<br>3. Send invitation. | Needs to be explored in Tiki | - |
| 6.  | Create event with mix: internal + external users | 1. Create event.<br>2. Add User B (internal) + alice@example.com (external).<br>3. Send invitation. | - User B (Needs to explore what's expected)<br>- External user gets email with .ics.<br>- Both appear in organizer's attendee list. | - |
| 7. | Send calendar invitation to an Internal user group (Not implemented in Tiki. Would be nice to have and invitations are sent to all members of the group) | - | - | - |


## Category 3: Attendee Response Management

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 8. | Attendee accepts the invitation | 1. User B receives an invitation.<br>2. Clicks "Accept". | - The event is added to User B's calendar.<br>- Organizer (User A) sees User B's status as "Accepted".<br>- Organizer receives a notification email (if configured). | - |
| 9. | Attendee declines the invitation. | 1. User B receives an invitation.<br>2. Clicks "Decline". | - The event is **NOT** added to User B's calendar (or is marked as declined).<br>- Organizer sees User B's status as "Declined".
| 10. | Attendee marks as Tentative. | 1. User B receives an invitation.<br>2. Clicks "Tentative". | - The event is added to User B's calendar but marked as tentative.<br>- Organizer sees User B's status as "Tentative". | - |
| 11. | Attendee responds then organizer updates event | 1. User B accepts invitation.<br>2. Organizer updates event time.<br>3. Check User B's status. | - User B's status reset to "Needs Action" or remain "Accepted" depending on system design. (to be discussed)<br>- User B receives update email. | - |

## Category 4: Event Updates & Synchronization

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 12. | Organizer updates the event time. | 1. Organizer changes the time of a sent meeting.<br>2. Saves/Sends the update. | - All attendees (including those who have already accepted) receive an update email.<br>- The event in the attendees' calendars is updated to the new time.<br>- Attendee response statuses are preserved or reset, as designed.(to be checked) | - |
| 13. | Organizer updates the event description. | 1. Organizer modifies description.<br>2. Sends the update. | - All attendees receive an update email.<br>- The event in their calendar reflects the new description. | - |
| 14. | Organizer updates the event location. | 1. Organizer modifies location.<br>2. Sends the update. | - All attendees receive an update email.<br>- The event in their calendar reflects the new location. | - |
| 15. | Organizer adds a new attendee to an existing event. | 1. Organizer adds User C to a meeting that User A and User B are already part of.<br>2. Sends the update. | - User C receives a new invitation email.<br>- Existing attendees (User A, B) receive an update email showing User C has been added.
| 16. | Organizer removes an attendee from an existing event. | 1. Organizer removes User B from the meeting.<br>2. Sends the update. | - User B receives a cancellation email for that specific event.<br>- The event is removed from User B's calendar.<br>- Remaining attendees receive an update email showing User B was removed. | - |
| 17. | Organizer removes many attendees from an existing event. | 1. Organizer removes some users from the meeting.<br>2. Sends the update. | - All the removed Users receive a cancellation email for that specific event.<br>- The event is removed from those Users' calendar.<br>- Remaining attendees receive an update email showing the updated list of attendees. | - |

## Category 5: Event Cancellation

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 18. | Organizer cancels the event. | 1. Organizer deletes/cancels the event.<br>2. Chooses to "Send Cancellation". | - All attendees receive a cancellation email.<br>- The event is removed from all attendees' calendars.<br>- The event is removed from the organizer's calendar (or marked as canceled). | - |

## Category 6: Participant Status & Role Management

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 19. | Set participant status to TENTATIVE on creation | 1. Create a new event.<br>2. Add a participant.<br>3. Set their status to TENTATIVE.<br>4. Check "Send via email" and send. | - The invitation email reflects the tentative status (e.g., shows "Tentative" or pre-selects the tentative button).<br>- In the organizer's view, the participant's status is "Tentative".<br>- The .ics file contains PARTSTAT=TENTATIVE. | - |
| 20. | Set participant status to ACCEPTED on creation | 1. Create a new event.<br>2. Add a participant.<br>3. Set their status to ACCEPTED.<br>4. Check "Send via email" and send | - The participant receives an email that may look like an "update" or "confirmation" rather than an action-required invitation.<br>- In the organizer's view, the participant's status is "Accepted".<br>- The .ics file contains PARTSTAT=ACCEPTED. The event is automatically added to their calendar. | - |
| 21. | Set participant status to NEEDS-ACTION on creation | 1. Create a new event.<br>2. Add a participant.<br>3. Set their status to NEEDS-ACTION (or leave as default).<br>4. Check "Send via email" and send. | - The participant receives a standard invitation email with action buttons (Accept, Decline, Tentative).<br>- In the organizer's view, the participant's status is "Needs Action".<br>- The .ics file contains PARTSTAT=NEEDS-ACTION.
| 22. | Assign "Chair" role to a participant | 1. Create an event.<br>2. Add Participant A as a "Required Participant" and Participant B as "Chair".<br>3. Send the invitation. | - The .ics file for both participants correctly identifies the roles (ROLE=CHAIR for B, ROLE=REQ-PARTICIPANT for A).<br>- In the organizer's view, the roles are displayed correctly.<br>- The "Chair" may receive different permissions (e.g., ability to modify event for all?). | - |
| 23. | Assign "Optional Participant" role | 1. Create an event.<br>2. Add a participant with the "Optional Participant" role.<br>3. Send the invitation. | - The .ics file contains ROLE=OPT-PARTICIPANT.<br>- The organizer's view may show optional attendees differently (e.g., italicized, or in a separate list).<br>- The attendee's calendar may show the event as less prominent. | - |
| 24. | Assign "Non-Participant" role | 1. Create an event.<br>2. Add a participant with the "Non-Participant" role.<br>3. Send the invitation. | - The .ics file contains ROLE=NON-PARTICIPANT.<br>- The "Non-Participant" receives the email but the event may be marked as "Free" or not block time in their calendar.<br>- They typically cannot respond to the invitation. | - | 
| 25. | Mix of roles and statuses in one event | 1. Create an event with many participants (eg.: 4):<br> - Chair (Status: Accepted)<br> - Required (Status: Needs-Action)<br> - Optional (Status: Tentative)<br> - Non-Participant (Status: Accepted)<br>2. Send the invitation. | - All invitations are sent correctly.<br>- The .ics attachments for each user have the correct ROLE and PARTSTAT combinations.<br>- The organizer's view clearly distinguishes all roles and statuses.
| 26. | Chair permissions verification | 1. User A creates event, User B as Chair.<br>2. User B tries to update/delete event.<br>3. User C (regular participant) tries same. | - Chair (User B) should be able to modify event.<br>- Regular participant (User C) should NOT be able to modify event. | - |

## Category 7: "Send via Email" Toggle Scenarios

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 27. | Create event with "Send via email" UNCHECKED | 1. Create an event with participants.<br>2. Uncheck "Send calendar invitations... via email".<br>3. Save the event. | - No email is sent to any of the participants.<br>- The event is created only on the organizer's calendar.<br>- Participants are added to the event in the organizer's view, but their status may be "Needs Action" (as no response is possible without an email). | - |
| 28. | Update event with "Send via email" UNCHECKED | 1. Update an existing event (e.g., change time).<br>2. Uncheck "Send calendar invitations... via email".<br>3. Save the event. | - No update email is sent to attendees.<br>- The event is updated only on the organizer's calendar.<br>- Attendees' calendars are out of sync and still show the old details. | - |
| 29. | Add participant with "Send via email" UNCHECKED | 1. Add a new participant to an existing event.<br>2. Uncheck "Send calendar invitations... via email".<br>3. Save the event. | - The new participant does not receive an invitation.<br>- The new participant is added to the event in the organizer's view.<br>- The existing participants do not receive an update about the new participant. | - |
| 30. | Create event with "Send via email" CHECKED, then update with it UNCHECKED | 1. Create and send an event (email checked).<br>2. Later, update the event location with the checkbox unchecked. | - Attendees do not receive the location update. Their calendars still have the old location. This is a critical test for user error scenarios. | - |
| 31. | Remove participant with Send email UNCHECKED | 1. Remove participant with "Send email" unchecked.<br>2. Save. | - Removed participant does NOT receive cancellation.<br>- Their calendar still shows the event (out of sync). | - |

## Category 8: "Hide Participants List" Privacy Scenarios

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 32. | Create event with "Hide participants" CHECKED | 1. Create an event with multiple participants (A, B, C).<br>2. Check "Hide participants list from others".<br>3. Send the invitation. | - When Participant A receives the email and .ics file, it does not contain the list of other attendees (B and C).<br> - When Participant A views the event in their calendar, they cannot see other attendees.<br>- The Organizer can always see the full list. | - |
| 33. | Create event with "Hide participants" UNCHECKED | 1. Create an event with multiple participants.<br>2. Leave "Hide participants list from others" unchecked.<br>3. Send the invitation. | - When a participant receives the email/.ics, it contains the full list of all attendees.<br>- A participant can see everyone else who is invited when they view the event. | - |
| 34. | Update an event toggling "Hide participants" | 1. Create and send an event with "Hide" unchecked (list is public).<br>2. Update the event, check "Hide participants", and send the update. | - Attendees receive an update.<br>- From this point forward, when attendees view the event, the participant list should be hidden. (not sure) | - |
| 35. | Response behavior with "Hide participants" | 1. Create an event with "Hide participants" checked.<br>2. User A and User B accept the invitation. | - When the Organizer looks at the event, they see that A and B have accepted.<br>- User A cannot see that User B has accepted, and User B cannot see that User A has accepted. | -  |

## Category 9: Complex & Edge Cases

| # | Action (Scenario Description) | Steps | Expected result | Current Result |
|---|---|---|---|---|
| 36. | Recurring event invitation. | 1. Create a recurring event (e.g., "Daily at 10 AM for 5 days").<br>2. Add attendees and send. | - Attendees receive a single invitation for the series.<br>- The entire series appears on their calendar.<br>- Accepting/Declining applies to the entire series. | - |
| 37. | Updating a recurring event. | 1. Organizer changes the time, location and description for the recurring event. <br>2. Sends the update. | - Attendees receive an update email for all the instances. <br>- The events in the attendees' calendars are updated to the new details. | - |
| 38. | Updating a single instance of a recurring event. | 1. Organizer changes the time for just one instance of a recurring meeting.<br>2. Sends the update. | - Attendees receive an update for only that specific instance.<br>- Their calendar shows the series with one exception. | - | 
| 39. | Recurring event with exception, then update the series | 1. Create a recurring event.<br>2. Change one instance (create an exception).<br>3. Then, update the time/location for the entire series. | - The base series should update, but the previously changed instance should either be updated too or preserve its exception, based on the calendar's logic. This is a complex but critical test. | - |
| 40. | Canceling a single instance of a recurring event | 1. Organizer cancels just one occurrence of a recurring meeting.<br>2. Sends the cancellation. | - Attendees receive a cancellation for only that instance.<br>- The event is removed from that specific date on their calendars; the rest of the series remains. | - |
| 41. | Delete a Recurring event without any exceptions | 1. Create a recurring event (e.g., "Weekly meeting every Monday for 2 months").<br>2. Add attendees and send the invitations.<br>3. Then, delete/cancel the event. | - The entire series of events is completely removed from the organizer's calendar.<br>- The entire series of events is completely removed from all attendees' calendars.<br>- No remnants or "orphaned" instances of the event remain on any calendar. | - |
| 42. | Delete the Recurring event having an exception | 1. Create a recurring event.<br>2. Change one instance (create an exception).<br>3. Then, delete/cancel the event. | - A cancellation email is sent to all attendees.<br>- The entire series, including the exception, is removed from the organizer's calendar. | - |
| 43. | Invitation with different time zones. | 1. Organizer creates an event from a timezone.<br>2. Attendee in another timezone receives it. | - The invitation email shows the time in both the organizer's and attendee's local time zones. | - |
| 44. | All-day events. | 1. Create an all-day event with invitees. <br>2. Send the invitation. | - The invitation is sent correctly.<br>- It appears as an all-day event in attendees' calendars. | - |
| 45. | High-volume of attendees (e.g., 100+). | 1. Create an event with a large number of invitees.<br>2. Send the invitation. | - All invitees receive the email (check a sample) and make sure the performance is acceptable. | - |
| 46. | Duplicate email address handling | 1. Create a new event and add the same email twice as invitee<br>Send the invitation | - Should send the invitation once | - |
| 47. | Duplicate invitation handling. | 1. An attendee receives the same invitation twice (e.g., due to a glitch). | - The calendar system should be smart enough not to create a duplicate event. It should update the existing one or ignore the duplicate. | - |
| 48. | Invalid email address handling | 1. Organizer adds invalid-email@domain as an attendee.<br>2. Sends the invitation. | - The system should handle the bounce-back gracefully (e.g., notify the organizer, not crash). | - |
| 49. | Event conflict detection for attendee | 1. User B has an existing event at 2 PM.<br>2. Send a new invitation to User B for 2 PM. | - When User B opens the invitation, their calendar should indicate a "Conflict" or "Busy" time slot. | - |
| 50. | Event conflict detection for organizer | 1. Organizer tries to create an event at a time they are already busy.<br>2. Add attendees and send. | - The organizer's calendar should warn them of their own conflict before sending, but still allow them to send it. | - |
| 51. | Very long subject/description | 1. Create an event with a subject and description of 1000+ characters.<br>2. Send the invitation. | - The email is sent without truncation or errors.<br>- The .ics file is correctly formatted and imported into attendees' calendars without issue. | - |
| 52. | Special characters in event details | 1. Use special chars in title/location: `Meeting @ 5pm w/ Bob & "The Team" (Conf-Rm#1)` <br>2. Send the invitation. | - The .ics file is correctly encoded.<br>- All clients display the special characters correctly without breaking the format. | - |
| 53. | Sequence number handling (part of .ics spec) | 1. Send an update to an event.<br>2. Send another update.<br>3. Inspect the .ics files. | - Each subsequent update email should have a higher SEQUENCE: number in the .ics attachment. This tells calendar clients which update is the most recent. | - |
| 54. | UID consistency (part of .ics spec) | 1. Send an invitation.<br>2. Send an update.<br>3. Send a cancellation.<br>4. Inspect all .ics files. | - The UID: (Unique Identifier) field in all .ics files for this event must be identical. This is how calendar clients know they are all for the same event. | -  |
| 55. | Imported .ics file from an unknown source

## Category 10: Interoperability & Cross-Platform Testing

For user satisfaction, this is a most critical. We should go through all the previous tests using Tiki calendar vs Other platforms.

| # | Action (Scenario Description) |
|---|---|
| 1. | Tiki Calendar (Organizer) -> Gmail (Attendee) |
| 2. | Tiki Calendar (Organizer) -> Outlook.com (Attendee) |
| 3. | Tiki Calendar (Organizer) -> Kolabnow.com (Attendee) |
| 4. | Gmail (Organizer) -> Tiki Calendar (Attendee) | 
| 5. | Outlook.com (Organizer) -> Tiki Calendar (Attendee) |
| 6. | Kolabnow.com (Organizer) -> Tiki Calendar (Attendee) |
| 7. | Tiki Calendar (Organizer) -> Tiki Calendar (Attendee) |



