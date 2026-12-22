# MirOS PC 2.4.0 — LockScreen Evolution

MirOS is a browser-based desktop workspace built with vanilla HTML, CSS and JavaScript. Version 2.4.0 focuses on a redesigned startup and sign-in experience, local profile pictures, custom keyboard shortcuts, animated notifications, a light-first interface and a clearly labelled phone preview.

## 2.4.0 highlights

- Light theme is the default; Dark and Auto remain available.
- Animated startup screen with a shorter, non-blocking boot sequence.
- Interface-wide motion and configurable animation speed, with reduced-motion support.
- Redesigned lock and sign-in experience.
- Simulated fingerprint animation only: no biometric hardware, WebAuthn, PIN, password or pattern.
- Custom local profile pictures, resized before saving in this browser.
- Local-only profiles and local backup/import; no Google account or Google Drive authentication/synchronization.
- Keyboard shortcut settings with built-in shortcuts and user-defined combinations.
- Notification Center cards, animated banners, dismissal and history.
- Phone-sized screens show a dismissible “Phone Preview” label explaining that MirOS Mobile will launch soon.
- Responsive phone layout and an optional touch-following virtual cursor.
- Existing MirOS applications, desktop, taskbar, virtual desktops, file manager, settings, local storage and offline shell are retained.

## Keyboard shortcuts

Built-in combinations include Win+E (File Manager), Win+D (Show desktop), Win+L (MirOS lock), Win+S (Search), Win+I (Settings), Win+N (Notification Center), Win+A (Control Center), Ctrl+Alt+M (MirOS Store), Ctrl+K (Notes), Ctrl+F (Search) and Alt+Tab (switch MirOS windows).

Users can add and remove custom combinations in Settings → Keyboard Shortcuts. Windows and browser-reserved key combinations may take priority and may not be delivered to a web app.

## Fingerprint interaction

The fingerprint graphic is a simulated visual unlock gesture only. Pressing it plays an animation and opens the local MirOS browser session. It is not biometric authentication and does not verify identity or protect Windows itself. No PIN fallback is included.

## Phone preview

On phone-sized screens, MirOS PC shows a “Phone Preview” label and the message “MirOS Mobile will launch soon.” This is a responsive preview of MirOS PC, not the separate MirOS Mobile product. The optional virtual cursor follows touch input as a visual pointer; normal touch interaction remains available.

## Privacy and storage

MirOS stores settings, local profile details, profile pictures, virtual files and app data in browser storage. Export local backups before clearing browser data or changing browser profiles. External website apps use their own privacy policies. Google sign-in and Google Drive synchronization are not part of MirOS.

## Browser limitations

MirOS runs inside a browser and does not replace Windows, control hardware settings unavailable to the browser, or provide native device authentication. Browser permissions govern local files, camera, microphone, location and notifications. Some system-reserved shortcuts may be intercepted by Windows or the browser. Service workers require HTTPS or localhost.

## Offline behavior

The service worker caches the MirOS shell. Local app functionality may continue offline; external websites and live online services still require internet. Offline support depends on each app and what has been cached.
