# Module 9: Frequency Modulation (FM) Theory

## Learning Objectives

After completing this module, you should be able to:

1. **Define and explain** the process of frequency modulation (FM) and distinguish it from amplitude modulation (AM) and phase modulation (PM).
2. **Analyze** an FM signal with respect to frequency deviation, carrier swing, rest frequency, modulation index, and sidebands.
3. **Illustrate** an FM waveform in both the time and frequency domains for varying modulating-signal amplitudes and frequencies.

---

## 9.1 Review of Communication Systems and Amplitude Modulation (AM)

Before examining angle modulation, it is helpful to review the foundational framework of electronic communication systems and amplitude modulation.

Every electronic communication system consists of three basic elements:

1. **Transmitter:** Processes and modulates the original information (modulating) signal onto a high-frequency carrier suitable for transmission.
2. **Communication Channel:** The physical or wireless medium through which the modulated signal propagates from sender to receiver.
3. **Receiver:** Recovers the original information signal from the received modulated wave.

Along the communication channel, the transmitted signal is inevitably corrupted by **noise**. In communication system analysis, noise is broadly categorized into two classes: **correlated noise** (noise that exists only when a signal is present, such as harmonic or intermodulation distortion) and **uncorrelated noise** (noise present regardless of whether a signal is being transmitted). Uncorrelated noise is further subdivided into **internal noise** (generated within the electronic components of the system itself) and **external noise** (originating outside the system, such as atmospheric, extraterrestrial, or man-made interference).

To transmit low-frequency information signals over long distances, the information must be impressed onto a high-frequency carrier wave—a process called **modulation**. In **amplitude modulation (AM)**, the modulating signal rides on the amplitude envelope of the carrier so that the information can propagate effectively to distant receivers.

Standard AM transmissions are classified into several ITU emission forms depending on how the carrier and sidebands are handled:

| ITU Designation | Full Name | Description |
| :--- | :--- | :--- |
| **A3E** | Double-Sideband Full Carrier (DSBFC) | Standard AM containing the carrier and both upper and lower sidebands. |
| **H3E** | Single-Sideband Full Carrier (SSBFC) | Full carrier transmitted with only one sideband. |
| **R3E** | Single-Sideband Reduced Carrier (SSBRC) | One sideband transmitted with a reduced-amplitude pilot carrier. |
| **C3F** | Vestigial Sideband (VSB) | One full sideband plus a partial (vestigial) portion of the other; used for analog TV video. |
| **B8E** | Twin Sideband (Independent Sideband) | Two independent sidebands carrying separate information channels. |
| **J3E** | Single-Sideband Suppressed Carrier (SSBSC) | One sideband only, with the carrier suppressed to maximize power and spectral efficiency. |

> [!IMPORTANT]
> **Why Suppress the Carrier in AM?**
> The carrier wave itself contains **no information**, yet in standard full-carrier AM (A3E) at $100\%$ modulation it consumes **two-thirds ($\frac{2}{3}$) of the total transmitted power**. To conserve power, the carrier can be suppressed using a **balanced modulator**. Given the modulating signal and the carrier signal as inputs, a balanced modulator produces an output consisting solely of the two sidebands with the carrier suppressed.

---

## 9.2 Angle Modulation Fundamentals

Whereas amplitude modulation encodes information by varying the carrier's amplitude, **angle modulation** encodes information by varying the **angle** (frequency or phase) of a sinusoidal carrier while keeping its amplitude constant.

Consider the general mathematical expression for an unmodulated sinusoidal carrier:

$$e_c(t) = E_c \sin(\omega_c t + \theta)$$

where:
- $E_c$ is the peak carrier **amplitude** (in volts),
- $\omega_c = 2\pi f_c$ is the carrier **angular frequency** (in radians per second), with $f_c$ as the carrier frequency (in hertz), and
- $\theta$ (or $\phi(t)$ when time-varying) is the **phase angle** (in radians or degrees).

Notice from the argument $(\omega_c t + \theta)$ that frequency and phase are mathematically coupled: changing $\omega_c$ indirectly changes the instantaneous phase angle, and changing the phase angle $\theta(t)$ indirectly changes the instantaneous frequency. Because both parameters reside inside the sine function's angle, varying either one gives rise to **angle modulation**.

**Definition (Angle Modulation):** *Angle modulation* is a type of analog modulation—so called because the modulating information remains an analog signal—wherein the **frequency or phase** of the carrier is varied in accordance with the **instantaneous amplitude** of the modulating signal.

> [!TIP] Instructor Note
> Just as in amplitude modulation—where the amplitude of the modulating signal ($E_m$) dictates the change in the carrier's amplitude—in angle modulation it is **still the instantaneous amplitude of the modulating signal** that drives the variation in the carrier's frequency or phase.

Depending on whether the modulating amplitude directly controls the carrier's frequency or its phase angle, angle modulation is divided into two types: **Frequency Modulation (FM)** and **Phase Modulation (PM)**.

![Figure 9.1: Angle Modulator Block Diagram](module-9-figures/fig-9-1-modulator-block.svg)
### 9.2.1 Frequency Modulation (FM)

**Frequency modulation (FM)** is a form of angle modulation in which the **instantaneous frequency of the carrier** is caused to vary by an amount proportional to the instantaneous amplitude of the modulating signal ($e_m(t)$). In FM, the carrier's peak amplitude $E_c$ remains strictly constant; only its frequency increases and decreases in step with the modulating voltage.

### 9.2.2 Phase Modulation (PM)

**Phase modulation (PM)** is a form of angle modulation in which the **phase angle of the carrier** is caused to depart from its unmodulated reference value (for example, shifting away from a $0^\circ$ reference to $90^\circ$ or $180^\circ$) by an amount proportional to the instantaneous amplitude of the modulating signal. Because phase and frequency are interrelated, varying the phase angle also produces an apparent change in frequency, though the underlying mechanism differs from FM (a distinction examined closely in Section 9.3).

### 9.2.3 How an FM Signal Is Produced

To visualize how an FM wave is generated, consider three time-aligned waveforms:
- **(a) Carrier Signal, $e_c(t)$:** An unmodulated wave with constant amplitude, constant frequency, and constant phase.
- **(b) Modulating Signal, $e_m(t)$:** The analog intelligence waveform (e.g., a sine wave) whose amplitude varies over time.
- **(c) FM Output Signal, $e_{FM}(t)$:** A constant-amplitude waveform whose instantaneous frequency tracks the instantaneous amplitude of $e_m(t)$.

![Figure 9.2: How an FM Signal Is Produced (Triangular Modulating Wave)](module-9-figures/fig-9-2-fm-production.svg)
Tracing the modulating signal from left to right illustrates how the FM wave behaves at each instant:

1. **No Modulating Signal ($e_m(t) = 0$):** When no information is present, there is **no frequency change**. The FM output is identical to the unmodulated carrier at its center frequency $f_c$.
2. **Positive Half-Cycle ($e_m(t) > 0$):** As the modulating amplitude rises positively, the carrier frequency increases—the cycles become **compressed** together. At the **maximum positive peak** ($+E_m$), the FM wave reaches its **maximum frequency ($f_{\max}$)**, corresponding to maximum positive frequency deviation.
3. **Zero Crossing ($e_m(t) = 0$):** As the modulating signal returns to zero, the carrier frequency decreases back to the exact unmodulated carrier frequency $f_c$ (zero deviation).
4. **Negative Half-Cycle ($e_m(t) < 0$):** As the modulating amplitude swings negative, the carrier frequency decreases below $f_c$—the cycles become **spread out**. At the **maximum negative trough** ($-E_m$), the FM wave reaches its **minimum frequency ($f_{\min}$)**, corresponding to maximum negative frequency deviation.

Thus, the FM signal continuously swings between $f_{\max}$ and $f_{\min}$ while maintaining a **constant envelope amplitude** throughout.

Comparing three different modulating-signal conditions further clarifies how amplitude and frequency of the intelligence affect the FM wave:

![Figure 9.3: Effect of Modulating Amplitude on FM Frequency Deviation](module-9-figures/fig-9-3-fm-amplitude-scenarios.svg)
- **(A) High-Amplitude Audio-Frequency Modulating Signal:** Produces a wide swing in carrier frequency—tightly compressed cycles at the positive peak (interval 2) and widely spaced cycles at the negative trough (interval 4)—returning to the center frequency during no-signal intervals (0–1 and 5–6).
- **(B) Low-Amplitude Audio-Frequency Modulating Signal:** Because frequency change is proportional to modulating amplitude, a smaller-amplitude sine wave produces a noticeably **smaller frequency swing** (less extreme compression and expansion).
- **(C) High-Frequency Audio-Frequency Modulating Signal:** A higher-frequency modulating sine wave (showing more cycles in the same time window) causes the FM carrier to **alternate more rapidly** between compressed and spread-out regions, while still maintaining constant amplitude throughout.

### 9.2.4 FM Applications

Frequency modulation is widely used across commercial, public-safety, and consumer communication systems, including:

1. **FM Broadcasting:** Commercial FM radio stations (e.g., $90.7\text{ MHz}$, $101.1\text{ MHz}$), valued for high-fidelity audio and superior noise immunity compared to AM.
2. **Private Land-Mobile Radio Systems:** Handheld two-way radios and walkie-talkies used in dispatch, security, and field operations.
3. **Direct Satellite Broadcasting:** High-frequency satellite downlinks.
4. **Transmission of the Sound Signal in Standard Television:** In standard analog television broadcasting (total channel bandwidth of $6\text{ MHz}$), the **picture (video) carrier** is transmitted using **AM** (vestigial sideband, C3F), whereas the **sound (audio) carrier**—spaced $4.5\text{ MHz}$ above the picture carrier—is transmitted using **FM**.
5. **Cordless and Cellular Telephone Systems:** Analog cordless phones and first-generation cellular voice links.

![Figure 9.4: Standard 6 MHz Analog TV Channel Spectrum (AM Picture + FM Sound)](module-9-figures/fig-9-4-tv-spectrum.svg)
---

## 9.3 Frequency Deviation, Carrier Swing, and Rest Frequency

In amplitude modulation, the **modulation index** $m = \frac{E_m}{E_c}$ (also called the *depth of modulation*) quantifies how much the carrier amplitude changes relative to its unmodulated level, immediately indicating whether the signal is unmodulated ($m = 0$), under-modulated ($m < 1$), $100\%$ modulated ($m = 1$), or over-modulated ($m > 1$).

In FM, where the carrier amplitude is constant and the frequency varies, the analogous measure of how far the carrier shifts is **frequency deviation**.

### Frequency Deviation ($\Delta f$)

**Frequency deviation**—denoted $\Delta f$ (and also commonly written as $\delta f$ or $f_d$)—is defined as:
- The **amount of frequency change** from the carrier center frequency.
- Equivalently, the **difference between the carrier frequency and the lowest output frequency** ($f_c - f_{\min}$), or the **difference between the highest output frequency and the carrier frequency** ($f_{\max} - f_c$).

$$\Delta f = f_{\max} - f_c = f_c - f_{\min}$$

> [!TIP] Instructor Note
> When plotting frequency deviation on a horizontal frequency axis, the shifts to the left and right of $f_c$ are often labeled $-\Delta f$ and $+\Delta f$. Keep in mind that **frequency itself is never negative**; the $-$ and $+$ signs simply indicate that the instantaneous frequency is *decreasing* toward $f_{\min}$ or *increasing* toward $f_{\max}$ relative to $f_c$.

### Rest Frequency ($f_c$)

The **rest frequency** is defined as the **output frequency of the FM transmitter when no modulating signal is applied**. Because the carrier sits undisturbed at its center value in the absence of intelligence, *rest frequency*, *center frequency*, and *unmodulated carrier frequency* all refer to the same quantity, $f_c$.

### Carrier Swing ($CS$)

As the modulating signal alternates between its positive and negative peaks, the FM carrier frequency swings back and forth between $f_{\max}$ and $f_{\min}$. The total peak-to-peak frequency excursion is called the **carrier swing ($CS$)** and is equal to twice the frequency deviation:

$$CS = f_{\max} - f_{\min}$$

Substituting $f_{\max} = f_c + \Delta f$ and $f_{\min} = f_c - \Delta f$:

$$CS = (f_c + \Delta f) - (f_c - \Delta f) = 2\Delta f$$

### The Two Major Concepts of FM

Understanding how the two parameters of a modulating signal—its **amplitude ($E_m$)** and its **frequency ($f_m$)**—independently govern an FM wave is essential for all subsequent FM analysis:

1. **The intelligence amplitude ($E_m$ or $V_m$) determines the *amount* of carrier frequency deviation.**
   $$\Delta f \propto E_m$$
   Increasing the modulating amplitude increases $\Delta f$ (producing a wider carrier swing); reducing the modulating amplitude reduces $\Delta f$.
2. **The intelligence frequency ($f_m$ or $f_i$) determines the *rate* of carrier frequency deviation.**
   Changing $f_m$ while holding $E_m$ constant does **not** change the amount of frequency deviation $\Delta f$—it only changes how rapidly the carrier frequency sweeps back and forth between $f_{\min}$ and $f_{\max}$.

![Figure 9.5: Frequency Deviation, Rest Frequency, and Carrier Swing](module-9-figures/fig-9-5-frequency-swing.svg)
> [!TIP] Instructor Note — The Hopping Analogy
> Imagine hopping forward by a distance of **$1\text{ meter}$**. If you take $1\text{ second}$ to make the hop (analogous to a lower modulating frequency, e.g., $f_m = 2\text{ kHz}$), you cover $1\text{ meter}$. If you hop twice as fast in **$0.5\text{ seconds}$** (analogous to $f_m = 4\text{ kHz}$), the **rate** of hopping doubles, but the distance of each hop is **still $1\text{ meter}$**. In the same way, increasing $f_m$ increases the *rate* at which the carrier deviates, while the *amount* of deviation ($\Delta f$) remains unchanged as long as $E_m$ is constant.

### The Subtle Difference Between FM and PM

Because both FM and PM vary the angle of the carrier, their mathematical forms look nearly identical. The fundamental distinction lies in **which carrier property is directly proportional to the modulating amplitude**:

1. If the instantaneous **frequency** of the signal is directly proportional to the amplitude of the input signal, it is **FM**.
2. If the instantaneous **phase** of the signal is directly proportional to the amplitude of the input signal, it is **PM**.

### Deviation Effects by Intelligence Parameters ($E_m$ and $f_m$)

Plotting frequency deviation ($f_d$ or $\delta$) against each intelligence parameter reveals a sharp, testable contrast between FM and PM:

![Figure 9.6: Deviation & Modulation Index vs. Intelligence Parameters (FM vs. PM)](module-9-figures/fig-9-6-deviation-effects.svg)
- **Effect of Modulating Signal Amplitude ($E_m$ or $V_m$) — Graph (a):**
  For **both FM and PM**, frequency deviation increases linearly with modulating signal amplitude ($\Delta f \propto E_m$). For example, if a $1\text{ V}_{\text{peak}}$ modulating signal produces $1\text{ kHz}$ of deviation, doubling the amplitude to $2\text{ V}_{\text{peak}}$ doubles the deviation to $2\text{ kHz}$.
- **Effect of Modulating Signal Frequency ($f_m$) — Graph (b):**
  - **FM only:** Frequency deviation is **constant**—completely unaffected by changes in $f_m$. Increasing $f_m$ from $1\text{ kHz}$ to $4\text{ kHz}$ leaves $\Delta f$ unchanged.
  - **PM only:** Frequency deviation increases **linearly** with $f_m$ (because a faster phase change over a shorter period produces a larger instantaneous frequency shift, $\frac{d\phi}{dt}$). Thus, in PM, frequency deviation is directly proportional to **both $E_m$ and $f_m$**, whereas in FM it depends **only on $E_m$**.

> [!IMPORTANT] Exam Key Point — FM vs. PM Dependence on $E_m$ and $f_m$
> - **FM:** $\Delta f \propto E_m$ only (unaffected by $f_m$).
> - **PM:** $\Delta f \propto E_m \cdot f_m$ (directly proportional to *both* modulating amplitude and modulating frequency).

### Time-Domain Comparison: Identifying FM vs. PM Waveforms

At a glance, an FM waveform and a PM waveform modulated by the same sine wave look very similar because changing frequency indirectly alters phase and vice versa in $e(t) = E_c \sin(\omega_c t + \Phi)$. However, inspecting *where* the maximum carrier compression and expansion occur along the modulating sine wave immediately distinguishes them:

![Figure 9.7: Time-Domain Comparison — FM vs. PM (Peaks vs. Zero-Crossings)](module-9-figures/fig-9-7-fm-vs-pm-waveforms.svg)
- **FM Waveform (`FIGURE 4-3a`):** Maximum frequency deviation occurs at the **amplitude peaks ($\pm V_{\max}$)** of the modulating wave—the carrier is **most compressed** at $+V_{\max}$ and **most spread out** at $-V_{\max}$.
- **PM Waveform (`FIGURE 4-3b`):** Maximum frequency deviation occurs at the **zero-crossing points** of the modulating wave (where the slope/rate of change of the modulating voltage is steepest)—the carrier is **most compressed** during the negative-to-positive zero crossing and **most spread out** during the positive-to-negative zero crossing.

---

## 9.4 Mathematical Analysis of Angle-Modulated Waves

In amplitude modulation (AM), intelligence is impressed onto a high-frequency carrier by varying its peak amplitude while holding its frequency constant. In **angle modulation**—which encompasses both **frequency modulation (FM)** and **phase modulation (PM)**—the peak carrier amplitude $E_c$ remains strictly constant, and the intelligence is carried in the **angle** (phase or frequency) of the sinusoidal carrier. Understanding angle-modulated waves requires examining them in both the **frequency domain** and the **time domain**, followed by their governing voltage equations and regulatory limits.

---

### 9.4.1 Angle-Modulated Wave in the Frequency Domain

In the frequency domain, the reference point of an FM signal is the unmodulated **carrier (center) frequency**, $f_c$. When a sinusoidal modulating signal $v_m(t)$ with peak amplitude $\pm V_m$ is applied:

- As $v_m(t)$ swings toward its **positive peak** ($+V_m$), the instantaneous carrier frequency increases above $f_c$ by an amount called the **frequency deviation** ($+\delta f$), reaching a maximum frequency:
  $$f_{\max} = f_c + \delta f$$
- As $v_m(t)$ swings toward its **negative peak** ($-V_m$), the instantaneous carrier frequency decreases below $f_c$ by $-\delta f$, reaching a minimum frequency:
  $$f_{\min} = f_c - \delta f$$

Thus, the instantaneous frequency of the FM wave continuously swings between $f_{\min}$ and $f_{\max}$ around the center frequency $f_c$. The total peak-to-peak frequency excursion, known as the **carrier swing**, is $2\delta f$.

![Figure 9.8: Angle-Modulated Wave in Frequency Domain and Time Domain](module-9-figures/fig-9-8-freq-time-domain.svg)
---

### 9.4.2 Angle-Modulated Wave in the Time Domain

When an angle-modulated wave is observed on an oscilloscope, we are viewing the signal in the **time domain**. Because period and frequency are reciprocally related ($T = \frac{1}{f}$), variations in instantaneous frequency appear directly as variations in the cycle-to-cycle period of the carrier:

- At the **maximum instantaneous frequency** ($f_{\max} = f_c + \delta f$), the cycle period is at its **minimum** ($T_{\min} = \frac{1}{f_{\max}}$), causing the carrier cycles to appear compressed or tightly packed.
- At the **minimum instantaneous frequency** ($f_{\min} = f_c - \delta f$), the cycle period is at its **maximum** ($T_{\max} = \frac{1}{f_{\min}}$), causing the carrier cycles to appear stretched or widely spaced.

Figure 9.4.2 illustrates both perspectives of angle modulation in the time domain: **(a) Phase Changing With Time**, where the modulating signal shifts the carrier phase between $-\Delta\theta$ and $+\Delta\theta$, and **(b) Frequency Changing With Time**, where the carrier envelope remains constant in amplitude while its cycle period alternates between $T_{\min}$ and $T_{\max}$.

---

### 9.4.3 Deviation Sensitivity and Modulation Index ($m_f$ and $m_p$)

#### Deviation Sensitivity ($k$ and $k_1$)

In an FM modulator, the amount of frequency deviation $\delta f$ produced is **directly proportional** to the peak amplitude $E_m$ (or $V_m$) of the modulating signal:

$$\delta f \propto E_m \implies \delta f = k E_m$$

where $k$ is the **frequency deviation sensitivity** (or modulator sensitivity) expressed in $\text{Hz/V}$ or $\text{kHz/V}$. Notably, in pure FM, $\delta f$ depends *only* on the modulating voltage amplitude $E_m$ and is independent of the modulating frequency $f_m$.

In contrast, in **phase modulation (PM)**, the peak phase deviation $\delta\theta$ (which equals the phase modulation index $m_p$) is directly proportional to the modulating amplitude via the **phase deviation sensitivity** $k_1$ (in $\text{rad/V}$):

$$m_p = \delta\theta = k_1 E_m$$

Because instantaneous frequency is the time derivative of phase ($\omega_i = \frac{d\theta}{dt}$), the equivalent frequency deviation in a PM wave is $\delta f_{\text{PM}} = m_p f_m = k_1 E_m f_m$, meaning that in PM, frequency deviation increases linearly with *both* $E_m$ and $f_m$.

#### Modulation Index ($m_f$ vs. $m_p$ and AM)

In **AM**, the modulation index is defined as the voltage ratio $m = \frac{E_m}{E_c}$, which must remain $\le 1$ ($100\%$) to avoid overmodulation and envelope distortion. Moreover, increasing $m$ in AM increases the total transmitted power according to $P_T = P_c\left(1 + \frac{m^2}{2}\right)$.

In **FM**, the **modulation index** ($m_f$) is defined as the ratio of the frequency deviation to the modulating signal frequency:

$$m_f = \frac{\delta f}{f_m}$$

where:
- $\delta f$ is the peak frequency deviation ($\text{Hz}$ or $\text{kHz}$),
- $f_m$ is the frequency of the modulating signal ($\text{Hz}$ or $\text{kHz}$),
- $m_f$ is a **unitless** quantity (and may be less than or much greater than $1$).

Unlike AM, increasing $m_f$ in FM does **not** change the total transmitted power; instead, increasing $m_f$ increases the **required transmission bandwidth** ($BW$).

> [!TIP] Instructor Note
> Keep the contrast between AM and FM clear for exams:
> - **AM:** $\uparrow m \implies \uparrow P_T$ (total power increases, $BW = 2f_m$ stays fixed).
> - **FM:** $\uparrow m_f \implies \uparrow BW$ (bandwidth increases, total power $P_T$ stays constant).

---

### 9.4.4 Time-Domain Equation of an FM Wave

For a sinusoidal modulating signal $e_m(t) = E_m \cos(\omega_m t)$ applied to an unmodulated carrier $e_c(t) = E_c \sin(\omega_c t)$, integrating the instantaneous frequency $\omega_i(t) = \omega_c + 2\pi \delta f \cos(\omega_m t)$ yields the standard **instantaneous voltage equation of an FM wave**:

$$e_{\text{FM}}(t) = E_c \sin(\omega_c t + m_f \sin \omega_m t) = E_c \sin(2\pi f_c t + m_f \sin 2\pi f_m t)$$

where:
- $e_{\text{FM}}(t)$ = instantaneous FM voltage at time $t$ ($\text{V}$),
- $E_c$ = peak amplitude of the unmodulated carrier wave ($\text{V}$),
- $\omega_c = 2\pi f_c$ = carrier angular velocity ($\text{rad/s}$),
- $m_f = \frac{\delta f}{f_m}$ = FM modulation index (dimensionless),
- $\omega_m = 2\pi f_m$ = modulating signal angular velocity ($\text{rad/s}$).

Conceptually, just as AM adds and subtracts the modulating waveform to and from the carrier amplitude $E_c$, FM adds and subtracts the modulating phase perturbation $m_f \sin \omega_m t$ to and from the carrier phase $\omega_c t$, causing the instantaneous frequency to swing between $f_c - \delta f$ and $f_c + \delta f$.

---

### 9.4.5 Worked Examples 1 & 2

#### Worked Example 1: Deviation Sensitivity, Frequency Deviation, and Modulation Index

**Problem:** In an FM system, when the audio frequency (AF) is $500\text{ Hz}$ and the AF voltage is $2.4\text{ V}$, the deviation is $4.8\text{ kHz}$.
1. If the AF voltage is now increased to $7.2\text{ V}$, what is the new deviation?
2. If the AF voltage is raised to $10\text{ V}$ while the AF is dropped to $200\text{ Hz}$, what is the deviation?
3. Find the modulation index for all three cases.

**Solution:**

Organize the given parameters for the three operating conditions:
- **Condition 1:** $f_{m1} = 500\text{ Hz}$, $E_{m1} = 2.4\text{ V}$, $\delta f_1 = 4.8\text{ kHz}$
- **Condition 2:** $f_{m2} = 500\text{ Hz}$ (unchanged), $E_{m2} = 7.2\text{ V}$, $\delta f_2 = ?$
- **Condition 3:** $f_{m3} = 200\text{ Hz}$, $E_{m3} = 10\text{ V}$, $\delta f_3 = ?$

**Step 1: Find the frequency deviation sensitivity $k$.**
Since $\delta f = k E_m$:
$$k = \frac{\delta f_1}{E_{m1}} = \frac{4.8\text{ kHz}}{2.4\text{ V}} = 2\text{ kHz/V}$$
Every $1\text{ V}$ increase in modulating amplitude produces a $2\text{ kHz}$ frequency deviation.

**Step 2: Calculate the new deviation $\delta f_2$ ($E_{m2} = 7.2\text{ V}$).**
$$\delta f_2 = k E_{m2} = \left(2\frac{\text{kHz}}{\text{V}}\right)(7.2\text{ V}) = \mathbf{14.4\text{ kHz}}$$

**Step 3: Calculate the new deviation $\delta f_3$ ($E_{m3} = 10\text{ V}$, $f_{m3} = 200\text{ Hz}$).**
Because FM frequency deviation depends only on modulating amplitude and not on $f_m$:
$$\delta f_3 = k E_{m3} = \left(2\frac{\text{kHz}}{\text{V}}\right)(10\text{ V}) = \mathbf{20\text{ kHz}}$$

**Step 4: Find the modulation index $m_f = \frac{\delta f}{f_m}$ for each condition.**
Convert all frequencies to consistent units ($\text{kHz}$) so that units cancel:
- **Condition 1:**
  $$m_{f1} = \frac{\delta f_1}{f_{m1}} = \frac{4.8\text{ kHz}}{500\text{ Hz}} = \frac{4.8\text{ kHz}}{0.5\text{ kHz}} = \mathbf{9.6}$$
- **Condition 2:**
  $$m_{f2} = \frac{\delta f_2}{f_{m2}} = \frac{14.4\text{ kHz}}{0.5\text{ kHz}} = \mathbf{28.8}$$
- **Condition 3:**
  $$m_{f3} = \frac{\delta f_3}{f_{m3}} = \frac{20\text{ kHz}}{0.2\text{ kHz}} = \mathbf{100}$$

---

#### Worked Example 2: Extracting Parameters from an FM Voltage Equation

**Problem:** Find **(a)** the carrier frequency, **(b)** the modulating frequency, **(c)** the modulation index, and **(d)** the maximum frequency deviation of the FM wave represented by the voltage equation:
$$v(t) = 12 \sin(6 \times 10^8 t + 5 \sin 1250 t)$$
**(e)** What power will this FM wave dissipate in a $10\ \Omega$ resistor?

**Solution:**

Compare the given equation directly with the standard FM form $e_{\text{FM}}(t) = E_c \sin(\omega_c t + m_f \sin \omega_m t)$:
- $E_c = 12\text{ V}$
- $\omega_c = 6 \times 10^8\text{ rad/s}$
- $m_f = 5$
- $\omega_m = 1250\text{ rad/s}$

**(a) Carrier frequency ($f_c$):**
Using $\omega = 2\pi f$:
$$f_c = \frac{\omega_c}{2\pi} = \frac{6 \times 10^8}{2\pi} \approx \mathbf{95.5\text{ MHz}}$$

**(b) Modulating frequency ($f_m$):**
$$f_m = \frac{\omega_m}{2\pi} = \frac{1250}{2\pi} \approx \mathbf{198.94\text{ Hz}}$$

**(c) Modulation index ($m_f$):**
Read directly as the coefficient of $\sin(\omega_m t)$:
$$m_f = \mathbf{5}$$

**(d) Maximum frequency deviation ($\delta f$):**
From $m_f = \frac{\delta f}{f_m}$:
$$\delta f = m_f \cdot f_m = 5 \times 198.94\text{ Hz} = \mathbf{994.7\text{ Hz}}$$

**(e) Power dissipated in a $10\ \Omega$ resistor ($P_c$):**
Since the amplitude of an FM wave is constant at $E_c$ (peak), its average power is the same as the unmodulated carrier power:
$$P_c = \frac{E_c^2}{2R} = \frac{12^2}{2(10\ \Omega)} = \frac{144}{20} = \mathbf{7.2\text{ W}}$$

---

### 9.4.6 FM Percent Modulation, FCC Rules, and Deviation Ratio ($DR$)

#### FM Percent Modulation

In AM, percent modulation is simply $\%M = m \times 100\%$. In FM, because there is no inherent $100\%$ physical ceiling like AM envelope pinch-off, **FM percent modulation** is defined relative to the **maximum allowable frequency deviation** ($\delta f_{\max}$) established by regulatory standards such as the Federal Communications Commission (FCC):

$$\%M = \frac{\delta f_{\text{actual}}}{\delta f_{\text{maximum}}} \times 100\%$$

where:
- $\delta f_{\text{actual}}$ is the actual peak frequency deviation produced by the modulating signal,
- $\delta f_{\text{maximum}}$ is the legal maximum deviation permitted for the given radio service.

#### FCC Rules and Deviation Ratio ($DR$ or $m_{f,\max}$)

The **Deviation Ratio ($DR$)**, also denoted $m_{f,\max}$, is defined as the **worst-case modulation index** obtained when both the **maximum allowable frequency deviation** ($\delta f_{\max}$) and the **maximum modulating frequency** ($f_{m(\max)}$) are used:

$$DR = m_{f,\max} = \frac{\delta f_{\max}}{f_{m(\max)}}$$

Operating beyond these limits causes the FM spectrum to expand into adjacent channels, interfering with other stations or services. Table 9.4.1 summarizes the FCC standards and corresponding deviation ratios across four major FM services.

| Service / Application | $\delta f_{\max}$ | $f_{m(\max)}$ | Deviation Ratio ($DR = m_{f,\max}$) |
| :--- | :---: | :---: | :---: |
| **FM Broadcast** | $75\text{ kHz}$ | $15\text{ kHz}$ | $5.0$ |
| **TV Sound (Aural)** | $25\text{ kHz}$ | $15\text{ kHz}$ | $1.67$ |
| **Public Safety Services (PSS)** | $5\text{ kHz}$ | $3\text{ kHz}$ | $1.67$ |
| **Amateur Radio** | $3\text{ kHz}$ | $3\text{ kHz}$ | $1.0$ |

> [!IMPORTANT] Exam & Board-Exam Requirement
> In board examinations and quizzes, problems typically state **only the service or application** (e.g., *"An FM broadcast band transmitter..."*) **without giving $\delta f_{\max}$ or $f_{m(\max)}$**. You must memorize the FCC values in the table above.
> - **Why $15\text{ kHz}$ for FM Broadcast and TV Sound?** Musical instruments and high-fidelity audio contain frequency components up to $15\text{ kHz}$.
> - **Why $3\text{ kHz}$ for Public Safety and Amateur Radio?** These services transmit human voice, whose intelligibility band is $300\text{–}3400\text{ Hz}$ ($\approx 3\text{ kHz}$).

---

### 9.4.7 Worked Example 3: FM Percent Modulation

**Problem:** An FM broadcast band transmitter has a peak deviation of $\pm 60\text{ kHz}$ for a particular input signal. Determine the percent modulation ($\%M$).

**Solution:**

1. Identify the given values and the applicable FCC standard:
   - Service: **FM broadcast band** $\implies \delta f_{\max} = 75\text{ kHz}$ (from FCC Rules)
   - Actual peak deviation: $\delta f_{\text{actual}} = 60\text{ kHz}$

2. Apply the FM percent modulation formula:
   $$\%M = \frac{\delta f_{\text{actual}}}{\delta f_{\max}} \times 100\% = \frac{60\text{ kHz}}{75\text{ kHz}} \times 100\% = \mathbf{80\%}$$

---

## 9.5 FM Frequency Spectrum, Bessel Functions, Bandwidth, and Power

Unlike AM—which produces only a carrier and a single pair of sidebands ($f_c \pm f_m$)—expanding the FM time-domain equation $e_{\text{FM}}(t) = E_c \sin(\omega_c t + m_f \sin \omega_m t)$ via trigonometric identities and Bessel series yields an infinite series of sinusoidal components at $f_c \pm n f_m$:

$$e_{\text{FM}}(t) = E_c \left\{ J_0(m_f)\sin(\omega_c t) + \sum_{n=1}^{\infty} J_n(m_f) \left[ \sin(\omega_c + n\omega_m)t + (-1)^n \sin(\omega_c - n\omega_m)t \right] \right\}$$

where $J_n(m_f)$ is the **Bessel function of the first kind of order $n$** evaluated at modulation index $m_f$.

---

### 9.5.1 Characteristics of the FM Frequency Spectrum

The frequency spectrum of an FM wave exhibits eight fundamental characteristics:

1. **Infinite Number of Sidebands:** An FM wave theoretically contains an **infinite** number of upper sidebands ($f_c + f_m, f_c + 2f_m, f_c + 3f_m, \dots$) and lower sidebands ($f_c - f_m, f_c - 2f_m, f_c - 3f_m, \dots$) spaced by integer multiples of $f_m$.

   ![Figure 9.9: FM Frequency Spectrum Expansion with Increasing Modulation Index](module-9-figures/fig-9-9-fm-spectra-mf.svg)
2. **Non-Monotonic Decay of $J$ Coefficients:** The Bessel coefficients $J_n(m_f)$ **eventually decrease** in magnitude as the sideband order $n$ increases, **but not in any simple monotonic manner**. Notice also the duality between AM and FM:
   - In **AM**, the envelope amplitude varies in the *time domain*, while the carrier amplitude $E_c$ remains constant in the *frequency domain*.
   - In **FM**, the envelope amplitude $\pm E_c$ remains constant in the *time domain*, while the carrier amplitude $J_0(m_f) E_c$ varies with $m_f$ in the *frequency domain*.

3. **Symmetry About the Carrier Frequency:** Sidebands at equal frequency distances $\pm n f_m$ from $f_c$ have **equal amplitudes** ($|J_n(m_f)| E_c$), so the magnitude spectrum is symmetrical about $f_c$.

4. **Dependence of $J$ Coefficients on $m_f$:** Looking at the Bessel function table, as **$m_f$ increases**, the values of higher-order **$J$ coefficients** grow, increasing the number of significant sideband pairs ($\uparrow m_f \implies \uparrow J_n$ for higher $n$).

5. **Constant Total Transmitted Power:** In FM, the **total transmitted power always remains constant** ($P_T = \frac{E_c^2}{2R}$), regardless of the modulation index. However, with **increased depth of modulation** ($\uparrow m_f$), power is redistributed from the carrier into more sidebands, so the **required bandwidth increases** ($\uparrow m_f \implies \uparrow BW$).

   ![Figure 9.10: AM vs. FM Waveform Envelope and Power/Bandwidth Comparison](module-9-figures/fig-9-10-am-vs-fm-power.svg)
6. **Infinite Theoretical Bandwidth:** Because an FM wave has infinitely many sidebands, its **theoretical bandwidth is infinite**. In practice, higher-order sideband amplitudes become negligibly small, allowing finite bandwidth approximations.

7. **Variable Carrier Component:** In FM, unlike AM, the **amplitude of the carrier component does not remain constant**; it is given by $J_0(m_f) E_c$, which varies as a function of $m_f$.

8. **Carrier Disappearance (Eigenvalues):** It is possible for the **carrier component of the FM wave to disappear completely** ($J_0(m_f) = 0$) at specific modulation indices known as **eigenvalues**—specifically at $m_f \approx 2.41, 5.53, 8.65, 11.79, \dots$

---

### 9.5.2 Bessel Functions of the First Kind (Table 4-1)

To determine the exact amplitudes of the carrier ($J_0$) and each sideband pair ($J_1, J_2, J_3, \dots$) for a given modulation index $m_f$, we consult **Table 4-1: Bessel Functions of the First Kind**.

- A **blank entry** (`—`) indicates a negligible sideband amplitude ($< 0.005$).
- **Negative values** in the table indicate a **$180^\circ$ phase reversal** (polarity inversion) of that frequency component, not negative magnitude.
- Notice the carrier zero-crossings ($J_0 = 0$) at $m_f = 2.41$, $5.53$, and $8.65$.

#### Table 4-1: Bessel Functions of the First Kind, $J_n(m_f)$

| $m_f$ | $J_0$ | $J_1$ | $J_2$ | $J_3$ | $J_4$ | $J_5$ | $J_6$ | $J_7$ | $J_8$ | $J_9$ | $J_{10}$ | $J_{11}$ | $J_{12}$ | $J_{13}$ | $J_{14}$ | $J_{15}$ | $J_{16}$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0.00** | 1.00 | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **0.25** | 0.98 | 0.12 | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **0.5** | 0.94 | 0.24 | 0.03 | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **1.0** | 0.77 | 0.44 | 0.11 | 0.02 | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **1.5** | 0.51 | 0.56 | 0.23 | 0.06 | 0.01 | — | — | — | — | — | — | — | — | — | — | — | — |
| **2.0** | 0.22 | 0.58 | 0.35 | 0.13 | 0.03 | — | — | — | — | — | — | — | — | — | — | — | — |
| **2.41** | 0 | 0.52 | 0.43 | 0.20 | 0.06 | 0.02 | — | — | — | — | — | — | — | — | — | — | — |
| **2.5** | -0.05 | 0.50 | 0.45 | 0.22 | 0.07 | 0.02 | 0.01 | — | — | — | — | — | — | — | — | — | — |
| **3.0** | -0.26 | 0.34 | 0.49 | 0.31 | 0.13 | 0.04 | 0.01 | — | — | — | — | — | — | — | — | — | — |
| **4.0** | -0.40 | -0.07 | 0.36 | 0.43 | 0.28 | 0.13 | 0.05 | 0.02 | — | — | — | — | — | — | — | — | — |
| **5.0** | -0.18 | -0.33 | 0.05 | 0.36 | 0.39 | 0.26 | 0.13 | 0.05 | 0.02 | — | — | — | — | — | — | — | — |
| **5.53** | 0 | -0.34 | -0.13 | 0.25 | 0.40 | 0.32 | 0.19 | 0.09 | 0.03 | 0.01 | — | — | — | — | — | — | — |
| **6.0** | 0.15 | -0.28 | -0.24 | 0.11 | 0.36 | 0.36 | 0.25 | 0.13 | 0.06 | 0.02 | — | — | — | — | — | — | — |
| **7.0** | 0.30 | 0.00 | -0.30 | -0.17 | 0.16 | 0.35 | 0.34 | 0.23 | 0.13 | 0.06 | 0.02 | — | — | — | — | — | — |
| **8.0** | 0.17 | 0.23 | -0.11 | -0.29 | -0.10 | 0.19 | 0.34 | 0.32 | 0.22 | 0.13 | 0.06 | 0.03 | — | — | — | — | — |
| **8.65** | 0 | 0.27 | 0.06 | -0.24 | -0.23 | 0.03 | 0.26 | 0.34 | 0.28 | 0.18 | 0.10 | 0.05 | 0.02 | — | — | — | — |
| **9.0** | -0.09 | 0.25 | 0.14 | -0.18 | -0.27 | -0.06 | 0.20 | 0.33 | 0.31 | 0.21 | 0.12 | 0.06 | 0.03 | 0.01 | — | — | — |
| **10.0** | -0.25 | 0.04 | 0.25 | 0.06 | -0.22 | -0.23 | -0.01 | 0.22 | 0.32 | 0.29 | 0.21 | 0.12 | 0.06 | 0.03 | 0.01 | — | — |
| **12.0** | 0.05 | -0.22 | -0.08 | 0.20 | 0.18 | -0.07 | -0.24 | -0.17 | 0.05 | 0.23 | 0.30 | 0.27 | 0.20 | 0.12 | 0.07 | 0.03 | 0.01 |

The oscillatory behavior of $J_n(m)$ as a function of modulation index $m$ is plotted below, clearly showing the decaying oscillations and the zero-crossings of $J_0(m)$ near $2.41, 5.53, 8.65$, and $11.79$.

![Figure 9.11: Bessel Functions of the First Kind Jn(mf) vs. Modulation Index](module-9-figures/fig-9-11-bessel-curves.svg)
---

### 9.5.3 FM Bandwidth: Exact Bessel Method, Carson's Rule, Narrowband & Wideband FM

Because the theoretical FM spectrum is infinite, practical engineering uses two primary methods and two limiting approximations to determine the required transmission bandwidth ($BW$).

#### 1. Practical (Exact) Bandwidth Using Bessel Functions

Using the Bessel function table (Table 4-1), count the number $n$ of significant sideband pairs on either side of $f_c$. Since each pair spans $f_m$ above and $f_m$ below the previous pair, the total bandwidth is:

$$BW = 2n f_m$$

where $n$ is the number of significant sideband pairs.

#### 2. Carson's Rule (98% Power Rule)

**Carson's Rule** provides a fast, closed-form estimate of the minimum bandwidth required to pass at least **$98\%$ of the total transmitted power** without requiring a Bessel table:

$$BW = 2(\delta f + f_m) = 2(1 + m_f)f_m$$

#### 3. Narrowband FM (NBFM)

When the modulation index is small ($m_f < 1$, specifically $f_m \gg \delta f$), $\delta f$ becomes negligible compared to $f_m$ in Carson's formula:

$$BW = 2(\underbrace{\delta f}_{\to 0} + f_m) \approx 2f_m \qquad (m_f < 1 \text{ and } f_m > \delta f)$$

Thus, narrowband FM occupies approximately the same bandwidth as standard AM ($2f_m$).

#### 4. Wideband FM (WBFM)

When the modulation index is large ($m_f > 1$, specifically $\delta f \gg f_m$), $f_m$ becomes negligible compared to $\delta f$ in Carson's formula:

$$BW = 2(\delta f + \underbrace{f_m}_{\to 0}) \approx 2\delta f \qquad (m_f > 1 \text{ and } f_m < \delta f)$$

---

### 9.5.4 FM Power Relations ($P_t$, $P_c$, and $P_n$)

Because the FM waveform maintains a constant peak amplitude $E_c$, the **total transmitted power** ($P_t$ or $P_{\text{trans}}$) delivered to a load resistance $R$ is constant and identical to the unmodulated carrier power:

$$P_t = P_{\text{trans}} = \frac{E_c^2}{2R}$$

When modulation is applied, this fixed total power is distributed among the carrier and the sideband pairs according to the squares of their respective Bessel coefficients:

- **Carrier Power ($P_c$):**
  $$P_c = J_0^2 \times P_{\text{trans}}$$

- **Power of a Single Sideband of Order $n$ ($P_n$):**
  $$P_n = J_n^2 \times P_{\text{trans}}$$
  Since each order $n \ge 1$ consists of **two** sidebands (one upper at $f_c + nf_m$ and one lower at $f_c - nf_m$) of equal amplitude, the combined power in the $n$-th sideband pair is $2J_n^2 P_{\text{trans}}$.

- **Total Power Conservation:**
  Summing the carrier power and all sideband-pair powers recovers the total transmitted power:
  $$P_{\text{total}} = \left(J_0^2 + 2J_1^2 + 2J_2^2 + 2J_3^2 + \dots\right) \times P_{\text{trans}} = P_{\text{trans}}$$
  (by the Bessel identity $J_0^2(m_f) + 2\sum_{n=1}^{\infty} J_n^2(m_f) = 1$).

---

### 9.5.5 Worked Examples: Spectrum, Bandwidth, Power, and Carrier Swing (Examples 4–12)

The following worked examples apply the Bessel function table (Table 4-1), Carson's rule, FM power relations, and carrier/frequency swing formulas to practical FM analysis problems.

---

#### Example 4: FM Bandwidth by Exact Method and Carson's Formula

**Problem Statement:**
Determine the bandwidth required to transmit an FM signal with a modulating frequency $f_i = 10\text{ kHz}$ and a maximum frequency deviation $\delta f = 20\text{ kHz}$ using:
- **(a)** The Exact (Bessel) Method
- **(b)** Carson's Formula

**Given:**
- Modulating frequency: $f_m = f_i = 10\text{ kHz}$
- Maximum frequency deviation: $\delta f = 20\text{ kHz}$

**Solution:**

1. **Compute the modulation index ($m_f$):**
   $$m_f = \frac{\delta f}{f_m} = \frac{20\text{ kHz}}{10\text{ kHz}} = 2.0$$

2. **(a) Exact (Bessel) Method:**
   From Table 4-1 (Bessel Functions of the First Kind) at $m_f = 2.0$, the component amplitudes are:
   $$J_0 = 0.22, \quad J_1 = 0.58, \quad J_2 = 0.35, \quad J_3 = 0.13, \quad J_4 = 0.03$$

   Taking $n = 3$ significant sideband pairs (retaining components with $|J_n| \ge 0.10$):
   $$BW = 2 f_m \cdot n = 2(10\text{ kHz})(3) = 60\text{ kHz}$$

   > [!TIP] Instructor Note
   > Using the stricter $1\%$ significance threshold ($|J_n| \ge 0.01$), $J_4 = 0.03$ would also be included, giving $n = 4$ and $BW = 2(10\text{ kHz})(4) = 80\text{ kHz}$. In the lecture, the instructor initially noted 4 pairs from the table, then settled on $n = 3$ ($BW = 60\text{ kHz}$) so that the Exact Method aligned with Carson's Formula. Always check your instructor's or exam's significance threshold ($|J_n| \ge 0.01$ vs. $|J_n| \ge 0.10$).

3. **(b) Carson's Formula:**
   $$BW = 2(\delta f + f_m) = 2(20\text{ kHz} + 10\text{ kHz}) = 60\text{ kHz}$$

> [!IMPORTANT] FM vs. AM Bandwidth Trade-off
> An AM signal with $f_m = 10\text{ kHz}$ requires only $BW_{\text{AM}} = 2 f_m = 20\text{ kHz}$. In this example, FM requires $60\text{ kHz}$—three times the bandwidth of AM. This illustrates the fundamental trade-off of FM: superior signal quality and noise immunity at the cost of greater bandwidth.

---

#### Example 5: FM Bandwidth Using Carson's Formula

**Problem Statement:**
What is the bandwidth required for an FM signal in which the modulating frequency is $3\text{ kHz}$ and the maximum deviation is $10\text{ kHz}$? Use Carson's Formula.

**Given:**
- Modulating frequency: $f_m = 3\text{ kHz}$
- Maximum frequency deviation: $\delta f = 10\text{ kHz}$

**Solution:**
Applying Carson's Formula directly:
$$BW = 2(\delta f + f_m) = 2(10\text{ kHz} + 3\text{ kHz}) = 2(13\text{ kHz}) = 26\text{ kHz}$$

> [!TIP] Instructor Note
> Pay strict attention to units in exams and recitations. During the live class recitation, the first student response was disqualified because of a unit typo (`26 kjz` instead of `26 kHz`).

---

#### Example 6: Complete Time-Domain FM Wave Analysis

**Problem Statement:**
An FM signal, $v(t) = 2000 \sin(2\pi \times 10^8 t + 2 \sin(\pi \times 10^4 t))$, is applied to a $50\,\Omega$ antenna. Determine:
- **(a)** The carrier frequency
- **(b)** The transmitted power
- **(c)** $m_f$
- **(d)** $f_m$
- **(e)** Bandwidth (by two methods)
- **(f)** Power in the largest and smallest sidebands

**Given:**
Comparing $v(t) = 2000 \sin(2\pi \times 10^8 t + 2 \sin(\pi \times 10^4 t))$ with the standard FM equation $v(t) = E_c \sin(2\pi f_c t + m_f \sin(2\pi f_m t))$:
- Peak carrier amplitude: $E_c = 2000\text{ V}$
- Antenna load resistance: $R = 50\,\Omega$

> [!IMPORTANT] Lecture Clarification on Antenna Resistance
> During the lecture, the instructor verbally read the load resistance as "$500\,\Omega$" while the slide displayed "$50\,\Omega$." However, all approved answers in class ($P_{\text{trans}} = 40\text{ kW}$, largest sideband $= 13.46\text{ kW}$, smallest sideband $= 72\text{ W}$) use the slide's **$R = 50\,\Omega$** value.

**Solution:**

- **(a) Carrier frequency ($f_c$):**
  $$2\pi f_c = 2\pi \times 10^8\text{ rad/s} \implies f_c = 10^8\text{ Hz} = 100\text{ MHz}$$

- **(b) Transmitted power ($P_{\text{trans}}$):**
  $$P_{\text{trans}} = \frac{E_c^2}{2R} = \frac{(2000\text{ V})^2}{2(50\,\Omega)} = \frac{4{,}000{,}000}{100} = 40{,}000\text{ W} = 40\text{ kW}$$

- **(c) Modulation index ($m_f$):**
  Reading the coefficient of the modulating sine term directly:
  $$m_f = 2$$

- **(d) Modulating frequency ($f_m$):**
  $$2\pi f_m = \pi \times 10^4\text{ rad/s} \implies f_m = \frac{\pi \times 10^4}{2\pi} = 5{,}000\text{ Hz} = 5\text{ kHz}$$

- **(e) Bandwidth (by two methods):**
  First, calculate the peak frequency deviation:
  $$\delta f = m_f f_m = 2(5\text{ kHz}) = 10\text{ kHz}$$

  1. **Exact (Bessel) Method:** From Table 4-1 at $m_f = 2.0$, there are $n = 4$ significant sideband pairs ($J_1 = 0.58$, $J_2 = 0.35$, $J_3 = 0.13$, $J_4 = 0.03$, all $\ge 0.01$):
     $$BW_{\text{exact}} = 2 f_m \cdot n = 2(5\text{ kHz})(4) = 40\text{ kHz}$$
  2. **Carson's Formula:**
     $$BW_{\text{Carson}} = 2(\delta f + f_m) = 2(10\text{ kHz} + 5\text{ kHz}) = 30\text{ kHz}$$

- **(f) Power in the largest and smallest sidebands:**
  From Table 4-1 at $m_f = 2.0$, the largest sideband coefficient is $J_1 = 0.58$ and the smallest significant sideband coefficient is $J_4 = 0.03$:
  - **Largest sideband (single sideband at $f_c \pm f_m$):**
    $$P_{1,\text{single}} = J_1^2 P_{\text{trans}} = (0.58)^2 (40\text{ kW}) = 0.3364 \times 40\text{ kW} = 13.456\text{ kW} \approx 13.46\text{ kW}$$
  - **Smallest significant sideband (4th sideband pair at $f_c \pm 4f_m$):**
    - For a single sideband: $P_{4,\text{single}} = J_4^2 P_{\text{trans}} = (0.03)^2 (40{,}000\text{ W}) = 36\text{ W}$.
    - For the sideband **pair** (both upper and lower):
      $$P_{4,\text{pair}} = 2 J_4^2 P_{\text{trans}} = 2(0.03)^2 (40{,}000\text{ W}) = 72\text{ W}$$
    *(Note: Using unrounded exact Bessel values $J_1(2) \approx 0.5767$ and $J_4(2) \approx 0.0340$ yields $P_{1,\text{single}} \approx 13.304\text{ kW}$ and $P_{4,\text{single}} \approx 46.24\text{ W}$, which also appeared in student calculations during the lecture.)*

---

#### Example 7: Actual vs. Approximate Minimum Bandwidth

*(Note: This slide was briefly shown and skipped in the live lecture; the complete solution is provided below.)*

**Problem Statement:**
For an FM modulator with a peak frequency deviation $\delta f = 10\text{ kHz}$, a modulating-signal frequency $f_m = 10\text{ kHz}$, $V_c = 10\text{ V}$, and a $500\text{-kHz}$ carrier, determine:
- **(a)** Actual minimum bandwidth from the Bessel function table
- **(b)** Approximate minimum bandwidth (Carson's Formula)

**Given:**
- $\delta f = 10\text{ kHz}$
- $f_m = 10\text{ kHz}$
- $V_c = 10\text{ V}$, $f_c = 500\text{ kHz}$

**Solution:**

1. **Modulation index:**
   $$m_f = \frac{\delta f}{f_m} = \frac{10\text{ kHz}}{10\text{ kHz}} = 1.0$$

2. **(a) Actual minimum bandwidth (Bessel table):**
   From Table 4-1 at $m_f = 1.0$, the significant coefficients ($|J_n| \ge 0.01$) are $J_0 = 0.77$, $J_1 = 0.44$, $J_2 = 0.11$, and $J_3 = 0.02$. Thus, $n = 3$ pairs of significant sidebands exist:
   $$BW_{\text{actual}} = 2 f_m \cdot n = 2(10\text{ kHz})(3) = 60\text{ kHz}$$

3. **(b) Approximate minimum bandwidth (Carson's Formula):**
   $$BW_{\text{approx}} = 2(\delta f + f_m) = 2(10\text{ kHz} + 10\text{ kHz}) = 40\text{ kHz}$$

---

#### Example 8: Power Distribution Across FM Spectral Components

*(Note: Assigned as seatwork in class because students did not yet have Table 4-1 open; the complete solution is provided below.)*

**Problem Statement:**
An FM transmitter has a power of $10\text{ W}$. If the index of modulation is $1.0$, determine the power in the various frequency components of the signal.

**Given:**
- Total transmitted power: $P_{\text{trans}} = 10\text{ W}$
- Modulation index: $m_f = 1.0$

**Solution:**
From Table 4-1 for $m_f = 1.0$, the Bessel coefficients are:
$$J_0 = 0.77, \quad J_1 = 0.44, \quad J_2 = 0.11, \quad J_3 = 0.02$$

1. **Carrier power ($P_c$):**
   $$P_c = J_0^2 P_{\text{trans}} = (0.77)^2 (10\text{ W}) = 5.929\text{ W}$$

2. **First sideband pair ($f_c \pm f_m$):**
   - Power per sideband: $P_{1,\text{single}} = J_1^2 P_{\text{trans}} = (0.44)^2 (10\text{ W}) = 1.936\text{ W}$
   - Total power in pair: $P_{1,\text{pair}} = 2 J_1^2 P_{\text{trans}} = 2(1.936\text{ W}) = 3.872\text{ W}$

3. **Second sideband pair ($f_c \pm 2f_m$):**
   - Power per sideband: $P_{2,\text{single}} = J_2^2 P_{\text{trans}} = (0.11)^2 (10\text{ W}) = 0.121\text{ W}$
   - Total power in pair: $P_{2,\text{pair}} = 2 J_2^2 P_{\text{trans}} = 2(0.121\text{ W}) = 0.242\text{ W}$

4. **Third sideband pair ($f_c \pm 3f_m$):**
   - Power per sideband: $P_{3,\text{single}} = J_3^2 P_{\text{trans}} = (0.02)^2 (10\text{ W}) = 0.004\text{ W}$
   - Total power in pair: $P_{3,\text{pair}} = 2 J_3^2 P_{\text{trans}} = 2(0.004\text{ W}) = 0.008\text{ W}$

5. **Total power verification:**
   $$P_{\text{total}} = P_c + P_{1,\text{pair}} + P_{2,\text{pair}} + P_{3,\text{pair}} = 5.929 + 3.872 + 0.242 + 0.008 = 10.051\text{ W} \approx 10\text{ W}$$
   *(The $0.051\text{ W}$ discrepancy is solely due to two-decimal-place rounding in Table 4-1.)*

---

#### Example 9: Permissible Range of Maximum Modulation Index

*(Note: Assigned as seatwork in class; the complete solution is provided below.)*

**Problem Statement:**
1. Determine the permissible range in maximum modulation index for commercial FM that has $30\text{ Hz}$ to $15\text{ kHz}$ modulating frequencies.
2. Repeat for a narrowband system that allows a maximum deviation of $10\text{ kHz}$ and $100\text{ Hz}$ to $3\text{-kHz}$ modulating frequencies.

**Solution:**

1. **Commercial FM Broadcast System ($\delta f_{\max} = 75\text{ kHz}$):**
   - At the lowest modulating frequency ($f_{m,\min} = 30\text{ Hz}$):
     $$m_{f,\max} = \frac{\delta f_{\max}}{f_{m,\min}} = \frac{75{,}000\text{ Hz}}{30\text{ Hz}} = 2500$$
   - At the highest modulating frequency ($f_{m,\max} = 15\text{ kHz}$):
     $$m_{f,\min} = \frac{\delta f_{\max}}{f_{m,\max}} = \frac{75\text{ kHz}}{15\text{ kHz}} = 5$$
   - **Permissible range:** $5 \le m_f \le 2500$

2. **Narrowband FM System ($\delta f_{\max} = 10\text{ kHz}$):**
   - At the lowest modulating frequency ($f_{m,\min} = 100\text{ Hz}$):
     $$m_{f,\max} = \frac{\delta f_{\max}}{f_{m,\min}} = \frac{10{,}000\text{ Hz}}{100\text{ Hz}} = 100$$
   - At the highest modulating frequency ($f_{m,\max} = 3\text{ kHz}$):
     $$m_{f,\min} = \frac{\delta f_{\max}}{f_{m,\max}} = \frac{10\text{ kHz}}{3\text{ kHz}} \approx 3.33$$
   - **Permissible range:** $3.33 \le m_f \le 100$

---

#### Carrier Swing and Frequency Swing Concepts

Before solving Examples 10–12, we define two closely related measures of total frequency excursion:

- **Carrier Swing ($C.S.$):** The total peak-to-peak variation in instantaneous frequency from the lowest frequency ($f_{\min}$, corresponding to $T_{\max}$) to the highest frequency ($f_{\max}$, corresponding to $T_{\min}$):
  $$C.S. = f_{\max} - f_{\min} = 2\,\delta f$$
- **Frequency Swing ($F.S.$):** The signed deviation about the resting carrier frequency:
  $$F.S. = \pm\,\delta f_{\text{actual}}$$

---

#### Example 10: Carrier Swing from Percent Modulation (ECE Board Exam, March 1996)

**Problem Statement:**
The carrier swing necessary to provide $80\%$ modulation in the FM broadcasting band is \_\_\_\_\_\_\_\_\_\_.

**Given:**
- Percent modulation: $\%M = 80\%$
- Commercial FM broadcasting band standard: $\delta f_{\max} = 75\text{ kHz}$

> [!IMPORTANT] Board Exam Tip
> Board exam problems that specify "FM broadcasting band" intentionally omit $\delta f_{\max} = 75\text{ kHz}$. You are expected to know this standard value from memory.

**Solution:**

1. Find the actual frequency deviation from the percent modulation formula:
   $$\%M = \frac{\delta f_{\text{actual}}}{\delta f_{\max}} \times 100\%$$
   $$80\% = \frac{\delta f_{\text{actual}}}{75\text{ kHz}} \times 100\% \implies \delta f_{\text{actual}} = 0.80 \times 75\text{ kHz} = 60\text{ kHz}$$

2. Compute the carrier swing:
   $$C.S. = 2\,\delta f_{\text{actual}} = 2(60\text{ kHz}) = 120\text{ kHz}$$

---

#### Example 11: Carrier Swing, Extreme Frequencies, and Modulation Index

**Problem Statement:**
A $107.6\text{ MHz}$ carrier is frequency modulated by a $7\text{ kHz}$ sine wave. The resultant has a frequency deviation of $50\text{ kHz}$. Determine:
- **(a)** Carrier swing ($C.S.$)
- **(b)** $f_{\max}$ and $f_{\min}$
- **(c)** Modulation index ($m_f$)

**Given:**
- $f_c = 107.6\text{ MHz}$
- $f_m = 7\text{ kHz}$
- $\delta f = 50\text{ kHz} = 0.05\text{ MHz}$

**Solution:**

- **(a) Carrier swing:**
  $$C.S. = 2\,\delta f = 2(50\text{ kHz}) = 100\text{ kHz}$$

- **(b) Maximum and minimum frequencies:**
  $$f_{\max} = f_c + \delta f = 107.6\text{ MHz} + 0.05\text{ MHz} = 107.65\text{ MHz}$$
  $$f_{\min} = f_c - \delta f = 107.6\text{ MHz} - 0.05\text{ MHz} = 107.55\text{ MHz}$$

- **(c) Modulation index:**
  $$m_f = \frac{\delta f}{f_m} = \frac{50\text{ kHz}}{7\text{ kHz}} \approx 7.14$$

---

#### Example 12: Modulation Index from Carrier Swing

**Problem Statement:**
What is the $m_f$ of an FM signal having a $C.S.$ of $100\text{ kHz}$ when the modulating signal has a frequency of $8\text{ kHz}$?

**Given:**
- $C.S. = 100\text{ kHz}$
- $f_m = 8\text{ kHz}$

**Solution:**

1. Solve for the frequency deviation:
   $$C.S. = 2\,\delta f \implies 100\text{ kHz} = 2\,\delta f \implies \delta f = 50\text{ kHz}$$

2. Compute the modulation index (unitless):
   $$m_f = \frac{\delta f}{f_m} = \frac{50\text{ kHz}}{8\text{ kHz}} = 6.25$$

---

## 9.6 FM System Characteristics and Practical Considerations

While frequency modulation requires significantly wider bandwidth than amplitude modulation, it offers decisive advantages in noise immunity, power efficiency, and interference rejection. Understanding these system-level characteristics—along with their practical engineering trade-offs—is essential for designing and analyzing real-world FM broadcast and communication links.

### 9.6.1 Advantages and Disadvantages of FM

**Advantages of FM:**
1. **Better noise immunity:** Because intelligence is carried in frequency variations rather than amplitude variations, amplitude-distorting noise has far less impact on the recovered signal.
2. **Superior noise performance and SNR improvement:** FM receivers can trade excess bandwidth for improved output signal-to-noise ratio (SNR).
3. **Rejection of interfering signals via the capture effect:** An FM receiver locks onto the stronger of two co-channel signals and suppresses the weaker one.
4. **Better power utilization and transmitter efficiency:** Because the FM carrier envelope remains constant, all transmitted power is utilized effectively without wasting two-thirds of the power in an unmodulated carrier as in conventional AM. Moreover, constant-envelope modulation allows transmitters to use high-efficiency **Class C RF power amplifiers** ($\approx 80\%$ efficiency), whereas AM requires less efficient linear amplifiers.

**Disadvantages of FM:**
1. **Wider bandwidth:** FM consumes substantially more spectrum than AM (e.g., $60\text{ kHz}$ vs. $20\text{ kHz}$ in Example 4).
2. **Complex and costly circuitry:** FM systems require additional stages such as amplitude limiters, frequency discriminators, and pre-emphasis/de-emphasis networks.
3. **Limited to Line-of-Sight (LOS) propagation:** At VHF and UHF frequencies, coverage is restricted by the Earth's curvature, requiring repeaters to extend range.

### 9.6.2 Noise Suppression: FM vs. AM and Limiter Action

**Noise immunity** refers to the ability of a communication interface to withstand externally coupled noise without corrupting the perceived signal. In radio communications, atmospheric, ignition, and industrial noise manifests primarily as **amplitude spikes** superimposed on the received RF waveform.

In an FM receiver, a **limiter** (a specialized clipper circuit) is placed ahead of the frequency detector. The limiter sets an amplitude threshold and clips off any noise spikes or amplitude variations at the peaks of the received signal, delivering a **constant-amplitude** FM wave to the demodulator. Because the intelligence resides entirely in the zero-crossing rate (frequency) of the wave, clipping the amplitude removes the noise without distorting the message.

By contrast, an **AM detector** relies directly on envelope (amplitude) variations to recover the modulating signal and cannot employ a limiter. Consequently, any noise spike riding on the AM envelope passes directly through to the audio output.

![Figure 9.12: FM Noise Suppression (Limiter Action) & Capture Effect](module-9-figures/fig-9-12-noise-capture.svg)
### 9.6.3 The Capture Effect

The **capture effect** occurs when two co-channel or adjacent-channel FM signals arrive at an FM receiver simultaneously. Due to the nonlinear action of the limiter and demodulator, the receiver **locks onto the stronger signal** and suppresses the weaker signal (as well as weak background noise).

When a mobile FM receiver—such as a car radio driving between two cities operating transmitters on the same frequency (e.g., Washington, D.C. and Baltimore at $90.9\text{ MHz}$)—moves through the overlap zone, the receiver locks onto whichever station produces the stronger field strength at that location. Only when the two signals are nearly equal in strength does reception fluctuate back and forth between them.

A major practical benefit of the capture effect is **frequency reuse**: geographically separated regions (such as Manila and Baguio) can reuse the same FM broadcast frequencies without mutual interference across most of their coverage areas.

### 9.6.4 FM Broadcast Band, Channel Allocation, and Guard Bands

Commercial FM broadcasting operates in the **upper VHF band from $88\text{ MHz}$ to $108\text{ MHz}$**, divided into **$200\text{ kHz}$-wide channels**. Operating in the VHF and UHF ranges provides an inherent noise advantage, as atmospheric and industrial noise is significantly lower there than in the MF and HF bands used by AM broadcasting.

Each $200\text{ kHz}$ FM channel is partitioned as follows:
- **Active modulation bandwidth:** $\pm 75\text{ kHz}$ maximum frequency deviation about the carrier, totaling $150\text{ kHz}$.
- **Guard bands:** Two **$25\text{ kHz}$ guard bands**—one on the lower edge and one on the upper edge of the channel—providing a buffer against adjacent-channel interference:
  $$BW_{\text{channel}} = 25\text{ kHz} + 150\text{ kHz} + 25\text{ kHz} = 200\text{ kHz}$$

![Figure 9.13: Commercial FM Broadcast Channel Allocation (200 kHz Channel)](module-9-figures/fig-9-13-guard-bands.svg)
> [!TIP] Instructor Note — Station Spacing in Practice
> Although each FM channel is $200\text{ kHz}$ wide, broadcast regulators leave intermediate channels unassigned in the same geographic area to further minimize adjacent-channel interference. For example, in Metro Manila, consecutive stations such as $90.7\text{ MHz}$ and $91.5\text{ MHz}$ are separated by $800\text{ kHz}$ ($0.8\text{ MHz}$)—a **4-channel separation** ($4 \times 200\text{ kHz} = 800\text{ kHz}$)—with the intervening channels left unassigned in that area.

### 9.6.5 Line-of-Sight (LOS) Propagation

Above $30\text{ MHz}$ (the VHF and UHF bands used by FM broadcast and mobile radio), radio waves pass through the ionosphere rather than reflecting back to Earth. Consequently, FM relies on **space-wave (line-of-sight) propagation**, which limits the service radius to slightly beyond the optical horizon due to Earth's curvature. To maximize coverage, FM broadcast and cellular antennas must be mounted atop tall towers or high buildings, and **repeaters** are required to relay signals over long distances or around terrain obstacles.

![Figure 9.14: Line-of-Sight (LOS) Propagation Above 30 MHz](module-9-figures/fig-9-14-line-of-sight.svg)
### 9.6.6 Pre-Emphasis and De-Emphasis

#### Motivation
In voice and music signals, high-frequency audio components naturally contain much less energy than low-frequency components. Meanwhile, in an FM demodulator, noise power spectral density increases with frequency (triangular noise spectrum). Because high-frequency intelligence is weak, it is easily contaminated by high-frequency noise—or even overridden via the capture effect—severely degrading the output SNR.

#### Pre-Emphasis (Transmitter Side)
**Pre-emphasis** is a high-pass RC filtering stage placed at the FM transmitter (before the frequency modulator) that **amplifies high-frequency audio signals** relative to low frequencies, raising their amplitude above the noise floor before transmission.

![Figure 9.15: Pre-Emphasis & De-Emphasis Networks and Combined Response](module-9-figures/fig-9-15-pre-de-emphasis.svg)
The standard North American/Philippine FM broadcast pre-emphasis network uses an $RC$ time constant of:
$$\tau = RC = 75\ \mu\text{s}$$

This corresponds to a $-3\text{ dB}$ (or $+3\text{ dB}$ boost) break frequency of:
$$f_c = \frac{1}{2\pi \tau} = \frac{1}{2\pi (75 \times 10^{-6}\text{ s})} \approx 2122\text{ Hz}$$

Key features of the **Pre-Emphasis Curve**:
- **Below $2122\text{ Hz}$:** Gain is flat at $0\text{ dB}$ (no boost; output equals input).
- **At $2122\text{ Hz}$:** Gain reaches $+3\text{ dB}$.
- **From $2122\text{ Hz}$ up to $f_u \ge 30\text{ kHz}$:** Gain increases linearly at **$+6\text{ dB/octave}$** (where an **octave** is a $2:1$ frequency ratio, e.g., $1\text{ kHz} \to 2\text{ kHz} \to 4\text{ kHz} \to 8\text{ kHz}$), reaching $+17\text{ dB}$ at $15\text{ kHz}$.

#### De-Emphasis (Receiver Side)
To restore the original audio tonal balance, the FM receiver uses a complementary **de-emphasis** circuit—a low-pass RC network (series resistor $R_1$ followed by a shunt capacitor $C$ to ground) placed after the frequency demodulator—with the exact same **$75\ \mu\text{s}$ time constant**.

Key features of the **De-Emphasis Curve** and **Combined Emphasis Curve**:
- **Below $2122\text{ Hz}$:** Gain is flat at $0\text{ dB}$.
- **At $2122\text{ Hz}$:** Gain drops to $-3\text{ dB}$.
- **Above $2122\text{ Hz}$:** Gain rolls off at **$-6\text{ dB/octave}$**, reaching $-17\text{ dB}$ at $15\text{ kHz}$.
- **Net Effect ($0\text{ dB}$):** The $+6\text{ dB/octave}$ transmitter boost and $-6\text{ dB/octave}$ receiver attenuation cancel out across the entire audio band, returning the intelligence signal to its original flat frequency response while simultaneously attenuating high-frequency channel noise introduced between the transmitter and receiver.

*(Note: In the lecture slide's combined Emphasis Curve figure, the lower dashed curve label contains a minor textbook typo reading "Pre-emphasis" where it refers to the De-emphasis response.)*

### 9.6.7 Summary of Practical Modulation Applications

The following table summarizes how FM and other modulation schemes are deployed across common communication systems:

| Application | Type of Modulation |
| :--- | :--- |
| AM broadcast radio | AM |
| FM broadcast radio | FM |
| FM stereo multiplex sound | DSB (AM) and FM |
| TV sound | FM |
| TV picture (video) | AM, VSB |
| TV color signals | Quadrature DSB (AM) |
| Cellular telephone | FM, FSK, PSK |
| Cordless telephone | FM, PSK |
| Fax machine | FM, QAM (AM plus PSK) |
| Aircraft radio | AM |
| Marine radio | FM and SSB (AM) |
| Mobile and handheld radio | FM |
| Citizens band radio | AM and SSB (AM) |
| Amateur radio | FM and SSB (AM) |
| Computer modems | FSK, PSK, QAM (AM plus PSK) |
| Garage door opener / TV remote | OOK |
| VCR / Family Radio Service | FM |

---

---

## 9.7 Master Formula Sheet & Quick Reference

### 9.7.1 Angle Modulation & Deviation Formulas

| Quantity | Symbol | Formula | Units / Notes |
| :--- | :---: | :--- | :--- |
| **Unmodulated Carrier** | $e_c(t)$ | $E_c \sin(\omega_c t + \theta)$ | $\omega_c = 2\pi f_c$ |
| **FM Instantaneous Wave** | $e_{\text{FM}}(t)$ | $E_c \sin(\omega_c t + m_f \sin \omega_m t)$ | $\omega_m = 2\pi f_m$ |
| **Frequency Deviation** | $\Delta f$ or $\delta f$ | $\delta f = f_{\max} - f_c = f_c - f_{\min} = k_1 E_m$ | Hz ($k_1$ in Hz/V) |
| **Carrier Swing** | $C.S.$ | $C.S. = 2\,\delta f = f_{\max} - f_{\min}$ | Hz (peak-to-peak frequency swing) |
| **Frequency Swing** | $F.S.$ | $F.S. = \pm \delta f_{\text{actual}}$ | Hz (signed deviation from $f_c$) |
| **FM Modulation Index** | $m_f$ | $m_f = \dfrac{\delta f}{f_m} = \dfrac{k_1 E_m}{f_m}$ | Dimensionless (radians of peak phase shift) |
| **PM Modulation Index** | $m_p$ | $m_p = k E_m$ | Radians ($k$ in rad/V; independent of $f_m$) |
| **FM Percent Modulation** | $\%m$ | $\%m = \dfrac{\delta f_{\text{actual}}}{\delta f_{\max}} \times 100\%$ | $\delta f_{\max}$ set by FCC rules |
| **Deviation Ratio** | $DR$ | $DR = m_{f,\max} = \dfrac{\delta f_{\max}}{f_{m,\max}}$ | Worst-case modulation index |
| **Time-Domain Extremes** | $T_{\min}, T_{\max}$ | $T_{\min} = \dfrac{1}{f_{\max}}, \quad T_{\max} = \dfrac{1}{f_{\min}}$ | $f_{\max} = f_c + \delta f,\; f_{\min} = f_c - \delta f$ |

### 9.7.2 Spectrum, Bandwidth & Power Formulas

| Quantity | Formula | Notes |
| :--- | :--- | :--- |
| **Exact Bessel Bandwidth** | $BW = 2\,n\,f_m$ | $n$ = number of significant sideband pairs from Table 4-1 |
| **Carson's Rule (Approx. BW)** | $BW = 2(\delta f + f_m) = 2f_m(m_f + 1)$ | Covers $\approx 98\%$ of total power |
| **Narrowband FM ($m_f \ll 1$)** | $BW \approx 2f_m$ | Only $J_0$ and $J_1$ pair significant (like AM) |
| **Wideband FM ($m_f \gg 1$)** | $BW \approx 2\,\delta f = C.S.$ | Bandwidth approaches carrier swing |
| **Total Transmitted Power** | $P_{\text{trans}} = \dfrac{E_c^2}{2R}$ | Constant! Independent of $m_f$ |
| **Carrier Component Power** | $P_0 = J_0^2 \times P_{\text{trans}}$ | Can drop to $0$ at Bessel nulls ($m_f \approx 2.4, 5.5, 8.65$) |
| **Single Sideband Power (order $n$)** | $P_n = J_n^2 \times P_{\text{trans}}$ | Total power in $n$-th pair (USB + LSB) is $2J_n^2 P_{\text{trans}}$ |
| **Power Conservation** | $P_{\text{total}} = \left(J_0^2 + 2\sum_{n=1}^{\infty} J_n^2\right) P_{\text{trans}} = P_{\text{trans}}$ | Sidebands draw power from the carrier |

### 9.7.3 FCC Rules, Broadcast Standards & Emphasis Networks

| Standard / Parameter | Value |
| :--- | :--- |
| **Commercial FM Broadcast Band** | $88\text{–}108\text{ MHz}$ |
| **Commercial FM Channel Width** | $200\text{ kHz}$ total ($150\text{ kHz}$ signal $[\pm 75\text{ kHz}]$ + two $25\text{ kHz}$ guard bands) |
| **Commercial FM Max Deviation ($\delta f_{\max}$)** | $\pm 75\text{ kHz}$ ($f_{m,\max} = 15\text{ kHz} \implies DR = 5$) |
| **TV Sound Carrier Max Deviation** | $\pm 25\text{ kHz}$ ($f_{m,\max} = 15\text{ kHz} \implies DR = 1.67$) |
| **Two-Way Mobile / Public Safety Max Deviation** | $\pm 5\text{ kHz}$ ($f_{m,\max} = 3\text{ kHz} \implies DR = 1.67$) |
| **Pre-emphasis / De-emphasis Time Constant ($\tau$)** | $\tau = RC = 75\ \mu\text{s} \implies f_c = \dfrac{1}{2\pi RC} \approx 2122\text{ Hz}$ |
| **Emphasis Slope** | $+6\text{ dB/octave}$ (Pre-emphasis HPF) / $-6\text{ dB/octave}$ (De-emphasis LPF) |

---

## 9.8 End-of-Chapter Review & Self-Check Questions

Test your mastery of Module 9 before moving on. Try answering each question before checking the answer key below.

### Conceptual Questions

1. **AM vs. FM Power Conservation:** Why does a balanced modulator suppress the AM carrier, and how does FM's total transmitted power behave differently as the modulation index increases?
2. **FM vs. PM Sensitivity:** If you double the modulating frequency $f_m$ while keeping the modulating amplitude $E_m$ constant, what happens to the frequency deviation $\delta f$ and modulation index in **(a)** FM and **(b)** PM?
3. **Time-Domain Identification:** On an oscilloscope displaying both a modulating sine wave and an angle-modulated wave, how can you tell whether the signal is FM or PM?
4. **Carrier Nulls:** At what values of $m_f$ (up to $m_f = 10$) does the carrier component in an FM signal completely disappear? Where does the carrier's power go when this happens?
5. **Guard Bands & Local Spacing:** Explain why a $200\text{ kHz}$ commercial FM channel uses only $\pm 75\text{ kHz}$ for modulation, and why local FM stations in the same city are typically spaced $800\text{ kHz}$ apart.
6. **Pre-emphasis & De-emphasis:** Why does FM noise disproportionately affect high-frequency modulating signals, and how do the $75\ \mu\text{s}$ pre-emphasis and de-emphasis networks fix this without distorting the audio?

### Quantitative Practice Problems

7. An FM transmitter has a rest frequency of $f_c = 98.5\text{ MHz}$ and a frequency deviation of $\delta f = 45\text{ kHz}$ when modulated by a $5\text{ kHz}$ audio tone. Find:
   - **(a)** The maximum and minimum instantaneous frequencies ($f_{\max}, f_{\min}$)
   - **(b)** The carrier swing ($C.S.$)
   - **(c)** The modulation index ($m_f$)
   - **(d)** The percent modulation (assuming commercial FM broadcast rules)
8. Using **Table 4-1**, determine the **exact bandwidth** and **Carson's Rule bandwidth** for an FM signal with $f_m = 8\text{ kHz}$ and $\delta f = 24\text{ kHz}$ (use $|J_n| \ge 0.01$ and compare with $|J_n| \ge 0.10$).
9. An FM transmitter outputs $P_{\text{trans}} = 20\text{ kW}$ at $m_f = 2.0$. Using Table 4-1 ($J_0 = 0.22,\; J_1 = 0.58,\; J_2 = 0.35,\; J_3 = 0.13,\; J_4 = 0.03$), calculate the power in the **carrier** ($P_0$) and in the **first sideband pair** ($2P_1$).
10. Calculate the cutoff frequency $f_c$ of a standard FM pre-emphasis/de-emphasis network with $\tau = RC = 75\ \mu\text{s}$.

---

### Answer Key

1. **AM vs. FM Power:** In AM, the carrier carries no intelligence and consumes $\frac{2}{3}$ of total transmitted power, so a balanced modulator suppresses it to save power. In FM, total transmitted power $P_t = E_c^2/(2R)$ stays **constant** regardless of $m_f$; as $m_f$ increases, power shifts from the carrier ($J_0$) into the sidebands ($J_1, J_2, \dots$).
2. **FM vs. PM when $f_m$ doubles ($E_m$ constant):**
   - **(a) FM:** $\delta f = k_1 E_m$ stays **constant**, while $m_f = \delta f / f_m$ is **halved**.
   - **(b) PM:** $m_p = k E_m$ stays **constant**, while the equivalent frequency deviation $\delta f = m_p f_m$ **doubles**.
3. **Time-Domain Identification:** In **FM**, maximum frequency compression occurs at the **positive peak** ($+V_{\max}$) and maximum expansion at the **negative trough** ($-V_{\max}$). In **PM**, maximum compression and expansion occur at the **zero-crossing points** (where the modulating slope $de_m/dt$ is steepest).
4. **Carrier Nulls:** $J_0(m_f) = 0$ at $m_f \approx 2.4,\; 5.5,\; 8.65$. All of the carrier's power is redistributed into the sidebands.
5. **Guard Bands & Local Spacing:** The $\pm 75\text{ kHz}$ ($150\text{ kHz}$ total) active swing leaves **$25\text{ kHz}$ guard bands** on both the upper and lower edges of the $200\text{ kHz}$ channel to prevent adjacent-channel interference. Local stations are spaced $800\text{ kHz}$ (4 channels) apart to provide strong isolation against receiver selectivity limits and capture-effect overlap.
6. **Pre-emphasis & De-emphasis:** In FM, noise voltage rises linearly with frequency (triangular noise spectrum), degrading SNR at high audio frequencies. Pre-emphasis (a $75\ \mu\text{s}$ high-pass RC filter at the transmitter) boosts high-frequency audio by $+6\text{ dB/octave}$ above $2.12\text{ kHz}$ before noise enters the channel; de-emphasis (a matching $75\ \mu\text{s}$ low-pass RC filter at the receiver) attenuates both the boosted audio and the channel noise by $-6\text{ dB/octave}$, restoring a flat $0\text{ dB}$ audio response while significantly suppressing high-frequency noise.
7. **Problem 7:**
   - **(a)** $f_{\max} = 98.545\text{ MHz}$, $f_{\min} = 98.455\text{ MHz}$
   - **(b)** $C.S. = 2(45\text{ kHz}) = 90\text{ kHz}$
   - **(c)** $m_f = 45\text{ kHz} / 5\text{ kHz} = 9.0$
   - **(d)** $\%m = (45\text{ kHz} / 75\text{ kHz}) \times 100\% = 60\%$
8. **Problem 8:** $m_f = 24 / 8 = 3.0$. From Table 4-1 at $m_f = 3.0$: $J_0 = -0.26,\; J_1 = 0.34,\; J_2 = 0.49,\; J_3 = 0.31,\; J_4 = 0.13,\; J_5 = 0.04,\; J_6 = 0.01$.
   - Exact ($|J_n| \ge 0.01$): $n = 6 \implies BW = 2(6)(8\text{ kHz}) = 96\text{ kHz}$ (or with $|J_n| \ge 0.10$: $n = 4 \implies 64\text{ kHz}$).
   - Carson's Rule: $BW = 2(24 + 8) = 64\text{ kHz}$.
9. **Problem 9:**
   - Carrier power: $P_0 = (0.22)^2 (20\text{ kW}) = 0.0484 \times 20\text{ kW} = 0.968\text{ kW}$ ($968\text{ W}$).
   - First sideband pair power: $2P_1 = 2(0.58)^2 (20\text{ kW}) = 2(0.3364)(20\text{ kW}) = 13.456\text{ kW}$.
10. **Problem 10:** $f_c = \dfrac{1}{2\pi \tau} = \dfrac{1}{2\pi (75 \times 10^{-6}\text{ s})} \approx 2122.07\text{ Hz}$ ($\approx 2.12\text{ kHz}$).
