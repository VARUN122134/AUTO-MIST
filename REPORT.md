# Auto Mist System

**Author:** Varun C  
**Project:** Moon Projects  
**Date:** July 2026  

---

## Table of Contents

1. [Introduction](#1-introduction)  
2. [Project Concept](#2-project-concept)  
3. [Deliverables](#3-deliverables)  
4. [References](#4-references)  

---

## 1. Introduction

### Problem Statement

Manual misting systems require user intervention to start, stop, and regulate output. In applications such as greenhouse cooling, outdoor cooling, or industrial dust suppression, an automated approach can improve efficiency, conserve water, and maintain consistent environmental conditions.

### Objectives

- Design an automatic mist system concept
- Outline the sensor integration, control logic, and actuation mechanism
- Produce presentation and report documentation

---

## 2. Project Concept

The Auto Mist System is an IoT-enabled device that:

- Uses environmental sensors (temperature, humidity, soil moisture) to detect when misting is needed
- Controls a high-pressure pump and solenoid valve to generate fine mist
- Operates on configurable thresholds or schedules
- Can be extended with WiFi/Bluetooth for remote monitoring

### Conceptual Block Diagram

```
┌────────────────┐    ┌──────────────────┐    ┌────────────────┐
│  Sensors       │───▶│  Microcontroller │───▶│  Pump + Valve  │
│  (Temp/Humid/  │    │  (Logic + Timer) │    │  (Mist Output) │
│   Moisture)    │    └──────────────────┘    └────────────────┘
└────────────────┘            │
                              ▼
                     ┌──────────────────┐
                     │  Power Supply    │
                     │  (12V / Battery) │
                     └──────────────────┘
```

---

## 3. Deliverables

### Auto mist _Presentation.pptx

Presentation slides covering:
- Problem statement
- Proposed solution
- System components
- Working principle
- Applications
- Advantages

### Project Report Form.pdf

Formal documentation including:
- Project abstract
- Component list
- Circuit diagram
- Cost estimation
- Conclusion

---

## 4. References

1. IoT-based smart misting systems — industry standards
2. Microcontroller-based environmental control systems
