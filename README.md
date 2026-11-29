<p align="center">
  <img src="banner.svg" alt="Max-Bin — Physical AI engineer in Tokyo" width="100%">
</p>

I work on end-to-end driving models at [TIER IV](https://github.com/tier4) and on getting them to run in real time inside [Autoware](https://github.com/autowarefoundation). On the side I build tooling for LLM coding agents.

## Work

### [autoware_oneplanner](https://github.com/autowarefoundation/autoware_oneplanner)

The ROS 2 / Autoware runtime for **OnePlanner** end-to-end planning models. It turns the LiDAR point cloud, vector map, route, traffic-light states and ego state into a trajectory, running the model with TensorRT at the LiDAR's rate: **12.7 ms p50** for the whole pass, with the BEV history kept on the GPU. Model on [Hugging Face](https://huggingface.co/AutowareFoundation/oneplanner).

<p align="center">
  <a href="https://github.com/autowarefoundation/autoware_oneplanner"><img src="https://raw.githubusercontent.com/autowarefoundation/autoware_oneplanner/HEAD/media/oneplanner_scenes.png" alt="OnePlanner on six replayed urban scenes: intersections, turns, red lights and queued traffic, with the planned 6 s trajectory drawn over the LiDAR cloud and vector map" width="60%"></a>
</p>

### End-to-end planning in Autoware

| | |
| --- | --- |
| [**autoware_universe**](https://github.com/autowarefoundation/autoware_universe/pulls?q=is%3Apr+author%3AMax-Bin+is%3Amerged) | TensorRT deployment of VAD and Diffusion Planner, the VAD TensorRT plugins, and the CARLA interface for closed-loop end-to-end simulation with multi-camera sensor kits |
| [**Diffusion-Planner**](https://github.com/tier4/Diffusion-Planner/pulls?q=is%3Apr+author%3AMax-Bin+is%3Amerged) | Training and evaluation of TIER IV's diffusion-based planner: RL fine-tuning, EPDMS and temporal-stability validation metrics, ONNX export |
| [**alpamayo-autoware**](https://github.com/autowarefoundation/alpamayo-autoware/pulls?q=is%3Apr+author%3AMax-Bin+is%3Amerged) | TensorRT expert engine and GPU-resident preprocessing for Alpamayo vision-language-action inference |

### LLM agents

| | |
| --- | --- |
| [**duo**](https://github.com/Max-Bin/duo) | An orchestration runtime for coding agents that treats premium requests as a scarce resource: a Commander that decides and an Executor that writes code, one git worktree per task, a 13-state task FSM with verification, correction budgets and crash recovery |
| [**autoware-dev-skill**](https://github.com/Max-Bin/autoware-dev-skill) | A Claude Code skill for Autoware development and debugging across perception, planning, control and localization |
| [**kimi-monitor**](https://github.com/Max-Bin/kimi-monitor) | Watches Kimi usage quotas and emails you when the weekly or 5-hour quota resets |

### Tooling

| | |
| --- | --- |
| [**autoware_viz**](https://github.com/Max-Bin/autoware_viz) | Renders a planner's trajectories over a recorded drive as chase-camera and bird's-eye frames, reels and scene figures. An earlier version drew the figure above. |
