# Zihan (Louie) Liu

I build and evaluate machine learning systems for robotics and computer vision. My background is in statistics, and I’m particularly interested in how predictions change when sensor inputs are noisy or decisions arrive late.

## Selected work

### [DrosoNav](https://github.com/louielau0610/DrosoNav) · Recurrent reinforcement learning

Can a quadruped navigate around moving obstacles with just **912 policy parameters**? I trained a recurrent policy in 2D and evaluated it in MuJoCo. Across five training seeds and 300 unseen scenarios, the policy completed **1,362 of 1,500 trials** safely. Continuous crossings were the hardest setting, with 121 successes in 180 trials.

[Policy](https://github.com/louielau0610/DrosoNav/blob/main/drosonav/policy.py) · [Training](https://github.com/louielau0610/DrosoNav/blob/main/drosonav/train.py) · [Trial data](https://github.com/louielau0610/DrosoNav/blob/main/results/blind300.csv) · [Offline result check](https://github.com/louielau0610/DrosoNav/blob/main/tools/verify_results.py) · [Evaluation summary](https://github.com/louielau0610/DrosoNav/blob/main/results/summary.json)

### [Teach2Nav](https://github.com/louielau0610/teach2nav-mapping) · Spatial perception

I worked on connecting language instructions, RGB-D observations and robot motion. The [three-floor demo](https://github.com/louielau0610/teach2nav-hm3d-video-demo) shows how a map grows as the robot visits 11 rooms. The [artifact guide](https://github.com/louielau0610/teach2nav-mapping/blob/master/docs/published_artifacts.md) links figures to the experiments that produced them.

### [K1 velocity measurement](https://github.com/louielau0610/k1_measurement_skill/blob/main/README.en.md) · Statistical evaluation

How closely does a robot follow its commanded speed? The toolkit separates measurements, uncertainty estimates and validation. A [companion module](https://github.com/louielau0610/k1_velocity_guard) handles unstable direction estimates near zero speed.

## Collaborative work

**Vision-language inference.** I implemented batched inference for image regions and wrote regression tests to compare batched and individual predictions, detect incomplete outputs and check evaluation metadata.

**[Kaggle · Wellbore geology prediction](https://github.com/yxwu666/kaggle-GOHII).** I contributed two open pull requests. The [validation pipeline](https://github.com/yxwu666/kaggle-GOHII/pull/2) separates training and validation wells and reports both overall and per-well RMSE. The [reproduction audit](https://github.com/yxwu666/kaggle-GOHII/pull/1) documents which public baselines could be run locally and which required additional artifacts.

## Preprints

- [GAUGE](https://arxiv.org/abs/2609.32154) · Choosing calibration trials with a Bayesian model of robot motion.
- [FutureRay](https://arxiv.org/abs/2609.32158) · Predicting how much room a quadruped will have to maneuver.

I also work on [360° camera processing](https://github.com/louielau0610/insta360-x5-360-pipeline) and enjoy quantitative research and backtesting.

*Training models and shoulders.*
