---
layout: page
title: A2R Lab GPU cluster
permalink: /projects/gpu-cluster/
description: A shared computing environment for robotics researchers at Dartmouth.
img: assets/img/a2r-network-topology.png
importance: 0
category: university-and-research
---

I designed and deployed the A2R Lab’s GPU cluster during my research visit to Dartmouth. I ran it for its first few months, and the lab still uses it.

## From login to a running job

Researchers submit jobs from a shared login machine. Slurm schedules them on Ubuntu compute nodes equipped with NVIDIA RTX 5090 and RTX 5080 GPUs. I set up NFS home directories so researchers could edit a script on the login machine and run it on a compute node without copying their files. Docker and Apptainer supported container-based workflows.

## Connecting compute and experiments

The network had to serve both GPU workloads and physical robotics experiments. I connected the compute machines over switched Ethernet, with a higher-bandwidth link for the shared host. The lab also had dedicated switching for motion-capture equipment. My work spanned the network, shared storage and scheduler, so I could trace a failed job from submission through to the machine running it.

{% include figure.liquid path=page.img alt="A2R Lab network topology showing the shared host, compute nodes and motion-capture switch." class="img-fluid rounded" zoomable=true %}
