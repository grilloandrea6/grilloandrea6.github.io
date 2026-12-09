---
layout: page
title: Object Tracking on an FPGA SoC
description: Profiling a soft-core system on FPGA and moving the bottleneck into custom Verilog, from 0.6 s to 240 µs per frame.
img: assets/img/esd_project/system.jpg
importance: 0
category: course-projects
related_publications: false
---

Final project of the **CS-476 Embedded System Design** course at EPFL (spring 2024), done with Riccardo Lionetto.
A camera on a 3D-printed pan-tilt mount detects a coloured object and turns to keep it centred.
Everything runs on an OpenRISC soft-core system on an FPGA, with the camera, SDRAM and HDMI output.

Code, report and presentation: [GitHub repository](https://github.com/grilloandrea6/embedded-system-design).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/esd_project/system.jpg" title="FPGA board, camera and pan-tilt mount" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The FPGA board, the camera and the pan-tilt mount with its two servos.
</div>

## From software to hardware

We first wrote the whole pipeline in C on the soft core: read each frame from SDRAM, apply a colour
threshold, convert the rest of the frame to grayscale, and average the coordinates of the detected pixels.
Profiling it with the hardware cycle counters showed the problem: about 44 million cycles per frame,
with the CPU stalled on memory about 60% of the time.

We then moved the per-pixel work into a custom Verilog camera module that thresholds and converts each
pixel as it streams in from the camera. The CPU only computes the object centre and the servo commands,
and a custom PWM module drives the two servos.

| | Software only | Hardware-accelerated |
|---|---|---|
| CPU cycles per frame | ~44 M | ~10 k |
| Execution time | ~0.6 s | ~240 µs |
| CPU waiting time | ~60% | ~20% |

We also tried a thresholding block without comparators, using simplified bounds that need only wires
and inverters. It used less logic but detected the object less reliably: a small example of the
cost–accuracy trade-offs that come up whenever an algorithm moves into hardware.
