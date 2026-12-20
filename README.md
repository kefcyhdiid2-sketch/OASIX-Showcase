# OASIX · The First Presence

**Can a phone camera and a laptop make a virtual body feel like your own?**

I’m a student building OASIX, a motion capture prototype in Unreal Engine 5. My first goal is simple. When I raise my hand, I want to see my avatar raise its hand and feel that the movement belongs to me.

![A figure facing the orbital ring inside ASTER 01](images/aster.jpg)

*ASTER 01 — An in-engine view of the station where I test movement and scale.*

## The first gesture

A phone connected over USB or a webcam supplies the image. MediaPipe estimates 33 body landmarks on the laptop. Unreal Engine uses those estimates to move the avatar’s upper body. The app processes video locally without saving it.

| At rest | Simulated arm raise |
| :--- | :--- |
| ![Avatar standing in LIMEN](images/rest.jpg) | ![Avatar raising one arm in LIMEN](images/raise.jpg) |

*LIMEN — I use the same camera angle and lighting to check how the shoulder, elbow and wrist move together. These frames illustrate the rig test.*

## What I’ve tested

- **Phone connection.** An iQOO Neo9 Pro connected over USB and opened the capture page.
- **Motion pipeline.** In a short test, a browser acting as the phone streamed a public pose sample. The pipeline processed 25.9 frames per second and Unreal acknowledged the poses. This is a sample result, not a live phone benchmark.
- **Stopping safely.** With synthetic inputs, I verified that gesture steering stops when tracking drops. The user must return to neutral before moving again.

## Building with Codex

I use Codex to work across TypeScript, Unreal C++ and Blender Python. One problem showed why that matters. The camera preview looked reversed, but the avatar was moving in the correct direction. With Codex, I separated preview mirroring from the way Unreal maps left and right.

My next experiment is to measure the delay between moving my hand and seeing the avatar respond, then compare the front and rear phone cameras.

![A figure overlooking a star field from the station](images/window.jpg)

*ASTER 01 — View from the observation deck.*

---

Independent student project · Public visual overview only. Source code, models and project files are kept separately.
