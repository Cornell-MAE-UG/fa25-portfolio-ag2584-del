---
layout: default
title: MAE 3260
image: /assets/images/suspenders/fig1_model_block.png
permalink: /projects/3260project
---

# Suspenders: PID Active Suspension for a Quarter-Car Model

This semester in MAE 3260 - System Dynamics, the final project was an open-ended study of a dynamic system of our choice. I chose active suspension. A passive suspension has one spring and one damper, so it always trades ride comfort against handling: a soft setup gives a smooth body but lets the wheel bounce and the tire load vary. The question I asked was whether a force actuator between the wheel and body, run by a PID controller, could improve comfort without giving up handling. This was a solo project. I used the quarter-car model and ride relations from MAE 4860 (Automotive Engineering) to build the model, then did all of the analysis and controller design in MATLAB.

## Modeling

One corner of a midsize sedan is modeled as a two-mass quarter-car: the body (sprung mass), the wheel (unsprung mass), a suspension spring and damper, a tire spring and an actuator force between the two masses. The spring, damper and tire values were estimated from the MAE 4860 ride relations (ride rate, wheel-hop frequency, damping ratio) for a 1.2 Hz body frequency. The equations of motion were written as ODEs, a state-space model and transfer functions, and checked against each other.

<img src="{{ '/assets/images/suspenders/fig1_model_block.png' | relative_url }}" alt="Quarter-car model and closed-loop block diagram" style="max-width:100%;" />

One result that shaped the rest of the project: the transfer function from actuator force to body motion has zeros at √(k_t/m_u), which is 11.25 Hz. At that frequency the actuator cannot affect body motion at all, so no controller can help there.

## Passive Trade-off

Before adding control, I swept the passive damping ratio from 0.1 to 1.0 on random roads. Comfort was best at ζ ≈ 0.15 and handling was best at ζ ≈ 0.5, so no single passive damper wins both. I kept ζ = 0.3 as the passive baseline.

<img src="{{ '/assets/images/suspenders/fig4_passive_tradeoff.png' | relative_url }}" alt="Passive damping sweep" style="max-width:100%;" />

## PID Controller

The controller acts on two signals, each with its own job:

- **P and I on ride-height error** (body minus wheel). This handles ride-height commands and added passenger load with zero steady-state error.
- **D on measured body velocity** (derivative on measurement). This adds damping to the body without stiffening its connection to the wheel, and avoids derivative kick on command steps.
- The actuator force is limited to ±3 kN, with clamping anti-windup on the integrator.

Final gains: K_p = 10 kN/m, K_i = 60 kN/(m·s), K_d = 5 kN·s/m.

## Testing: One Road to Tune, Two to Validate

The gains were tuned on a fixed test track with a driveway ramp, a speed hump and a pothole. They were then validated on two families of random roads that were never used for tuning: a random square-wave road and a colored-noise road (filtered white noise, the PSD method from lecture), with 30 seeds each.

<img src="{{ '/assets/images/suspenders/fig5_testtrack.png' | relative_url }}" alt="Test track response, passive vs PID" style="max-width:100%;" />

<img src="{{ '/assets/images/suspenders/fig6_random.png' | relative_url }}" alt="Random road validation over 30 seeds" style="max-width:100%;" />

<img src="{{ '/assets/images/suspenders/fig7_bode_closedloop.png' | relative_url }}" alt="Closed-loop vs passive Bode magnitudes" style="max-width:100%;" />

<img src="{{ '/assets/images/suspenders/fig9_command.png' | relative_url }}" alt="Ride-height command following and load disturbance" style="max-width:100%;" />

## Results

| Metric | Passive | PID |
|---|---|---|
| RMS body accel, test track | 1.17 m/s² | 0.86 m/s² (−26%) |
| RMS body accel, square-wave roads | 2.64 m/s² | 2.35 m/s² (−11%, 30/30 seeds better) |
| RMS body accel, colored-noise roads | 1.50 m/s² | 1.37 m/s² (−9%, 30/30 seeds better) |
| RMS tire load change (handling) | — | +3.0% square, +3.4% colored |
| Worst-case suspension travel | 9.0 cm | 7.7 cm (limit 8 cm) |
| Peak actuator force | — | 1,087 N (limit 3 kN) |
| −3 cm ride-height command | cannot follow | 4.9% overshoot, 1.6 s settling, 0 error |

The biggest improvement was on the speed hump (−44% RMS body acceleration), because it mainly excites the 1.2 Hz body mode that the D term damps. The short pothole showed almost no improvement, because its energy sits near the 11.25 Hz point where the actuator can't affect the body. Seeing that transfer-function zero show up directly in the time-domain results was the most interesting part of the project for me.

## Downloads

- [Final Report (PDF)]({{ '/assets/files/PLACEHOLDER_MAE3260_Final_Report_Suspenders.pdf' | relative_url }})
- [MATLAB Code (ZIP)]({{ '/assets/files/PLACEHOLDER_Suspenders_MATLAB.zip' | relative_url }})