# NEXUS BOT updates

The newest version: **1.8.3** (2027-01-02).

One Dhan login for your laptop and phone, so they stop logging each other out (run supabase/dhan_share.sql once). NEXUS no longer keeps retrying after Dhan refuses the TOTP code (Dhan locks the login after 5 wrong codes), and logs in again when Dhan says Invalid Token. The cat fits the smallest laptop windows.

- Windows: [NEXUS-BOT-Setup-1.8.3.exe](NEXUS-BOT-Setup-1.8.3.exe)
- Android: [NEXUS-BOT-1.8.3.apk](NEXUS-BOT-1.8.3.apk)

Installed NEXUS BOT apps read `version.json` and update themselves (the laptop shows Update now; the phone asks). Published with `tools/publish_update.py`; only the newest version is kept.
