# DANCER: method details

This document summarizes Sections III–IV and Table I of the supplied anonymous RA-L draft. It describes the intended implementation; it is not evidence that the implementation has been released or tested here.

## Task and control stack

Three altitude-held x500 quadrotors navigate static cylindrical clutter toward a centroid goal. Bearing regulation maintains shape while collective translation, uniform scaling and coordinated yaw change the formation's pose and footprint.

The policy period is 0.25 s (4 Hz); each UAV's CBF–QP runs at 20 Hz. The actors share parameters, but evaluate their own observations. Their proposals are communicated and averaged. Execution therefore requires state/proposal exchange; it is not communication-free.

For centroid $p_c$, collective translation $v_T$, scale rate $v_S$, and common yaw rate $\omega$, the world-frame collective velocity is

$$
u_i^{TSY}=v_T+v_S(p_i-p_c)+\omega e_3\times(p_i-p_c).
$$

The nominal translational command adds body-frame bearing feedback transformed to the world frame. The nominal yaw rate adds bearing heading feedback to the common learned yaw rate. Coordinated heading rotation is necessary for the yaw motion to preserve body-frame bearings.

## Observations and obstacle encoding

| Quantity | Manuscript specification |
| --- | --- |
| Per-agent observation | 48 dimensions: 28 navigation/state entries and two 10-entry obstacle records |
| Obstacle selection | Two obstacles nearest to the formation centroid, sorted by center distance |
| Record | Relative center (3), radius (1), distance (1), velocity (3), type flag (1), validity mask (1) |
| Static obstacle fields | Velocity zero; cylinder type flag zero |
| Missing records | Zero-filled with validity mask zero |
| Shared encoder | Two ReLU layers, 64–64 |
| Pooling | Masked mean and masked elementwise max; zero max output for an empty valid set |
| Other obstacle information | Clipped minimum clearance over all obstacles |
| History | Three safe-velocity commands, with the most recent command also present in the separate velocity block |
| Normalization | Elementwise; statistics have not been supplied |

The observation's world-frame neighbor bearings differ from the body-frame desired/measured bearings used by the analytic controller.

Symmetric pooling is invariant to permutations of the **same selected obstacle set**. It does not eliminate changes when a third obstacle enters the nearest-two set. Translation and yaw inherit the pooling invariance, but the separate scale branch reads the ordered observation and does not inherit it. The architecture illustration shows the main path and does not depict that separate branch.

## Actions and training

The actor produces five entries: three translation velocities (m/s), one scale rate (1/s), and one yaw rate (rad/s). The altitude-held task must be reconciled with the implementation's vertical-action handling before executable configs are released.

The main actor has 256–256 hidden layers; a 64–64–1 scale branch adds to the raw scale output before the bounded action mapping. Shared exploration noise is added before tanh, and the mean of the bounded proposals forms the team command. Evaluation disables exploration noise.

The scale gate prevents further learned contraction at size ratio <= 0.8 and further learned expansion at >= 1.0. This is a command gate, **not a hard bound on the realized formation size**: per-UAV safety corrections can stretch the formation outside that interval.

MATD3 uses twin centralized critics, delayed actor updates and target-policy smoothing. The paper describes a 39-dimensional joint state and a 7-dimensional executed action (six planar safe-velocity components plus the common yaw rate), giving 46 critic inputs. Both current and target actions pass through the filter. Actor gradients pass through the averaging and differentiable QP layer. The critic/replay components are training-only.

The reward combines goal progress and braking, clearance and workspace costs, slack penalties, formation/size recovery, smooth actions, and terminal outcomes. Table I does not fully specify all constants used in the equations; the parameter records preserve those omissions instead of inventing defaults.

## Safety filter and scope of its guarantee

Each UAV minimizes velocity deviation from its nominal command with a quadratic slack penalty. Constraints cover teammate separation, obstacle clearance, and componentwise velocity limits.

- The QPs use all obstacles in each evaluated scene, despite the actor's two-record input.
- The nominal velocity is norm-limited to 1 m/s before the QP; the QP imposes componentwise bounds.
- The obstacle and inter-UAV distance parameters are both 1.5 m.
- The obstacle/inter-UAV gains are 3 and 2; slack weight is 100,000.
- Yaw bypasses the translational QP.
- Workspace limits enter reward and termination, not barrier constraints.
- The forward-invariance argument assumes continuous-time execution, exact tracking and zero slack. Sampled PX4 execution and nonzero slack do not inherit an unconditional collision-avoidance guarantee.

## Arrival and formation recovery

Equations (12)–(13) define the certificate. At each policy measurement:

1. Increment the dwell counter if planar centroid-goal distance <= 0.3 m and planar centroid speed <= 0.1 m/s; otherwise reset it to zero.
2. Certify success when the counter reaches two, RMS bearing error <= 0.25, and no failure occurs at that step.

The bearing-error check is at certification; it is not part of the counter update. Use the exact measured-step definition rather than substituting an elapsed-time test. The two-step criterion is sampled at the 0.25 s policy period.

**Held** independently records whether the final formation size ratio is in [0.90, 1.15]. It is not part of the certificate. Introductory prose also mentions localization error, but the explicit certificate contains no separate localization-error threshold; this needs author clarification.

## Variants

| Variant | Learned channels | Analytic heading feedback |
| --- | --- | --- |
| T | Translation; scale and yaw zeroed | Active |
| T+S | Translation and scale; learned yaw zeroed | Active |
| T+S+Y | Translation, scale and yaw | Active |

For experiment controls and baseline adaptations, see the [reproduction protocol](reproduction.md).
