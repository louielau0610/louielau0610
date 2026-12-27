# Zihan (Louie) Liu

I study statistics and build machine learning systems for robots. My work connects training, simulation and CPU inference. I’m especially interested in how small models behave when observations are noisy or decisions arrive late.

## Selected work

### [DrosoNav](https://github.com/louielau0610/DrosoNav) · Recurrent reinforcement learning

Can a quadruped navigate around moving obstacles with just **912 policy parameters**? I trained a recurrent policy in 2D and evaluated it in MuJoCo. Across five training seeds and 300 unseen scenarios, the policy completed **1,362 of 1,500 trials** safely. Continuous crossings were the hardest setting, with 121 successes in 180 trials.

[Policy](https://github.com/louielau0610/DrosoNav/blob/main/drosonav/policy.py) · [Training](https://github.com/louielau0610/DrosoNav/blob/main/drosonav/train.py) · [Trial data](https://github.com/louielau0610/DrosoNav/blob/main/results/blind300.csv) · [Evaluation summary](https://github.com/louielau0610/DrosoNav/blob/main/results/summary.json)

### [Teach2Nav](https://github.com/louielau0610/teach2nav-mapping) · Spatial perception

I worked on connecting language instructions, RGB-D observations and robot motion. The [three-floor demo](https://github.com/louielau0610/teach2nav-hm3d-video-demo) shows how a map grows as the robot visits 11 rooms. The [artifact guide](https://github.com/louielau0610/teach2nav-mapping/blob/master/docs/published_artifacts.md) links figures to the experiments that produced them.

### [K1 velocity measurement](https://github.com/louielau0610/k1_measurement_skill/blob/main/README.en.md) · Statistical evaluation

How closely does a robot follow its commanded speed? The toolkit separates measurements, uncertainty estimates and validation. A [companion module](https://github.com/louielau0610/k1_velocity_guard) handles unstable direction estimates near zero speed.

## Preprints

- [GAUGE](https://arxiv.org/abs/2609.32154) · Choosing calibration trials with a Bayesian model of robot motion.
- [FutureRay](https://arxiv.org/abs/2609.32158) · Predicting how much room a quadruped will have to maneuver.

I also work on [360° camera processing](https://github.com/louielau0610/insta360-x5-360-pipeline) and enjoy quantitative research and backtesting.

*Training models and shoulders.*
