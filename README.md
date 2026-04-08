# IAGF-SA: Impedance-Driven Anisotropic Guidance Field Enhanced Shared Autonomy

[IEEE Robotics and Automation Letters | Accepted March 2026](https://ieeexplore.ieee.org/)

[**Paper PDF**]() &nbsp;|&nbsp; [**Supplementary Material**]()

## Overview

**IAGF-SA** is a novel shared autonomy paradigm that enables intuitive, continuous, physically-grounded robot intent communication while naturally guiding human actions.

Shared autonomy (SA) enables robots to infer human intent and assist in its achievement. While most research focuses on improving intent inference, it overlooks whether humans can understand the robot's intent in return. Without such mutual understanding, collaboration becomes less effective, degrading user experience and task performance.

IAGF-SA addresses this gap by extending SA with an **embodied (physically-grounded) communication channel** inspired by impedance control. This channel adaptively modulates the robot's dynamic response to human input, enabling bidirectional human-robot understanding.

## Key Features

- 🥽 **Embodied Communication**: Physically-grounded robot intent communication through adaptive impedance modulation
- 🤝 **Bidirectional Understanding**: Enables humans to understand robot's intent in return
- 🎯 **Improved Task Performance**: User studies demonstrate performance gains across multiple scenarios
- ⌨️ **Two Teleoperation Interfaces**: Compatible with different input devices

## IAGF: The Core Method

The core of IAGF-SA is the **Impedance-Driven Anisotropic Guidance Field (IAGF)**, which enables physically-grounded robot intent communication through adaptive impedance modulation.

### Core Principle

Inspired by impedance control, IAGF adaptively modulates the robot's dynamic response to human input. The key insight is that the robot's impedance profile itself can serve as an embodied communication channel—conveying robot intent through physical behavior rather than explicit signals.

### Mathematical Formulation

The anisotropic guidance field is characterized by:
- **Stiffness modulation**: Direction-dependent resistance that communicates desired vs. allowed motion regions
- **Damping adaptation**: Velocity-dependent feedback that conveys urgency and priority
- **Guidance anisotropy**: Differentiated response along vs. perpendicular to inferred intent direction

This creates a "virtual guidance field" that humans can naturally perceive and follow, achieving bidirectional human-robot understanding.

---

### Deployment Pipeline (Implementation Details)

The above IAGF principle is deployed through the following pipeline:

1. **Goal Inference**: Interprets user's intent from control inputs (e.g., joystick signals)
2. **Robot Decision**: Autonomous policy generates an assistive command
3. **Action Blending**: Fuses user's and robot's commands with impedance-driven anisotropic guidance
4. **Embodied Communication Channel**: Physically-grounded intent communication through adaptive impedance modulation

## User Studies

Evaluated across three scenarios and two teleoperation interfaces:
- Improved task performance
- Enhanced human-robot agreement
- Better subjective user experience

## Citation

If you use this work in your research, please cite:

```
@ARTICLE{IAGF-SA2026,
  author={Chen, Sihan and Xu, Hang and Lu, Yupu and Wang, Chen and Duan, Benfang and Jia, Ruixing and Pan, Jia},
  journal={IEEE Robotics and Automation Letters},
  title={Shared Autonomy Assisted by Impedance-Driven Anisotropic Guidance Field},
  year={2026},
  volume={},
  number={},
  pages={},
  doi={}
}
```

## License

See [LICENSE](LICENSE) for details.

---