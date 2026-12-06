# Test results

| Scope | Recorded result | Evidence boundary |
|---|---|---|
| C002-R1 | Czech and English switching, nine module views, vector PDF upload, English firmware diagnosis, document import and retrieval and a live local model response. English persisted across restarts of both the development application and browser with the same profile. | Live development copy with synthetic inputs. Physical hardware workflows were not repeated. |
| Night Shift 009 browser regression | 7 of 7 recorded browser suites passed. | Documented fixtures and supported UI paths. |
| PDF2CNC regression | 22 of 22 synthetic vector drawings passed the recorded suite. | Geometry and simulation evidence, without machining a part. |
| Historical read-only tests | Firmware USB inventory and host storage probe confirmed in the documented host setup. | Read-only observations. SMART was blocked under the restricted execution profile. |
| Independent verification | Mission 017 reran the 15-check TSC verifier successfully. | Some checks verified stored evidence and artifacts rather than repeating an interactive browser test. |
| Blocked work | The live GPU LoRA training workflow was blocked on the tested host and was not executed. | No fine-tuning or model improvement claim. |

Raw test artifacts and internal configurations are excluded from this package.
