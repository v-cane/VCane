# VCane

VCane is a capstone project developing a contactless wayfinding aid that complements the traditional long cane through distance sensing and directional haptic feedback.

## Software development branches

The two benchtop prototypes are developed independently in this repository:

- [Sensor Benchtop Prototype (sensor)](https://github.com/Ed-E122705/VCane/tree/sensor): Arduino-based range sensor acquisition, planar geometry estimation, and accessible data visualization.
- [Mechanical Benchtop Prototype (mechanical)](https://github.com/Ed-E122705/VCane/tree/mechanical): STM32-based motor control, reaction torque measurement, and accessible experiment management.

Each development branch contains its own prototype folder and software requirements document (README.md). The `main` branch is reserved for reviewed and validated work from both prototypes.

Changes should be committed to the relevant development branch first, then reviewed through a pull request into `main` when ready. The two development branches are intended to remain available throughout the project.
