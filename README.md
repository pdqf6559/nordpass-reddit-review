# nordpass reddit: what do users actually praise, what breaks, and which plan is worth buying? (TOTP export gaps, migration bugs, real renewal prices)

Reddit threads about NordPass keep landing in the same two places. Autofill, especially on Android, and biometric unlock inside the browser extension are what people single out as better than whatever they left behind. TOTP handling is where the complaints pile up, and the sharpest one came from NordPass staff. In a February 2026 r/NordPass thread, an official account wrote that showing TOTP secret keys was never actively planned and that there are currently no plans to implement it.

That single reply is more specific than most published reviews. Below is what the recurring Reddit claims look like once you check them against NordPass's own announcements and its current pricing page, including which complaints have already expired and which ones still apply in December 2026.

> **Quick pick**
> - **One person, browser plus phone:** Premium, 1 year. **$23.88 for the first year** ($1.99/mo), renewing at **$35.88/yr** ($2.99/mo).
> - **Staying 27 months or buying for a household:** the 2-year + 3 months terms. Premium **$37.53 up front**, Family (6 accounts) **$67.23 up front**.
> - **Free:** 1 account, no multi-device access. Enough to test autofill on one machine, not enough to live with.
>
> 👉 [See the current Premium and Family first-term prices](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## All NordPass plans, first-term price vs. renewal price

Prices are USD, read from NordPass's personal plans page in November 2026 and excluding VAT. First-term prices are what the plans page advertises. Renewal prices are the ones shown in the auto-renew notice at checkout, which is why they can look uncomfortably higher than the headline number.

| Plan | Who it covers | First-term price | Renews at | Sign up |
| --- | --- | --- | --- | --- |
| Free | 1 account, no multi-device access | $0 | $0 | [Use the free plan](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| Premium, 1 year | 1 account, unlimited devices | $23.88 first year ($1.99/mo) | $35.88/yr ($2.99/mo) | [Choose Premium 1-year](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| Premium, 2 years + 3 months | 1 account, unlimited devices | $37.53 up front ($1.39/mo) | $35.88/yr ($2.99/mo) | [Choose Premium 2-year](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| Family, 1 year | 6 accounts, unlimited devices | $44.28 first year ($3.69/mo) | $71.88/yr ($5.99/mo) | [Choose Family 1-year](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |
| Family, 2 years + 3 months | 6 accounts, unlimited devices | $67.23 up front ($2.49/mo) | $71.88/yr ($5.99/mo) | [Choose Family 2-year](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356) |

Business and Enterprise seats are sold through a separate channel and aren't part of the personal plans page above.

**Which one actually fits.** A single person who renews the 1-year plan once pays $23.88 + $35.88 = **$59.76 across two years**. The 2-year + 3 months plan charges **$37.53 for 27 months**, so it wins on cost as soon as you're confident you'll stay past the first year. On Family, the 2-year term works out to roughly **$0.42 per person per month** across those 27 months, against $71.88/yr at renewal if you keep renewing annually. If you only want to test whether autofill behaves on your phone, the free tier covers exactly one account on one device and nothing more.

👉 [Start with Premium at $23.88 for the first year](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## What Reddit keeps praising, and whether it holds up

**Autofill is the most repeated compliment.** A five-day user in November 2025 called it "stronger and more reliable than any other password manager I've tried, especially on Android." A Bitwarden refugee in February 2026 said the same thing from the other direction: autofill on the phone was more reliable than Bitwarden's had been. In the comments, one person reported Android autofill appearing above the Samsung keyboard with the site's favicon, and another said NordPass autofill worked smoothly in Brave, a browser where Proton Pass' autofill did not work for them. Two independent threads, months apart, pointing the same way. It's still a subjective impression, not a measured benchmark.

**Biometric unlock in the extension is the detail worth knowing.** With Bitwarden, the browser extension needs the desktop app installed before biometric login works. The February 2026 reviewer described NordPass doing it differently: biometrics work in the browser extension directly, using a passkey stored in Windows Credential Manager. He was running the Edge extension, the Windows app and the Android app on a Samsung phone and tablet, and said biometrics worked on all of them. He also rated the tablet app specifically, because it uses a real tablet layout rather than a stretched phone interface.

NordPass's own Authenticator feature extends this: codes are gated behind biometric verification before they're revealed, which most standalone authenticator apps don't do.

## The TOTP problem that still stands

Storing and generating two-factor codes inside NordPass is supported on Premium and Family, on the browser extension and the iOS and Android apps, since January 2026. What you cannot do is get the underlying secret key back out.

The February 2026 reviewer put it plainly. In Bitwarden, editing an entry shows the secret key behind the code. In NordPass he couldn't find a way to view it, and exporting the vault to CSV didn't include the secret key either. He called that "an absolute must" for offline backup, because without the key you can't regenerate codes after being locked out or after moving to another manager.

NordPass's reply was direct: showing the TOTP secret is something "we haven't ever actively planned," with no current plans to implement it. The same reply said a standalone authenticator-style code list has been in the backlog for a while but isn't planned for launch this year.

One wrinkle worth knowing before you weigh that reply. Another Redditor in the same thread posted a screenshot of a different Nord representative saying the feature *is* planned, and remarked that one agent says one thing while another says the opposite. NordPass's public statements on this point are not consistent across channels.

**What it means for you.** If you plan to keep TOTP codes inside NordPass, save the setup keys or backup codes somewhere outside it, on paper or in an encrypted file. Without them, a lockout or a switch to another manager means re-enrolling every 2FA account from scratch, one service at a time.

## Migrating from another manager: what actually happens

The full path from Bitwarden, as reported in February 2026:

1. **JSON export failed.** Importing Bitwarden's `.json` file into NordPass returned "the file had no items to import," even though the file opened fine in Notepad. NordPass staff confirmed it as a bug within 15 minutes of the post going up and gave the reporter two months of Premium as thanks. A second user in the comments hit the same JSON error.
2. **CSV worked.** Re-exporting from Bitwarden as `.csv` imported "pretty much flawlessly."
3. **A few TOTP entries didn't come across.** Bitwarden had stored the full URL for some entries instead of the key. The import gave a list of the failures, and re-entering those keys by hand took a few minutes.
4. **Notes, custom fields and folders transferred intact.**
5. **Cards, identification documents and uploaded files did not transfer at all.** They aren't part of Bitwarden's export in the first place, so they have to be rebuilt manually in any manager you move to. The reviewer said it took a few minutes; how long it takes you depends on how many documents you've stored.

**Mobile is a separate story.** A November 2025 user found that the phone app has no import or export at all, and that desktop import is clunky: download a ZIP from the old manager, extract the JSON, then import. He also said there was no export button inside the desktop app. Do your migration on a computer, and keep the old CSV until you've logged into a few accounts and confirmed the codes work.

👉 [Check the current plan lineup before you migrate your vault](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## Startup speed and the autolock trade-off

"Every time I open the NordPass app, it takes a few seconds to load," the November 2025 reviewer wrote, noting that no other manager he'd used had that delay. At least two commenters said the slow start pushed them to Proton Pass. One long-time commenter suspected the standalone desktop app is being deprioritised and said he now uses the browser extension almost exclusively.

There's a related annoyance: being asked for the master password constantly. NordPass's answer is the Autolock setting, which you can loosen so the vault stays unlocked longer. On an older Android tablet, one 2024 post described near-constant logouts and a password prompt every time the browser needed it, though that's an old device and an old thread.

**What it means for you.** If you mostly work in a browser extension, the startup delay barely registers. If you open the desktop app a dozen times a day, it will.

## Complaints that have expired, and promises that haven't landed

**Expired:** "There isn't an option for TOTP 2FA for the Premium plan, only for Business." That was true in November 2025 and stopped being true in January 2026, when NordPass launched Authenticator for Premium and Family users across the browser extension and the mobile apps. Setup requires biometrics switched on first, then codes sync across your devices and autofill during logins.

**Not confirmed:** Family plan sharing. A November 2025 commenter complained that the Family plan can't automatically share newly created passwords, with folder-based sharing restricted to Business and Enterprise. NordPass replied that it was coming to personal accounts "soon," rolling out gradually over a couple of months. There's no public confirmation that it shipped, so if shared folders are the reason you're considering Family, verify the current state before paying for a 27-month term.

**Still open:** TOTP secret visibility and export, covered above, with the official position contradicted by at least one other Nord representative.

## Who shouldn't buy NordPass

- **You want one vault holding passwords *and* TOTP secrets, with keys you can export for offline backup.** NordPass won't give you the keys, and the official line is that it doesn't plan to.
- **You move password data on your phone.** Import and export don't exist in the mobile app.
- **You're buying Family specifically for automatic shared folders.** Check that it exists first.
- **A few seconds of app launch time would irritate you daily.**

For context on alternatives, without links: Bitwarden raised its annual price from $10 to $20 in early 2026 and does show TOTP secret keys, with a standalone code list. One Redditor who weighed 1Password against NordPass called 1Password "rather unappealing but rock solid," and NordPass "very attractive but relatively brittle," which is a fair summary of a product that gets the daily autofill right and stumbles on data portability.

## The decision, by situation

- **One person, one browser, one phone, mostly autofill:** Premium 1-year at **$23.88**. Set a reminder before renewal, when it becomes **$35.88/yr**.
- **Confident you'll stay, or bundling with a VPN you already renew:** Premium 2 years + 3 months at **$37.53** up front for 27 months.
- **Up to six people:** Family 2 years + 3 months at **$67.23**, about **$0.42 per person per month**, but confirm shared folders work the way you need before committing.
- **Just testing:** the free tier, one account, one device.

Two things to confirm at checkout before you pay. First, the renewal price in the auto-renew notice, since first-term prices exclude VAT and the renewal figure doesn't appear on the plans page at all. Second, the refund window: NordPass's plans page doesn't publish one, and cancelling auto-renewal does not by itself trigger a refund, so check the terms or ask support before the charge goes through. The renewal charge also lands about 14 days before the new period starts.

👉 [Compare NordPass plans and pick a term](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)
