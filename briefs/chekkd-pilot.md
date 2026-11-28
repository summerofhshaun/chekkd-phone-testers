# Brief: Chekkd synthetic pilot (sign-in and ID check)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.

This is a test copy of Chekkd that talks only to a fake server on this machine. Nothing is real: no real people, no real ID, no real money. Use only the values below.

Chekkd lets someone verify who they are once and keep a Trust Passport, then get the other person in a deal checked before they meet.

## Your goal, as your persona

1. Tap **Continue with Chekkd**. Sign in with `tester@example.test` and the code `123456`.
2. Open **Trust Passport**, tap **Verify your identity**, then **Verify my ID**. Start the identity check and read the disclosure. Tap **Finish sample check** in the sample dialog.
3. The first check comes back incomplete on purpose. Follow the app's retry, accept the new disclosure, and tap **Finish sample check** again.
4. Confirm the app shows your identity checks as complete in the same account.
5. Then look around the screens you can reach (Trust Passport, Activity, Settings) the way a first-time user would.

## What to report

- Any screen where you didn't know what to do next, or a button did nothing.
- Missing Back: report it only when you are stuck (no Back or Close, and the iPhone edge swipe doesn't work). Name the screen and how you got there. Main tabs, the first welcome screen, and sheets that already have Close or Cancel don't need one.
- A Back that takes you somewhere unexpected or loses what you typed.
- Words cut off, broken in the middle, or unreadable at your text size.
- The word "invitation" anywhere. Chekkd's word is "request".
- Whether the incomplete check explained clearly what to do, and whether the retry worked.
