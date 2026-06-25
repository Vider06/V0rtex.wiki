# Tab — SET (Settings)

Global application settings for V0RTEX. Most changes apply immediately without restarting.

---

## Sections

### General
- Language and locale
- Date/time format
- Default file browser starting directory
- Scan auto-start on file drop toggle

### Performance
- Scan thread count (parallel file processing)
- API request delay (rate limit protection)
- YARA compilation cache on/off
- Log verbosity level

### Privacy
- Auto-censor logs (redacts IPs, usernames, emails from log files)
- Keep uncensored copy in `debug_log/UNCENSORED/`
- Clear scan history on exit toggle

### Advanced
- Danger popup suppression (DANGER POPUP settings)
- tshark path override
- Python executable path override
- API timeout in seconds
- Max scan history rows

### Notifications
- Desktop notification on scan complete
- Sound on YARA hit
- Status bar blink on new detection

### Network
- HTTP proxy URL for all outbound requests
- TOR toggle (routes API lookups through TOR if configured in NET tab)
- Connection timeout

---

## Tips

- Enable **Auto-censor logs** if you share debug logs with others — it strips usernames from file paths, IP addresses, and email addresses automatically.
- Increase scan thread count on machines with many cores to speed up batch scanning.
- Set API request delay to at least 1 second if you have a free VirusTotal key — the free tier enforces a rate limit of 4 requests per minute.
