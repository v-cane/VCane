# Mechanical Benchtop Prototype — Software Requirements

**Version:** 0.1 (first draft)  
**Status:** Proposed specification for advisor and team review; no implementation yet.

## 1. Purpose and scope

The mechanical benchtop prototype will evaluate the control moment gyroscope (CMG) mechanism intended to generate directional haptic feedback for VCane. Its primary objective is to characterize the relationship between flywheel speed, arm and gimbal motion, and the resulting reaction torque.

The initial software will support safe, repeatable motor experiments and measure reaction torque. The longer-term objective is to generate a specified reaction-torque profile over time; closed-loop torque tracking is a later stage, informed by the initial experimental measurements.

## 2. Hardware and proposed architecture

- The STM32 microcontroller ordered for the prototype (exact device and board revision to be confirmed).
- Two flywheel motors with suitable motor controllers.
- One arm motor and one gimbal motor, with suitable motor drivers.
- Encoders or appropriate speed/position feedback for the rotating components.
- Reaction torque measurement instrumentation; strain-gauge-based measurement or a separate data acquisition system (DAQ) is under consideration.
- A computer for experiment commands, logging, analysis, and accessible feedback.

Proposed data flow:

1. The user configures and initiates a test through the computer.
2. The computer sends validated experiment commands to the STM32.
3. The STM32 controls the motor drivers, reads feedback, and monitors operating conditions.
4. Measurement data and execution status are transmitted back to the computer. Torque data may be obtained from the STM32 or a separate DAQ, provided it is time-aligned with motor measurements.
5. The computer saves and presents the results through plots, text, and accessible chart exploration.

Time-critical motor control and device-side safety handling will remain on the STM32; the computer will manage the experiments and user interface, not act as the real-time motor controller.

## 3. Software platforms

| Platform | Proposed responsibility |
| --- | --- |
| STM32CubeIDE | Embedded firmware development, compilation, programming, and debugging. |
| STM32CubeMX | Pin assignment, clock and peripheral configuration, and initialization code generation. |
| Embedded C / STM32 HAL | Motor commands, encoder measurement, timing, communication, and device-side monitoring. |
| Python 3 / pySerial | Computer-side communication, experiment controls, and logging. |
| NumPy | Numerical processing and experimental analysis. |
| CSV | Store experimental measurements on the computer. |
| Matplotlib | Produce standard numerical plots. |
| py-maidr (MAIDR) | Candidate for accessible chart exploration, including text and sonification. |
| NVDA on Windows | Screen-reader compatibility testing. |

Required peripherals are expected to include timers, PWM or the motor controllers' required command interface, encoder interfaces, and USB/UART communication. ADC or other interfaces will be selected according to the torque instrumentation. Exact pin assignments and peripheral configurations will be determined after confirming the board and components.

## 4. Functional and performance requirements

| ID | Requirement | Verification |
| --- | --- | --- |
| MEC-01 | Support independent commands for both flywheel motors, the arm motor, and the gimbal motor within agreed operating limits. | Verify each motor channel separately under controlled conditions. |
| MEC-02 | Record measured flywheel speeds and arm/gimbal angular position and velocity, as supported by the installed feedback devices. | Compare measurements with a suitable reference. |
| MEC-03 | Record calibrated reaction torque, including the measured axis and sign convention; retain raw instrument readings when available. | Perform zero and known-load calibration checks. |
| MEC-04 | Run repeatable tests using documented command values, durations, and initial conditions. | Repeat a prescribed experiment and compare logs. |
| MEC-05 | Timestamp commands and measurements and align motor and torque data for analysis. | Verify timing and alignment for a known test sequence. |
| MEC-06 | Provide start, stop, configuration validation, readiness/fault status, and data-saving operations. | Verify the complete experiment workflow. |

No fixed motor control or torque acquisition frequency is mandated in this first draft. The appropriate rates will be determined from the actuator interfaces, encoder resolution, torque instrumentation, and mechanical response. The sensor prototype's 60 Hz requirement does not apply to these control loops. Control, measurement, and computer display rates may differ and should be documented separately.

## 5. Operating limits and safety requirements

| ID | Requirement | Verification |
| --- | --- | --- |
| MEC-S01 | Motors shall not start automatically when the controller powers up, resets, or reconnects to the computer. | Verify behavior with the motor system made safe for testing. |
| MEC-S02 | Commands outside validated speed, position, or other operating limits shall be rejected and reported. | Test rejected commands before powered motion tests. |
| MEC-S03 | Communication loss, invalid feedback, or a detected fault shall trigger a defined safe response on the controller; restarting shall require deliberate user action. | Test fault handling in a controlled setup. |
| MEC-S04 | Provide a readily accessible physical emergency stop independent of the computer interface, and a keyboard-accessible normal stop. | Review with the hardware team and validate stop behavior before full-speed tests. |

Operating limits, stopping behavior (including flywheel coast-down), guarding, and emergency-stop design must be agreed with the hardware team before powered testing. Software status alone must not be used as proof that the mechanism is safe to approach.

## 6. Data logging and visualization

The computer will save an experiment CSV and associated configuration information, including elapsed time, commanded/measured motor speeds, arm and gimbal positions and angular velocities, measured torque, and status/fault indicators where available. Units, coordinate frames, and torque sign conventions must be documented.

Initial outputs will include:

- Commanded and measured motor speeds versus time.
- Arm and gimbal angle versus time.
- Reaction torque versus time for the measured axis or axes.
- A text summary of relevant results, such as peak torque and its time, steady-state speed, and repeatability.

Raw and processed measurements will be distinguishable. Post-experiment plots and analysis are sufficient initially. Live displays may be added if they improve experiment operation without interfering with data collection.

## 7. Accessibility and experiment operation

| ID | Requirement | Verification |
| --- | --- | --- |
| MEC-A01 | All routine operations (configure, start, status, stop, save, review) shall be operable with a keyboard. | Complete a test run without a mouse. |
| MEC-A02 | Prompts, readiness, operating state, confirmations, and fault messages shall be readable with NVDA. | Test on Windows using NVDA without visual output. |
| MEC-A03 | Numerical measurements and important trends shall be available through accessible text and data tables with units. | Interpret a recorded experiment without relying on a chart. |
| MEC-A04 | Evaluate MAIDR for keyboard-accessible chart exploration and optional sonification. | Compare accessible chart output with the saved measurements. |

A simple text-based Python interface is proposed rather than a custom dashboard or additional experiment-control hardware. The operator shall be able to request status on demand; important state changes and faults must be distinguishable from routine output. Raw high-rate telemetry must not overwhelm the screen reader. Hardware safety mechanisms remain necessary regardless of the user interface.

## 8. Validation and future development

Initial validation will proceed from communication and individual motor tests to feedback measurement, torque calibration, and repeatable combined experiments under approved operating conditions. The user must be able to operate and review a test using the keyboard and NVDA.

A later development stage will introduce desired torque profiles, compare desired and measured torque, and evaluate closed-loop torque tracking. This is important for the final VCane device but is not a mandatory feature of the first measurement-focused implementation.

Open decisions:

- Exact STM32 board, motor controllers, command interfaces, and pin assignments.
- Encoder/speed feedback availability and torque sensing method, calibration, and DAQ.
- Operating limits, safe-stop behavior, control and acquisition frequencies, and quantitative acceptance criteria.
- Hardware-team safety review and MAIDR compatibility with the selected chart types.

Wireless communication, custom dashboards, and full integration with the sensor prototype are outside the initial scope.

## 9. References

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
- [pySerial documentation](https://pyserial.readthedocs.io/)
- [Matplotlib documentation](https://matplotlib.org/stable/)
- [MAIDR for Python](https://py.maidr.ai/)
- [NVDA screen reader](https://www.nvaccess.org/)
