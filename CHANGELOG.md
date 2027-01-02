# 0.5 — permission recovery beta

- Actual overlay permission status on screen and on resume.
- No redundant request when permission is granted.
- Standard Android settings first, then VIDAA manufacturer permission manager; app-specific manual ADB instructions only if neither screen is available.
- Clear message when permission is revoked during use.
- No new permissions, automatic self-grant, or vendor system package changes.
- C3U standby/wake revocation reproduced. Native VIDAA permission-manager recovery from the updated app verified (actual AppOps allow); lasting retention is not claimed.
