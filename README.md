# 6Green: Energy-aware deployment of FaaS applications

This is a meta repository providing pointers to OSS relevant to the activitis of the [Ubiquitous Internet research group](https://ui.iit.cnr.it/en/) of [CNR-IIT](https://www.iit.cnr.it/en/claudio.cicconetti/) in the project _Green Technologies for 5/6G Service-Based Architectures ([6Green](https://www.6green.eu/)), funded by the European Union in the [SNS JU](https://smart-networks.europa.eu/).

The R&D activities have focused on **Stateful FaaS for Energy Consumption Minimisation** and consist of two parts.

In the first part, we have performed mathematical modelling and analysis, which has been published in [1]. The validation has been performed with a custom event-driven simulator developed in the Rust programming language, released as OSS under a MIT license on GitHub:

- [Simulator of stateful FaaS systems](https://github.com/ccicconetti/stateful-faas-sim)

In the second part, we have performed an experimental evaluation with a testbed of small edge nodes, related to the practical comparison of the stateless vs. stateful serverless computing paradigms. The [EDGELESS platform](https://github.com/edgeless-project/edgeless/) was used to design, deploy, and monitor the execution of stateless/stateful applications on the small edge node cluster. The scripts to reproduce the experiments and plot the results, as well as the experiment artifacts, are available at the following GitHub repositories:

- [Calibration scenario](https://github.com/edgeless-project/cnr-experiments/tree/main/experiments/010-6green-calib), with 1 Raspberry Pi 5 and 1 AGX Orin.
- [Main scenario](https://github.com/edgeless-project/cnr-experiments/tree/main/experiments/009-6green-state), with 10 Raspberry Pi 5 and 10 AGX Orin devices.

## Scientific publications

[1] C. Cicconetti, R. Bruno and A. Passarella, "Energy-Efficient Deployment of Stateful FaaS Vertical Applications on Edge Data Networks," 2024 33rd International Conference on Computer Communications and Networks (ICCCN), Kailua-Kona, HI, USA, 2024, pp. 1-9, doi: [10.1109/ICCCN61486.2024.10637549](https://doi.org/10.1109/ICCCN61486.2024.10637549).

