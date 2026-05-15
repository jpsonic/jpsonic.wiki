# Jpsonic’s New RememberMe: Why Session Persistence is the Silent King of UX

### 1. It’s Not Just a Checkbox. It’s a Policy.
Do you think of the "Remember Me" checkbox as just a minor convenience to skip a login screen? 
For an administrator, it’s much more than that—it is the **Security Policy** that defines the tradeoff between usability and risk. It determines *who* can stay authenticated, on *which* device, and for *how long*. Jpsonic has redesigned this logic from the ground up, evolving it into a tool that allows administrators to maintain full **Sovereignty** over their server.

### 2. The "Idle Time" Trap: Media Servers are Different.
Why is "Remember Me" a make-or-break feature for a media server? 
The answer is simple: while most web apps assume active interaction, media servers are **"Idle" by default**. 

Picture this: you finish listening to an album, and when you go to pick the next one, you’re kicked back to the login screen because your session expired. This is the "Worst Case Scenario" for UX. For a media server, session persistence isn't just a luxury; it’s a **Critical Non-Functional Requirement** to keep the user immersed in the music.

### 3. Admin Guide: Dialing in your "Sweet Spot"

The Jpsonic configuration screen is designed to let you stack your defenses from top to bottom. 

<img width="845" height="448" alt="image" src="https://github.com/user-attachments/assets/89c7c2e5-8950-451d-8a50-564a0d45b15c" />

#### ■ Feature Quick Reference


| Feature | Description | Admin Benefit |
| :--- | :--- | :--- |
| **Enable** | Shows "Remember Me" on login screen | Reduces manual login friction to zero. |
| **Rotation Type** | Policy for updating the Server Key | Determines the "Freshness" of security. |
| **Rotation Period** | Auto-update at 0:00 AM (Daily/Weekly/Monthly) | **Midnight Pulse**: Silent auto-defense while you sleep. |
| **Validity Period** | Max duration of the auto-login token | Sets the "Lifespan" of the access pass. |
| **Sliding Expiration** | Resets the validity period on each use | **Ultimate UX**: Active users never get logged out. |
| **Rotate Now** | Immediate key update & cookie invalidation | **Sovereign Kill**: Instant reset if security is compromised. |

#### ■ Deep Dive into Features

1. **Remember Me Enable**
   - The foundation. If this is off, all advanced logic remains dormant. If you want to skip the login hassle without sacrificing security, start here.

2. **Server Key Rotation Type**
   - Choose your strategy for managing the "Master Key" of authentication.
     - **RESTART**: **The Airsonic Default**. A "One-Time-Only" style where the key is discarded every time the server starts.
     - **FIXED**: Equivalent to **Airsonic's property/env specification**. The key remains static.
     - ★**PERIOD**: **The Jpsonic Evolution**. The modern solution that prevents "Logout on Restart" while automatically refreshing security in the background.

3. **Rotation Period** (Available in "PERIOD" mode)
   - Defines how often the key is refreshed. The system performs a "Midnight Pulse" check at 0:00 AM daily, so the admin never has to rotate keys manually.

4. **Token Validity Period**
   - The expiration date of the "Pass" issued to the user's browser. If you use "Sliding Expiration," a 1-month setting is usually plenty.

5. ★**Sliding Expiration**
   - When enabled, the expiration timer resets every time the user accesses the server. This allows for an ideal lifecycle: **Active users stay logged in semi-permanently, while abandoned devices are automatically locked out.**

6. **Rotate Server Key Now**
   - Your emergency button. Instantly generates a new key and invalidates all existing cookies (**Sovereign Kill**), forcing a clean state across all devices.

---

### Case Study: 3 Recommended Profiles

**Case A: The Ultimate UX (Personal Use)**
- **Mode**: `PERIOD (Weekly)` / **Sliding**: `ON`
- **Goal**: Extinguish the "Login" prompt. As long as you use your device regularly, you have instant, direct access to your music.

**Case B: Modern Container Ops (Docker / Auto-update)**
- **Mode**: `PERIOD (Monthly)` / **Sliding**: `ON`
- **Goal**: Optimized for environments where containers frequently restart (e.g., via Watchtower). **"Apply the security patches, but don't stop the user's music."** 

**Case C: Hardened Security (Hardened Server)**
- **Mode**: `RESTART` or `PERIOD (Daily)` / **Validity**: `1 Day`
- **Goal**: Treat keys as ephemeral. Prioritize a "Fortress" defense over convenience, minimizing the window of risk for lost or stolen devices.

---

### 📝 A Technical Note on Implementation

#### Key Management: Jpsonic vs. Legacy Airsonic

Unlike the legacy Airsonic, Jpsonic has deprecated the use of environment variables or property files for defining the server key. We’ve moved to a **fully automated, DB-managed key lifecycle.** Why? Because hardcoding secrets in environment variables is simply not **elegant**. It’s messy, prone to leaks, and doesn't scale with modern key rotation policies. 

Some might argue: *"But what if someone steals my DB? Then they have the key!"* To that, we say: if an attacker has already breached your system to the point where they are dumping your database, your "Remember Me" key is honestly the least of your worries. You've got much bigger fires to put out. 

#### Behavioral Logic During Key Rotation(Incident Response)

Rotating the server authentication key immediately invalidates all cookies stored on all devices. However, this is **not** a function to "force logout" users immediately. While the "Auto-login" session is invalidated, the system **transitions the user to a standard session** at that point. This standard session remains valid until one of the following occurs: the user logs out, the idle timeout is exceeded, or the server is restarted.

Even after clicking the rotation button, you will not be logged out immediately. This allows you to verify the behavior and system status as an administrator without losing access. For absolute session termination across the entire server, a key rotation followed by a server restart is the definitive procedure.

---

### Conclusion: Your Server, Your Rules.
Jpsonic redesigned RememberMe because "good enough" wasn't enough. 
Don't stop the music, but don't lower your guard either. 

**Stay secure, stay caffeinated, and keep the music playing.**
