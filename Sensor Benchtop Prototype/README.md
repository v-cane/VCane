# Sensor Benchtop Prototype — Software Requirements

**Version:** 0.1 (first draft)  
**Status:** Proposed specification for advisor and team review; no implementation yet.

## 1. Purpose and scope

The sensor benchtop prototype will evaluate the three range sensors intended for VCane, a contactless wayfinding aid. Its primary objective is to validate the proposed sensor mounting geometry and determine how accurately the sensor arrangement can characterize planar surfaces.

The prototype will prioritize spatial accuracy, repeatability, and understanding sensor limitations rather than high-speed acquisition. It is not intended to implement the final obstacle detection or haptic feedback system.

## 2. Hardware and proposed architecture

- Three Waveshare ToF Laser Range Sensors, using individually identifiable readings over cascaded UART.
- Arduino Uno R3 boards and Grove Base Shield V2 boards currently available to the team.
- A computer connected over USB serial for experiment control, calculations, logging, and visualization.

Proposed data flow:

1. The range sensors measure distance to the target surface.
2. An Arduino queries the sensors and identifies each reading.
3. Measurements are transmitted to the computer over USB serial.
4. Python processes the measurements using the known sensor geometry, logs the results, and presents them to the user.

The Uno R3 shares its hardware serial interface with the onboard USB-to-serial connection. The original proposal uses one Uno R3 for sensor communication and a second Uno R3 as an I2C-to-USB serial relay. This is a workaround for the available hardware, not a requirement for two processors. A single board with independent suitable serial interfaces is preferable if it satisfies the communication requirements. The simplest reliable configuration will be selected after checking sensor baud rate, electrical compatibility, and communication reliability.

## 3. Software platforms

| Platform | Proposed responsibility |
| --- | --- |
| Arduino IDE and Arduino C++ | Program the Arduino; query sensors, validate readings, and transmit data. |
| Python 3 / pySerial | Receive measurements and provide keyboard-operated experiment controls. |
| NumPy | Geometry calculations and numerical analysis. |
| CSV | Store raw and processed experimental data on the computer. |
| Matplotlib | Produce standard numerical plots. |
| py-maidr (MAIDR) | Candidate for accessible chart exploration, including text and sonification. |
| NVDA on Windows | Screen-reader compatibility testing. |

The Arduino will primarily handle acquisition; geometry calculations and visualization will run on the computer to simplify firmware and experimentation. Additional libraries will be introduced only if needed.

## 4. Functional and performance requirements

| ID | Requirement | Verification |
| --- | --- | --- |
| SEN-01 | Acquire and identify distance readings from all three sensors. | Test each sensor independently and then in cascade. |
| SEN-02 | Record timestamps, validity status, and sensor IDs; identify missing, stale, or invalid readings instead of treating them as valid measurements. | Disconnect a sensor or use an out-of-range target. |
| SEN-03 | Provide an adjustable acquisition rate up to the supported hardware limit; no experimental requirement exceeds 60 Hz. | Measure actual complete-set frequency and missing readings. |
| SEN-04 | Estimate surface orientation and position using the calibrated sensor mounting geometry. | Compare estimates with known target positions and angles. |
| SEN-05 | Report when geometry or measurement quality is insufficient to estimate the requested surface parameters reliably. | Test degenerate geometry and invalid readings. |
| SEN-06 | Save raw and calculated results and the experiment configuration to the computer. | Retrieve and reproduce an analysis from a saved run. |

An initial target of approximately 10–20 Hz is proposed, subject to sensor capability. A complete measurement set means one current reading from each of the three sensors. Individual sensor updates and complete sets are distinct; reading the same sample multiple times does not increase measurement resolution. The achieved sampling rate and timing skew will be characterized. Reaching 60 Hz is not a mandatory acceptance criterion.

## 5. Geometry and sensor characterization

Each measured point is obtained from the calibrated sensor origin, its beam direction, and the measured distance: **point = origin + distance × unit beam direction**.

The software will use these points to estimate the target surface. If the measurements are confined to a two-dimensional cross-section, the result will be a line orientation in that cross-section, not an unrestricted three-dimensional plane. A three-dimensional plane estimate requires at least three non-collinear points on the same surface.

The analysis will report the angle relative to the sensor beam or a defined mounting reference, and relative to vertical or the ground when the mounting reference is known. Coordinate axes, angle conventions, and calibration parameters must be documented.

Experiments will characterize distance and angle errors, repeatability, spatial resolution, field of view, usable range, and the effects of target material, orientation, and lighting. The software must not imply greater precision than the measurements support. Numerical acceptance thresholds will be agreed after initial characterization.

## 6. Data logging and visualization

The computer will save a CSV for each run, including elapsed time, sensor IDs, distances (with units), validity indicators, calculated surface orientation/position, and experiment configuration or a reference to its saved metadata.

Initial outputs will include:

- Distance versus time for each sensor.
- Estimated surface angle versus time.
- Measured points and the estimated surface in the relevant coordinate frame.
- A text summary with valid sample count, distance/angle estimates, variability, and errors against known geometry when available.

Raw readings will be retained separately from derived or filtered values. Post-experiment plotting is sufficient for the first version; live plots may be added if useful.

## 7. Accessibility and experiment operation

| ID | Requirement | Verification |
| --- | --- | --- |
| SEN-A01 | All routine experiment operations (configure, start, status, stop, save, review) shall be operable with a keyboard. | Complete a test run without using a mouse. |
| SEN-A02 | Prompts, confirmation messages, and errors shall be readable with NVDA. | Complete a test run with NVDA on Windows. |
| SEN-A03 | Numerical results, units, validity, and plot trends shall be available as text and accessible data tables, without requiring a visual chart. | Retrieve specific values and interpret a trend without sight. |
| SEN-A04 | Evaluate MAIDR for keyboard-accessible chart exploration and optional sonification. | Test representative line plots and compare the output with the underlying data. |

A simple text-based Python interface is proposed. Data collection must be independent of screen-reader announcements; status and summaries should be available on demand without flooding the terminal with raw readings. Standard plots will use clear labels and units and will not communicate meaning through color alone.

## 8. Validation and open decisions

Initial acceptance consists of a repeatable experiment collecting all three readings, calculating a supported surface estimate, saving the data, and independently reviewing the results using the keyboard and screen reader.

To be confirmed before or during implementation:

- Final Arduino arrangement, sensor protocol configuration, and achievable complete-set sampling rate.
- Calibrated sensor positions, beam directions, and geometrical observability.
- Operating distance, target conditions, and quantitative accuracy/resolution criteria.
- MAIDR compatibility with the selected plots and user feedback on accessibility.

Advanced filtering, real-time dashboards, wireless communication, obstacle classification, and integration with the mechanical prototype are outside the first-version scope.

## 9. References

- [Waveshare ToF Laser Range Sensor documentation](https://www.waveshare.com/wiki/TOF_Laser_Range_Sensor)
- [Arduino Uno R3 documentation](https://docs.arduino.cc/hardware/uno-rev3/)
- [pySerial documentation](https://pyserial.readthedocs.io/)
- [Matplotlib documentation](https://matplotlib.org/stable/)
- [MAIDR for Python](https://py.maidr.ai/)
- [NVDA screen reader](https://www.nvaccess.org/)
