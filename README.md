# Rustessenger – Rust + Tauri wrapper specifikáció messenger.com-hoz

Ez a dokumentum egy **megvalósítási tervet** ad egy Linux-first Messenger wrapperhez, amely:

- `messenger.com` felületet ágyaz be Tauri WebView-ben,
- KDE/Plasma tray integrációt ad,
- memóriabiztonságos Rust backenddel működik,
- támogatja az auto logint,
- többfiókos session isolationt biztosít,
- notification bridge-et ad a weboldal és a desktop között,
- Wayland + Plasma 6 + CachyOS környezetre optimalizált.

---

## 1) Célarchitektúra

**Stack:**
- **Rust** (Tauri backend, session manager, biztonsági rétegek)
- **Tauri v2** (ablakkezelés, tray, permissions)
- **WebView** (`https://www.messenger.com`)
- **Tokio** (háttér-feladatok, async eseménykezelés)
- **Serde / serde_json** (konfiguráció és IPC payload)
- **notify-rust** (freedesktop notification fallback)

**Fő komponensek:**
1. **UI Shell (Tauri Window):** Messenger webapp hostolása.
2. **Tray Controller:** KDE tray ikon, menü, unread count badge-state.
3. **Session Manager:** profil-alapú cookie/storage izoláció.
4. **Auth Helper:** opcionális auto-login workflow (secure credential retrieval).
5. **Notification Bridge:** web notification event -> native desktop notification.
6. **Platform Adapter (Linux/Wayland):** Wayland-safe visibility/focus/open behavior.

---

## 2) Projektstruktúra javaslat

```text
rustessenger/
├── src-tauri/
│   ├── src/
│   │   ├── main.rs
│   │   ├── tray.rs
│   │   ├── session.rs
│   │   ├── notifications.rs
│   │   ├── auth.rs
│   │   └── config.rs
│   ├── capabilities/
│   │   └── default.json
│   ├── icons/
│   ├── tauri.conf.json
│   └── Cargo.toml
├── src/
│   ├── app.ts
│   └── messenger-bridge.ts
├── public/
└── README.md
```

> Ha minimál frontend kell, a `src/` rész lehet csak preload/bridge réteg, a fő UI-t a messenger.com adja.

---

## 3) Memóriabiztonság és hardening

A memóriabiztonság alapból Rust oldalon adott, de a wrappert külön is keményíteni kell:

1. **Unsafe tiltás:**
   - `#![forbid(unsafe_code)]` a Rust crate rootban.
2. **Szűk Tauri permissions/capabilities:**
   - csak a szükséges API-k legyenek engedélyezve (window, tray, notification, fs minimálisan).
3. **Domain allowlist:**
   - kizárólag `https://www.messenger.com` és szükséges statikus domainek.
4. **Navigation guard:**
   - minden új navigáció validálása backend oldalon.
5. **CSP + remote content policy:**
   - inline script tiltás ahol lehet, iframe policy restriktív.
6. **Secret kezelés:**
   - token/jelszó **nem** plain configban; Linux keyring/secret service használata.
7. **Pánik-kezelés és log redaction:**
   - érzékeny adatok maszkolása logban.

---

## 4) Auto login (biztonságos)

Javasolt workflow:

1. Felhasználó első login kézzel (webview).
2. Session cookie-k/profil adatok profile mappában tárolódnak (izoláltan).
3. Opcionális "Remember account" kapcsoló:
   - csak account alias + profile azonosító mentése.
   - hitelesítő adat titkos tárolóba (Secret Service/libsecret).
4. App induláskor:
   - profil betöltés,
   - érvényes session esetén automatikus belépés,
   - lejárt sessionnél kontrollált relogin.

**Fontos:** jelszó automatikus kitöltés helyett preferált a session-cookie persistálás, mert kisebb attack surface.

---

## 5) Session isolation (multi-account)

Minden account külön perzisztens profilt kap:

- `~/.local/share/rustessenger/profiles/<profile-id>/`.
- Külön cookie store, local storage, indexeddb.
- A tray menüben profilváltó (Aktív profil: Személyes / Munka).
- Profil törlésekor secure wipe best-effort:
  - storage fájlok törlése,
  - titkos tárolóban account entry törlése.

Izolációs szabályok:
- Profilok között nincs shared storage.
- IPC eventek profile-id scope-ban mennek.
- Notification payload tartalmaz profil-azonosítót.

---

## 6) KDE/Plasma tray integration

Tray menü minimum:

- **Messenger megnyitása/elrejtése**
- **Unread számláló reset / refresh**
- **Profil váltás**
- **Indítás rendszerrel**
- **Kilépés**

KDE specifikus ajánlások:
- StatusNotifierItem kompatibilitás.
- Monokróm tray ikon + dark/light változat.
- Bal klikk: show/hide ablak.
- Középső klikk opcionálisan "mark read sync" trigger.

Wayland alatt:
- Kerüld a kényszerfókuszt (`request_user_attention` preferált).
- Minimize-to-tray viselkedés explicit user beállítással.

---

## 7) Notification bridge

### Cél
A messenger webes értesítéseit natív Linux desktop notificationná alakítani.

### Mechanika
1. Web oldali bridge script figyeli Notification API-t / DOM változásokat.
2. Eventet küld Tauri event buson keresztül Rustnak.
3. Rust oldali normalizálás:
   - title/body/avatar/icon
   - profile-id
   - deep-link thread URL
4. `notify-rust` vagy Tauri notification plugin dispatch.
5. Klikkre app előhozás + megfelelő beszélgetésre navigálás.

### Deduplikáció
- hash(`profile-id + thread-id + timestamp_bucket`) alapján.
- flood protection: pl. 2 sec debounce azonos thread esetén.

---

## 8) Wayland + Plasma 6 + CachyOS kompatibilitás

Tesztmátrix javaslat:

- KDE Plasma: 6.x
- Session: Wayland
- Distros: CachyOS (rolling), Arch (baseline)
- Compositor: KWin

Stabilitási checklist:
- Tray ikon megjelenik login után és reboot után.
- Window restore működik task switcherrel.
- Notification click callback konzisztens.
- Fractional scaling mellett icon/UI éles.
- Global shortcutok nem ütköznek KDE bindekkel.

Packaging:
- AppImage + pacman csomag opció.
- `.desktop` és autostart entry Wayland-kompatibilis.

---

## 9) Minimál Tauri konfigurációs minták

`tauri.conf.json` irányelvek:
- CSP és allowlist restriktív.
- `withGlobalTauri=false` ha nem szükséges globális API.
- Single-instance lock.
- Deep link protocol (opcionális `rustessenger://thread/...`).

Rust oldali pluginok:
- `tauri-plugin-notification`
- `tauri-plugin-store` (nem érzékeny app state)
- `tauri-plugin-single-instance`
- secret service integráció saját wrapperrel

---

## 10) Fejlesztési roadmap

1. **MVP**
   - Messenger betöltés Tauri ablakban
   - Tray show/hide + quit
2. **Session isolation**
   - Profilkezelés + profilváltás
3. **Notification bridge v1**
   - Bejövő üzenet natív notification
4. **Auto-login hardening**
   - Secret service + recovery flow
5. **Wayland finomhangolás**
   - fókusz / restore / startup edge case-ek
6. **Release engineering**
   - AppImage, PKGBUILD, CI signing

---

## 11) Biztonsági és adatvédelmi megjegyzések

- A wrapper nem kerülheti meg a Messenger/Meta auth folyamatát.
- 2FA eseteket explicit kezelni kell (fallback web flow).
- Felhasználói adat export/törlés funkció ajánlott.
- Privacy policy: lokálisan tárolt adatok listázása.

---

## 12) Rövid implementációs kezdőpont (parancsok)

```bash
# 1) Tauri app scaffolding
cargo install create-tauri-app
create-tauri-app rustessenger

# 2) futtatás
cd rustessenger
cargo tauri dev

# 3) linux notify + keyring függőségek
cargo add notify-rust serde serde_json tokio --features full
```

Ez a terv egy production-közeli irányt ad a kért feature-ökhöz úgy, hogy a mag komponensek Rustban maradjanak, és a rendszer natívan illeszkedjen KDE/Wayland környezethez.
