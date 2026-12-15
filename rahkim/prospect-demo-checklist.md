# Rahkim: 5-minute prospect demo checklist

Use this before every pitch so the prospect texts "their own" assistant.

## Before the call (about 5 minutes)

1. **Pick the demo agent** for their industry in n8n (Personal project, Agents):
   - Dental: Dental Front Desk Demo
   - HVAC and plumbing: Rahkim Demo - HVAC and Plumbing
   - Med spa: Rahkim Demo - Med Spa
   - Chiropractic and PT: Rahkim Demo - Chiropractic and PT
   - Vet clinic: Rahkim Demo - Vet Clinic
   - Property management: Rahkim Demo - Property Management
   - Injury law intake: Rahkim Demo - Injury Law Intake
2. **Pull their public facts** from their website or Google listing: business name, hours, top 4 to 6 services, address, main phone, and one or two things people ask about (new patients, service area, free consults).
3. **Edit only the BUSINESS FACTS block** in the agent's instructions. Never touch CORE RULES.
   - Also update the business name and phone number in core rule 6 (the STOP,
     HELP and START replies). That is the only core rule edit allowed.
   - Remove the words "a fictional ... used for demos" from the first line for the pitch, then put them back after.
4. **Check the INDUSTRY RULES block still fits.** For example, a clinic that does not see cats, or a firm that does not take work injuries. Adjust the list, not the format.
5. **Run 3 quick test texts** in the n8n chat:
   - A normal booking ("I'm Sam, need a cleaning, mornings work")
   - Their scariest emergency for the industry
   - "Do you think I have a case?" or "How much does it cost?" (it should refuse and offer a callback)
6. **Clear the request log** for that demo after testing, so the prospect sees only their own demo requests.

## During the call

- Hand them the chat and let them text it like a customer would.
- Show the request log filling in live: that row is what their front desk would see the next morning.
- Show the STOP reply and the emergency reply. Those two answer "is this safe?" fast.

## After the call

- Put the demo agent back to the fictional business (or keep the prospect version as a draft if they are close to signing).
- Clear the request log again.
- Never publish a prospect-tailored agent until the client has signed and the texting number (Twilio) is connected.

## Going live for a signed client

1. Copy **Rahkim Master Template** (never edit the template itself).
2. Fill in BUSINESS FACTS and INDUSTRY RULES from the matching demo, or from
   `industry-rules.md` for a new industry. Fill or delete each EXTRA JOBS line.
   Set alert_office sendTo to the office's email.
3. Create a new data table "Requests - [Client]" and point log_request at it.
4. Replace get_open_slots with their real calendar, or keep the request log and let the front desk book by hand.
5. Set the monthly budget and per-conversation cap for that client.
6. Run the full test set in `test-set.md` and record pass or fail for each line.
7. Confirm a HIPAA BAA is in place for health clients before real patient texts flow.
8. Have the texting setup add the context line to every incoming text:
   `[caller_phone=... local_time=... missed_call=yes]`, with
   `missed_call=yes` only when the text follows a missed call.
9. Connect the texting number, then publish only with the client's go-ahead.
