# Module 10: Radio Receivers

## Learning Objectives

Upon completing this module, the student should be able to:

1. **Define** a radio receiver and explain its role in recovering baseband intelligence from modulated radio-frequency (RF) carriers within an electronic communication system.
2. **Analyze** the DC biasing, quiescent operating point ($Q$-point), coupling/bypass capacitor behavior, and midband AC voltage gain of a Common-Emitter Voltage-Divider Bias (CE-VDB) amplifier, and explain the transition from wideband audio amplification to tuned RF/IF amplification.
3. **Describe** the four fundamental functions of a radio receiver in chronological order: *Selection*, *Reception*, *Detection*, and *Reproduction*.
4. **Define and compute** key radio receiver performance parameters: *Selectivity*, *Quality Factor* ($Q$), *Bandwidth* ($\text{BW}$), *Shape Factor* ($SF$), *Sensitivity*, *Bandwidth Improvement* ($BI$), *Noise Figure Improvement* ($NFI$), *Dynamic Range* ($DR$), *Fidelity*, *Insertion Loss* ($IL$), and *Equivalent Noise Temperature* ($T_{\text{eq}}$).
5. **Compare** Tuned Radio Frequency (TRF) and Superheterodyne receiver architectures, explain the principle of superheterodyne frequency conversion, and identify the stages of AM and FM superheterodyne receivers.

---

## 10.1 Introduction to Radio Receivers & Amplifier Fundamentals

### 10.1.1 Role of the Radio Receiver in a Communication System

An electronic communication system consists of three primary subsystems: a **transmitter (Tx)**, a **communication channel (CC)**, and a **receiver (Rx)**. At the transmitter, a low-frequency baseband intelligence signal $e_m(t)$ (such as speech, music, text, or video) is impressed onto a high-frequency carrier $e_c(t)$ through modulation—producing an Amplitude Modulated (AM), Frequency Modulated (FM), or Phase Modulated (PM) waveform suitable for electromagnetic propagation. As this modulated wave traverses the communication channel, it suffers attenuation and picks up unwanted electrical disturbances (**noise**).

A **radio receiver** is an electronic equipment—or collection of interconnected electronic circuits—designed to intercept modulated radio waves from the channel and convert them back into their original intelligence in a form understandable by a human listener or end-user device.

To appreciate the receiver's task, it is helpful to recall how intelligence is encoded in the two major broadcast modulation schemes:

- **Amplitude Modulation (AM):** The intelligence is carried in the **amplitude envelope** of the carrier. A standard AM spectrum consists of a carrier $f_c$ and two sidebands ($f_c - f_m$ and $f_c + f_m$). In commercial AM broadcasting ($535\text{–}1605\text{ kHz}$), channel bandwidth is $9\text{ kHz}$ under Philippine National Telecommunications Commission (NTC) allocations (with $36\text{ kHz}$ or four-channel spacing between adjacent local stations, e.g., $630\text{ kHz}$, $666\text{ kHz}$, $702\text{ kHz}$) and $10\text{ kHz}$ under international/FCC standards.
- **Frequency Modulation (FM):** The intelligence is carried in **instantaneous frequency variations** ($\pm \Delta f$) around the center carrier frequency $f_c$, while the carrier amplitude remains constant ($P_T = \text{constant}$). Under commercial FM broadcasting ($88\text{–}108\text{ MHz}$), each channel occupies $200\text{ kHz}$, comprising $\pm 75\text{ kHz}$ maximum frequency deviation ($150\text{ kHz}$ total swing) plus $25\text{ kHz}$ guard bands on both sides to minimize adjacent-channel interference, with $800\text{ kHz}$ ($0.8\text{ MHz}$, or four channels) separating adjacent Philippine stations (e.g., $90.7\text{ MHz}$, $91.5\text{ MHz}$, $92.3\text{ MHz}$).

Because the electromagnetic waves arriving at a receiving antenna are typically only a few microvolts in amplitude and coexist with many competing stations and broadband noise, **amplification** is one of the most critical building blocks inside any radio receiver.

---

### 10.1.2 Review of BJT Amplifier Configurations

Bipolar Junction Transistors (BJTs) are configured in one of three fundamental topologies depending on which terminal is common to both the input and output AC signal paths: **Common-Base (CB)**, **Common-Collector (CC)**, and **Common-Emitter (CE)**. Table 10.1 summarizes their small-signal performance characteristics.

| Parameter | Common-Base (CB) | Common-Collector (CC) | Common-Emitter (CE) |
| :--- | :---: | :---: | :---: |
| **Voltage Gain ($A_V$)** | **High (H)** | Low (L) | Moderate (M) |
| **Current Gain ($A_I$)** | Low (L) | **High (H)** | Moderate (M) |
| **Power Gain ($A_P$)** | Moderate (M) | Low (L) | **High (H)** |
| **Input Impedance ($Z_{\text{in}}$)** | Low (L) | High (H) | Moderate (M) |
| **Output Impedance ($Z_{\text{out}}$)** | High (H) | Low (L) | Moderate (M) |
| **Phase Shift** | $0^\circ$ | $0^\circ$ | $180^\circ$ |

Among the three configurations, the **Common-Emitter (CE)** amplifier is the workhorse of general-purpose and receiver amplifier stages because it provides the **highest power gain ($A_P$)** along with balanced, moderate voltage gain, current gain, input impedance, and output impedance. Its only notable characteristic is a $180^\circ$ phase inversion between input and output signals.

> [!TIP] Instructor Note — Memorizing the BJT Configuration Table
> Notice the dominant parameter for each configuration using the first letter of its common terminal:
> - **C**ommon **B**ase (`B` $\to$ *Boltahe* / Voltage): highest **voltage gain ($A_V$)**.
> - **C**ommon **C**ollector (`C` $\to$ *Current*): highest **current gain ($A_I$)**.
> - **C**ommon **E**mitter (`E` $\to$ *Enerhiya* / Power): highest **power gain ($A_P$)**.
>
> Arrange the columns alphabetically (**CB**, **CC**, **CE**) and read down the diagonal for the dominant gains ($H, H, H$), while recalling the impedance/gain symmetry (`H` opposite `L`, `M` filling the remaining slots) and the phase shifts ($0^\circ$, $0^\circ$, $180^\circ$).

---

### 10.1.3 Common-Emitter Voltage-Divider Bias (CE-VDB) Amplifier

To operate reliably in a receiver, a CE amplifier must be properly biased so that its gain remains stable against transistor $\beta$ variations and temperature changes. The **Voltage-Divider Bias (VDB)** topology, shown in Figure 10.1, is the standard circuit used to achieve this stability.

![Figure 10.1: Common-Emitter Voltage-Divider Bias (VDB) Amplifier](module-10-figures/fig-10-1-ce-vdb-amplifier.svg)

#### DC Biasing and $Q$-Point Placement

In **DC analysis**, all capacitors act as **open circuits**, isolating the DC biasing core ($V_{CC}$, $R_1$, $R_2$, $R_C$, $R_E$, and the NPN transistor) from the AC input source $V_{\text{in}}$ and load resistor $R_L$. The voltage divider formed by $R_1$ and $R_2$ sets a fixed base voltage $V_B$, provided the stiff voltage-divider condition is satisfied:

$$\beta R_E \ge 10 R_2$$

When this condition holds, the base current loading is negligible, and the DC currents are determined sequentially:

$$I_C = \beta I_B, \qquad I_E = I_C + I_B \approx I_C$$

Once the DC emitter current $I_E$ is known, the transistor's **dynamic AC emitter resistance** $r'_e$ is calculated as:

$$r'_e = \frac{26\text{ mV}}{I_E}$$

The DC biasing network establishes the **quiescent operating point ($Q$-point)** along the DC load line plotted on the collector characteristic curves ($I_C$ vs. $V_{CE}$). The DC load line spans from **cutoff** ($V_{CE,\text{cutoff}}$, where $I_C \approx 0$ and the transistor is **OFF**) to **saturation** ($I_{C,\text{sat}}$, where $V_{CE} \approx 0\text{ V}$ and the transistor is fully **ON**). Between these extremes lies the **active region**, where linear amplification occurs.

> [!IMPORTANT] Centering the $Q$-Point to Prevent Distortion
> For undistorted linear amplification, the $Q$-point must be placed near the **center of the active region** along the DC load line. If the $Q$-point is placed too high (near $I_{C,\text{sat}}$), the positive half-cycle of the collector current clips at saturation; if placed too low (near $V_{CE,\text{cutoff}}$), the negative half-cycle clips at cutoff. Both cases introduce severe nonlinear distortion to the signal.

#### Coupling and Bypass Capacitors in AC Analysis

In **AC analysis** at midband operating frequencies, the DC supply $V_{CC}$ is treated as an AC ground, and all three capacitors act as **short circuits**:

1. **Input Coupling Capacitor ($C_1$):** Passes the AC input signal $V_{\text{in}}$ into the base while blocking DC bias voltages from leaking back into the signal source.
2. **Output Coupling Capacitor ($C_2$):** Passes the amplified AC collector signal to the load $R_L$ while blocking the collector's DC voltage from reaching the load.
3. **Emitter Bypass Capacitor ($C_3$):** Connected in parallel with $R_E$, $C_3$ shorts the emitter to AC ground. Without $C_3$, $R_E$ would remain in the AC path and severely reduce voltage gain; with $C_3$ bypassing $R_E$, the emitter is effectively common to both input and output, yielding the midband voltage gain:

$$A_V = \frac{R_C \parallel R_L}{r'_e}$$

> [!TIP] Instructor Note — The "Giant vs. Dwarf" Analogy for Capacitors and Inductors
> A simple way to remember how reactive components treat AC versus DC is to picture **AC as a giant** and **DC as a dwarf**:
> - **Capacitor ("River" Analogy):** Think of the gap between capacitor plates as a wide *river*. The **AC giant** can step right across the river (**allows AC**), whereas the **DC dwarf** cannot cross (**blocks DC**).
> - **Inductor ("Tunnel" Analogy):** Think of a coiled inductor as a low *tunnel*. The **DC dwarf** walks easily through the tunnel (**allows DC**), whereas the **AC giant** cannot fit inside (**blocks AC**).

---

### 10.1.4 Motivation for Tuned RF and IF Amplifiers

A standard RC-coupled CE-VDB amplifier exhibits a broad, flat-topped bandpass frequency response designed to amplify a wide range of audio or low-frequency (LF) signals uniformly. While ideal for audio stages, a wideband amplifier is unsuitable at the front end of a radio receiver.

A receiving antenna intercepts electromagnetic waves from **all** transmitters operating across the spectrum simultaneously, along with atmospheric and thermal noise. If the front-end amplifier has a wide, unselective passband, it will amplify desired and undesired stations alike, causing severe interference and overloading subsequent stages. Therefore, RF and IF amplifier stages in radio receivers replace or supplement broadband resistive loads with **tuned $LC$ resonant circuits** (parallel inductor-capacitor networks). By resonating at a specific desired frequency $f_R$, tuned amplifiers selectively boost only the target channel while rejecting out-of-band signals.

---

## 10.2 Receiver Functions and Performance Parameters

### 10.2.1 The Four Basic Functions of a Radio Receiver

Every radio receiver, regardless of complexity, performs four fundamental functions in strict chronological order:

1. **Selection:** The ability of the receiver to select a particular station's carrier frequency from among all other station frequencies simultaneously appearing at the receiving antenna. For example, in the $88\text{–}108\text{ MHz}$ commercial FM band, the receiver must isolate a desired station (e.g., $90.7\text{ MHz}$) while rejecting neighboring broadcasts (e.g., $91.9\text{ MHz}$, $101.1\text{ MHz}$, $101.9\text{ MHz}$).
2. **Reception:** The physical process that occurs when the transmitted electromagnetic wave (EMW) passes across the receiver antenna and induces a corresponding RF voltage across the antenna terminals.
3. **Detection (Demodulation):** The action of separating the low-frequency (audio or baseband) intelligence ($f_m$) from the high-frequency RF carrier ($f_c$) and sideband structure.
4. **Reproduction:** The action of converting the recovered electrical baseband signal (with amplitude $\pm E_m$ and period $T = 1/f_m$) back into acoustic sound waves via a speaker—or into text, images, or video—so that it can be interpreted by the human user.

> [!TIP] Instructor Note — Mnemonic for Receiver Functions (`SRDR`)
> Remember the four functions in their exact chronological order using **"Senior Doctor" (`S-R-D-R`)**:
> **S**election $\to$ **R**eception $\to$ **D**etection $\to$ **R**eproduction.
> You cannot reproduce or detect a signal before it is selected and received.

---

### 10.2.2 Overview of Receiver Performance Parameters

To evaluate and compare how well a receiver performs its four functions, engineers use nine standard performance parameters, easily remembered by the mnemonic **`SSS-BAND-FIN`**:

1. **S**electivity
2. **S**hape Factor ($SF$)
3. **S**ensitivity
4. **B**andwidth Improvement ($BI$)
5. **N**oise Figure Improvement ($NFI$)
6. **D**ynamic Range ($DR$)
7. **F**idelity
8. **I**nsertion Loss ($IL$)
9. **N**oise Temperature Equivalent ($T_{\text{eq}}$)

---

### 10.2.3 Selectivity, Quality Factor ($Q$), and Bandwidth ($\text{BW}$)

**Selectivity** is the measure of a receiver's ability to accept a given band of frequencies and reject all others—that is, the extent to which it can differentiate between the desired information signal and disturbances or competing signals at other frequencies.

Selectivity is directly governed by the **Quality Factor ($Q$)** of the tuned $LC$ circuits used in the receiver. By definition, $Q$ is the dimensionless ratio of inductive reactance to circuit resistance at resonance:

$$Q = \frac{X_L}{R} = \frac{2\pi f_R L}{R}$$

where $f_R$ is the resonant frequency in hertz ($\text{Hz}$), $L$ is the inductance in henries ($\text{H}$), and $R$ is the total series resistance of the coil/tank in ohms ($\Omega$). For a parallel $LC$ tank circuit, the resonant frequency is given by:

$$f_R = \frac{1}{2\pi \sqrt{LC}}$$

The resonant frequency, quality factor, and $-3\text{ dB}$ (half-power) **bandwidth ($\text{BW}$)** are linked by the fundamental relation:

$$f_R = Q \cdot \text{BW} \qquad \Longleftrightarrow \qquad \text{BW} = \frac{f_R}{Q}$$

On a tuned circuit's selectivity curve (attenuation vs. frequency), the peak response at $f_R$ is normalized to $0\text{ dB}$, and the $-3\text{ dB}$ half-power points define the lower cutoff frequency $f_1$ ($\text{LSF}$) and upper cutoff frequency $f_2$ ($\text{USF}$):

$$\text{BW} = f_2 - f_1 = \text{USF} - \text{LSF}$$

$$\text{LSF} = f_R - \frac{\text{BW}}{2}, \qquad \text{USF} = f_R + \frac{\text{BW}}{2}$$

> [!TIP] Instructor Note — "From Cubao" & High-$Q$ Trade-off
> Memorize $f_R = Q \cdot \text{BW}$ as **"from Cubao"** ($f_R = Q \cdot \text{BW}$). Rearranging gives $\uparrow Q = \frac{f_R}{\text{BW}\downarrow}$:
> - **High-$Q$ tuned circuits** produce a **narrow bandwidth**, making the receiver **highly selective** ("choosy") so only the desired signal passes.
> - **Low-$Q$ tuned circuits** produce a **wide bandwidth**, allowing adjacent stations and excess noise to enter.
>
> Improved selectivity in practical receivers is achieved either by **cascading tuned circuits** (as in a TRF receiver, where 1, 2, and 3 cascaded tanks progressively narrow the passband) or by using **crystal or mechanical filters**.

#### Worked Example 10.1: Tuned Circuit Resonant Frequency, $Q$, Bandwidth, LSF, and USF

**Problem:** Assume that a $10\ \mu\text{H}$ coil with a resistance of $20\ \Omega$ is connected in parallel with a $101.4\text{ pF}$ variable capacitor. Determine: (a) the resonant frequency $f_R$, (b) the quality factor $Q$, (c) the bandwidth $\text{BW}$, (d) the lower side frequency $\text{LSF}$, and (e) the upper side frequency $\text{USF}$.

**Given:**
- $L = 10\ \mu\text{H} = 10 \times 10^{-6}\text{ H}$
- $R = 20\ \Omega$
- $C = 101.4\text{ pF} = 101.4 \times 10^{-12}\text{ F}$

**Solution:**

**(a) Resonant Frequency ($f_R$):**
Notice that $f_R = Q \cdot \text{BW}$ cannot be used yet because both $Q$ and $\text{BW}$ are unknown. Instead, we compute $f_R$ directly from $L$ and $C$:
$$f_R = \frac{1}{2\pi \sqrt{LC}} = \frac{1}{2\pi \sqrt{(10 \times 10^{-6}\text{ H})(101.4 \times 10^{-12}\text{ F})}}$$
$$f_R = \frac{1}{2\pi \sqrt{1.014 \times 10^{-15}}} = \frac{1}{2\pi (3.1843 \times 10^{-8})} \approx \mathbf{5.00\text{ MHz}}$$

**(b) Quality Factor ($Q$):**
Using $f_R = 5\text{ MHz}$:
$$Q = \frac{X_L}{R} = \frac{2\pi f_R L}{R} = \frac{2\pi (5 \times 10^6\text{ Hz})(10 \times 10^{-6}\text{ H})}{20\ \Omega} = \frac{314.16\ \Omega}{20\ \Omega} = \mathbf{15.71}$$
*(Note: $Q$ is unitless because $Q = f_R / \text{BW}$ is a ratio of $\text{Hz}/\text{Hz}$.)*

**(c) Bandwidth ($\text{BW}$):**
$$\text{BW} = \frac{f_R}{Q} = \frac{5 \times 10^6\text{ Hz}}{15.71} = \mathbf{318.27\text{ kHz}}$$

**(d) Lower Side Frequency ($\text{LSF}$):**
$$\text{LSF} = f_R - \frac{\text{BW}}{2} = 5\text{ MHz} - \frac{318.27\text{ kHz}}{2} = 5\text{ MHz} - 0.1591\text{ MHz} = \mathbf{4.84\text{ MHz}}$$

**(e) Upper Side Frequency ($\text{USF}$):**
$$\text{USF} = f_R + \frac{\text{BW}}{2} = 5\text{ MHz} + \frac{318.27\text{ kHz}}{2} = 5\text{ MHz} + 0.1591\text{ MHz} = \mathbf{5.16\text{ MHz}}$$

*(Check: $\text{USF} - \text{LSF} = 5.16\text{ MHz} - 4.84\text{ MHz} = 0.32\text{ MHz} \approx 318.27\text{ kHz} = \text{BW}$.)*

---

### 10.2.4 Shape Factor ($SF$)

While the $-3\text{ dB}$ bandwidth indicates the passband width, it does not describe how steeply the filter attenuates frequencies just outside the passband. **Shape Factor ($SF$)** is a measure of the steepness of the selectivity curve's skirts (skirt selectivity). It is defined as the ratio of the $60\text{-dB}$-down bandwidth to the $6\text{-dB}$-down bandwidth of a tuned circuit or filter, as illustrated in Figure 10.2:

$$SF = \frac{\text{BW}_{60\text{ dB}}}{\text{BW}_{6\text{ dB}}} = \frac{f_4 - f_3}{f_2 - f_1}$$

where $f_1, f_2$ are the $-6\text{ dB}$ cutoff frequencies and $f_3, f_4$ are the $-60\text{ dB}$ cutoff frequencies.

![Figure 10.2: Receiver Selectivity Curve and Shape Factor (SF)](module-10-figures/fig-10-2-selectivity-shape-factor.svg)

An **ideal ("brick-wall") selectivity curve** has vertical skirts, meaning $f_3 = f_1$ and $f_4 = f_2$, which yields an ideal shape factor of **$SF = 1.0$**. Practical receivers exhibit flared skirts with $SF > 1.0$; the closer $SF$ is to $1.0$, the steeper the skirts and the better the adjacent-channel rejection.

#### Worked Example 10.2: Shape Factor Calculation

**Problem:** Assume the $60\text{-dB}$ bandwidth of a receiver filter is $12\text{ kHz}$ and the $6\text{-dB}$ bandwidth is $3\text{ kHz}$. Determine the Shape Factor.

**Solution:**
$$SF = \frac{\text{BW}_{60\text{ dB}}}{\text{BW}_{6\text{ dB}}} = \frac{12\text{ kHz}}{3\text{ kHz}} = \mathbf{4.0}$$

---

### 10.2.5 Sensitivity

**Sensitivity** is the ability of a receiver to pick up weak input signals and amplify them to produce a usable output. Sensitivity is fundamentally a **function of receiver gain**—higher overall gain allows the receiver to detect weaker antenna voltages. Typical sensitivity benchmarks for commercial broadcast receivers are:

- **FM Receivers:** $5\text{ to }10\ \mu\text{V}$ (characterized by high selectivity and strong noise immunity).
- **AM Receivers:** $100\ \mu\text{V}$ or more (often described as highly sensitive to weak amplitude changes, though more susceptible to amplitude noise).

---

### 10.2.6 Bandwidth Improvement ($BI$) and Noise Figure Improvement ($NFI$)

Thermal noise power generated within a receiver stage is directly proportional to its operating bandwidth:

$$P_n = k T B$$

where $k = 1.38 \times 10^{-23}\text{ J/K}$ is Boltzmann's constant, $T$ is absolute temperature in kelvin ($\text{K}$), and $B$ is the receiver bandwidth in hertz ($\text{Hz}$). Reducing the bandwidth as the signal moves from the wideband RF front end to the narrower Intermediate Frequency (IF) stage directly reduces the noise power passed to the detector.

**Bandwidth Improvement ($BI$)** is the noise reduction ratio achieved by narrowing the bandwidth from the RF stage to the IF stage:

$$BI = \frac{\text{BW}_{\text{RF}}}{\text{BW}_{\text{IF}}}$$

Expressing this improvement in decibels yields the **Noise Figure Improvement ($NFI$)**:

$$NFI = NF_{\text{improvement}} = 10 \log_{10}(BI) = 10 \log_{10}\left(\frac{\text{BW}_{\text{RF}}}{\text{BW}_{\text{IF}}}\right)$$

> [!IMPORTANT] Noise Figure ($NF$) vs. Noise Figure Improvement ($NFI$)
> Recall that the **Noise Figure ($NF$)** of an amplifier or network is the ratio of input signal-to-noise ratio to output signal-to-noise ratio, $NF = \frac{(S/N)_{\text{in}}}{(S/N)_{\text{out}}}$, which measures signal degradation.
> - For **Noise Figure ($NF$):** the **lower** the value, the **better** (less degradation).
> - For **Noise Figure Improvement ($NFI$):** the **higher** the value, the **better** (greater noise reduction from bandwidth narrowing).

#### Worked Example 10.3: Noise Figure Improvement

**Problem:** Determine the noise figure improvement ($NFI$) for a receiver with $\text{BW}_{\text{RF}} = 200\text{ kHz}$ and $\text{BW}_{\text{IF}} = 10\text{ kHz}$.

**Solution:**
1. Compute the Bandwidth Improvement ($BI$):
   $$BI = \frac{\text{BW}_{\text{RF}}}{\text{BW}_{\text{IF}}} = \frac{200\text{ kHz}}{10\text{ kHz}} = 20$$
2. Convert to Noise Figure Improvement ($NFI$) in decibels:
   $$NFI = 10 \log_{10}(20) = \mathbf{13.01\text{ dB}}$$

---

### 10.2.7 Dynamic Range ($DR$)

**Dynamic Range ($DR$)** is the difference in decibels between the minimum input signal level necessary to discern a signal (the receiver's **sensitivity** or noise-floor threshold) and the maximum input level that will overdrive the receiver, causing nonlinear distortion or blocking. Equivalently, it defines the **useful input power or voltage range** of the receiver, as depicted in Figure 10.3.

![Figure 10.3: Receiver Dynamic Range (DR)](module-10-figures/fig-10-3-dynamic-range.svg)

In terms of voltage and power, dynamic range is given by:

$$DR_{\text{dB}} = 20 \log_{10}\left(\frac{V_{\max,\text{input}}}{\text{Sensitivity}_{\text{Volts}}}\right), \qquad DR_{\text{dB}} = 10 \log_{10}\left(\frac{P_{\max}}{P_{\min}}\right)$$

#### Worked Example 10.4: Maximum Allowable Input Power

**Problem:** A receiver has a dynamic range of $85\text{ dB}$ and a sensitivity (threshold) of $1.5\text{ nW}$. Determine the maximum allowable input signal power $P_{\max}$.

**Given:**
- $DR_{\text{dB}} = 85\text{ dB}$
- $P_{\min} = 1.5\text{ nW} = 1.5 \times 10^{-9}\text{ W}$

**Solution:**
$$DR_{\text{dB}} = 10 \log_{10}\left(\frac{P_{\max}}{P_{\min}}\right)$$
$$85 = 10 \log_{10}\left(\frac{P_{\max}}{1.5 \times 10^{-9}\text{ W}}\right)$$
$$8.5 = \log_{10}\left(\frac{P_{\max}}{1.5 \times 10^{-9}\text{ W}}\right)$$
$$P_{\max} = (1.5 \times 10^{-9}\text{ W}) \times 10^{8.5} = (1.5 \times 10^{-9})(3.1623 \times 10^{8}) = 0.47434\text{ W} = \mathbf{474.34\text{ mW}}$$

Thus, the receiver operates linearly without distortion for input powers between $1.5\text{ nW}$ and $474.34\text{ mW}$.

#### Worked Example 10.5: Blocking Dynamic Range in Voltage

**Problem:** A receiver has a sensitivity of $0.6\ \mu\text{V}$ and a blocking dynamic range of $60\text{ dB}$. What is the strongest signal that can be present along with a $0.6\ \mu\text{V}$ signal without blocking taking place?

**Given:**
- $\text{Sensitivity}_{\text{Volts}} = V_{\min} = 0.6\ \mu\text{V}$
- $DR_{\text{dB}} = 60\text{ dB}$

**Solution:**
$$DR_{\text{dB}} = 20 \log_{10}\left(\frac{V_{\max}}{V_{\min}}\right)$$
$$60 = 20 \log_{10}\left(\frac{V_{\max}}{0.6\ \mu\text{V}}\right)$$
$$3 = \log_{10}\left(\frac{V_{\max}}{0.6\ \mu\text{V}}\right)$$
$$V_{\max} = (0.6\ \mu\text{V}) \times 10^3 = 600\ \mu\text{V} = \mathbf{0.6\text{ mV}}$$

---

### 10.2.8 Fidelity, Insertion Loss ($IL$), and Equivalent Noise Temperature ($T_{\text{eq}}$)

- **Fidelity:** The measure of a communication system's ability to produce, at the receiver output, an **exact replica of the original source information**. For example, if a $1\text{ kHz}$, $5\text{ V}_{\text{pp}}$ audio tone is transmitted, high fidelity requires that the demodulated output reproduce that same $1\text{ kHz}$ waveform without amplitude, frequency, or phase distortion.
- **Insertion Loss ($IL$):** The ratio of the power transferred to the load ($P_{\text{out}}$) to the power at the source ($P_{\text{in}}$), expressed in decibels:
  $$IL = 10 \log_{10}\left(\frac{P_{\text{out}}}{P_{\text{in}}}\right)$$
  Because practical transmission lines, filters, and coupling networks dissipate power ($P_{\text{out}} < P_{\text{in}}$), $10 \log_{10}(P_{\text{out}}/P_{\text{in}})$ yields a negative decibel value representing signal attenuation along the path.
- **Equivalent Noise Temperature ($T_{\text{eq}}$):** A parameter commonly used in low-noise RF and satellite receivers to express the internal noise contribution of a receiver or amplifier as an equivalent thermal noise temperature referenced to standard room temperature $T_0 = 290\text{ K}$:
  $$T_{\text{eq}} = 290(F - 1) \qquad \Longleftrightarrow \qquad F = \frac{T_{\text{eq}}}{290} + 1$$
  where $F$ is the linear noise factor ($F = 10^{NF_{\text{dB}}/10}$). A lower $T_{\text{eq}}$ corresponds to a quieter, higher-performance receiver front end.

---

## 10.3 Tuned Radio Frequency (TRF) Receivers

Before the widespread adoption of frequency-conversion architectures, early radio reception relied on the **Tuned Radio Frequency (TRF)** receiver. A TRF receiver amplifies and filters the incoming radio-frequency (RF) signal directly at its transmitted carrier frequency prior to demodulation, without performing any intermediate frequency translation.

### 10.3.1 Architecture and the ARDAS Block Diagram

The functional architecture of a TRF receiver is compactly remembered through the mnemonic **ARDAS**: **A**ntenna, **R**F Amplifier, **D**etector, **A**udio Amplifier, and **S**peaker.

![Figure 10.4: Tuned Radio Frequency (TRF) Receiver Block Diagram (ARDAS)](module-10-figures/fig-10-4-trf-block.svg)

Each stage in Figure 10.4 performs a distinct signal-processing role:

1. **Antenna (A):** Intercepts radiated electromagnetic waves across the RF spectrum and converts them into weak induced voltages fed to the receiver input.
2. **RF Amplifier (R):** Consists of one or more cascaded tuned amplifier stages (e.g., 1st RF Amplifier, 2nd RF Amplifier) that select the desired carrier frequency $f_r$ and boost the weak signal amplitude above the noise floor. All tuned stages share a **ganged tuning** mechanism so they track the same resonant frequency simultaneously.
3. **Detector (D):** Demodulates the amplified RF carrier to recover the original baseband modulating signal (audio or intelligence).
4. **Audio Amplifier (A):** Amplifies the low-level baseband audio signal to a power level sufficient to drive the output transducer.
5. **Speaker (S):** Converts the amplified electrical audio signal back into acoustic waves.

> [!TIP] Instructor Note
> Use the **ARDAS** mnemonic (**A**ntenna $\rightarrow$ **R**F Amp $\rightarrow$ **D**etector $\rightarrow$ **A**udio Amp $\rightarrow$ **S**peaker) to anchor the signal flow of a TRF receiver. Notice that there is **no mixer** and **no local oscillator**—every RF stage operates directly at the incoming station frequency $f_r$.

### 10.3.2 Simplified Circuit Implementation

To improve selectivity, a practical TRF receiver cascades multiple parallel $LC$ tank circuits between successive RF amplifier stages, as illustrated in the simplified schematic of Figure 10.5.

![Figure 10.5: TRF Receiver Simplified Circuit](module-10-figures/fig-10-5-trf-circuit.svg)

In Figure 10.5:
- The antenna couples into the primary parallel $LC$ tank circuit ($L_1 C_1$), which provides initial band-limiting before the first RF amplifier.
- Additional $LC$ tank stages ($L_2 C_2$, and up to three or four cascaded tanks in multi-stage designs) are placed after each RF amplifier stage. As more tuned circuits are cascaded, the overall selectivity curve narrows around $f_r$, rejecting adjacent-channel interference.
- All variable tuning capacitors ($C_1, C_2, \dots$) are **mechanically ganged** on a common shaft so that turning a single tuning knob shifts the resonant frequency of every tank circuit in unison.
- Following the final RF stage, a semiconductor **diode detector** rectifies the AM envelope, while the shunt filter capacitor $C_f$ (paired with a load resistor) removes the residual RF carrier component, passing only the audio envelope to the **AF amplifier** and **speaker**.

### 10.3.3 Advantages and Disadvantages of the TRF Receiver

#### Advantages
1. **Good Sensitivity:** Because multiple cascaded RF amplifiers boost the incoming signal directly at the front end, the TRF receiver readily picks up weak signals.
2. **Simple Circuitry:** Eliminating frequency-conversion stages (no mixer or local oscillator) keeps the hardware architecture straightforward and inexpensive to construct.

#### Disadvantages
Despite its simplicity, the TRF receiver suffers from three fundamental limitations that restrict its use in modern wideband communications:

1. **Poor Selectivity (Bandwidth Variation Across the Tuning Band):**
   The bandwidth of a single tuned $LC$ circuit is governed by its resonant frequency $f_r$ and quality factor $Q$:
   $$f_r = Q \cdot \text{BW} \implies \text{BW} = \frac{f_r}{Q}$$
   Because the coil's quality factor $Q = \frac{X_L}{R} = \frac{2\pi f_r L}{R}$ does not remain constant in exact proportion to $f_r$ over a wide frequency range—and because a practical filter is designed around a fixed nominal $Q$—the passband $\text{BW}$ widens substantially at the high end of the band and narrows at the low end. Consequently, a TRF receiver cannot maintain a uniform $10\text{ kHz}$ AM channel bandwidth across the entire commercial broadcast band ($535\text{ kHz}$ to $1605\text{ kHz}$).
2. **Instability:**
   Cascading multiple high-gain RF amplifier stages all tuned to the *exact same* radio frequency creates a high risk of regenerative feedback through parasitic inter-electrode capacitances and stray coupling. This feedback often causes the RF section to break into unwanted **self-oscillation**.
3. **Requires Multi-Stage Tuning (Tracking):**
   Tuning to a new station requires adjusting multiple $LC$ tank circuits simultaneously. Achieving exact **tracking**—keeping $L_1 C_1 = L_2 C_2 = \dots$ identical across the entire tuning range—is mechanically and electrically difficult; slight component tolerances cause mistuning, gain loss, and distorted frequency response.

> [!IMPORTANT]
> **Why TRF Fails at Wideband Reception:** As $f_r$ increases across a broadcast band, a constant-$Q$ tuned circuit produces a proportionally wider bandwidth ($\text{BW} = f_r / Q$). At the high end of the AM band, the passband spills into adjacent stations; if $Q$ is raised to fix the high end, the low-end passband becomes too narrow and clips the desired audio sidebands.

### 10.3.4 Worked Examples: $Q$-Factor, Selectivity, and Bandwidth Variation

#### Example 10.3.1: Tuned Circuit Resonant Frequency, $Q$-Factor, Bandwidth, and Side Frequencies
Assume that a $10\text{ }\mu\text{H}$ coil with a resistance of $20\text{ }\Omega$ is connected in parallel with a $101.4\text{ pF}$ variable capacitor. Determine:
1. The resonant frequency $f_R$,
2. The quality factor $Q$,
3. The bandwidth $\text{BW}$, and
4. The lower side frequency ($\text{LSF}$) and upper side frequency ($\text{USF}$).

**Solution:**

**Given:**
$$L = 10\text{ }\mu\text{H} = 10 \times 10^{-6}\text{ H}, \qquad R = 20\text{ }\Omega, \qquad C = 101.4\text{ pF} = 101.4 \times 10^{-12}\text{ F}$$

**Step 1: Resonant Frequency ($f_R$)**  
We cannot use $f_R = Q \cdot \text{BW}$ yet because both $Q$ and $\text{BW}$ are unknown. Instead, we compute $f_R$ directly from the $LC$ tank parameters:
$$f_R = \frac{1}{2\pi\sqrt{LC}} = \frac{1}{2\pi\sqrt{(10 \times 10^{-6}\text{ H})(101.4 \times 10^{-12}\text{ F})}}$$
$$f_R = \frac{1}{2\pi\sqrt{1.014 \times 10^{-15}}} \approx 5.00\text{ MHz}$$

**Step 2: Quality Factor ($Q$)**  
Using the inductive reactance at resonance, $X_L = 2\pi f_R L$:
$$Q = \frac{X_L}{R} = \frac{2\pi f_R L}{R} = \frac{2\pi(5 \times 10^{6}\text{ Hz})(10 \times 10^{-6}\text{ H})}{20\text{ }\Omega} \approx 15.71$$
*(Note: $Q = \frac{f_R}{\text{BW}}$ is a ratio of two frequencies in $\text{Hz}$, confirming that $Q$ is unitless.)*

**Step 3: Bandwidth ($\text{BW}$)**  
Rearranging $f_R = Q \cdot \text{BW}$:
$$\text{BW} = \frac{f_R}{Q} = \frac{5 \times 10^{6}\text{ Hz}}{15.71} \approx 318.27\text{ kHz}$$

**Step 4: Lower and Upper Side Frequencies ($\text{LSF}$ and $\text{USF}$)**  
The passband is centered at $f_R$, with half of the bandwidth extending below $f_R$ and half above $f_R$:
$$\text{LSF} = f_R - \frac{\text{BW}}{2} = 5\text{ MHz} - \frac{318.27\text{ kHz}}{2} = 5000\text{ kHz} - 159.135\text{ kHz} \approx 4.84\text{ MHz}$$
$$\text{USF} = f_R + \frac{\text{BW}}{2} = 5\text{ MHz} + \frac{318.27\text{ kHz}}{2} = 5000\text{ kHz} + 159.135\text{ kHz} \approx 5.16\text{ MHz}$$
As a verification check: $\text{USF} - \text{LSF} = 5.16\text{ MHz} - 4.84\text{ MHz} = 0.32\text{ MHz} \approx 318.27\text{ kHz} = \text{BW}$.

---

#### Example 10.3.2: TRF Bandwidth Variation Across the AM Commercial Broadcast Band ($Q = 54$)
For an AM commercial broadcast band receiver with an input filter quality factor of $Q = 54$, determine the bandwidth at the low end and high end of the RF section. Then evaluate the effect of adjusting $Q$ to achieve a standard $10\text{ kHz}$ bandwidth at the high end.

**Solution:**

**Given:**
- AM commercial broadcast band: $535\text{ kHz}$ to $1605\text{ kHz}$
- Input filter quality factor: $Q = 54$
- Standard AM channel bandwidth: $\text{BW}_{\text{std}} = 10\text{ kHz}$ (international standard; $9\text{ kHz}$ is used in Philippine AM broadcasting)

**Step 1: Bandwidth at the Low End ($f_R = 540\text{ kHz}$)**  
Because a standard $10\text{ kHz}$ AM channel occupies $\pm 5\text{ kHz}$ around its carrier, the lowest valid carrier frequency starting from $535\text{ kHz}$ is $535\text{ kHz} + 5\text{ kHz} = 540\text{ kHz}$ (spanning $535\text{ kHz}$ to $545\text{ kHz}$):
$$\text{BW}_{\text{low}} = \frac{f_{R,\text{low}}}{Q} = \frac{540\text{ kHz}}{54} = 10\text{ kHz}$$
At the low end of the band, $Q = 54$ yields the exact $10\text{ kHz}$ standard bandwidth.

**Step 2: Bandwidth at the High End ($f_R = 1600\text{ kHz}$)**  
Similarly, stepping $5\text{ kHz}$ inward from the upper band edge of $1605\text{ kHz}$ places the highest carrier at $1605\text{ kHz} - 5\text{ kHz} = 1600\text{ kHz}$:
$$\text{BW}_{\text{high}} = \frac{f_{R,\text{high}}}{Q} = \frac{1600\text{ kHz}}{54} \approx 29.63\text{ kHz} \approx 30\text{ kHz}$$
*(Note: The lecture notes round this as $29.67\text{ kHz} \cong 30\text{ kHz}$.)*  
With a $30\text{ kHz}$ passband centered at $1600\text{ kHz}$, the filter passes frequencies from $1585\text{ kHz}$ to $1615\text{ kHz}$ ($15\text{ kHz}$ on each side), admitting adjacent-channel signals and out-of-band noise.

**Step 3: Adjusting $Q$ for the High End and Its Effect on the Low End**  
To restore the required $\text{BW} = 10\text{ kHz}$ at $f_{R,\text{high}} = 1600\text{ kHz}$, the quality factor must be increased to:
$$Q_{\text{new}} = \frac{f_{R,\text{high}}}{\text{BW}_{\text{std}}} = \frac{1600\text{ kHz}}{10\text{ kHz}} = 160$$
However, if $Q_{\text{new}} = 160$ is used when tuning to the low end ($f_{R,\text{low}} = 540\text{ kHz}$):
$$\text{BW}_{\text{low,new}} = \frac{f_{R,\text{low}}}{Q_{\text{new}}} = \frac{540\text{ kHz}}{160} = 3.375\text{ kHz} \quad (\text{approx. } 3.33\text{ kHz in lecture notes})$$
Because $3.375\text{ kHz} \ll 10\text{ kHz}$, the passband becomes far too narrow at the low end, severing the upper and lower sidebands of the desired AM signal and degrading audio fidelity. Thus, a TRF receiver would require continuously varying $Q$ at every station—demonstrating why the TRF architecture is impractical for wideband reception.

---

## 10.4 Superheterodyne Receivers

To overcome the bandwidth variation, instability, and multi-stage tracking problems of the TRF receiver, **Major Edwin Armstrong** invented the **superheterodyne receiver** *(note: some slide decks misprint his first name as "Edward")*. The defining principle of the superheterodyne architecture is **frequency down-conversion**: regardless of which incoming RF station frequency $f_s$ is selected, the receiver translates it to a **constant, fixed lower frequency**—called the **Intermediate Frequency (IF)**—before performing high-gain amplification and demodulation. Because the IF amplifier operates at a single fixed frequency, its tuned circuits can be optimized once for sharp, uniform selectivity and high stability across the entire tuning band.

### 10.4.1 AM (ARMIDAS) and FM (ARMILDAS) Block Diagrams

Superheterodyne receivers are the most widely used receiver architecture across AM/FM broadcasting, television, cellular, satellite, radar, and GPS systems. Their stage-by-stage signal flow is captured by two mnemonics: **ARMIDAS** for AM receivers and **ARMILDAS** for FM receivers.

![Figure 10.6: AM Superheterodyne Receiver Block Diagram (ARMIDAS)](module-10-figures/fig-10-6-superhet-am-block.svg)

#### AM Superheterodyne Receiver: ARMIDAS
As shown in Figure 10.6, an AM superheterodyne receiver comprises seven stages (**A-R-M-I-D-A-S**):

1. **Antenna (A):** Picks up all radiated RF signals in the environment and feeds them to the RF section.
2. **RF Amplifier / Pre-selector (R):** Provides initial band-limiting (pre-selection) to reject unwanted **image frequencies**, amplifies weak incoming signals at $f_s$, and improves the overall signal-to-noise ratio ($\text{SNR}$) and sensitivity.
   - *Advantages of including an RF amplifier:* (1) Greater gain and better sensitivity, (2) better signal-to-noise ratio, (3) better selectivity, and (4) improved image-frequency rejection.
3. **Mixer / Converter (M) with Local Oscillator (LO):** Often referred to as the **1st detector** (even though baseband information is not yet extracted here). The mixer combines the incoming RF signal $f_s$ with the **Local Oscillator** frequency $f_{LO}$ in a nonlinear device to down-convert the carrier to the fixed intermediate frequency $f_{IF}$ ($455\text{ kHz}$ for AM).
4. **IF Amplifier (I):** A high-gain, fixed-tuned bandpass amplifier centered at $f_{IF}$. Because $f_{IF}$ never changes, the IF section provides the bulk of the receiver's gain and sharp adjacent-channel selectivity without bandwidth variation.
5. **Detector / Demodulator (D):** Extracts the original baseband modulating signal (envelope) from the amplified IF carrier. In AM receivers, this is typically a diode envelope detector, which also feeds back a DC control voltage for **Automatic Gain Control (AGC)** to prevent strong stations from overloading the IF and RF stages.
6. **Audio Amplifier (A):** Amplifies the recovered baseband audio signal.
7. **Speaker (S):** Converts the amplified electrical audio signal into sound.

#### FM Superheterodyne Receiver: ARMILDAS
An FM superheterodyne receiver follows the same front-end and back-end structure as AM, but inserts a **Limiter (L)** stage between the IF amplifier and the detector, yielding the mnemonic **ARMILDAS**:
$$\text{Antenna} \rightarrow \text{RF Amp} \rightarrow \text{Mixer (with LO)} \rightarrow \text{IF Amp} \rightarrow \textbf{Limiter} \rightarrow \text{Detector (Discriminator)} \rightarrow \text{Audio Amp} \rightarrow \text{Speaker}$$
- **Limiter (L):** Clips amplitude variations (such as atmospheric or impulse noise) from the $10.7\text{ MHz}$ FM IF signal before it reaches the FM detector (discriminator), ensuring that only frequency variations are demodulated.
- **Automatic Frequency Control (AFC):** FM receivers may also include an AFC feedback loop from the discriminator back to the local oscillator to stabilize $f_{LO}$ against frequency drift.

#### Advantages and Disadvantages of the Superheterodyne Receiver
- **Advantages:**
  1. **Good Selectivity:** Fixed-frequency IF stages achieve narrow, uniform passbands with steep skirts across the entire tuning band.
  2. **Sufficient Image-Frequency Rejection:** Combining an RF pre-selector with a well-chosen IF suppresses unwanted image signals.
- **Disadvantages:**
  1. **Moderate Sensitivity** (compared to specialized direct-RF designs with extreme front-end gain, though still very high in practice).
  2. **Complex Circuitry:** Requires additional stages—specifically the mixer, local oscillator, IF amplifier chain, and (for FM) a limiter.

> [!TIP] Instructor Note
> Remember the two superheterodyne mnemonics by contrasting them with TRF (**ARDAS**):
> - **AM Superhet:** **ARMIDAS** (inserts **M**ixer and **I**F Amp between R and D).
> - **FM Superhet:** **ARMILDAS** (adds **L**imiter after I, and D is an FM discriminator).

### 10.4.2 Heterodyning, Mixer Operation, and Ganged Tuning

**Heterodyning** is the process of mixing two frequencies together in a **nonlinear device** (the mixer) to translate a modulated signal from one carrier frequency to another while retaining all originally transmitted information (amplitude, frequency, and phase relationships of the sidebands).

![Figure 10.7: Mixer Heterodyning Process](module-10-figures/fig-10-7-mixer-heterodyning.svg)

As illustrated in Figure 10.7, when the desired RF signal $f_s$ and the local oscillator signal $f_{LO}$ are applied to a nonlinear mixer, four primary frequency components appear at the output:
1. The original RF signal frequency, $f_s$
2. The local oscillator frequency, $f_{LO}$
3. The **sum frequency** (up-conversion), $f_{LO} + f_s$
4. The **difference frequency** (down-conversion), $|f_{LO} - f_s|$

In standard superheterodyne receivers, the IF bandpass filter selects only the **difference frequency** $f_{IF} = |f_{LO} - f_s|$ and rejects $f_s$, $f_{LO}$, and $f_{LO} + f_s$.

#### Ganged Tuning
To keep the mixer output locked onto the fixed $f_{IF}$ regardless of which station $f_s$ the user selects, the RF amplifier's tuned circuit and the local oscillator's tuned circuit are **ganged** together via a single mechanical or electronic control (see Figure 10.6). Turning the tuning dial simultaneously shifts both $f_s$ and $f_{LO}$ so that their difference remains constant at $f_{IF}$.

### 10.4.3 Local Oscillator Injection and Popular IF Values

Depending on whether the local oscillator frequency $f_{LO}$ is set above or below the desired signal frequency $f_s$, two injection modes are defined:

1. **High-Side Injection ($f_{LO} > f_s$):**
   $$f_{IF} = f_{LO} - f_s \implies f_{LO} = f_s + f_{IF}$$
   High-side injection is the standard choice in commercial AM and FM broadcast receivers because it requires a smaller tuning capacitance ratio across the band. For example, in AM broadcasting ($535$–$1605\text{ kHz}$ with $f_{IF} = 455\text{ kHz}$), $f_{LO}$ tunes from $990\text{ kHz}$ to $2060\text{ kHz}$ (a frequency ratio of $\approx 2.08:1$), whereas low-side injection would require $f_{LO}$ to tune from $80\text{ kHz}$ to $1150\text{ kHz}$ (a ratio of $\approx 14.4:1$, which is impractical with a single variable capacitor).

2. **Low-Side Injection ($f_{LO} < f_s$):**
   $$f_{IF} = f_s - f_{LO} \implies f_{LO} = f_s - f_{IF}$$
   Used in specialized high-frequency or microwave receivers where generating a higher $f_{LO}$ is undesirable.

#### Popular Standard Intermediate Frequencies
In standard broadcast engineering and board examinations, the intermediate frequency is treated as a known constant determined by the application:

| Receiver Type | Standard Intermediate Frequency ($f_{IF}$) | Typical RF Band |
| :--- | :--- | :--- |
| **AM Commercial Broadcast** | **$455\text{ kHz}$** | $535\text{ kHz} - 1605\text{ kHz}$ |
| **FM Commercial Broadcast** | **$10.7\text{ MHz}$** | $88\text{ MHz} - 108\text{ MHz}$ |

> [!IMPORTANT]
> Always memorize **$f_{IF,\text{AM}} = 455\text{ kHz}$** and **$f_{IF,\text{FM}} = 10.7\text{ MHz}$**. Problem statements frequently specify only the service (AM or FM) without explicitly stating $f_{IF}$. Unless specified otherwise, standard broadcast receivers use **high-side injection** ($f_{LO} = f_s + f_{IF}$).

---

### 10.4.4 Worked Examples and Seatwork Solutions

#### Example 10.4.1: AM Superheterodyne Tuning Process
Select an AM station at $f_s = 640\text{ kHz}$. Tuning the RF amplifier to the lower end of the AM band simultaneously tunes the local oscillator to $f_{LO} = 1095\text{ kHz}$. Determine all four frequency components produced at the output of the mixer and identify which component is passed by the IF amplifier.

**Solution:**

**Given:**
$$f_s = 640\text{ kHz}, \qquad f_{LO} = 1095\text{ kHz} = 1.095\text{ MHz}$$

**Mixer Output Components:**
1. **Local oscillator frequency:** $f_{LO} = 1095\text{ kHz} = 1.095\text{ MHz}$
2. **AM station carrier frequency:** $f_s = 640\text{ kHz}$
3. **Difference frequency (IF):**
   $$f_{IF} = f_{LO} - f_s = 1095\text{ kHz} - 640\text{ kHz} = 455\text{ kHz}$$
   *(Note: The lecture slide contains a typographical error printing `445-kHz`; the correct arithmetic difference is $455\text{ kHz}$.)*
4. **Sum frequency:**
   $$f_{\text{sum}} = f_{LO} + f_s = 1095\text{ kHz} + 640\text{ kHz} = 1735\text{ kHz} = 1.735\text{ MHz}$$

The IF amplifier is sharply tuned to $455\text{ kHz}$, so it accepts and amplifies the **$455\text{ kHz}$ difference frequency** while rejecting $640\text{ kHz}$, $1.095\text{ MHz}$, and $1.735\text{ MHz}$.

---

#### Example 10.4.2: FM Broadcasting Station Local Oscillator Frequency
An FM signal at $f_s = 107.1\text{ MHz}$ is translated by an FM radio receiver to an intermediate frequency of $f_{IF} = 10.7\text{ MHz}$ for amplification and detection. Determine the required output frequency of the local oscillator, $f_{LO}$ (assuming standard high-side injection).

**Solution:**

**Given:**
$$f_s = 107.1\text{ MHz}, \qquad f_{IF} = 10.7\text{ MHz}$$

**Step 1: Set up the high-side injection heterodyne equation**
$$f_{LO} - f_s = f_{IF}$$

**Step 2: Solve for $f_{LO}$**
$$f_{LO} = f_{IF} + f_s = 10.7\text{ MHz} + 107.1\text{ MHz} = 117.8\text{ MHz}$$

Thus, the local oscillator must be tuned to **$117.8\text{ MHz}$** so that mixing $117.8\text{ MHz}$ with $107.1\text{ MHz}$ produces the constant $10.7\text{ MHz}$ IF.

---

#### Seatwork 10.4.1: Determining the Tuned Station Frequency ($f_s$)
Determine the desired station frequency $f_s$ to which the receiver is tuned for each of the following local oscillator frequencies (assuming standard high-side injection):
1. $f_{LO} = 1085\text{ kHz}$
2. $f_{LO} = 1157\text{ kHz}$
3. $f_{LO} = 1121\text{ kHz}$
4. $f_{LO} = 101.4\text{ MHz}$
5. $f_{LO} = 113.4\text{ MHz}$

**Solutions:**

For high-side injection, $f_{LO} - f_s = f_{IF} \implies f_s = f_{LO} - f_{IF}$.
- Items 1–3 are in the kilohertz range, indicating **AM broadcast** ($f_{IF} = 455\text{ kHz}$).
- Items 4–5 are in the megahertz range, indicating **FM broadcast** ($f_{IF} = 10.7\text{ MHz}$).

1. **Item 1 ($f_{LO} = 1085\text{ kHz}$, AM):**
   $$f_s = 1085\text{ kHz} - 455\text{ kHz} = 630\text{ kHz} \quad (\text{e.g., DZMM})$$

2. **Item 2 ($f_{LO} = 1157\text{ kHz}$, AM):**
   $$f_s = 1157\text{ kHz} - 455\text{ kHz} = 702\text{ kHz}$$

3. **Item 3 ($f_{LO} = 1121\text{ kHz}$, AM):**
   $$f_s = 1121\text{ kHz} - 455\text{ kHz} = 666\text{ kHz}$$

4. **Item 4 ($f_{LO} = 101.4\text{ MHz}$, FM):**
   $$f_s = 101.4\text{ MHz} - 10.7\text{ MHz} = 90.7\text{ MHz}$$

5. **Item 5 ($f_{LO} = 113.4\text{ MHz}$, FM):**
   $$f_s = 113.4\text{ MHz} - 10.7\text{ MHz} = 102.7\text{ MHz}$$

---

#### Example 10.4.3: AM Sideband Down-Conversion Through the Mixer
An AM transmitter modulates a $1000\text{ kHz}$ carrier ($f_c$) with a $1\text{ kHz}$ audio tone ($f_m$). At the AM superheterodyne receiver, the local oscillator is tuned to $f_{LO} = 1455\text{ kHz}$. Determine the transmitted RF frequency components, the down-converted IF difference components, and the rejected sum components at the mixer output.

**Solution:**

**Step 1: Transmitted AM RF Frequency Components ($f_s$)**  
An AM wave consists of the carrier and two symmetrical side frequencies:
$$\text{LSF}_{\text{RF}} = f_c - f_m = 1000\text{ kHz} - 1\text{ kHz} = 999\text{ kHz}$$
$$f_{c,\text{RF}} = 1000\text{ kHz}$$
$$\text{USF}_{\text{RF}} = f_c + f_m = 1000\text{ kHz} + 1\text{ kHz} = 1001\text{ kHz}$$
The RF signal bandwidth is $1001\text{ kHz} - 999\text{ kHz} = 2\text{ kHz}$.

**Step 2: Mixer Difference Components ($f_{LO} - f_s$, passed to IF Amplifier)**  
Subtracting each incoming RF component from $f_{LO} = 1455\text{ kHz}$:
$$\text{LSF}_{\text{IF}} = 1455\text{ kHz} - 1001\text{ kHz} = 454\text{ kHz}$$
$$f_{c,\text{IF}} = 1455\text{ kHz} - 1000\text{ kHz} = 455\text{ kHz}$$
$$\text{USF}_{\text{IF}} = 1455\text{ kHz} - 999\text{ kHz} = 456\text{ kHz}$$
Notice two key properties of high-side heterodyne down-conversion:
- **Modulation Preservation:** The IF carrier is translated to $455\text{ kHz}$, and the sidebands remain separated by $1\text{ kHz}$ from the carrier ($\text{BW}_{\text{IF}} = 456\text{ kHz} - 454\text{ kHz} = 2\text{ kHz}$), preserving the original $1\text{ kHz}$ modulating tone.
- **Spectral Inversion:** Because $f_{LO} > f_s$, the original RF upper side frequency ($1001\text{ kHz}$) maps to the IF lower side frequency ($454\text{ kHz}$), and the original RF lower side frequency ($999\text{ kHz}$) maps to the IF upper side frequency ($456\text{ kHz}$).

**Step 3: Mixer Sum Components ($f_{LO} + f_s$, rejected by IF Filter)**  
Adding each incoming RF component to $f_{LO} = 1455\text{ kHz}$ yields:
$$1455\text{ kHz} + 999\text{ kHz} = 2454\text{ kHz}$$
$$1455\text{ kHz} + 1000\text{ kHz} = 2455\text{ kHz}$$
$$1455\text{ kHz} + 1001\text{ kHz} = 2456\text{ kHz}$$
These sum frequencies ($2454$–$2456\text{ kHz}$) lie far outside the $455\text{ kHz}$ IF passband and are rejected by the IF amplifier's tuned circuits.

---

## 10.5 Image Frequency, IFRR, and Double Spotting

One of the defining challenges of the superheterodyne architecture is that mixing is a nonlinear multiplication process that responds to **absolute frequency differences**. Whenever a desired signal $f_s$ mixes with the local oscillator frequency $f_{LO}$ (also written $f_o$) to produce the intermediate frequency $f_{IF}$, there exists a second, undesired frequency—symmetric on the opposite side of $f_{LO}$—that produces the exact same $f_{IF}$. This undesired frequency is called the **image frequency** ($f_i$ or $\text{IM}$). Because it translates to the exact passband of the IF strip, the IF filters cannot distinguish it from the desired station; once an image signal reaches the mixer, it passes through the remainder of the receiver and causes **image-channel interference**.

### Derivation of Image Frequency: High-Side vs. Low-Side Injection

The location of the image frequency depends on whether the local oscillator is tuned above or below the desired RF signal:

1. **High-Side Injection ($f_{LO} > f_s$):**
   In standard AM and FM broadcast receivers, the local oscillator operates above the desired signal frequency by an amount equal to $f_{IF}$:
   $$f_{IF} = f_{LO} - f_s \implies f_{LO} = f_s + f_{IF}$$
   Now consider an undesired signal $f_i$ located *above* $f_{LO}$ by the same offset $f_{IF}$. When $f_i$ enters the mixer, the difference frequency is:
   $$f_i - f_{LO} = f_{IF} \implies f_i = f_{LO} + f_{IF}$$
   Substituting $f_{LO} = f_s + f_{IF}$ yields the high-side image frequency:
   $$f_i = f_s + 2f_{IF}$$

2. **Low-Side Injection ($f_{LO} < f_s$):**
   When the local oscillator is tuned below the desired signal frequency (sometimes used at UHF/microwave frequencies to keep oscillator design simpler):
   $$f_{IF} = f_s - f_{LO} \implies f_{LO} = f_s - f_{IF}$$
   An undesired signal $f_i$ located *below* $f_{LO}$ by $f_{IF}$ satisfies:
   $$f_{LO} - f_i = f_{IF} \implies f_i = f_{LO} - f_{IF}$$
   Substituting $f_{LO} = f_s - f_{IF}$ yields the low-side image frequency:
   $$f_i = f_s - 2f_{IF}$$

Combining both injection modes gives the general image-frequency equation:

$$f_i = f_s \pm 2f_{IF}$$

where the $+$ sign applies to **high-side injection** and the $-$ sign applies to **low-side injection**. In either case, the desired signal and its image are separated by $2f_{IF}$, with the local oscillator sitting midway between them.

![Figure 10.8: Signal, Local Oscillator, and Image Frequency Relationship](module-10-figures/fig-10-8-image-frequency-spectrum.svg)

---

### Tuned-Circuit Bandwidth and Front-End Preselection

Because the IF amplifier cannot reject an image frequency once it has been converted to $f_{IF}$, the image **must be attenuated before it reaches the mixer**. This is the primary job of the RF preselector (antenna coupling circuit and tuned RF amplifier stages).

Consider a tuned front-end circuit centered at $f_s = 20\text{ MHz}$ with a $-3\text{ dB}$ (half-power) bandwidth of $BW = 2\text{ MHz}$—spanning from $19\text{ MHz}$ to $21\text{ MHz}$. If the receiver uses $f_{IF} = 500\text{ kHz} = 0.5\text{ MHz}$ with high-side injection ($f_{LO} = 20.5\text{ MHz}$), the image frequency lies at $f_i = 21\text{ MHz}$. Because $21\text{ MHz}$ sits right on the upper $-3\text{ dB}$ edge of the RF passband, the tuned circuit does not adequately reject it; the image passes into the mixer and converts to $21 - 20.5 = 0.5\text{ MHz}$, interfering directly with the desired $20\text{ MHz}$ signal. Narrowing the front-end selectivity curve—for example, by cascading additional tuned RF amplifier stages—pushes the $-3\text{ dB}$ skirt inward so that $f_i$ falls deep in the stopband.

---

### Worked Examples: Image Frequency and Station Identification

#### Example 10.1: $20\text{ MHz}$ Signal with $500\text{ kHz}$ IF
**Problem:** A receiver is designed to pick up a desired signal at $f_s = 20\text{ MHz}$. If the intermediate frequency is $f_{IF} = 500\text{ kHz}$, determine the image frequency.

**Solution:**
Convert $f_{IF}$ to megahertz so all terms share consistent units:
$$f_{IF} = 500\text{ kHz} = 0.5\text{ MHz}$$
Applying the general image-frequency formula:
$$f_i = f_s \pm 2f_{IF} = 20\text{ MHz} \pm 2(0.5\text{ MHz}) = 20 \pm 1\text{ MHz}$$
- **High-side injection** ($f_{LO} = 20.5\text{ MHz}$):
  $$f_i = 20 + 1 = \mathbf{21\text{ MHz}}$$
- **Low-side injection** ($f_{LO} = 19.5\text{ MHz}$):
  $$f_i = 20 - 1 = \mathbf{19\text{ MHz}}$$

Thus, the image frequencies occur at **$19\text{ MHz}$** (low-side) and **$21\text{ MHz}$** (high-side).

---

#### Example 10.2: $455\text{ kHz}$ IF and $1570\text{ kHz}$ Image Interference
**Problem:** A superheterodyne receiver has an IF of $455\text{ kHz}$ and is experiencing image-channel interference at a frequency of $1570\text{ kHz}$. To what station frequency is the receiver tuned?

**Solution:**
Rearranging $f_i = f_s \pm 2f_{IF}$ to solve for the desired signal $f_s$:
$$f_s = f_i \mp 2f_{IF}$$
Substituting $f_i = 1570\text{ kHz}$ and $f_{IF} = 455\text{ kHz}$:
$$f_s = 1570\text{ kHz} \mp 2(455\text{ kHz}) = 1570\text{ kHz} \mp 910\text{ kHz}$$
This yields two algebraic candidates:
- $f_s = 1570 - 910 = \mathbf{660\text{ kHz}}$
- $f_s = 1570 + 910 = 2480\text{ kHz}$

Because $f_{IF} = 455\text{ kHz}$ identifies this as a standard **AM broadcast receiver**, its tuning range is $535\text{ kHz}$ to $1605\text{ kHz}$. Since $2480\text{ kHz}$ lies outside the AM broadcast band, the receiver must be tuned to **$660\text{ kHz}$**.

---

### Standard Intermediate Frequencies

Different radio services standardize on specific intermediate frequencies to balance image rejection, adjacent-channel selectivity, and component availability. Table 10.1 lists the standard IF values commonly encountered in practice and on licensure examinations.

| System / Application | Standard Intermediate Frequency ($f_{IF}$) |
| :--- | :--- |
| **AM Broadcast** | $455\text{ kHz}$ |
| **AM Broadcast (automobiles)** | $262.5\text{ kHz}$ |
| **FM Broadcast** | $10.7\text{ MHz}$ |
| **FM Two-Way Radios** | $21.4\text{ MHz}$ |
| **Television Picture IF** | $41.25\text{ MHz}$ (or $45.75\text{ MHz}$)* |
| **Television Sound IF** | $45.75\text{ MHz}$ (or $41.25\text{ MHz}$)* |
| **Radar Rx / Tx** | $30\text{ MHz}$ or $60\text{ MHz}$ |
| **Satellite Receiver** | $70\text{ MHz}$ |

*\*Note: In NTSC television receivers, the picture carrier IF is $45.75\text{ MHz}$ and the sound carrier IF is $41.25\text{ MHz}$ (separated by $4.5\text{ MHz}$); memorize the exact pair for your course reference.*

> [!TIP] Instructor Note
> Board exam problems frequently state only the **application** (e.g., *"An AM broadcast receiver..."* or *"An FM broadcast receiver..."*) without explicitly giving $f_{IF}$. Commit Table 10.1—especially **$455\text{ kHz}$ for AM** and **$10.7\text{ MHz}$ for FM**—to memory so you can supply the missing constant immediately.

---

### Image Frequency Rejection Ratio ($IFRR$)

The ability of a receiver's front-end tuned circuits to suppress the image frequency relative to the desired signal is quantified by the **Image Frequency Rejection Ratio ($\text{IFRR}$)**, defined as the **ratio of the gain at the signal frequency to the gain at the image frequency**.

For a single parallel-tuned RF circuit with loaded quality factor $Q$:

$$\text{IFRR} = \sqrt{1 + Q^2 \rho^2}$$

Expressed in decibels:

$$\text{IFRR}_{\text{dB}} = 20 \log_{10}(\text{IFRR}) = 20 \log_{10}\sqrt{1 + Q^2 \rho^2}$$

where the fractional detuning factor $\rho$ (rho) is given by:

$$\rho = \frac{f_i}{f_s} - \frac{f_s}{f_i}$$

If the front end contains $n$ identical, uncoupled tuned circuits prior to the mixer, the overall rejection ratio is the product of the individual stage ratios: $\text{IFRR}_{\text{total}} = (\sqrt{1 + Q^2 \rho^2})^n$, or $n \times 20\log_{10}\sqrt{1 + Q^2 \rho^2}$ in decibels.

> [!TIP] Instructor Note
> To remember the order of terms in $\rho = \dfrac{f_i}{f_s} - \dfrac{f_s}{f_i}$, use the **"easy" ($i\text{–}s\text{–}s\text{–}i$) mnemonic**: reading top-to-bottom across the two fractions gives $i, s, s, i$ — *"easy!"*

![Figure 10.9: Effect of Tuned-Circuit Selectivity (Q) and IF on Image Rejection](module-10-figures/fig-10-9-ifrr-curves.svg)

---

#### Example 10.3: IFRR at $1000\text{ kHz}$ vs. $25\text{ MHz}$
**Problem:** In a broadcast superheterodyne receiver having no RF amplifier, the loaded $Q$ of the antenna coupling circuit (at the input to the mixer) is $100$. If the intermediate frequency is $455\text{ kHz}$, calculate:
- **(a)** the image frequency and its rejection ratio at $1000\text{ kHz}$
- **(b)** the image frequency and its rejection ratio at $25\text{ MHz}$

**Solution:**

**Part (a): $f_s = 1000\text{ kHz}$, $Q = 100$, $f_{IF} = 455\text{ kHz}$**
1. **Image frequency:**
   $$f_i = f_s \pm 2f_{IF} = 1000\text{ kHz} \pm 2(455\text{ kHz}) = 1910\text{ kHz} \text{ or } 90\text{ kHz}$$
   Using standard high-side injection, $f_i = \mathbf{1910\text{ kHz}}$.

2. **Detuning factor $\rho$:**
   $$\rho = \frac{f_i}{f_s} - \frac{f_s}{f_i} = \frac{1910}{1000} - \frac{1000}{1910} = 1.91 - 0.5236 \approx \mathbf{1.39}$$

3. **IFRR in decibels:**
   $$\text{IFRR}_{\text{dB}} = 20 \log_{10}\sqrt{1 + Q^2 \rho^2} = 20 \log_{10}\sqrt{1 + (100)^2 (1.39)^2} = 20 \log_{10}(139.00) = \mathbf{42.86\text{ dB}}$$

---

**Part (b): $f_s = 25\text{ MHz}$, $Q = 100$, $f_{IF} = 455\text{ kHz} = 0.455\text{ MHz}$**
1. **Image frequency:**
   $$f_i = 25\text{ MHz} \pm 2(0.455\text{ MHz}) = 25.910\text{ MHz} \text{ or } 24.09\text{ MHz}$$
   Using high-side injection, $f_i = \mathbf{25.91\text{ MHz}}$.

2. **Detuning factor $\rho$:**
   $$\rho = \frac{25.91}{25} - \frac{25}{25.91} = 1.0364 - 0.9649 \approx \mathbf{0.07}$$

3. **IFRR in decibels:**
   $$\text{IFRR}_{\text{dB}} = 20 \log_{10}\sqrt{1 + (100)^2 (0.07)^2} = 20 \log_{10}\sqrt{1 + 49} = 20 \log_{10}(7.071) = \mathbf{16.99\text{ dB}}$$

**Comparison:** At $1000\text{ kHz}$, a $455\text{ kHz}$ IF places the image nearly twice as high as the desired signal ($\rho = 1.39$), achieving a strong $42.86\text{ dB}$ rejection even without an RF amplifier. At $25\text{ MHz}$, however, $455\text{ kHz}$ is tiny compared to $f_s$, so $f_i$ sits very close to $f_s$ ($\rho = 0.07$) and rejection collapses to just $16.99\text{ dB}$.

---

### Selection of IF and Remedies for Image Interference

Choosing the intermediate frequency involves a fundamental engineering trade-off:
- **If the IF is too low:** The image frequency $f_s \pm 2f_{IF}$ lies very close to $f_s$, resulting in **poor image rejection** (even though the IF circuitry itself is simple and easy to build).
- **If the IF is too high:** Image rejection improves, but achieving narrow adjacent-channel selectivity at high frequencies becomes difficult, requiring **complex circuitry** (and if the IF falls inside the RF tuning band, direct IF feedthrough occurs).

> [!IMPORTANT] Remedies for Image-Channel Interference
> 1. **Choose a medium value of IF** suited to the operating frequency band (or use dual-conversion superheterodyne design: a high first IF for image rejection, followed by a low second IF for sharp adjacent-channel selectivity).
> 2. **Improve the front-end selectivity** of the receiver by adding or cascading tuned RF preselector amplifier stages ahead of the mixer.

---

### Double Spotting

**Double spotting** occurs when a receiver picks up the **same station at two nearby points on the tuning dial**. It is caused by poor front-end selectivity or inadequate image-frequency rejection.

When the receiver is tuned to the desired station's actual frequency $f_s$, the local oscillator is at $f_{LO} = f_s + f_{IF}$ (assuming high-side injection) and the station is heard normally. However, if the user tunes the dial down to $f_{\text{dial}} = f_s - 2f_{IF}$, the local oscillator shifts to $f_{LO}' = (f_s - 2f_{IF}) + f_{IF} = f_s - f_{IF}$. The strong station at $f_s$ now acts as the **image** of $f_{\text{dial}}$: if the front end fails to reject $f_s$, it mixes with $f_{LO}'$ to produce $f_s - (f_s - f_{IF}) = f_{IF}$, causing the same broadcast to appear a second time on the dial.

![Figure 10.14: Double Spotting on Receiver Tuning Dial](module-10-figures/fig-10-14-double-spotting.svg)

---

## 10.6 Receiver Sections, Control Circuits, FM & SSB Receivers

Following frequency conversion in the mixer, the signal enters the back half of the superheterodyne receiver, where it is amplified, stabilized by control loops, demodulated, and delivered to the listener.

### The IF Section

The **IF section** (often called the **IF strip**) consists of a series of cascaded IF amplifiers and fixed-tuned bandpass filters. Because every received station is translated to the same fixed intermediate frequency, the IF strip can be permanently optimized for maximum gain and selectivity:
- **Primary Gain Stage:** Most of the receiver's total gain is achieved in the IF section, amplifying the down-converted signal significantly (up to $10^6$ in voltage gain).
- **Primary Selectivity Stage:** The IF bandpass filters reject adjacent-channel signals and interference; the overall IF bandwidth is matched to the bandwidth of the desired modulated signal (e.g., $\approx 10\text{ kHz}$ for AM broadcast, $\approx 200\text{ kHz}$ for wideband FM).

### Detector and AM Diode Envelope Detection

The **detector** (demodulator) converts the amplified IF signal back into the original baseband source of information. In standard AM receivers, this is accomplished by an **AM diode envelope detector**.

![Figure 10.11: AM Diode Envelope Detector Circuit](module-10-figures/fig-10-11-diode-detector.svg)

In the diode envelope detector:
1. **Rectification:** The diode conducts only on the positive half-cycles of the modulated IF carrier, stripping away the negative half-cycles.
2. **Envelope Filtering:** A parallel $RC$ low-pass network ($R_L$ and $C$) charges to the peak of each positive IF cycle and discharges slowly between peaks. The capacitor $C$ bypasses the high-frequency IF carrier ripple to ground while allowing the slower modulating audio envelope to appear across $R_L$.
3. **DC Blocking:** A coupling capacitor removes the residual DC carrier level, passing only the recovered AC audio signal to the volume control and audio section.

### Audio Section

The **audio section** comprises several cascaded audio-frequency (AF) voltage and power amplifiers. Its purpose is to boost the low-level baseband signal from the detector to a power level sufficient to drive a loudspeaker or earphones without distortion.

---

### Receiver Control Circuits

Modern superheterodyne receivers incorporate five key auxiliary control and monitoring circuits to maintain stable, quiet, and user-friendly operation:

![Figure 10.10: Receiver Control Circuits — AGC, AFC, and Squelch](module-10-figures/fig-10-10-agc-afc-squelch.svg)

1. **Automatic Gain Control (AGC) / Automatic Volume Control (AVC):**
   AGC limits unwanted variations in the receiver's audio output caused by fluctuations in received signal strength (such as atmospheric fading or moving toward/away from a transmitter). A DC voltage proportional to the average IF carrier level is extracted from the detector, low-pass filtered, and fed back to adjust the gain of the IF (and sometimes RF) amplifiers—keeping the average output amplitude nearly constant.
   - **Reverse AGC:** Increases negative bias (or decreases collector/drain current) as signal strength rises, moving the transistor toward cutoff to reduce gain.
   - **Forward AGC:** Increases bias and collector current as signal strength rises, pushing the transistor toward saturation where its transconductance and gain drop.

2. **Automatic Frequency Control (AFC):**
   AFC senses the frequency difference between the actual local oscillator frequency and the desired tuning frequency, producing a DC control voltage proportional to that error. This voltage is fed back to a voltage-controlled tuning element (such as a varactor diode) in the local oscillator to pull $f_{LO}$ back onto frequency and prevent oscillator drift.

3. **Squelch Circuit:**
   A receiver's sensitivity—and therefore its internal noise gain—is **maximum when no signal is being received**, such as when tuning across empty space between stations (e.g., between $90.7\text{ MHz}$ and $91.5\text{ MHz}$). Without suppression, this produces loud, irritating static ("rushing" noise). The **squelch circuit** monitors the IF carrier or noise level and **quiets (mutes) the audio output in the absence of a received signal** exceeding a preset threshold.

4. **Blanking Circuit (Noise Blanker):**
   A blanking circuit detects the occurrence of high-amplitude, short-duration impulse noise spikes (such as automotive ignition or switching transients) and momentarily **mutes the receiver by shutting off a portion of the signal path** for the brief duration of the pulse.

5. **S-Meter (Signal-Strength Meter):**
   An **S-meter** is a calibrated meter (typically driven by the AGC control voltage) designed to indicate relative **signal strength** for comparison, to aid in fine-tuning the receiver to peak carrier strength, and to assist in aiming directional antennas.

---

### Superheterodyne FM Receiver (`ARMILDAS`)

While an AM superheterodyne receiver follows the `ARMIDAS` architecture (**A**ntenna, **R**F amp, **M**ixer/LO, **I**F amp, **D**etector, **A**udio amp, **S**peaker), an **FM superheterodyne receiver** adds a **Limiter** stage before the detector (called a **Discriminator**), forming the **`ARMILDAS`** architecture.

![Figure 10.12: FM Superheterodyne Receiver Block Diagram (ARMILDAS)](module-10-figures/fig-10-12-superhet-fm-block.svg)

Tracing the signal and waveforms stage by stage:
1. **Antenna & RF Amplifier:** Captures the weak FM wave (constant amplitude, varying frequency) and amplifies it while providing initial front-end selectivity.
2. **Mixer & Local Oscillator:** Gang-tuned with the RF amplifier, the LO down-converts the FM signal to the standard **$10.7\text{ MHz}$ IF** while preserving its frequency deviations.
3. **IF Amplifier:** Provides the bulk of the receiver's gain and adjacent-channel selectivity. By the output of the IF strip, the FM wave has large amplitude, though it may still carry unwanted amplitude variations from noise or fading.
4. **Limiter:** A circuit unique to FM receivers that **eliminates any amplitude variations on the received signal before demodulation**. By symmetrically clipping the IF waveform to a constant peak-to-peak level, the limiter strips away AM noise while leaving the zero-crossings (and thus the frequency modulation) intact.
5. **Discriminator (FM Detector):** A circuit designed to **respond to frequency-shift variations** and extract the baseband audio-frequency component from the constant-amplitude IF signal.
6. **Audio Amplifier & Speaker:** Amplifies the recovered baseband audio and converts it into sound.

---

### Basic SSB Receiver and Transceiver

Single-Sideband (SSB) communication suppresses the carrier at the transmitter using a balanced modulator and removes one sideband with a sharp crystal or mechanical filter. Because no carrier is transmitted, a standard AM diode envelope detector cannot demodulate an SSB signal without severe distortion.

![Figure 10.13: Basic Single-Sideband (SSB) Superheterodyne Receiver](module-10-figures/fig-10-13-ssb-receiver.svg)

A **basic SSB receiver** modifies the superheterodyne architecture in two essential ways:
1. **Carrier Reinsertion Oscillator (CRO / BFO):** Injects a locally generated carrier at the exact IF frequency into the detector (a **product detector**) to replace the suppressed carrier and enable coherent demodulation back to baseband audio.
2. **AFC Circuits:** Because even a small frequency offset (a few tens of hertz) between the suppressed carrier and the reinserted carrier shifts the pitch of recovered speech, tight **AFC** is applied to stabilize the local oscillator.

In practical two-way communications, the SSB receiver and transmitter are combined into an **SSB Transceiver** that shares expensive components—most notably the **crystal filter** and **local oscillators (`LO 1`, `LO 2`, `LO 3`)**—via `RX`/`TX` switching:
- **Receive (`RX`) Path:** Antenna $\rightarrow$ `RX`/`TX` switch $\rightarrow$ RF amplifier $\rightarrow$ First mixer (`LO 3`) $\rightarrow$ Second mixer (`LO 2`) $\rightarrow$ `RX` switch $\rightarrow$ **Crystal filter** $\rightarrow$ `RX` switch $\rightarrow$ Cascaded IF amplifiers $\rightarrow$ Product detector (`LO 1`) $\rightarrow$ Audio amplifier $\rightarrow$ Speaker.
- **Transmit (`TX`) Path:** Microphone $\rightarrow$ Audio amplifier $\rightarrow$ Balanced modulator (`LO 1`) $\rightarrow$ `TX` switch $\rightarrow$ **Crystal filter** $\rightarrow$ `TX` switch $\rightarrow$ Amplifier $\rightarrow$ First TX mixer (`LO 2`) $\rightarrow$ Second TX mixer (`LO 3`) $\rightarrow$ Driver $\rightarrow$ Linear power amplifier $\rightarrow$ `RX`/`TX` switch $\rightarrow$ Antenna.

---

### Seatwork: Module 10 Practice Problems

Solve the following problems completely. Show all substitutions and state the assumed standard intermediate frequency where applicable.

1. The local FM stereo rock station is at $96.5\text{ MHz}$. What must be the local oscillator frequency?
2. A superheterodyne receiver is tuned to $2738\text{ kHz}$. The IF is $475\text{ kHz}$. What is the image frequency?
3. What might cause a $120\text{ MHz}$ aircraft transmission to be received on an FM broadcast band receiver with a $10.7\text{ MHz}$ IF?
4. An AM receiver is tuned to a broadcast station at $600\text{ kHz}$. Calculate the image rejection ratio in $\text{dB}$ if the input filter consists of one tuned circuit with a $Q$ of $60$. *(ECE Board Exam, Nov 2004)*
5. A receiver has two uncoupled tuned circuits before the mixer, each with a $Q$ of $75$. The signal frequency is $100.1\text{ MHz}$. The IF is $10.7\text{ MHz}$. The local oscillator uses high-side injection. Calculate the image rejection ratio in $\text{dB}$. *(ECE Board Exam, Nov 2004)*

#### Answers & Key Steps
1. Using $f_{IF} = 10.7\text{ MHz}$ (FM broadcast) and high-side injection: $f_{LO} = 96.5 + 10.7 = \mathbf{107.2\text{ MHz}}$ (or $85.8\text{ MHz}$ for low-side injection).
2. $f_i = 2738 \pm 2(475) = \mathbf{3688\text{ kHz}}$ (high-side) or $\mathbf{1788\text{ kHz}}$ (low-side).
3. **Image-channel interference** due to poor front-end selectivity. With $f_{IF} = 10.7\text{ MHz}$ and high-side injection, $120\text{ MHz}$ is the image of $f_s = 120 - 2(10.7) = \mathbf{98.6\text{ MHz}}$ ($f_{LO} = 109.3\text{ MHz}$). When tuned to $98.6\text{ MHz}$, the $120\text{ MHz}$ aircraft signal reaches the mixer and mixes with $109.3\text{ MHz}$ to produce $10.7\text{ MHz}$.
4. With $f_{IF} = 455\text{ kHz}$ and high-side injection: $f_i = 600 + 2(455) = 1510\text{ kHz}$; $\rho = \frac{1510}{600} - \frac{600}{1510} = 2.119$; $\text{IFRR}_{\text{dB}} = 20\log_{10}\sqrt{1 + 60^2(2.119)^2} = \mathbf{42.09\text{ dB}}$.
5. $f_i = 100.1 + 2(10.7) = 121.5\text{ MHz}$; $\rho = \frac{121.5}{100.1} - \frac{100.1}{121.5} = 0.3899$. For one circuit: $\text{IFRR}_{1,\text{dB}} = 20\log_{10}\sqrt{1 + 75^2(0.3899)^2} = 29.33\text{ dB}$. For two uncoupled circuits: $\text{IFRR}_{\text{total, dB}} = 2 \times 29.33\text{ dB} = \mathbf{58.65\text{ dB}}$.

---

---

## 10.7 Master Formula Sheet & Quick Reference

### 10.7.1 CE-VDB Amplifier & Tuned-Circuit Formulas

| Quantity | Formula | Notes |
| :--- | :--- | :--- |
| **VDB Stiffness Condition** | $\beta R_E \ge 10 R_2$ | Ensures $V_B \approx V_{CC} \dfrac{R_2}{R_1 + R_2}$ |
| **Dynamic Emitter Resistance** | $r'_e \approx \dfrac{26\text{ mV}}{I_E}$ | Room-temperature small-signal resistance |
| **Midband AC Voltage Gain** | $A_V \approx \dfrac{R_C \parallel R_L}{r'_e}$ | With emitter bypass capacitor $C_E$ |
| **Resonant Frequency** | $f_R = \dfrac{1}{2\pi\sqrt{LC}}$ | LC tank resonance |
| **Quality Factor** | $Q = \dfrac{X_L}{R} = \dfrac{2\pi f_R L}{R} = \dfrac{f_R}{BW}$ | Higher $Q \implies$ narrower $BW$, sharper selectivity |
| **3-dB Bandwidth & Cutoffs** | $BW = \dfrac{f_R}{Q}, \quad f_{\text{LSF}} = f_R - \dfrac{BW}{2}, \quad f_{\text{USF}} = f_R + \dfrac{BW}{2}$ | Upper/Lower side frequencies |

### 10.7.2 Receiver Performance Parameters (`SSS-BAND-FIN`)

| Parameter | Formula | Notes |
| :--- | :--- | :--- |
| **Shape Factor** | $SF = \dfrac{BW_{-60\text{ dB}}}{BW_{-3\text{ dB}}}$ (or $\dfrac{BW_{-60\text{ dB}}}{BW_{-6\text{ dB}}}$) | Ideal $SF = 1.0$; typical $\approx 2\text{–}4$ |
| **Bandwidth Improvement** | $BI = \dfrac{BW_{RF}}{BW_{IF}}$ | Ratio of RF passband to narrower IF passband |
| **Noise Figure Improvement** | $NFI_{\text{dB}} = 10\log_{10}\!\left(\dfrac{BW_{RF}}{BW_{IF}}\right)$ | Noise reduction from IF narrowing |
| **Dynamic Range** | $DR_{\text{dB}} = 10\log_{10}\!\left(\dfrac{P_{\max}}{P_{\min}}\right) = 20\log_{10}\!\left(\dfrac{V_{\max}}{V_{\min}}\right)$ | Span from MDS (noise floor) to $1\text{ dB}$ compression |
| **Equivalent Noise Temp.** | $T_{eq} = T_0(NF - 1)$ | $T_0 = 290\text{ K}$, $NF$ in linear ratio |
| **Insertion Loss** | $IL_{\text{dB}} = 10\log_{10}\!\left(\dfrac{P_{\text{in}}}{P_{\text{out}}}\right)$ | Filter/stage passband loss |

### 10.7.3 Superheterodyne, Image Frequency & IFRR Formulas

| Quantity | Formula | Notes |
| :--- | :--- | :--- |
| **High-Side Injection** | $f_{LO} = f_s + f_{IF}$ | Standard for AM ($455\text{ kHz}$) & FM ($10.7\text{ MHz}$) |
| **Low-Side Injection** | $f_{LO} = f_s - f_{IF}$ | Used when $f_s$ is very high |
| **Image Frequency (High-Side)** | $f_{si} = f_s + 2f_{IF} = f_{LO} + f_{IF}$ | Unwanted station above $f_{LO}$ |
| **Image Frequency (Low-Side)** | $f_{si} = f_s - 2f_{IF} = f_{LO} - f_{IF}$ | Unwanted station below $f_{LO}$ |
| **Image Frequency Ratio** | $\rho = \dfrac{f_{si}}{f_s} - \dfrac{f_s}{f_{si}}$ | Remember: $i\text{–}s\text{–}s\text{–}i$ |
| **Image Freq. Rejection Ratio** | $IFRR = \sqrt{1 + Q^2 \rho^2}, \quad IFRR_{\text{dB}} = 20\log_{10}(IFRR)$ | Higher $Q$ or higher $f_{IF} \implies$ better rejection |

### 10.7.4 Receiver Architectures & Standard Intermediate Frequencies

| Architecture / Standard | Key Details |
| :--- | :--- |
| **TRF Receiver (`ARDAS`)** | Antenna $\to$ RF Amp $\to$ Detector $\to$ Audio Amp $\to$ Speaker |
| **AM Superheterodyne (`ARMIDAS`)** | Antenna $\to$ RF Amp $\to$ Mixer (+LO) $\to$ IF Amp ($455\text{ kHz}$) $\to$ Detector $\to$ Audio $\to$ Speaker (+AGC) |
| **FM Superheterodyne (`ARMILDAS`)** | Antenna $\to$ RF Amp $\to$ Mixer (+LO) $\to$ IF Amp ($10.7\text{ MHz}$) $\to$ Limiter $\to$ Discriminator $\to$ Audio (+AFC) |
| **SSB Superheterodyne** | Uses IF crystal filter + **Product Detector** + **BFO** (reinserts suppressed carrier) |
| **Standard IFs** | AM Broadcast: **$455\text{ kHz}$** · FM Broadcast: **$10.7\text{ MHz}$** · TV: **$41\text{–}47\text{ MHz}$** ($45.75\text{ MHz}$ pix / $41.25\text{ MHz}$ sound) |

---

## 10.8 End-of-Chapter Review & Self-Check Questions

### Conceptual Questions

1. **CE-VDB Amplifier Capacitors:** Why are coupling capacitors ($C_{\text{in}}, C_{\text{out}}$) and the emitter bypass capacitor ($C_E$) treated as open circuits in DC analysis and short circuits in midband AC analysis?
2. **TRF Limitations:** Explain why a TRF receiver tuned for $10\text{ kHz}$ bandwidth at the low end of the AM band ($540\text{ kHz}$) suffers poor adjacent-channel selectivity at the high end ($1600\text{ kHz}$), and how the superheterodyne architecture solves this.
3. **High-Side vs. Low-Side Injection:** Why do standard AM and FM broadcast receivers use **high-side injection** ($f_{LO} = f_s + f_{IF}$) instead of low-side injection?
4. **Image Frequency & IF Trade-off:** Increasing the intermediate frequency ($f_{IF}$) improves image rejection ($IFRR$). What is the main disadvantage of making $f_{IF}$ too high?
5. **Control Circuits:** Distinguish the roles of **AGC**, **AFC**, **Squelch**, and **S-Meter** in a radio receiver.
6. **FM vs. SSB Detection:** Why does an FM superheterodyne receiver require a **Limiter** before its **Discriminator**, whereas an SSB receiver requires a **BFO** and **Product Detector**?

### Quantitative Practice Problems

7. A parallel tuned RF circuit has $L = 12\ \mu\text{H}$, $C = 84.4\text{ pF}$, and effective series resistance $R = 15\ \Omega$. Find:
   - **(a)** Resonant frequency $f_R$
   - **(b)** Quality factor $Q$
   - **(c)** $3\text{-dB}$ bandwidth $BW$ and cutoff frequencies ($f_{\text{LSF}}, f_{\text{USF}}$)
8. An AM broadcast receiver ($f_{IF} = 455\text{ kHz}$, high-side injection) is tuned to a station at $f_s = 720\text{ kHz}$. Find:
   - **(a)** The local oscillator frequency $f_{LO}$
   - **(b)** The image frequency $f_{si}$
   - **(c)** The $IFRR$ (linear and in dB) if the RF front-end has $Q = 60$.
9. An FM receiver ($f_{IF} = 10.7\text{ MHz}$, high-side injection) is tuned to $f_s = 99.5\text{ MHz}$. Calculate $f_{LO}$ and the image frequency $f_{si}$.
10. A receiver has an RF passband of $BW_{RF} = 150\text{ kHz}$ and an IF passband of $BW_{IF} = 10\text{ kHz}$. Calculate the **Bandwidth Improvement ($BI$)** and **Noise Figure Improvement ($NFI$)** in dB.

---

### Answer Key

1. **Coupling & Bypass Capacitors:** Reactance $X_C = \frac{1}{2\pi f C}$. At DC ($f = 0$), $X_C \to \infty$ (open circuit), isolating the DC bias $Q$-point. At midband AC frequencies, $X_C \approx 0$ (short circuit), allowing AC signals to pass and bypassing $R_E$ to maximize AC voltage gain.
2. **TRF Limitation vs. Superheterodyne:** In a TRF receiver, $Q$ is roughly constant, so $BW = f_R / Q$ triples from $540\text{ kHz}$ to $1600\text{ kHz}$ ($\approx 10\text{ kHz} \to 29.6\text{ kHz}$). A superheterodyne receiver translates every incoming station to a **fixed** $f_{IF}$ ($455\text{ kHz}$), allowing fixed, high-$Q$ IF filters to provide uniform selectivity across the entire band.
3. **High-Side Injection:** High-side injection requires a smaller tuning capacitance ratio ($C_{\max}/C_{\min}$) for the local oscillator across wide bands (especially the $535\text{–}1605\text{ kHz}$ AM band, where low-side $f_{LO}$ would span $80\text{–}1150\text{ kHz}$, a $>14:1$ frequency ratio requiring $>200:1$ capacitance variation!).
4. **High $f_{IF}$ Trade-off:** While a higher $f_{IF}$ pushes the image frequency farther away (improving $IFRR$), it makes achieving narrow adjacent-channel selectivity harder (requires higher-$Q$ IF filters since $BW = f_{IF}/Q$) and can introduce IF amplifier stability/tracking issues.
5. **Control Circuits:** **AGC** adjusts RF/IF gain to keep audio output steady despite fading; **AFC** corrects local oscillator frequency drift in FM receivers; **Squelch** mutes the audio stage when no carrier is present to block inter-station noise; **S-Meter** indicates relative received signal strength.
6. **FM vs. SSB Detection:** FM intelligence resides in frequency variations, so a **Limiter** strips off amplitude noise/spikes before the **Discriminator** converts frequency deviations to audio. SSB suppresses both the carrier and one sideband, so a **BFO** must reinsert the missing carrier into the **Product Detector** to recover intelligible audio.
7. **Problem 7:**
   - **(a)** $f_R = \dfrac{1}{2\pi\sqrt{12\times 10^{-6}\times 84.4\times 10^{-12}}} \approx 5.00\text{ MHz}$
   - **(b)** $X_L = 2\pi(5.00\times 10^6)(12\times 10^{-6}) \approx 377.0\,\Omega \implies Q = \dfrac{377.0}{15} \approx 25.13$
   - **(c)** $BW = \dfrac{5.00\text{ MHz}}{25.13} \approx 198.9\text{ kHz}$; $f_{\text{LSF}} \approx 4.90\text{ MHz}$, $f_{\text{USF}} \approx 5.10\text{ MHz}$
8. **Problem 8:**
   - **(a)** $f_{LO} = 720 + 455 = 1175\text{ kHz}$
   - **(b)** $f_{si} = 720 + 2(455) = 1630\text{ kHz}$
   - **(c)** $\rho = \dfrac{1630}{720} - \dfrac{720}{1630} = 2.2639 - 0.4417 = 1.8222$; $IFRR = \sqrt{1 + (60 \times 1.8222)^2} \approx 109.34 \implies IFRR_{\text{dB}} = 20\log_{10}(109.34) \approx 40.78\text{ dB}$
9. **Problem 9:** $f_{LO} = 99.5 + 10.7 = 110.2\text{ MHz}$; $f_{si} = 99.5 + 2(10.7) = 120.9\text{ MHz}$.
10. **Problem 10:** $BI = \dfrac{150\text{ kHz}}{10\text{ kHz}} = 15$; $NFI_{\text{dB}} = 10\log_{10}(15) \approx 11.76\text{ dB}$.
