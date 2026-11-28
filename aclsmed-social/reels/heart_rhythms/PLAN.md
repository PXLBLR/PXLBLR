# Heart rhythms series — 10 narrated reels, Nov 9–18, 2026 (one a day)

Format (all 10): 9:16, ~30 s, IG Reels + YouTube Shorts safe (all content inside y 250–1500, 80 px side margins).
The owner's heart cross-section (CardioLens Cardiac Conduction illustration, `public/heart.png`, background keyed out)
shows what the rhythm does to the heart; a synthetic lead II strip runs underneath on monitor paper.
Every reel: normal beat first (~6 s) → the rhythm → what it means → what to do (AHA 2025) → "Practice it on ACLSMED Sim
· ACLSMED.COM" + disclaimer. Voice-over: the owner's "Mikko (narration) v2" voice (Prayer Voice.app, Mac only).
Every reel goes through the clinical review gate (sources, independent audit, RN sign-off) before it is scheduled.

| # | Date | Rhythm | What lights up on the heart | Action beat (verify against AHA 2025) |
|---|---|---|---|---|
| 01 | Mon Nov 9 | Ventricular fibrillation | Chaotic wavelets across both ventricles; no squeeze | Shockable: CPR + defibrillate ASAP |
| 02 | Tue Nov 10 | Pulseless VT | One fast circuit in a ventricle, bypassing the conduction tree | Shockable: CPR + defibrillate |
| 03 | Wed Nov 11 | Torsades de pointes | Ventricular wavelets twisting around; long QT on the sinus strip first | Magnesium; defibrillate if pulseless |
| 04 | Thu Nov 12 | Asystole | Everything dark, flat line | Not shockable: CPR, epinephrine ASAP, H's & T's |
| 05 | Fri Nov 13 | PEA | Conduction fires normally but the ventricles don't move | Not shockable: CPR, epinephrine, find the cause |
| 06 | Sat Nov 14 | Atrial fibrillation | Atria shimmer chaotically; AV node lets signals through irregularly | Rate/rhythm control; stroke risk |
| 07 | Sun Nov 15 | Atrial flutter | One big loop circling the right atrium; AV node passes every 2nd–4th wave | Sawtooth, 2:1 at ~150 |
| 08 | Mon Nov 16 | SVT (AVNRT) | A tiny loop spinning inside the AV node | Vagal manoeuvres → adenosine; synchronized cardioversion if unstable |
| 09 | Tue Nov 17 | 2nd-degree Mobitz II | Some atrial beats stop below the AV node | Pacing ready; unstable → pacing/epinephrine |
| 10 | Wed Nov 18 | 3rd-degree block | Atria and ventricles fire on their own clocks; nothing crosses | Pacing; atropine may not work |
| 11 | (not scheduled) | Sinus bradycardia | Normal sinus conduction, just slow (~42/min) | Only if perfusion is poor: atropine, then pacing or epinephrine/dopamine drip |

Valves: open question to the owner — show valve opening/closing per beat (and failing to move in VF/PEA), or only the
affected conduction/region?

## 01 V-fib — voice-over script (mockup timing)
| t (s) | Line |
|---|---|
| 0.3 | This is a normal beat. |
| 1.8 | The SA node fires, the signal travels down to the ventricles, and they squeeze together. |
| 6.6 | Now, V-fib. |
| 8.0 | Chaotic electrical activity across the ventricles. They quiver instead of squeezing. |
| 14.0 | No squeeze means no cardiac output. No pulse. |
| 19.5 | V-fib is shockable. Start CPR and defibrillate as soon as possible. |
| 25.6 | Practice it on ACLSMED Sim. ACLSmed dot com. |

Sources to cite (V-fib): AHA 2025 Adult Cardiac Arrest Algorithm (VF/pVT shockable; CPR, shock, CPR 2 min);
AHA/ACCF/HRS ECG standardization (no identifiable P, QRS or T in VF). Strip is synthetic.

Mockup render: `out/heart_vfib_mockup.mp4` (SFX only: the app's QRS beep on sinus beats, V-fib alarm; voice added on the Mac).

## 11 Sinus bradycardia (built 2026-11-27, awaiting RN sign-off; not scheduled)
Heart: the normal sinus conduction animation (`heart: "sinus"`, the same mode as every reel's normal beat) at 42/min;
existing heart.png, no new anatomy. Strip: ECGSim `sinus-brady` (42/min, PR 0.16 s, QRS 0.09 s).
Sources to cite (sinus bradycardia): AHA 2025 Part 9 Adult ALS, "Initial Management of Bradycardia" (treat reversible
causes, COR 1; atropine for bradycardia with hemodynamic compromise, COR 2a; if unresponsive, epinephrine/dopamine
infusion or transcutaneous pacing, COR 2b; normal in athletes and during sleep); AHA 2025 Adult Bradycardia With a Pulse
Algorithm (compromise = hypotension, altered mental status, shock, ischemic chest discomfort, acute heart failure;
causes incl. ischemia, beta blockers, hypoxia; atropine 1 mg IV, repeat every 3-5 min, max 3 mg, not in the narration);
AHA/ACCF/HRS ECG standardization, Part II diagnostic statement list (Circulation 2007;115:1325) for "sinus bradycardia";
2018 ACC/AHA/HRS bradycardia guideline (<50/min research cut-off; the reel uses the classic <60 definition). Full
citations with URLs in `rhythms/R11_sinus_brady/script.json` ("sources"). Strip is synthetic.
