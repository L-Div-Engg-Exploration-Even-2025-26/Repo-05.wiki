# 5) Motor Selection and Adaptation Calculation

## Robot Specifications

| Parameter | Value |
|------------|---------|
| Chassis Length | 220 mm |
| Chassis Width | 150 mm |
| Wheel Diameter | 66 mm |
| Wheel Radius | 33 mm |
| Ground Clearance | 20 mm |
| Wheelbase | 150 mm |
| Track Width | 110 mm |
| Estimated Total Weight | 1.5 kg |

---

## Step 1: Load on Each Wheel

Total weight:

```text
W = m × g
W = 1.5 × 9.81
W = 14.7 N
```

Load per wheel:

```text
Ww = 14.7 / 4
Ww = 3.67 N
```

---

## Step 2: Required Torque

Assuming coefficient of rolling friction:

```text
μ = 0.3
```

Force required:

```text
F = μ × W
F = 0.3 × 14.7
F = 4.41 N
```

Wheel radius:

```text
r = 33 mm = 0.033 m
```

Torque required:

```text
T = F × r
T = 4.41 × 0.033
T = 0.145 Nm
```

Applying safety factor of 2:

```text
Trequired = 0.145 × 2
Trequired = 0.29 Nm
Trequired = 2.96 kg-cm
```

---

## Step 3: Speed Calculation

Desired speed:

```text
V = 0.5 m/s
```

Wheel circumference:

```text
C = π × D
C = 3.14 × 0.066
C = 0.207 m
```

Wheel RPM:

```text
RPM = (V × 60) / C
RPM = (0.5 × 60) / 0.207
RPM = 145 RPM
```

Required motor speed:

```text
≈ 150 RPM
```

---

## Step 4: Motor Selection

### Selected Motor

**12V DC Geared Motor**

| Specification | Value |
|--------------|--------|
| Rated Voltage | 12 V |
| Speed | 150 RPM |
| Torque | 5 kg-cm |
| Quantity | 2 Nos |
| Drive Type | Differential Drive |

### Reason for Selection

- Torque (5 kg-cm) > Required Torque (2.96 kg-cm)
- Speed closely matches calculated value (145 RPM)
- Suitable for indoor and outdoor surveillance operation
- Compatible with L298N Motor Driver

---

## Step 5: Motor Adapter Selection

### Wheel Adapter

| Parameter | Value |
|------------|---------|
| Shaft Diameter | 6 mm |
| Wheel Bore | 6 mm |
| Material | Aluminium |
| Type | Hub Clamp Adapter |

### Motor Mount

| Parameter | Value |
|------------|---------|
| Type | L-Bracket |
| Material | Mild Steel |
| Thickness | 3 mm |

### Fasteners

```text
M3 × 10 mm Screws
M3 Nuts and Washers
```

---

## Final Selection

| Component | Selected Value |
|------------|----------------|
| Motor Type | DC Geared Motor |
| Voltage | 12 V |
| Speed | 150 RPM |
| Torque | 5 kg-cm |
| Driver | L298N |
| Wheel Diameter | 66 mm |
| Shaft Adapter | 6 mm Hub Adapter |
| Motor Mount | L-Bracket |

---

### Conclusion

A 12V, 150 RPM geared DC motor with a torque rating of 5 kg-cm is selected for the surveillance robot platform. The selected motor satisfies both speed and torque requirements while maintaining compatibility with the L298N motor driver and the 66 mm wheel assembly.