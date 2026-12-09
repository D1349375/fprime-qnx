
# F Prime on QNX

F Prime is NASA/JPL's open-source flight software framework. This project ports it
to QNX 8.0 as a reusable platform library: upstream Ref and a second existing
F Prime deployment build and run on a QNX 8.0 guest with short patches. A reference
attitude determination and control system (ADCS) then runs an untrusted machine
learning advisor in its own QNX process. When the advisor dies, the flight software
keeps producing estimates with its own rule-based fault detection, isolation and
recovery (FDIR), QNX reports the death to the ground station, QNX System Launch and
Monitor (SLM) starts a replacement, and the flight software accepts advice only from
the new session.

[For judges](#for-judges) · [Video](https://youtu.be/EXg_HU274aM) · [Demo](#see-it-work) · [QNX Evidence Index](docs/en/evidence-index.md) ·
[Reproduce](docs/en/reproduce.md) · [Adopt](docs/en/adopt.md) · [Limitations](#limitations)

![Advisor failure and recovery: the advisor stops, QNX reports it, FDIR takes over, SLM replaces it, fresh advice is accepted](docs/img/recovery-sequence.svg)

![F Prime GDS events from the ADCS on QNX: start-up, advisor process death, FDIR engaged and a new advisor session accepted](docs/img/adcs-recovery-events.png)

*F Prime's ground data system (GDS) on the Linux host, connected to FlightSW on a
QNX 8.0 x86-64 guest. The first two rows are from start-up. After the advisor is
stopped, QNX process-death notification produces `ProcessDied`, FlightSW's freshness
check engages FDIR (`RESULT_TIMEOUT`), and the replacement advisor's new session is
accepted.*

## Highlights

| | What it shows | Check it |
| --- | --- | --- |
| **Existing F Prime deployments run on QNX** | Upstream Ref builds for QNX 8.0 and completes a GDS command, event and telemetry round trip. The MathComponent tutorial, a second existing deployment, needed a two-line patch and the pinned F Prime release, then passed its GDS command checks and unit tests on the QNX guest. | [Ref round trip](docs/en/results.md#ref-and-adcs-ground-system) · [Math check](docs/en/reproduce.md#mathcomponent-tutorial-adoption) · [Ref patch](adoption/ref-qnx.patch) · [Math patch](adoption/math-qnx.patch) |
| **An untrusted advisor, isolated by QNX and checked by FlightSW** | The ML advisor runs in its own QNX process and exchanges data with the flight software (FlightSW) over native message passing through bounded queues, so the flight loop does not block on it. When the advisor stops, FlightSW's own freshness check hands control to FDIR without waiting for the death report, QNX process-death notification reaches the ground, SLM starts a replacement, and FlightSW accepts advice only from the new session. | [Recovery sequence](#see-it-work) · [FlightSW session handover](docs/en/results.md#frozen-candidate-restart-behavior) |
| **A platform library, not a fork** | `FprimeQnx` adds a pulse-driven rate-group timer, a native message driver and a process monitor. A deployment registers it in `settings.ini` and swaps its timer instance. F Prime's OSAL suites report 261 passed, 0 failed and 1 skipped on the QNX target with a test portability patch. | [Adoption guide](docs/en/adopt.md) · [OSAL results](docs/en/results.md#osal-v1) |
| **Contributed back** | Two QNX Codelabs are open pull requests to `qnx/codelabs`, the QNX open-source ecosystem. Portability findings are reported to `nasa/fprime`, where maintainers labeled both issues. A test-only fix waits for maintainer acceptance, as the upstream process requires. | [Codelab #90](https://github.com/qnx/codelabs/pull/90) · [Codelab #91](https://github.com/qnx/codelabs/pull/91) · [Upstream status](docs/en/upstream.md) |

## For judges

| Criterion | Claim and evidence |
| --- | --- |
| Technological Implementation | A QNX platform library for F Prime with a pulse-driven rate-group timer, a native message-passing driver and a process-death monitor, built with `qcc` and run on a QNX 8.0 guest. F Prime's OSAL suites pass on the target, and a fault case verifier checks each ADCS scenario. [QNX source and checks](#evidence-of-qnx-use) · [OSAL results](docs/en/results.md#osal-v1) · [Fault case verifier](FprimeQnxReference/test/int/check-m3.py) · [Host CI](docs/en/reproduce.md#sdk-free-host-checks) |
| Design | One four-step adoption path for existing deployments, one script that builds from a fresh clone, boots a new QNX guest and checks Ref through GDS, the standard F Prime GDS as the operator interface for both Ref and the ADCS, and two Codelabs that walk a new user through it. [Adoption guide](docs/en/adopt.md) · [Clean rebuild](docs/en/reproduce.md#ref-and-gds-v2-and-v2b) · [ADCS ground system](docs/en/reproduce.md#adcs-ground-system) |
| Potential Impact | QNX is absent from F Prime's supported and planned platforms, while NASA's cFS already has QNX build work in progress. `FprimeQnx` lets an existing F Prime deployment move to QNX with a short patch instead of a rewrite, and the ADCS reference shows the QNX features a flight team would build on: separate processes, native message passing, process-death notification and supervised restart. [Why](#why) · [Upstream status](docs/en/upstream.md) |
| Innovation & AI Creativity | The learned advisor is treated as untrusted. QNX supplies the boundary (a separate process, native message passing, process-death notification and SLM restart) and FlightSW supplies the policy (rule-based FDIR, the RecoveryGate and a session check). In 10 of 10 recorded restart pairs, advice from the revoked session was rejected and the new session was adopted. The QNX build reproduces the model's reference outputs. [Restart behavior](docs/en/results.md#frozen-candidate-restart-behavior) · [Inference check](docs/en/results.md#trained-advisor-and-offline-replay) |
| Best Use of QNX-specific Technologies | Native message passing (`name_attach`, `MsgSend`, `MsgReceive`, `MsgReply`), timer pulses, disconnect and unblock pulses with `TimerTimeout`, process-manager death notification, SLM supervision, a read-only resource manager (`/dev/fprime/gate`), `SCHED_FIFO`, shared memory and `tracelogger`. Each links to pinned source and the check that exercises it. [Evidence of QNX use](#evidence-of-qnx-use) · [QNX Evidence Index](docs/en/evidence-index.md#qnx-mechanisms) |
| Best Codelab/Tutorial | [Run F Prime Ref on QNX 8.0](https://github.com/qnx/codelabs/pull/90) teaches building an existing F Prime deployment for a QNX 8.0 QEMU guest and checking it from GDS. [Observe ADCS fault recovery on QNX 8.0](https://github.com/qnx/codelabs/pull/91) teaches reading process death, FDIR handover and the new session in GDS. Both are open pull requests to `qnx/codelabs`. |

## See it work

Run the [ADCS GDS check](docs/en/reproduce.md#adcs-ground-system), or follow the
[ADCS fault recovery Codelab](https://github.com/qnx/codelabs/pull/91). GDS shows the
command acknowledgment, `ProcessDied`, and `ControlSource` moving from ML to FDIR and
back to ML with a new `AdvisorSession`. The [submission video](https://youtu.be/EXg_HU274aM)
is recorded on the QNX guest. It shows the Ref adoption at [0:17](https://youtu.be/EXg_HU274aM?t=17),
the ADCS recovery at [1:14](https://youtu.be/EXg_HU274aM?t=74) and the RecoveryGate
with its read-only device at [1:50](https://youtu.be/EXg_HU274aM?t=110).

## Why

Flight software teams that already use F Prime need a starting point for bringing
an existing deployment to a QNX target. QNX is absent from F Prime's published
supported and planned platform lists, and NASA's separate cFS project has QNX
multi-target build work in progress. [F Prime supported platforms](https://fprime.jpl.nasa.gov/latest/docs/user-manual/framework/supported-platforms/) ·
[NASA cFS QNX build work](https://github.com/nasa/cFS/pull/1114)

Onboard machine learning is attractive and hard to trust. The reference deployment
treats the advisor as a component that may stall, crash or give wrong advice.
QNX keeps it in a separate address space, reports its death and restarts it under
SLM. FlightSW decides which advice to use and keeps a rule-based fallback.
The advisor stands in for any component a flight team cannot fully trust. The
project's point is the boundary and the recovery, not model accuracy.
[Architecture](docs/en/architecture.md)

![F Prime on QNX runtime architecture](docs/img/architecture.svg)

## Evidence of QNX use

| Mechanism | Fixed source | What to check |
| --- | --- | --- |
| Timer and pulses | [QnxTimer](https://github.com/D1349375/fprime-qnx/blob/84e722f0ed0f67eec93860204451d048032af11d/FprimeQnx/Svc/QnxTimer/QnxTimer.cpp#L85-L139) | Ref returns rate group 1 telemetry to GDS. |
| Native message passing | [QnxMsgDriver server and client](https://github.com/D1349375/fprime-qnx/blob/84e722f0ed0f67eec93860204451d048032af11d/FprimeQnx/Drv/QnxMsgDriver/QnxMsgDriver.cpp#L28-L141) | FlightSW and the advisor exchange snapshots and advice in different processes. |
| Disconnect and unblock pulses | [Driver pulse handling](https://github.com/D1349375/fprime-qnx/blob/84e722f0ed0f67eec93860204451d048032af11d/FprimeQnx/Drv/QnxMsgDriver/QnxMsgDriver.cpp#L49-L95) | The held-reply case ties the unblock pulse to the pending receive ID. |
| Process isolation and SLM | [SLM template](https://github.com/D1349375/fprime-qnx/blob/84e722f0ed0f67eec93860204451d048032af11d/FprimeQnxReference/qnx/m3-slm.xml.in#L2-L22) | FlightSW uses FDIR before accepting a result from the replacement session. |
| Process-manager death notification | [QnxProcessMonitor](https://github.com/D1349375/fprime-qnx/blob/71fe650b3ba43e0afc77f15d8f6776c840cbffa9/FprimeQnx/Svc/QnxProcessMonitor/QnxProcessMonitor.cpp#L32-L108) · [Event schema](https://github.com/D1349375/fprime-qnx/blob/71fe650b3ba43e0afc77f15d8f6776c840cbffa9/FprimeQnx/Svc/QnxProcessMonitor/QnxProcessMonitor.fpp#L9-L11) | GDS records one `ProcessDied` for the stopped advisor. |
| Read-only resource manager | [GateStatus attach](https://github.com/D1349375/fprime-qnx/blob/8257f67bde07f6f20d87d352392e635d142741de/FprimeQnxReference/FlightDeployment/GateStatus.cpp#L42-L80) · [Read-only handlers](https://github.com/D1349375/fprime-qnx/blob/8257f67bde07f6f20d87d352392e635d142741de/FprimeQnxReference/FlightDeployment/GateStatus.cpp#L144-L173) | `gds-check.sh --gate-status` reads one Gate snapshot from `/dev/fprime/gate`, checks that a root write fails and that the path disappears at shutdown. |
| FIFO scheduling | [Flight scheduling](https://github.com/D1349375/fprime-qnx/blob/71fe650b3ba43e0afc77f15d8f6776c840cbffa9/FprimeQnxReference/FlightDeployment/Main.cpp#L496-L514) | The ground harness checks the flight thread's scheduling policy. |
| Shared memory and kernel instrumentation | [Crash marker](https://github.com/D1349375/fprime-qnx/blob/d96c9f5a3696e620c65c507f7552f2d9c007cb78/FprimeQnxReference/MlDeployment/Main.cpp#L154-L164) · [Local trace runner](https://github.com/D1349375/fprime-qnx/blob/d96c9f5a3696e620c65c507f7552f2d9c007cb78/FprimeQnxReference/test/int/run-m3-traced.sh#L8-L21) | The harness checks one-shot crash injection. The optional diagnostic runner captures local evidence. |

Each link is pinned to the revision where that mechanism was last verified, so the
SHAs differ between rows. The [QNX Evidence Index](docs/en/evidence-index.md) gives
the target revisions, commands and acceptance checks for each item.

## Results

| Check | Observed result |
| --- | --- |
| Ref and GDS | Clean cross-build and QNX boot, two NO-OP events and rate group 1 telemetry. [Ref results](docs/en/results.md#ref-and-adcs-ground-system) |
| MathComponent tutorial | The GDS check passed all seven steps on the QNX guest, and the tutorial's own unit tests passed: MathSender 2 and MathReceiver 3, none failed. [Math results](docs/en/results.md#ref-and-adcs-ground-system) |
| F Prime OSAL suites with the portability patch | 261 passed, 0 failed, 1 skipped across 18 suites: 258 passed and 1 skipped in the 17 upstream suites, plus three native CPU and memory checks. The guest lacks `/dev/full`. [Suite results](docs/en/results.md#osal-v1) |
| ADCS GDS | The stopped advisor's `ProcessDied` reached GDS. FlightSW used FDIR, accepted a fresh session after SLM replacement and reconnected to GDS. [Ground results](docs/en/results.md#ref-and-adcs-ground-system) |
| ADCS fault cases | The fault matrix exercised FDIR takeover, rejection of invalid advice by the Gate, sensor isolation and a held IPC reply. [Fault results](docs/en/results.md#deterministic-adcs) |
| Advisor restart behavior | In 10 of 10 recorded pairs the restarted advisor rejoined with a new session, its adopted result matched the held-out replay and advice from the revoked session was rejected. [Restart summary](docs/en/results.md#frozen-candidate-restart-behavior) |
| Offline inference | In the OPS-SAT replay, the QNX build matched the reference scores within tolerance and produced the same labels. [Model results](docs/en/results.md#trained-advisor-and-offline-replay) |

## Adopt it

1. Add `FprimeQnx` to `library_locations` in `settings.ini`.
2. Activate the QNX tools and run `fprime-util generate qnx-x86_64`.
3. Use `Svc.QnxTimer` for rate groups that use `Svc.LinuxTimer`.
4. Review deployment-specific drivers and sequencers. Ref omits the Rust-dependent
   `WasmSequencer` and keeps `cmdSeq`. [Adoption guide](docs/en/adopt.md)

## Build and run

Use Ubuntu 24.04, KVM and the libvirt guest network. Install QNX SDP 8.0.6
and the F Prime tools as described in [Host setup](docs/en/host-setup.md).
The target is a QNX 8.0.0 x86-64 guest on QEMU/KVM, built with QNX SDP 8.0.6 and
`qcc` GCC 12.2.0. The frozen commit below covers Ref and the ADCS; the MathComponent
adoption is on `main`.

```bash
git clone --recurse-submodules https://github.com/D1349375/fprime-qnx.git
cd fprime-qnx
git checkout --detach 71fe650b3ba43e0afc77f15d8f6776c840cbffa9
git submodule update --init --recursive
source "$HOME/qnx800/qnxsdp-env.sh"
source "$HOME/.venvs/fprime-qnx/bin/activate"
scripts/clean-rebuild.sh
```

The [reproduction guide](docs/en/reproduce.md) covers OSAL, ADCS GDS, fault cases,
model preparation, replay and SDK-free host checks.

## Limitations

Target evidence covers an x86-64 QNX guest under WSL2 and QEMU/KVM. Ref also
cross-builds for QNX AArch64. The ADCS AArch64 build, AArch64 execution and
physical QNX hardware remain unverified. The project's flight deadline checker occasionally
recorded a missed cycle in the nested guest. The project publishes no evaluation of QNX timing.
ADCS uses simulated sensors with a fixed bias and a slow drift on one sensor.
The project does not claim that the learned advisor improves attitude estimates:
in the bias exercise FDIR and the FFN first alerted in the same cycle, and in the
drift comparison the conventional residual warned first. Hosted CI runs on Linux.
[Full limitations](docs/en/limitations.md)

## At a glance

| Item | Details |
| --- | --- |
| Category | Open-Source Contribution & Ports. [QNX Global Hackathon rules](https://qnx.devpost.com/rules) |
| Upstream | Standalone port with [`nasa/fprime` v4.4.2](https://github.com/nasa/fprime/tree/f22ce8f2f2943e641d454e9daa7f129e6c878d32) as a submodule at `f22ce8f2f2943e641d454e9daa7f129e6c878d32`. |
| QNX target | QNX SDP 8.0.6 and QNX 8.0.0 x86-64 on QEMU/KVM under Ubuntu 24.04 and WSL2. Ref also cross-builds for AArch64. [Coverage](docs/en/evidence-index.md#target-and-host-coverage) |
| Frozen target source | [`71fe650b3ba43e0afc77f15d8f6776c840cbffa9`](https://github.com/D1349375/fprime-qnx/commit/71fe650b3ba43e0afc77f15d8f6776c840cbffa9). [Evidence index](docs/en/evidence-index.md) |
| Toolchain | `qcc` GCC 12.2.0, CMake and `fprime-util`. [Host setup](docs/en/host-setup.md) |
| License | [Apache-2.0](LICENSE) |
| CI | [![Host checks](https://github.com/D1349375/fprime-qnx/actions/workflows/host-checks.yml/badge.svg)](https://github.com/D1349375/fprime-qnx/actions/workflows/host-checks.yml) Host checks only. |

## Project documents

[Architecture](docs/en/architecture.md) · [Results](docs/en/results.md) ·
[Upstream status](docs/en/upstream.md) · [Glossary](docs/en/glossary.md) ·
[Engineering logs (Traditional Chinese)](docs/zh/)

F Prime is developed by NASA/JPL. This independent project has no affiliation
with NASA, JPL or BlackBerry QNX. The offline dataset is OPSSAT-AD v2 by Bogdan
Ruszczak and collaborators, based on ESA OPS-SAT telemetry. The dataset record
uses CC BY 4.0, and its files include a KP Labs MIT license.
[Dataset and attribution](https://doi.org/10.5281/zenodo.15108715)
