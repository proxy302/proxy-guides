# How do I give every account its own IP and its own browser window?

Run one browser window per IP and keep the two together: the window uses only that IP, matches its time zone and language to the IP's location, and keeps its sign-ins, so each account always shows the same place, language and clock. You can do this by hand with a browser profile and proxy settings for every account, or let the Proxy302 Official Client do it: sign in, open "My IPs", and click "Open browser" next to an IP to get a Chrome window that uses only that IP. Proxy302 makes the client and sells the IPs, so this guide describes our own tool; the by-hand route below works with any proxy.

## What has to match for one account

| Item | Why it matters | By hand | In the Proxy302 client |
|---|---|---|---|
| Exit IP | The account sees one stable address | Proxy settings per profile | Each window uses only its own IP |
| Time zone | A browser clock far from the IP's country looks inconsistent | Set it per profile | Set from the IP's location |
| Language | Same reason | Set it per profile | Set from the IP's location |
| WebRTC | A leak can show an address other than the proxy | Check at a leak-test page | The first page of a new window shows the check |
| Sign-ins | Logging in again each time creates noise | One profile folder per account | Kept for next time |
| Proxy credentials | Pasting them each time is where mistakes happen | Saved in the profile | Nothing to type |

## By hand, with any proxy

1. Create one browser profile per account and never open two accounts in the same profile.
2. Put one proxy in each profile and write the account, profile and IP on one line of a sheet.
3. Set the time zone and language to match the IP's country.
4. Open a leak-test page and confirm the visible IP, time zone, language and WebRTC all agree before you sign in.
5. Keep the same IP for the life of the account; do not move an account between IPs to "refresh" it.

## With the Proxy302 Official Client

The client is a desktop app for Windows 10/11 (64-bit) and macOS 12 or later; Google Chrome must be installed. At the time of writing (28 Nov 2026) the current version is 3.5.1. The interface is in English, Russian and Chinese.

1. Download it from https://proxy302.com/client/ and sign in with email or phone, or sign up in the app.
2. Buy IPs in "Market", or use the ones already on your account; every IP appears under "My IPs".
3. Click "Open browser" next to an IP. The window uses only that IP, and windows of different IPs share nothing.
4. Check the first page of the new window: it tests time zone, language and WebRTC on the spot.

Two other things it does: it can run a repetitive task across several IP windows while steps that need you (sign-in, payment, publishing) stop and wait for you, and it can connect to AI tools through a local MCP connection that can read your balance, list your IPs and fetch a proxy address, but cannot buy, renew or top up. If you already use AdsPower, BitBrowser, ixBrowser or VMLogin, you can keep entering the proxy details there as before.

## What this does not do

- An IP does not make a service available where it is not offered, and it does not change a platform's rules or guarantee that an account is never restricted.
- "One browser per IP" separates windows; it does not make several people share one account safely.

Release notes: https://proxy302.com/guides/proxy302-client-changelog/
