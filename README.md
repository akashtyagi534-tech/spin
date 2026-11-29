Create a complete, production-ready Flutter + Node.js/Python full-stack Reward, Daily Bonus & Spin Wheel App with a Master Admin Panel. Build all features cleanly in a single unified repository (`flutter_app/` + backend + Admin Dashboard):

### 1. User Account & Wallet System (Mobile Number + Password, No OTP):
- **Sign Up / Login:** Users register/login using **Full Name**, **10-Digit Indian Mobile Number (`+91`)**, and **Password** so their wallet balance, spin history, referrals, and daily rewards stay synced in the cloud across devices.
- **Add Funds / VIP Pass Deposit (Razorpay / UPI QR Integration):**
  - Users can add balance (starting from ₹10, ₹50, ₹100, ₹500) via Razorpay / UPI with Admin approval or instant webhook verification.
  - Display clear terms inside the app: *"Loyalty Reward & Promotional Points Wallet"*.

### 2. Daily Growth / Interest Engine (Auto-Credited Daily):
- **Weekly 50% Growth Plan (e.g., ₹10 becomes ₹15 after 7 days):**
  - Whenever a user holds active wallet balance (or referral bonus balance that they haven't withdrawn yet), automatically calculate and credit **daily incremental bonus/interest** every 24 hours (~7.14% per day so ₹10 grows to ₹15 in 7 days).
  - Keep crediting daily growth continuously as long as the user keeps their balance in the wallet without withdrawing.
  - Show a live **"Today's Earnings / Daily Growth Meter"** and countdown timer to the next daily credit on the Home screen.

### 3. Daily Spin Wheel Game (1 Free Spin/Day + Weighted Odds):
- **Spin Wheel UI:** Interactive, colorful 8-slice Spin Wheel displaying prizes: **₹3, ₹5, ₹10, ₹25, ₹50, ₹100, Smartphone (Mobile), and Better Luck Next Time**.
- **Strict Server-Side Probability Control:**
  - Allow strictly **1 Free Spin per user every 24 hours** (server-validated timestamp so clearing app data cannot bypass it).
  - Configure backend probability weights so **only ₹3, ₹5, or ₹10** ever win on standard spins, while **₹100 and Mobile** appear visually on the wheel as jackpot slices (with adjustable win probability % controllable from the Admin Panel).
  - Automatically add won spin amounts (₹3/₹5/₹10) directly into the user's main wallet so they also earn daily interest if not withdrawn.

### 4. Viral Referral System (₹25 Per Share/Invite):
- Generate a unique **Referral Code & WhatsApp Share Link** for every user.
- When a referred friend registers and activates their account, credit **₹25 Referral Bonus** to the referrer's wallet.
- If the user does not withdraw this ₹25 bonus, it automatically joins their active wallet balance and earns the same **daily interest** every day.

### 5. Weekly Withdrawal Rules (Minimum ₹100, Once Per Week):
- **Withdrawal Screen:** Users enter their **UPI ID** or **Bank Details** and withdrawal amount.
- **Strict Withdrawal Guardrails:**
  - Enforce **Minimum Withdrawal = ₹100** (disable submit button below ₹100 with clear helper text).
  - Enforce **Maximum 1 Withdrawal Request per 7 Days (Once a Week)** per mobile number, showing the exact next eligible withdrawal date/countdown.
  - Deduct requested amount immediately into `Pending Payout` status until Admin approves/pays.

### 6. Master Admin Panel (Full Control & CSV Export):
- **Users & Wallet Management:** View all registered users (**Name, Mobile Number, Password, Current Balance, Total Deposited, Daily Interest Earned, Referral Count, Joined Date**) + **Download CSV / Excel** button.
- **Deposit & Withdrawal Approval Queue:** Approve or reject user UPI deposit proofs and weekly ₹100+ withdrawal requests with 1 click, updating user wallet status in real time.
- **Live Config Controls:** Toggle/edit **Daily Interest %**, **Referral Bonus (₹25)**, **Minimum Withdrawal (₹100)**, **Spin Wheel Slice Weights**, and **AdMob Banner/Rewarded Ad IDs** directly from the Admin Panel.

### 7. Android Build Readiness:
- Ensure `flutter_app/pubspec.yaml`, `AndroidManifest.xml` (`INTERNET`, `usesCleartextTraffic="true"`), and GitHub Actions APK workflow build cleanly with zero errors.
