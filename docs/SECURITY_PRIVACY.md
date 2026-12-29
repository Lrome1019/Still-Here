# Still Here: Security & Privacy

> **Security / privacy draft.** Prepared Dec 29, 2026. This is a plan, not something we have built yet, and not legal advice. Open questions are marked **[Open]**; proposals that need agreement are marked **[Proposal]**.
>
> **Promises this doc follows (README):**
> - No cameras in private spaces. Bathrooms use sensors only.
> - Caregivers get **alerts**, not unlimited live video.
> - Health and personal data are encrypted and never committed to this repo.
> - Testing uses simulated movements and synthetic data only.

---

## 0. Notes before using this

1. **Nothing here is built yet.** The app uses mock data. There is no backend, login or consent screen.
2. **Video field.** `docs/ARCHITECTURE.md` has a `videoClipUrl` on events. The MVP doesn't need it, so remove it. **[Proposal]**
3. **Secrets gap.** Git does not ignore plain `.env` files in this repo. Fix this before backend work starts.

---

## 1. Data we use

- **Ring tokens and keys:** backend only, never in the app.
- **Device names, rooms, online status:** to know where something happened and if a device works.
- **Motion and door events:** for inactivity and the bathroom timer. These reveal daily routine, so treat them as sensitive.
- **Check-ins and alerts:** for escalation and the event log.
- **Medications, allergies, history:** for EMS Info only. **[Open]** Do we store these in the MVP?
- **Contacts:** name, phone, email, to send alerts.

**We don't collect:** video, audio, facial recognition or precise location. We don't sell data, use it for ads, or train AI on it.

---

## 2. Consent

The person who owns the Ring account may not be the person being monitored. **We need consent from both.**

**Before monitoring starts, the person sees and taps to agree to:**
- which devices and rooms are used
- who gets alerts, and what the alerts say
- how long data is kept
- that alerts can be late or missed, and this is not medical or emergency monitoring

**After that:**
- They can pause or stop at any time, without caregiver approval.
- They can remove a caregiver, and access ends right away.
- Caregivers accept an invite before getting alerts, and can opt out.

**[Open]** What about people who can't consent for themselves? **[Proposal]** Not supported in the MVP.

---

## 3. What caregivers see

- **Yes:** alerts, monitoring on/off, device offline.
- **Only if the person allows it:** room name, medical details.
- **No:** live video, clips, full daily routine.

The app also needs an **access history**, so people can see who viewed their data. Ring requires this.

**Notification text:** no medical details, possible cause or "bathroom", because other people can see lock screens. **[Proposal]**
> "Still Here: [Name] didn't answer a check-in at [time]. Please check on them."

---

## 4. Security rules

- **Webhooks:** verify Ring's HMAC signature, save the event, reply within 5 seconds. Use `request_id` to block duplicates.
- **Account linking:** validate the nonce.
- **Access:** the server checks permission on every request.
- **Encryption:** HTTPS everywhere, and encrypted storage on the backend and phone.
- **Escalation timer:** runs on the backend, so it works if the phone is off.
- **Bathroom:** the backend refuses to assign a camera there.
- **Logs:** no names, medical details or tokens.
- **Secrets:** never in the repo, Discord, screenshots, AI tools or `EXPO_PUBLIC_` variables. Ring shows its keys only once.

---

## 5. Alexa voice guardrails

Anyone in the room, or even a TV, can say "I'm okay". Alexa can recognize a voice, but Amazon says this **isn't authentication**. So we use it as a hint, never as proof.

**Main rule: identity checks can slow down "I'm okay", but never "I need help".**

| Someone says | Voice recognized | Not recognized |
|---|---|---|
| "I need help" | Alert contacts now | Alert contacts now |
| "I'm okay" | Close the check-in | Ask them to confirm on the phone. The timer keeps running. **[Proposal]** |
| Unclear or no answer | Ask once more. The timer keeps running. | Same |
| Change settings, contacts or pause | Phone app only | Phone app only |
| Ask for medical details or history | Phone app only | Phone app only |

**When the voice isn't recognized**
> "Thanks. I couldn't tell who's speaking. Please tap 'I'm okay' on [Name]'s phone, or say 'I need help'."

**If nobody confirms, contacts get**
> "Still Here: Someone answered [Name]'s check-in, but we couldn't confirm it was them. Please check on them."

**Other rules**
- **No PIN during a check-in.** Someone who is hurt or confused may not remember it. **[Proposal]**
- **Linked account:** the skill only works for the home linked to that person's Still Here account.
- **Real Alexa requests only:** check the signature, the skill ID, and that the request is under 150 seconds old.
- **Clear answers only:** "yes" or "cancel" alone doesn't close a check-in from an unrecognized voice.
- **Voice data:** voice recognition is optional and needs consent. We don't store recordings or make our own voiceprints.
- **Record it:** save whether the answer came by voice or phone, and whether the voice was recognized.

**Alexa policy limits**
- A skill can't contact 911 or collect health information (Amazon may allow health information in some countries), and can't claim to be life-saving.
- Alexa notifications are limited per day, so the phone must always get the check-in too. **[Open]** Can Alexa speak first?

---

## 6. Keeping and deleting data

- **Events and alerts:** 30 days.
- **Medical details and contacts:** until the person edits them or deletes their account.
- **Ring tokens:** deleted as soon as Ring is disconnected.

People can delete their account in the app. Deletion covers backups and outside services, is confirmed to the user, and leaves an audit record.

---

## 7. Words to avoid

- "Seizure detected" or "Fall detected". Use "Unusual movement" or "Possible fall".
- "We've let your caregivers know", unless the alert was really sent.
- "Your check-in will be sent when you reconnect", until we build that.
- "Help is being contacted". Say "I'm contacting [Contact] now".
- "HIPAA compliant" or "medical monitoring".

**Disclaimer for setup, Settings, EMS Info and the store listing:**
> "Still Here is not a medical device or emergency service. It does not diagnose any condition. Alerts can be delayed or missed. Talk to a licensed healthcare provider about medical concerns, and call 911 in an emergency."

---

## 8. Must pass before certification

- [ ] Fake webhooks are rejected, and duplicates create only one alert.
- [ ] Bad or expired nonces are rejected.
- [ ] Monitoring never starts without consent, and pausing stops it.
- [ ] A caregiver can't see another person's data, and a removed caregiver sees nothing.
- [ ] "I need help" always alerts contacts, even from an unrecognized voice.
- [ ] An unrecognized "I'm okay" doesn't stop the timer.
- [ ] Fake or old Alexa requests are rejected.
- [ ] An offline device shows as offline, not "no activity".
- [ ] Escalation works with the phone off, and a failed alert is shown as failed.
- [ ] Account deletion works everywhere and is confirmed.
- [ ] Public privacy policy and a way to report abuse are live.
- [ ] Ring's Privacy & Legal questionnaire and [preflight checklist](https://developer.amazon.com/docs/ring/certify.html#preflight-checklist) are done.

---

## 9. Questions

**For the team**
1. Can caregivers ever see clips?
2. Can alerts name the room?
3. Do we store medical details in the MVP?
4. If Alexa doesn't recognize the voice, should "I'm okay" still need a phone confirmation?

**For Ring**
1. Rule 2.8 bars uses where failure "could lead to death, injury, or property damage". How should we describe fall and seizure awareness?
2. Can a student team submit an app that stores medication details, or does it need a legal entity?

**For Amazon Alexa**
1. Does a check-in skill like ours count as a health or emergency skill?

**For a legal adviser**
1. Do HIPAA or other health-privacy laws apply to us?

---

**Sources:** [Content Policy](https://developer.amazon.com/docs/ring/content-policy.html) · [Program Requirements](https://developer.amazon.com/docs/ring/program-requirements.html) · [Onboarding Kit](https://developer.amazon.com/docs/ring/ring-app-challenge-onboarding-kit.html) · [Challenge FAQ](https://community.amazondeveloper.com/t/ring-app-challenge-developer-faq/30168) · [Certification guide](https://developer.amazon.com/docs/ring/certify.html) · [Alexa personalization](https://developer.amazon.com/en-US/docs/alexa/custom-skills/add-personalization-to-your-skill.html) · [Alexa policy](https://developer.amazon.com/en-US/docs/alexa/custom-skills/policy-requirements-for-an-alexa-skill.html) · [Alexa request checks](https://developer.amazon.com/en-US/docs/alexa/custom-skills/host-a-custom-skill-as-a-web-service.html)
