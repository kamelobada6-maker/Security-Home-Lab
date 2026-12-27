# Experiment 01 — Snort Deployment

![Level](https://img.shields.io/badge/Level-Low-green)
![Category](https://img.shields.io/badge/Category-Blue%20Team-blue)
![Project](https://img.shields.io/badge/Project-Security%20Home--Lab-navy)

## Overview

This experiment documents the initial deployment of Snort
in my Security Home-Lab.

The project focuses on network monitoring, the initial
deployment process, and documenting the observed alert output.

## Objective

The objectives of this experiment were to

- Deploy Snort on Ubuntu Server.
- Document the lab environment.
- Record the initial configuration and monitoring results.
- Organize evidence from the experiment.

## Lab Environment

| Component | Role |
|---|---|
| Ubuntu Server | Snort host |
| Kali Linux | Lab workstation |
| Metasploitable 2 | Lab target |
| Snort | Network monitoring |

## Lab Architecture

![Lab Architecture](figure-01.jpeg)

*Figure 1 — Overview of the Security Home-Lab.*

## 1. Environment Documentation

The following screenshots show Internal Network Setup:

![Environment Screenshot](figure-02.png)

*Figure 2 — Lab environment screenshot.*

![Environment Screenshot](figure-03.png)

*Figure 3 — Lab environment screenshot.*

![Environment Screenshot](figure-04.png)

*Figure 4 — Lab environment screenshot.*



#Installation & Configuration
To download snort put

 
sudo apt-get update
sudo apt-get install snort -y

you most go to
 
sudo nano /etc/snort/snort.conf


and thin chage the ip to home network
.

![Deployment Screenshot](figure-05.png)

*Figure 5 — Deployment terminal output.*



Test and validate the Snort configuration file:
sudo snort -T -i enp0s8 -c /etc/snort/snort.conf3

the results

![Configuration Screenshot](figure-06.png)

*Figure 6 — Test and validate the Snort configuration file


##	Custom Rule Writing
Create the first custom detection rule:

2.	sudo nano /etc/snort/rules/local.rules



![Monitoring Screenshot](figure-07.png)

*Figure 7 — first custom detection rule


Commands Executed on Kali Linux (Attacker)
•	Send ICMP echo requests to trigger the alert:
ping 172.30.2.100


![Observation Screenshot](figure-08.png)


Run Snort to monitor live traffic:
sudo snort -i enp0s8 -A console -c /etc/snort/snort.conf

![Result Screenshot](figure-09.png)

*Figure 9 — Final recorded terminal output.*

## Results

The experiment produced a set of screenshots documenting
the initial deployment and monitoring session.

The evidence above provides a visual record of the work.
Specific observations should be recorded alongside each
screenshot.

## Lessons Learned

- The importance of keeping deployment records organized.
- The value of capturing evidence during each stage.
- The need to distinguish observed results from expectations.

## Conclusion

This experiment documents my first Snort deployment
within the Security Home-Lab.

The report provides a starting point for tracking
my progress and organizing future experiments.

## References

- Deploying Snort — Video 04
- [Add the original video link]

## Full Report

[Download Experiment 01 PDF](Experiment%2001%20New.pdf)

---

[Back to Security Home-Lab](../../../README.md)
