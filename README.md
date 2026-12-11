# Aangan Capital — Loan Against Property (LAP) AI Voice Agent
An automated outbound AI voice qualification agent built on **Retell AI** (`Single Prompt Agent`) for **Aangan Capital**, designed to inform existing customers about a pre-approved **Loan Against Property (LAP)** offer of up to **₹75,00,000 (75 Lakhs)** and conduct a natural preliminary eligibility check in **English** and **Hindi** before handing qualified leads off to a senior loan expert.
---
## Key Capabilities
- **Pre-Verification Privacy & Recording Compliance:** Discloses call recording once in the opening line (with a natural pause), never reveals loan/customer details before confirming `{{customer_name}}`, handles recording objections honestly, and discloses AI identity when asked.
- **Sequential 7-Point Qualification with Out-of-Order Memory:** Captures Property Type, Ownership Status, Original Document Availability, Loan Amount, Occupation & Income Mode, Estimated Market Value, and Tenure (3–15 years) without re-asking already answered details.
- **Strict Business Logic & Handoff Gates:**
  - **Immediate Disqualification:** Agricultural property, Cash income, missing original documents, non-ownership, or refusing the 75L cap / 3–15 yr tenure limit.
  - **Transfer Logic Switch:** Routes active existing loans on the collateral property or requests to reduce current EMI to a loan transfer specialist—while avoiding false transfers on closed past loans, non-property loans, or questions about new-loan EMI.
  - **Negotiable Limits:** Offers the ₹75 Lakh cap when >₹75L is requested and 3–15 yr adjustments before disqualifying.
  - **Mandatory Handoff Gate:** Transfers to a senior loan expert only after all 7 eligibility points are answered and verified.
- **Voice & Imperfect STT Resilience:** Recovers gracefully from noisy/garbled voice transcripts (`(unintelligible audio)`, homophones, missing units), supports natural Indian English and conversational Hindi/Hinglish, and strictly enforces `{{agent_gender}}` grammar.
---
## Retell AI Configuration
| Component | Configuration |
| :--- | :--- |
| **Agent Type** | Single Prompt Agent (`AI speaks first` — Dynamic message) |
| **Model & Voice** | `Tell 1` / `Monika` (`Multilingual` — Indian English & Hindi) |
| **Built-in Tool** | `end_call` (triggered across handoff, disqualification, transfer, callback, and refusal paths) |
| **Dynamic Variables** | `company_name`, `customer_name`, `agent_name`, `agent_gender`, `current_date`, `current_day`, `current_time`, `additional_context_from_rag`, `language_to_speak`, `conversation_history`, `customer_utterance` |
| **Post-Call Extraction** | `eligibility_status`, `property_type`, `ownership_status`, `original_documents_available`, `loan_amount_lakhs`, `occupation_and_income_mode`, `property_market_value`, `tenure_years`, `disqualification_or_exit_reason`, `alternate_phone_number` |
---
## Testing & Iteration Highlights
Real issues discovered during live Retell `Chat` and `Audio` testing and fixed in the prompt:
1. **Exploratory Callers:** Saying *"I am not looking currently, but good it is above 15 lakhs"* prematurely triggered `Not Interested`. Narrowed exit triggers to explicit refusals so curious callers stay engaged.
2. **Alternate Phone Confirmation:** The agent initially read back a dictated 10-digit number (*"सही है ना?"*) and called `end_call` in the same turn. Split into a strict multi-turn wait-for-confirmation flow.
3. **Transfer vs. Closed / New-Loan EMI:** Added handling to distinguish closed past loans, non-property loans, and new-loan EMI questions from active collateral loans requiring Transfer.
4. **Medical/Personal Emergencies:** Capped callback asks at once and added an immediate empathetic exit without pushing for a callback during medical emergencies (*"My father is really unwell"*).
5. **Time-of-Day & Hindi Openings:** Fixed UTC server time mismatches (`"Good morning"` at 6:51 PM IST / `"Good night"` midday) with IST-aware neutral greetings, spaced-dash opening pauses (` - - - `), and strict opening `{{language_to_speak}}` adherence.
6. **WhatsApp / Spam / Competitor Objections:** Added honest self-serve fallbacks (*"check Aangan Capital's official app/website"* instead of blunt refusals), no-OTP/official-channel scam reassurance, varied competitor rebuttals, and whole-utterance acknowledgment even during immediate disqualification.
7. **Ambiguous Document Status & Bilingual Switching:** Added a quick clarifying check for *"abhi paas mein nahi hai"* (locker/home vs. another bank vs. photocopies) and bilingual mirroring for sustained Hindi/Hinglish inputs.
---
## Call Recordings & Call Logs (Google Drive — Anyone with the link can view)
**Main Drive Folder:** `[Paste Google Drive Folder Link]`
| # | Scenario | Language | What It Proves | Recording & Log Link |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Full Success – All 7 Eligible Points & Handoff | English | Happy path, sequential check & handoff gate | `[Paste Link]` |
| 2 | Full Success – All 7 Eligible Points & Handoff | Hindi | Natural Hindi, strict gender grammar & STT recovery | `[Paste Link]` |
| 3 | Agricultural Property + Competitor 2-Day Remark | English | Immediate disqualification & full-turn reply | `[Paste Link]` |
| 4 | Cash Income + Hinglish Comprehension | Hinglish / English | Immediate cash disqualification & Hinglish understanding | `[Paste Link]` |
| 5 | Existing Loan / Reduce EMI | English | Transfer logic switch & immediate `end_call` | `[Paste Link]` |
| 6 | Busy Driving + "Send Details on WhatsApp" | English | Callback handling, no false WhatsApp promise & self-serve exit | `[Paste Link]` |
| 7 | Answers Given Out of Order | English | No repeated questions + handoff gate checks skipped items | `[Paste Link]` |
| 8 | Third-Party Pickup + Alternate Number Read-Back | Hindi / English | Pre-verification privacy & 2-step phone confirmation | `[Paste Link]` |
| 9 | Spam / Scam Skepticism + Interest Rate Question | English | Trust signals (no OTP/payment), opt-out & flow recovery | `[Paste Link]` |
| 10 | Insisting on Human + Competitor Lower Rates | English | AI transparency, varied rebuttal & non-looping exit | `[Paste Link]` |
---
## Repository Files
- `system_prompt.txt` — Final production System Prompt used in Retell AI
- `Aangan_Capital_LAP_Submission.docx` — Full submission document (System Prompt, Testing Notes, Call Logs Table, Configuration)
- `README.md` — Project overview, architecture, iteration notes, and call index
