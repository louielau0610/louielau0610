# Louie Lau

I study how machine learning systems behave when observations are noisy or decisions arrive late. My background is in statistics, and I work on robot navigation, computer vision and model evaluation.

## Selected projects

### [DrosoNav](https://github.com/louielau0610/DrosoNav) · Reinforcement learning

I trained a **912-parameter recurrent policy** in 2D and evaluated it on a simulated quadruped in MuJoCo. It cleared moving obstacles safely in **1,362 of 1,500 blind trials** across five training seeds. Continuous crossings accounted for 59 of the 138 failures.

[Policy](https://github.com/louielau0610/DrosoNav/blob/main/drosonav/policy.py) · [Training](https://github.com/louielau0610/DrosoNav/blob/main/drosonav/train.py) · [Trial data](https://github.com/louielau0610/DrosoNav/blob/main/results/blind300.csv) · [Verify the results](https://github.com/louielau0610/DrosoNav#verify-the-saved-trials)

### [Teach2Nav](https://github.com/louielau0610/teach2nav-mapping) · Language and spatial perception

I worked on connecting spoken instructions to RGB-D observations and robot motion. The [three-floor replay](https://github.com/louielau0610/teach2nav-hm3d-video-demo) shows how depth scans build an occupancy map across 11 rooms. The [experiment guide](https://github.com/louielau0610/teach2nav-mapping/blob/master/docs/published_artifacts.md) traces each visualization to its inputs.

### [K1 velocity measurement](https://github.com/louielau0610/k1_measurement_skill) · Statistical modeling

I measured how closely a legged robot followed speed commands and built an offline workflow for validating records and estimating uncertainty. A [companion module](https://github.com/louielau0610/k1_velocity_guard) handles a related problem. Near zero speed, small sensor errors can produce large changes in the estimated direction of travel.

### [Insta360 X5](https://github.com/louielau0610/insta360-x5-360-pipeline) · Computer vision

I built a Python pipeline that stitches dual-fisheye images into a panorama and six cubemap faces. It uses lens calibration and a moving seam to handle disagreement between the two views.

## Collaborative work

**Vision-language inference.** I implemented batched inference for image regions and wrote regression tests to compare individual and batched predictions, detect missing outputs and validate evaluation metadata.

**[Kaggle · Wellbore geology prediction](https://github.com/yxwu666/kaggle-GOHII).** I submitted two pull requests. The [validation pipeline](https://github.com/yxwu666/kaggle-GOHII/pull/2) holds out entire wells and reports overall and per-well RMSE. The [reproduction audit](https://github.com/yxwu666/kaggle-GOHII/pull/1) documents which public baselines ran locally and which required additional files.
