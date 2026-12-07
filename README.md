# Help Desk Playbook

Practical help desk procedures from my work on the IT help desk at the University of Baltimore (Office of Technology Services). These are general how-to guides — no university-internal details, no names, and no ticket numbers.

## (a) MFA Reset Walkthrough

Use this when a user cannot sign in because their multi-factor authentication is not working — for example, they got a new phone, deleted the authenticator app, or their codes are not accepted.

1. Confirm the user's identity. Ask for their full name and university email address, and verify them against the account on file. Never reset MFA for someone you have not verified.
2. Ask what changed. A new phone, a restored backup, or a changed phone number usually explains the problem.
3. Check the account's current MFA status and registered methods before making changes.
4. Remove the old or broken authentication method, then guide the user to register a new one step by step while they are on the phone or in person.
5. Have the user test a sign-in with the new method before ending the call. If it works, the reset is done.
6. If sign-in still fails, check for the common causes: the device clock being wrong (authenticator codes depend on the time), the wrong account selected in the app, or a temporary lockout after too many failed attempts. Wait out a lockout rather than trying to force it.
7. Remind the user to keep a backup sign-in method registered if one is available, and to update their MFA method when they change phones.

## (b) Account Unlock / Password Reset Flow

Use this when a user is locked out of their account or cannot remember their password.

1. Confirm the user's identity first — full name and university email address, verified against the account.
2. Check whether the account is locked out, disabled, or simply has a wrong password. A lockout usually clears after a set time, so tell the user how long to wait if that is the case.
3. If a password reset is needed, send the reset link to the user's verified recovery address or walk them through the self-service reset, depending on the account type.
4. When setting a new password, remind the user it should be long and unique to this account, and that they should not share it with anyone.
5. After the reset, have the user sign in while you are still with them. If MFA is also involved, be ready to walk through the MFA steps in section (a).
6. If the account is still not working after a reset, check the basics: Caps Lock, the wrong username or email domain, an expired password, or an account that has been disabled for another reason. Escalate with a clear note if the cause is not something you can fix at the desk.

## (c) How to Document a Ticket Well

Good documentation is what lets the next person pick up a ticket without starting over.

**What to record**

- Who reported the issue and how to reach them.
- What the issue is, in the user's own words, plus what you observed yourself.
- The device and software involved: operating system, application, and version if you know it.
- What you already tried, in order, and what happened each time.
- The final resolution, or the current status if the ticket is still open.

**How to phrase the resolution**

- Write it so someone who was not there can follow it: state what was done, not just that it was done. "Reset the user's MFA method and had the user re-register the authenticator app; sign-in verified" is useful. "Fixed it" is not.
- Note anything the user needs to do next, for example "User to test printing from their laptop tomorrow."
- Keep it factual and neutral. Record what happened, not opinions about the user.
- If you escalated the ticket, say who it went to and why, and what you had already ruled out.

## (d) First-Response Troubleshooting Checklist

Work through these in order before escalating. Most campus issues are solved at this stage.

**Wi-Fi**

- Is Wi-Fi turned on, and is the device connected to the right network?
- Forget the network and reconnect; check whether other devices have the same problem.
- Ask whether the issue follows the user to other buildings or only happens in one place.
- Restart the device if reconnecting does not help.
- Check whether the user's account credentials are current — an expired password often breaks Wi-Fi sign-in.

**Printing**

- Is the printer on, connected, and showing the right status (not out of paper or jammed)?
- Is the user sending the job to the correct printer and queue?
- Have the user check whether the document appears in the print queue and whether there is an error message.
- Try a different document or application to rule out a problem with one file.
- Restart the print spooler or the device if the queue is stuck, and confirm the user can print a test page.

**Login failures**

- Check Caps Lock and confirm the username or email address is spelled correctly.
- Ask whether the password was changed recently, and whether the same password works on another service.
- Check whether the account is locked out or the password has expired.
- Try a different browser or a private window to rule out a saved-password or cache problem.
- If MFA is involved, see section (a).

**Email access**

- Confirm the user can sign in to the web version of email; if webmail works, the problem is with the mail app or device settings, not the account.
- Check whether the account is over its storage limit, which can block sending and receiving.
- In the mail app, check the account settings, then remove and re-add the account if the settings look right but mail is not syncing.
- Ask whether the user is missing specific messages or all mail — missing specific messages usually points to a filter or rule, or messages landing in another folder.
- If the user cannot send mail, check the outgoing server settings and whether they are connected to the internet.
