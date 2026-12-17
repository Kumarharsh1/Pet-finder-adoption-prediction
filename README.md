# Long Waiters — PetFinder.my AI Fur Good

Browser-side LightGBM prototype that identifies pets likely to wait more than 100 days for adoption and routes micro-sponsorship to fund their care.

## Live Demo
- **Netlify Demo:** https://musical-medovik-10906b.netlify.app/
- **Kaggle Notebook:** https://www.kaggle.com/code/kumarharsh11/long-waiters-petfinder-ai-fur-good-notebook

## What it does
1. Enter a pet's profile (type, age, breed, fee, photo count, description length, etc.).
2. The trained LightGBM model runs locally in your browser (zero server inference cost) and outputs an **Urgency Score (0–100%)** — the estimated chance the pet waits >100 days.
3. Donors can test micro-sponsorships (RM10/RM30/RM100) and add local business sponsors (RM10–RM300).
4. Rescuers record spending in a transparent ledger.
5. The **Shelter list** sorts pets by expected wait time so donations go where they are needed most.

## Model & Validation
- **Dataset:** PetFinder.my Adoption Prediction (`train.csv`, 14,993 pets).
- **Target:** binary `long_waiter = (AdoptionSpeed == 4)` (~28% positive).
- **Features:** Type, Age, Breed1, Gender, MaturitySize, FurLength, Vaccinated, Dewormed, Sterilized, Health, Quantity, Fee, PhotoAmt, DescriptionLength.
- **Validation:** 5-fold `StratifiedGroupKFold` grouped by `RescuerID` (prevents rescuer leakage).
- **Result:** **AUC 0.751** vs **0.6566** for logistic regression baseline.
  - Dogs: 0.7542 | Cats: 0.7450
  - Calibration matches actual rates closely (predicted 58.0% vs actual 58.1% in highest quintile).

## Fundraising & Cost Math (from notebook simulation)
- 1,000 micro-donors × RM2 = **RM2,000** pool
- 80% routed to pets with Urgency Score ≥ 70 → ~**1,066 care days funded**
- Estimated adoption lift: **~+15%**
- Hosting: ~**$5/month**; Inference: **$0** (runs in browser)
- Cost as % of funds raised: **~0.28%**

## Abuse Safeguards (demo)
- Max **RM300 per pet per day** per browser
- **10-second cooldown** between gifts
- Never allows donations above the goal
- Notebook simulation flags >10 tx/user/day and >RM25 single gifts

## Files
- `index.html` — complete client-side app with embedded LightGBM trees
- `petfinder_analysis.ipynb` — Kaggle notebook (training, validation, calibration, export)
- `README.md` — this file

## Limitations
- **Test mode only:** no real payments or card details.
- Records stay in browser localStorage (no server backend).
- Binary long-waiter simplification (not official 5-class QWK metric).
- Only 14 tabular features; image/text metadata could improve further.
