### Datta Mullapudi

[dattam327.github.io](https://dattam327.github.io)

Mechatronics senior at Texas A&M, interested in building and testing electromechanical systems. Graduating December 2027, looking for Summer 2027 internships.

At Tata Advanced Systems I automated AS9102 first article inspection data extraction and built a CMM-to-SPC reporting pipeline. Since 2022 I have run a mobile auto repair business, which is where I learned vehicle diagnostics and CAN bus. The projects below carry that into code: CAD that is generated and checked by software, streaming data validation, and bare-metal embedded work.

#### Projects

| Project | What it does | Outcome |
|---|---|---|
| [virion](https://github.com/Dattam327/virion) | Design and simulation of a 1 m AUV, built from a parametric Fusion script | Hand calcs to 20 m; OpenFOAM fairing study cut predicted hull drag 17% |
| [fusion-mcp](https://github.com/Dattam327/fusion-mcp) | MCP server and Fusion add-in exposing 24 CAD operations over a token-auth localhost bridge | 115 tests in CI against a simulated Fusion API, plus a geometry check for real Fusion |
| [telemetry-pipeline](https://github.com/Dattam327/telemetry-pipeline) | Kafka to Spark Structured Streaming to partitioned Parquet | Reason-tagged dead letter queue; tested restart from checkpoint with no loss or repeats |
| [STM32-Assembly-Mechatronics](https://github.com/Dattam327/STM32-Assembly-Mechatronics) | Bare-metal ARM Cortex-M4 assembly labs on the STM32F401RE | Register-level GPIO, polling and multi-sensor logic, no HAL |

Also public: [rsrs-site](https://github.com/Dattam327/rsrs-site), a static landing page for a repair-shop follow-up idea.

#### Shown in these repos

```
Python, pytest, GitHub Actions, Git
Autodesk Fusion API (parametric CAD), CFD (OpenFOAM)
Kafka, Spark Structured Streaming, Parquet
ARM assembly on STM32
```

#### Also used (work and coursework, not shown here)

```
CAD / analysis   SolidWorks, CATIA, Onshape, ANSYS (FEA), KiCad, MATLAB
Embedded         C on STM32, ESP32, Arduino, Raspberry Pi, CAN / OBD-II
Test / quality   NI CompactDAQ, LabVIEW, oscilloscopes, CMM, SPC, GD&T, AS9102 FAI
Other            Linux
```
