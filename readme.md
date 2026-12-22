# MirOS PC 2.4.1 — Visual Experience Update

MirOS is a browser-based desktop workspace built with vanilla HTML, CSS and JavaScript. Version 2.4.1 focuses on a 30-second dark startup sequence, a clearer Light/Dark theme system, a preview-first wallpaper selector, rounded animated notifications and consistent interface motion.

## 2.4.1 highlights

- Light is the default desktop theme; Dark is fully supported with dedicated surface, text, form and placeholder contrast.
- The boot screen always uses a dark appearance, independent of the selected desktop theme.
- Startup lasts 30 seconds. The startup sequence remains visible even if desktop interface animations are disabled.
- Light theme wallpaper choices use `lwallpaper.png` and `lwallpaper2.png`; Dark theme choices use `wallpaper.png` and `wallpaper2.png`. Theme changes remember separate wallpaper selections.
- The repository currently does not contain the two Light wallpaper image files. MirOS references those exact filenames and displays a built-in Light fallback until the image assets are added.
- Wallpaper Studio now provides a large desktop preview, theme-specific galleries, staged selection, and explicit Apply/Cancel actions. Choosing a tile does not immediately change the desktop.
- Custom image and URL wallpapers can be previewed before applying.
- Notifications use rounded rectangular cards with smooth entrance, dismissal and exit animations.
- Interface motion covers windows, panels, menus, controls, desktop shortcuts, wallpaper previews, notifications and lock-screen transitions.
- Reduced-motion and animation accessibility preferences remain respected by the desktop interface.
- The redesigned two-stage lock screen remains available with **Win + L**. Its fingerprint control is a simulated visual unlock only, not real biometric authentication; no PIN fallback is included.
- Local custom profile pictures, keyboard shortcuts, phone preview, existing apps, desktop, taskbar, virtual desktops, file manager, settings, local storage and offline shell are retained.

## Keyboard shortcuts

Built-in combinations include Win+E (File Manager), Win+D (Show desktop), Win+L (MirOS lock), Win+S (Search), Win+I (Settings), Win+N (Notification Center), Win+A (Control Center), Ctrl+Alt+M (MirOS Store), Ctrl+K (Notes), Ctrl+F (Search) and Alt+Tab (switch MirOS windows).

Users can add and remove custom combinations in Settings → Keyboard Shortcuts. Windows and browser-reserved key combinations may take priority and may not be delivered to a web app.

## Wallpaper behavior

Wallpaper selection is staged in Wallpaper Studio. Select a tile or preview a custom image, then choose **Apply wallpaper** to save it. **Cancel** discards the pending selection. Light and Dark themes keep separate wallpaper choices. Add the two Light wallpaper image files to the repository using the exact filenames above to use them instead of the built-in fallback.

## Fingerprint interaction

The fingerprint graphic is a simulated visual unlock gesture only. Pressing it plays an animation and opens the local MirOS browser session. It is not biometric authentication and does not verify identity or protect Windows itself. No PIN fallback is included.

## Privacy and storage

MirOS stores settings, local profile details, profile pictures, virtual files and app data in browser storage. Export local backups before clearing browser data or changing browser profiles. External website apps use their own privacy policies. Google sign-in and Google Drive synchronization are not part of MirOS.

## Browser limitations

MirOS runs inside a browser and does not replace Windows, control hardware settings unavailable to the browser, or provide native device authentication. Browser permissions govern local files, camera, microphone, location and notifications. Some system-reserved shortcuts may be intercepted by Windows or the browser. Service workers require HTTPS or localhost.

## Offline behavior

The service worker caches the MirOS shell and attempts to cache the optional wallpaper assets. Local app functionality may continue offline; external websites and live online services still require internet. Offline support depends on each app and what has been cached.
