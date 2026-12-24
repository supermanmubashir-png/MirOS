# MirOS PC 2.4.5 Ultra

MirOS is a browser-based desktop workspace built with vanilla HTML, CSS and JavaScript. Version 2.4.3 Ultra delivers a redesigned lock screen, visual wallpaper previews, consistent Light/Dark themes, system-wide motion, compact notification banners and a rebuilt Quick Access control center.

## 2.4.3 Ultra highlights

- The lock screen now has a new editorial clock layout, dynamic greeting, wallpaper treatment, and a separate glass sign-in composition. Fingerprint remains a simulated visual unlock only.
- Wallpaper Studio retains its desktop preview mockup, staged selection and Apply/Cancel flow so the desktop can be previewed before applying.
- Light and Dark theme surfaces, controls, panels and text use theme variables for improved contrast.
- Quick Access is rebuilt as a responsive control center with internet status, six working MirOS preference toggles, display-brightness preview and MirOS sound-volume controls.
- Notification banners are compact rounded rectangles positioned above the Quick Access/taskbar area, with title, optional detail, dismiss control and smooth entrance/exit motion.
- Notification Center remains a separate history panel with clear-all support.
- Interface motion respects the system animation and reduced-motion preferences.
- The 30-second dark startup sequence remains in place.

## 2.4.3 Ultra retained features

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
- The redesigned lock screen remains available with **Win + L**. It supports None, simulated Fingerprint, PIN, Password, Pattern and Swipe. The fingerprint animation is not biometric authentication. Local credentials protect only the MirOS browser session.
- Local custom profile pictures, keyboard shortcuts, phone preview, existing apps, desktop, taskbar, virtual desktops, file manager, settings, local storage and offline shell are retained.

## Keyboard shortcuts

Built-in combinations include Win+E (File Manager), Win+D (Show desktop), Win+L (MirOS lock), Win+S (Search), Win+I (Settings), Win+N (Notification Center), Win+A (Control Center), Ctrl+Alt+M (MirOS Store), Ctrl+K (Notes), Ctrl+F (Search) and Alt+Tab (switch MirOS windows).

Users can add and remove custom combinations in Settings → Keyboard Shortcuts. Windows and browser-reserved key combinations may take priority and may not be delivered to a web app.

## Wallpaper behavior

Wallpaper selection is staged in Wallpaper Studio. Select a tile or preview a custom image, then choose **Apply wallpaper** to save it. **Cancel** discards the pending selection. Light and Dark themes keep separate wallpaper choices. Add the two Light wallpaper image files to the repository using the exact filenames above to use them instead of the built-in fallback.

## Fingerprint interaction

Fingerprint is one of six MirOS sign-in options and is a simulated visual unlock only. PIN, password and pattern credentials are locally hashed. These methods do not verify identity with Windows or secure the underlying Windows account.

## Privacy and storage

MirOS stores settings, local profile details, profile pictures, virtual files and app data in browser storage. Export local backups before clearing browser data or changing browser profiles. External website apps use their own privacy policies. Google sign-in and Google Drive synchronization are not part of MirOS.

## Browser limitations

MirOS runs inside a browser and does not replace Windows, control hardware settings unavailable to the browser, or provide native device authentication. Browser permissions govern local files, camera, microphone, location and notifications. Some system-reserved shortcuts may be intercepted by Windows or the browser. Service workers require HTTPS or localhost.

## Offline behavior

The service worker caches the MirOS shell and attempts to cache the optional wallpaper assets. Local app functionality may continue offline; external websites and live online services still require internet. Offline support depends on each app and what has been cached.


## 2.4.3 Ultra additions

- The existing 30-second startup screen and its presentation are unchanged.
- First-Time Setup now contains 44 guided stages, including expanded date, Start menu, notification, sound, privacy, permission, offline and MirStudio preferences.
- The MS-1879PC hardware profile is fixed and read-only. There is no Custom Specs editor or hardware specification editor in Settings.
- Device Info presents the built-in MirStudio device profile and separately checks browser-exposed audio and peripheral capabilities. Browser privacy restrictions may hide physical device names.
- Sign-in supports None, simulated Fingerprint, PIN, Password, Pattern and Swipe. PIN/password/pattern credentials are locally hashed. These options protect only the MirOS browser session, not Windows.
- Wallpaper preview is available from Settings → Personalization with preview-before-apply behavior.
- The missing Notes renderer is restored with local note creation, editing, autosave and deletion.
- MirCodeStudio branding is replaced by MirStudio while retaining the legacy internal app ID so existing pins and app data remain compatible.
- The lock-screen clock is smaller and centered.


## 2.4.4 Ultra — First-Time Setup & Lock Screen

- First-Time Setup has a complete high-contrast dark redesign with brighter text, clearer labels, readable controls, improved spacing, responsive layouts and animated stage transitions.
- The guided setup contains 45 stages, including a dedicated fixed MS-1879PC hardware profile review before the final setup summary.
- Hardware specifications are fixed, read-only system information. There is no Custom Specs editor and no hardware specification editing in MirOS Settings.
- The fixed profile is MirStudio MS-1879PC: MS-1600 Pro CPU (16 cores / 32 threads, 4.30 GHz base, up to 5.70 GHz boost); 128 GB DDR5 6400 MHz; MS-Ultra 2900 GPU with 32 GB GDDR7; two 8 TB and one 4 TB Gen 5.0 NVMe M.2 SSDs; 4K UHD OLED 240 Hz display; MirOS 2.4.4 Ultra 64-bit; Ethernet, Wi-Fi and Bluetooth.
- Audio input/output, keyboard, mouse and touchscreen details are checked only where supported by browser/device APIs. Browser privacy controls may prevent exact device model detection.
- Lock-screen clock is smaller and horizontally centered near the top-middle of the display.
- A Samsung-inspired compact Now Bar appears below the clock. It shows actual MirOS notification count/status, expands to show detail and does not invent media or background activities that MirOS cannot observe.
- Fingerprint sign-in uses a dedicated animated SVG fingerprint symbol. It is simulated visual interaction only and never accesses real biometric hardware.
- Existing startup screen markup and presentation are unchanged.


## 2.4.5 Ultra — Boot Modes & Futuristic Identity

- Startup & Animations now includes three saved boot modes: **Fresh Boot** (30 seconds, default), **Fast Boot** (15 seconds) and **Quick Boot** (5 seconds). The selected mode persists in local settings and changes the actual startup duration.
- The lock screen and sign-in experience have been redesigned with a Samsung × sci-fi visual direction: holographic lighting, animated orbital details, glass surfaces, a centered clock, the existing Samsung-style Now Bar and responsive layouts.
- Sign-in retains all six local methods: None, simulated Fingerprint, PIN, Password, Pattern and Swipe. The settings dialog again exposes all six choices.
- Fingerprint has a dedicated animated touch sensor with contact, simulated verification and success states. It remains a visual simulation only; no biometric hardware, browser biometric API, Windows authentication or PIN fallback is used.
- Existing profile pictures, local credentials, lock-screen behavior, desktop features, apps, settings, fixed MS-1879PC profile and offline shell are retained.
