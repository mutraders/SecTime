# SecTime

Windows website and URL-section blocker by Sec Diode.

## Download

Download the standalone Windows installer (Windows 10/11 x64, no extra dependencies required):

- **[SecTime-Setup.exe](https://github.com/mutraders/SecTime/releases/latest/download/SecTime-Setup.exe)**

All releases: [Releases](https://github.com/mutraders/SecTime/releases)

## What it does

- **Domain blocking:** Adding a domain like `instagram.com` blocks the apex domain, `www`, `m`, and all subdomains across browsers and apps using a local DNS filter (`127.0.0.1:53`), Windows NRPT rules, WFP port 53/853 lockdown, and browser policies. It does not block shared CDN IPs.
- **Specific URL blocking:** Block sections of a site like `https://www.youtube.com/shorts/` or `https://www.instagram.com/reels/` while leaving the rest of YouTube or Instagram working. Handled via a local browser extension (Chrome, Edge, Brave, Firefox) that catches both normal page loads and client-side SPA navigation without installing a root CA or decrypting HTTPS traffic.
- **60-day lock:** Configure and test your rules first. Once you activate the 60-day commitment, you can still add new domains or URL rules, but you cannot edit or remove existing rules, disable protection, stop the service as a standard user, or uninstall until the timer finishes. Time is checked against multiple NTP servers and monotonic uptime rather than relying only on the local clock.
- **Local-only:** No account, no cloud sync, no telemetry. Only blocked attempts and integrity logs are stored locally under `C:\ProgramData\SecTime`.

## Setup

1. Run `SecTime-Setup.exe` as Administrator and click **Install & Start SecTime**.
2. To enable URL-path blocking (YouTube Shorts, Instagram Reels, etc.), load the bundled extension in your browser:
   - **Chrome / Edge / Brave:** Open `chrome://extensions` (or `edge://extensions`), enable **Developer mode**, click **Load unpacked**, and select `C:\Program Files\SecTime\extensions\chromium`.
   - **Firefox:** Open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on**, and select `C:\Program Files\SecTime\extensions\firefox\manifest.json`.
3. Open **SecTime** and check **Overview** to confirm the service is running and your browser shows as connected.

## Notes

- **Windows account:** If you use an Administrator account daily, Windows allows an administrator to override local system controls. For stronger self-discipline, run your daily session on a standard Windows account with a separate admin account.
- **VPNs / proxies:** Third-party VPN clients or custom system proxies can bypass local DNS/WFP rules; SecTime flags detected VPN/proxy adapters in the dashboard.
- **Uninstalling:** After the 60-day lock ends (or before locking), uninstall normally from Windows **Installed Apps** or run `C:\Program Files\SecTime\SecTime-Setup.exe --uninstall`.