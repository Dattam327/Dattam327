### Datta Mullapudi

Mechatronics senior at Texas A&M. I work on test, manufacturing and quality engineering: measurement benches, inspection automation, and CAD that is generated and checked from code.

At Tata Advanced Systems I automated AS9102 first article inspection data extraction and built a CMM-to-SPC reporting pipeline. Since 2022 I have run a mobile auto repair business, which is where I learned vehicle diagnostics and CAN bus.

#### Projects

| Project | What it does | Outcome |
|---|---|---|
| [virion](https://github.com/Dattam327/virion) | 1 m AUV designed entirely from a parametric Fusion build script | Hand calcs to 20 m; OpenFOAM fairing study cut predicted hull drag 17% |
| [fusion-mcp](https://github.com/Dattam327/fusion-mcp) | MCP server and Fusion add-in exposing 24 CAD operations over a token-auth localhost bridge | 112 tests, runs without Fusion via an API stub |
| [telemetry-pipeline](https://github.com/Dattam327/telemetry-pipeline) | Kafka to Spark Structured Streaming to partitioned Parquet | Reason-tagged dead letter queue, checkpointed restarts, pytest in CI |
| [STM32-Assembly-Mechatronics](https://github.com/Dattam327/STM32-Assembly-Mechatronics) | Bare-metal ARM Cortex-M4 assembly on the STM32F401RE | Register-level GPIO, polling and multi-sensor logic, no HAL |
| [rsrs-site](https://github.com/Dattam327/rsrs-site) | Landing page for RSRS, a declined-repair follow-up voice agent for repair shops | Single static file, win-back calculator, mailto lead capture |

#### Stack

```
CAD / analysis   SolidWorks, Autodesk Fusion, CATIA, Onshape, ANSYS (FEA), CFD, KiCad
Embedded         STM32 (C, ARM assembly), ESP32, Arduino, Raspberry Pi, CAN / OBD-II
Test / quality   NI CompactDAQ, LabVIEW, oscilloscopes, CMM, SPC, GD&T, AS9102 FAI
Software / data  Python, pytest, Kafka, Spark, MATLAB, Git, Linux
```
