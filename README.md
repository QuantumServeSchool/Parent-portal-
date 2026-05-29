# QuantumServe Parent Portal
### East Africa School Parent Access — Uganda · Kenya · Tanzania · Rwanda

---

## What This Is

The parent-facing mobile portal. Parents view their child's fees, exam results, attendance, school notices, and payment instructions. Works on any phone browser — no app install needed.

**This repo is separate from the School Portal.** They share the same Supabase backend but are deployed independently.

---

## Repos

| App | Repo | Audience |
|-----|------|----------|
| **School Portal** | `github.com/yourorg/quantumserve-school` | Staff only |
| **Parent Portal** | `github.com/yourorg/quantumserve-parent` | Parents only |

---

## No Licence Required for Parents

Parents do **not** need a licence key. Parents do **not** go through any onboarding wizard.

**Access works like this:**

1. School purchases a QuantumServe licence and goes live on the School Portal
2. School administrator admits a student into the system — enters the parent's phone number
3. That parent opens the Parent Portal, selects their school, enters their phone number
4. OTP is sent to their phone via SMS (Africa's Talking)
5. They verify the OTP — portal opens showing their child's data

**The school licence gates parent access indirectly:**
- If `schools.is_active = true` → parent can find and access the school
- If `schools.is_active = false` (licence expired/revoked) → school disappears from search, parent cannot log in
- Parents never interact with the licence system at all

---

## What Parents See

| Tab | What's Shown |
|-----|-------------|
| Home | Child profile, fee balance, quick pay, latest notice |
| Fees | Per-term fee accounts, payment history with receipts, mobile money instructions |
| Results | Released exam results by session, UNEB/KNEC grade breakdown |
| Notices | School announcements filtered to parents audience |
| Attendance | Daily register, weekly view, monthly summary, absence alerts |

**Parents only ever see their own children.** RLS at the database level enforces this — a parent's phone number is matched against `students.guardian1_phone` or `students.guardian2_phone` within a specific `school_id`. No cross-school, no cross-family data is ever returned.

---

## Siblings (Multiple Children)

One parent, multiple children at the same school — fully supported.

- All children linked to the same phone number are loaded together
- A **Switch Child** button appears in the header when siblings are detected
- Each child has their own fee account, results, and attendance
- Parent switches between children with one tap — no re-authentication

---

## Session Persistence

Parents search for their school **once only**. After that:

| Event | What Happens |
|-------|-------------|
| First open | Search for school → enter phone → OTP → into app |
| Every open after | Goes straight to app — no search, no phone, no OTP |
| Sign Out | Clears session only — school and phone binding stays. Next open: phone login with school pre-filled |
| Change School | Nuclear option — clears everything. Only needed if child moves schools |

School, phone number, and child list are stored permanently in `localStorage` with no expiry. OTP is only required on first login and after explicit Sign Out.

---

## Mobile Money Payment Instructions

The portal shows payment instructions appropriate to the school's country:

| Country | Methods Shown |
|---------|-------------|
| Uganda | MTN MoMo (`*165#`) + Airtel Money (`*185#`) |
| Kenya | M-Pesa (`*334#` or app) |
| Tanzania | Bank transfer |
| Rwanda | Bank transfer |

Payment codes (paybill numbers, merchant codes) are pulled from the school's record in Supabase — configured by the school administrator.

**The portal shows instructions only — it does not process payments directly.** Parents dial their mobile money app, make the payment, and the bursar records it in the School Portal. The parent portal then reflects the updated balance.

---

## Supabase Setup

This portal shares the same Supabase project as the School Portal. **No additional migration needed** — just point to the same project.

Update the two constants at the top of `index.html`:

```javascript
const SUPABASE_URL  = 'https://YOUR_PROJECT_ID.supabase.co';
const SUPABASE_ANON = 'your-anon-key-here';
```

The anon key is safe to expose in the frontend — RLS policies at the database level enforce that parents only see their own children's data.

---

## OTP / SMS (Production)

In the current build, OTP is simulated (enter `123456` to pass). For production:

1. Create an Africa's Talking account at `africastalking.com`
2. Get your API key and sender ID
3. Update the school record in Supabase:
   ```sql
   UPDATE schools SET
     sms_provider  = 'africas_talking',
     sms_api_key   = 'your-api-key',
     sms_sender_id = 'SCHOOL'
   WHERE slug = 'your-school-slug';
   ```
4. Deploy a Supabase Edge Function that:
   - Receives `(school_id, student_id, phone)`
   - Generates a 6-digit OTP
   - Hashes it with `bcrypt` and stores in `parent_portal_sessions`
   - Sends the plaintext OTP via Africa's Talking SMS API
   - Returns success/failure
5. Replace the demo OTP block in `sendOTP()` with a call to that Edge Function

Africa's Talking supports Uganda (MTN/Airtel networks), Kenya (Safaricom/Airtel), Tanzania, and Rwanda.

---

## Deploy

### Option A — Static hosting (recommended)

Upload `index.html` to any static host. Works immediately.

- **Netlify**: drag and drop the file
- **GitHub Pages**: push to repo, enable Pages in Settings
- **Vercel**: connect repo, auto-deploys on push

### Option B — GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "Initial deploy"
git branch -M main
git remote add origin https://github.com/yourorg/quantumserve-parent.git
git push -u origin main
```

Enable GitHub Pages in repo Settings → Pages → Source: main branch.

Your parent portal URL becomes: `https://yourorg.github.io/quantumserve-parent/`

Share this URL with parents via:
- SMS blast to all guardian phones
- Printed on fee statements
- Posted on school notice board
- Added to school admission letters

---

## Offline Support

The portal works on poor connections:

- Last loaded fees, results, notices, and attendance are cached
- Offline banner appears when connection drops
- Cached data is shown with a warning
- Data refreshes silently when connection returns

Cache is stored in `localStorage` — no service worker required.

---

## Security Model

| Concern | How It's Handled |
|---------|-----------------|
| Cross-school access | `school_id` on every query, RLS enforced at DB layer |
| Cross-family access | Phone verified against `guardian1_phone` / `guardian2_phone` in `students` table |
| OTP brute force | Max 5 attempts, lockout field in `parent_portal_sessions` |
| Session hijacking | Session token hashed, scoped to `(school_id, student_id, phone)` |
| Licence bypass | Parent access derives from `schools.is_active` — no way to bypass |
| Sensitive staff data | Parents never query `staff_members`, `payroll_runs`, `payslips`, or `audit_logs` |

---

## File Structure

```
quantumserve-parent/
├── index.html          ← entire app (single file)
└── README.md
```

Single-file architecture. No build step. No npm. No framework. Works on any phone browser including low-end Android (Tecno, Infinix, itel).

---

## Architecture

```
Parent opens portal on phone browser
        │
        ▼
Selects school (one-time, then cached)
        │
        ▼
Enters phone number registered at school
        │
        ▼
OTP sent via Africa's Talking SMS
        │
        ▼
Supabase: verifies phone against students.guardian_phone
          within school_id — RLS blocks all other data
        │
        ▼
Parent sees: fees · results · notices · attendance
             for their children only
             nothing else in the database is accessible
```
