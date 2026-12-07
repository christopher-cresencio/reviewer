# ECEN 202 — Module 10: Radio Receivers (Verbatim Lecture & Slide Capture)

- **Source Video:** `Copy of 11-23-2026.mp4` (`2:25:27`, 145 minutes)
- **Instructor:** Engr. Jo-Ann V. Magsumbol, PECE, AER, CSSYB, ACPE, PhD ECE
- **Format:** Chronological clean-verbatim lecture transcript interleaved with exact slide/PDF/whiteboard text, LaTeX equations, diagram/circuit descriptions, teacher handwritten annotations, and embedded keyframe snapshots.
- **Note on Phase 1:** Nothing is summarized or omitted—every spoken explanation, tangent, Tagalog/Taglish aside, student Q&A, slide bullet, and handwritten annotation is preserved verbatim.

---

# Module 10: Radio Receivers — Part 1 (00:00–29:59)

---

## [00:00–00:26] Introduction & PowerPoint Deck Preview — Module 10: Radio Receivers

**Slide / Deck Text (`Module 10 - Radio Receivers.pptx`):**
- **Slide 2 (Title Slide, `00:18`):**
  > **MODULE 10**  
  > **RADIO RECEIVERS**  
  > Prepared by:  
  > Dr. Jo-Ann V. Magsumbol, PECE, AER, CSSYB, ACPE
- **Slide Sorter Overview (`00:09–00:17`, `00:21–00:26`):**
  - Slide 1: Classroom utilization notice (*"This material is for classroom utilization only. Only those who are currently enrolled in this subject course are allowed to use it. No one is authorized to share or upload or reproduce this material without the permission of the one who compiled."*)
  - Slide 2: Title slide (*Module 10: Radio Receivers*)
  - Slide 3: *Objectives* (1. Define radio receiver; 2. Discuss the parameters used in radio receivers; 3. Discuss the two types of radio receiver; 4. Explain the theory of superheterodyne; 5. Illustrate and identify the parts of a simple superheterodyne receiver.)
  - Slide 4: *Radio Receiver* (definitions)
  - Slide 5: *Functions of Radio Receiver* (A. Selection, B. Reception, C. Detection, D. Reproduction)
  - Slide 6: *Selection*
  - Slides 7–9 (partially visible): *Reception*, *Detection*, *Reproduction*

**Visual Description:**
- At `00:00–00:03`, the screen shows the meeting avatar (`J` for Jo-Ann Magsumbol) and "Jo-Ann Magsumbol has started screen sharing".
- At `00:09` and `00:21–00:24`, PowerPoint is open in Slide Sorter view (`Slide 2 of 91`), briefly going full-screen on Slide 2 at `00:18` (showing a faded telecom tower background with the Polytechnic University of the Philippines 1904 seal watermark) before switching via the Windows taskbar to Adobe Acrobat (`fm + rx.pdf`, 29 pages) to review the previous FM lecture first.

![Module 10: Radio Receivers Title Slide](module-10-frames/p1_01_module10_title.jpg)

### Verbatim Transcript

**[00:00]** Okay, let's get started with our next topic, which is all about radio receiver. But prior to that, let me have a review first.

---

## [00:27–01:48] `fm + rx.pdf` (Page 1 of 29) — FM Theory Review

**Slide / PDF Text:**
- Handwritten whiteboard page titled **"FM theory"** (no pre-printed PDF text; entire page consists of the teacher's handwritten notes).

**Teacher's Handwritten Annotations & Derivations:**
- **Top-left title:** `FM theory`
- **Block diagram (left-to-center):**
  - Input on the left: $e_m(t)$ written above $E_m \cos \omega_m t$, with an arrow labeled $f_m$ pointing right into a rectangular block labeled `Freq. Mod`.
  - Bottom input pointing up into the `Freq. Mod` block: $e_c(t)$.
  - Below $e_c(t)$:
    $$e_c \sin(\omega_c + \phi)t$$
    with an underbrace beneath $\omega_c + \phi$ labeled $\theta$.
  - Output arrow exiting the right of `Freq. Mod`, labeled:
    $$e_{\text{FM}}(t) = E_c \sin(\omega_c t + m_f \sin \omega_m t)$$
- **Annotation below $m_f$ (right side):**
  - A squiggly downward arrow from $m_f$ pointing to:
    $$\frac{\delta f}{f_m}$$
    (handwritten $\delta f / f_m$ representing $\frac{\Delta f}{f_m}$).

**Diagram Description:**
- A clean, black-ink block diagram of a frequency modulator (`Freq. Mod`) showing the modulating signal $e_m(t) = E_m \cos \omega_m t$ entering from the left at frequency $f_m$, the carrier signal $e_c(t)$ entering from below, and the resulting FM wave $e_{\text{FM}}(t)$ exiting to the right, with $m_f$ expanded underneath into $\Delta f / f_m$.

![FM Theory Block Diagram and Equation](module-10-frames/p1_02_fm_theory.jpg)

### Verbatim Transcript

**[00:18]** Review muna natin yung discussion natin last time. Okay? So last time we talked about FM or frequency modulation, and in frequency modulation, we have the frequency modulator, and there are two inputs: yung ating modulating signal represented by $e_m(t)$, and in terms of equation, we usually represent it in terms of cosine, which is equal to the peak value of $E_m \cos(\omega_m t)$.

**[00:50]** And for the frequency modulator, other input is carrier signal or $e_c(t) = E_c \sin(\omega_c + \phi(t))$ wherein $\omega_c + \phi$ is the $\theta$.

**[01:13]** And for our FM, we input the modulating signal and the carrier signal to the frequency modulator, we will have the FM signal. And for the FM signal, we have carrier, you see, peak amplitude, then $\sin(\omega_c t + m_f \sin(\omega_m t))$. And we know that this modulation index $m_f$ is equivalent to the frequency deviation divided by $f_m$ ($\frac{\Delta f}{f_m}$).

---

## [01:48–07:59] `fm + rx.pdf` (Page 2 of 29) — Frequency Deviation, $f_{\max}$ / $f_{\min}$, and Angle Modulation (FM vs. PM)

*(Note: At `01:48`, the teacher briefly flashes Page 3 before returning to Page 2 at `01:51` through `07:59`.)*

**Slide / PDF Text:**
- Handwritten whiteboard page (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top-left labels:** `s.a.` and `f.d.`
- **Left-side vertical frequency-deviation diagram:**
  - Three vertical guide lines: left line labeled $f_{\min}$, center axis labeled $f.c.$ ($f_c$), right line labeled $f_{\max}$.
  - Horizontal dimension marks above the axis: $-\delta f$ (from $f_c$ to $f_{\min}$) and $+\delta f$ (from $f_c$ to $f_{\max}$).
  - Below the horizontal axis, a modulating sine wave is drawn **rotated $90^\circ$ vertically** along the $f_c$ center line, swinging between $+$ (right, toward $f_{\max}$) and $-$ (left, toward $f_{\min}$):
    - First cycle: standard amplitude reaching the $f_{\max}$ and $f_{\min}$ guide lines.
    - Second cycle: smaller amplitude (narrower swing, labeled $+$ and $-$ inside the peaks, not reaching $f_{\max}$/$f_{\min}$).
    - Third cycle: larger amplitude (overshooting past the $f_{\max}$ and $f_{\min}$ guide lines).
    - Fourth cycle (bottom): higher-frequency cycle with the same amplitude as the first cycle, touching the $f_{\max}$ and $f_{\min}$ guide lines.
- **Top-right equations:**
  $$f_{\max} = f_c + \delta f \qquad f_{\min} = f_c - \delta f$$
  $$\delta f \propto e_m$$
- **Middle-right Angle Modulation comparison:**
  - Heading: `∠ Modulation`
  - `(1) FM` (with `F` underlined twice) $\Rightarrow$ arrow pointing to a graph of $\phi$ (red) / $\delta f$ (black) on the vertical axis vs. $e_m$ on the horizontal axis, showing a straight diagonal line through the origin with black and red projection lines demonstrating direct proportionality.
  - `(2) PM` (with `P` underlined twice), with a red arrow pointing to the same $\phi$ vs. $e_m$ graph.
- **Bottom-right graph ($\delta$ vs. $f_m$):**
  - Vertical axis: $\delta$ (deviation); horizontal axis: $f_m$ (modulating frequency).
  - Horizontal purple/green line labeled **`FM`** (constant deviation regardless of $f_m$).
  - Thick orange diagonal line starting from the origin and rising linearly, labeled **`PM`** (deviation increases directly with $f_m$).

**Diagram Description:**
- Left: Vertical time-vs-frequency swing diagram illustrating how instantaneous frequency deviation $\pm \Delta f$ tracks the amplitude of the modulating signal $e_m$ independently of $f_m$.
- Right: Two comparison plots distinguishing FM and PM: both FM frequency deviation and PM phase deviation increase linearly with modulating amplitude $e_m$, whereas as modulating frequency $f_m$ increases, FM deviation stays constant while PM deviation increases linearly.

![Frequency Deviation and FM vs PM Angle Modulation Graphs](module-10-frames/p1_03_freq_deviation_fm_pm.jpg)

### Verbatim Transcript

**[02:02]** And we also have last time, for our carrier frequency, so nag-su-swing yung ating carrier frequency between the maximum value, which is $f_{\max}$, and the minimum value represented by $f_{\min}$. By what amount? Amount equal to frequency deviation, represented by positive frequency deviation ($+\Delta f$) or negative frequency deviation ($-\Delta f$).

**[02:35]** And then we say that this frequency deviation is directly proportional to the amplitude of the modulating signal. Ibig sabihin, habang lumalaki yung amplitude ng ating modulating signal, lalaki din yung frequency deviation. Kaya dito sa picture natin, ni-return it 90 degrees yung ating amplitude or modulating signal represented by this positive and negative. So habang nagiging mataas yung amplitude from zero—yung reference natin na amplitude, zero—magiging positive siya until such time ma-reach niya yung maximum. Pag na-reach niya yung maximum amplitude, mare-reach din niya yung maximum frequency.

**[03:17]** Ganun din pag bumababa naman siya, babalik siya dun sa carrier frequency or center frequency. And then when it cross the negative side, or bababa dito sa negative side yung amplitude natin, bababa din yung frequency deviation natin by an amount of this value, until such time ma-reach natin yung maximum negative na amplitude, that will be equivalent to $f_{\min}$.

**[03:49]** And again, sa scenario na 'to, yung isang period natin ay lumiit yung amplitude. Dahil lumiit yung amplitude natin, mapapansin niyo yung bagong frequency deviation ito na, maliit din. Ganun din dito ay maliit frequency deviation niya.

**[04:08]** Ngayon, pag nilakihan naman natin yung amplitude—ito lumagpas siya dun sa line natin—so ang mangyayari sa frequency deviation natin, lalagpas din siya dito. Dito na yung magkakaroon ng bagong frequency deviation.

**[04:22]** And then at this point, so you would notice at this particular instant of time, parehas sila nitong scenario na 'to ng amplitude, 'di ba? Nagkaiba lang sila sa frequency. Mas mabilis yung—or mas mataas—mas mataas yung frequency nito. But it doesn't matter, kasi ang tinitingnan natin dito ay amplitude lang ng modulating signal. So pag pino-project natin siya sa taas, parehas lang sila ng frequency deviation. Ito, parehas lang sila ng frequency deviation nung unang signal. Kasi nga, frequency deviation is directly proportional to the amplitude of the modulating signal.

**[05:05]** Now, for our $f_{\max}$, equal siya dun sa carrier frequency, yung reference natin, tapos dinagdag, 'di ba? So ang dinagdag natin itong frequency deviation. So ito yung frequency deviation. So that's why we have $f_c + \Delta f$, yun yung $f_{\max}$ natin. Ganun din yung $f_{\min}$. Reference natin ulit $f_c$, tapos nabawasan siya ng amount ng deviation, so that will be $f_c - \Delta f$.

**[05:56]** And then we have this FM, 'di ba dalawa yung klase ng angle modulation, angle kasi 'to eh. Two types of angle modulation: we have FM, frequency modulation, and phase modulation. Sa frequency modulation, ito yung graph natin. Ito yung amplitude of the modulating signal, ito yung frequency deviation. So yung kulay itim, habang tinataasan natin yung amplitude ng modulating signal, yung frequency deviation tumataas din. Si PM, yung pula naman, itong phase deviation, ibig sabihin, habang tumataas din yung amplitude ng modulating signal, tataas din yung phase deviation.

**[06:42]** Now, in this particular case, pagka ang pinag-uusapan naman natin ay frequency ng modulating signal represented by $f_m$, makikita niyo na sa FM or frequency modulation, itong modulating frequency signal, so all throughout constant siya, 'di ba? Hindi nagbabago. Katulad nitong scenario na 'to, ito yung frequency niya, tapos itong isa parehas lang din sila ng amplitude, sa frequency lang sila nagkaiba, pero parehas pa rin yung deviation, 'di ba? Ito parehas oh. Parehas. So dito rin makikita niyo kung ang frequency ko dito ay $1\text{ k}$, ang deviation niya constant. Pag ginawa kong $2\text{ k}$, constant pa rin kasi ito yung graph natin para sa FM, hindi nagbabago.

**[07:37]** But in PM, phase modulation ang pinag-uusapan natin, yung pag binago daw natin 'tong frequency—binago natin 'yan, here going to here—tapos ang pinag-uusapan natin ay phase modulation, tataas din yung phase deviation. So directly proportional siya. Kaya yung graph natin itong kulay orange for phase modulation. So that's the difference.

---

## [08:00–09:11] `fm + rx.pdf` (Page 3 of 29) — Percent Modulation ($\%M$) and Deviation Ratio ($DR$)

**Slide / PDF Text:**
- Handwritten whiteboard page (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top formula (Percent Modulation):**
  $$\%M = \frac{\delta f_{\text{actual}}}{\delta f_{\max}} \times 100\%$$
  - $\delta f_{\max}$ in the denominator is circled, with an arrow pointing from it to the handwritten note: `FCC Rules`.
- **Middle-to-bottom section (Deviation Ratio):**
  - `DR. = worst case scenario`
  - Below it, inside a large rectangular box:
    $$m_{f\max} = \frac{\delta f_{\max}}{f_{m\max}}$$
  - A curved arrow leads from the right side of the box up to `worst case scenario`, with two diagonal slash marks `//` at the bottom-right corner of the box.

![Percent Modulation and Deviation Ratio Formulas](module-10-frames/p1_04_percent_mod_deviation_ratio.jpg)

### Verbatim Transcript

**[08:11]** [audio cut/pause] ...na pumapasok.

**[08:15]** So for this one, sa AM nung nag-compute tayo ng percent modulation, we simply multiply small letter $m$ by $100\%$. Not with FM. Sa FM, kina-calculate natin yung percent modulation using actual frequency deviation over maximum frequency deviation ($\frac{\Delta f_{\text{actual}}}{\Delta f_{\max}}$). Tapos yung maximum frequency deviation dapat kabisado natin, kasi nakalagay yun sa table nung FCC, if you can recall yung discussion natin last time, 'di ba? So you have to memorize, kasi hindi binabanggit or ibinibigay during board exam yung value ng frequency deviation maximum. Dapat kabisado per applications. Then we multiply it by $100\%$, with that we will be able to solve for percent modulation.

**[09:11]** We also have what we call $DR$. Ano yung $DR$? Deviation ratio. Deviation ratio happens when there is a worst-case scenario. Bakit niyo sinabing worst-case scenario? Kasi yung modulation index natin ay naka-maximum. Ba't siya magiging maximum? Dahil yung ating frequency deviation maximum over $f_{m,\max}$ ($\frac{\Delta f_{\max}}{f_{m,\max}}$), parehas silang maximum, naka-maximum. Dahil pag naka-maximum 'yan, madaming sidebands, kasi tataas 'tong modulation index natin. Kaya tinawag siya na worst-case scenario. Hindi na pwedeng greater than that value, yun na yung worst-case. Okay?

---

## [09:12–10:44] `fm + rx.pdf` (Page 4 of 29) — Bandwidth (BW) Calculation

**Slide / PDF Text:**
- Handwritten whiteboard page titled **`BW Calculation`** (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top-left title:** `BW Calculation`
- **Method 1 (top-left):**
  - `1) Exact BW`
  - $\text{BW} = 2 f_m \cdot n$
  - Arrow from $n$ pointing up-right to `# of pairs of sideband.` and below it `BFT` (Bessel Function Table).
  - Below the formula: $m_f = ? \implies n$
- **Method 2 (bottom-left):**
  - `② Carson's Formula`
  - $\text{BW} = 2(\delta f + f_m)$
- **Method 3 (top-right):**
  - `③ NBFM`
  - $m_f \ll 1$
  - $\text{BW} = 2 f_m$
- **Method 4 (bottom-right):**
  - `④ WBFM`
  - $m_f \gg 1$
  - $\text{BW} = 2 \delta f$

![FM Bandwidth Calculation Methods](module-10-frames/p1_05_bw_calculation.jpg)

### Verbatim Transcript

**[10:00]** So for number four... So we have also last time calculated bandwidth sa FM. So sa bandwidth calculation, meron tayong tinatawag na exact bandwidth method. Sa exact bandwidth method, $\text{BW} = 2 f_m \times n$. Yung $n$ natin, 'yan yung number of pairs of sidebands. Tapos yung number of pairs of sidebands makikita natin sa Bessel function table. So dapat ma-compute muna natin yung modulation index, kasi ang makikita sa Bessel function table ay modulation index. Pag alam na natin yung modulation index, malalaman natin yung $n$, which is the number of pairs of sidebands.

**[10:49]** Another way of computing the bandwidth is through Carson's formula. So sa Carson's formula, bandwidth is calculated as twice the sum of frequency deviation plus $f_m$ ($\text{BW} = 2(\Delta f + f_m)$). So 'yan yung ginagamit natin dahil 'di ba sabi natin ang FM or frequency modulation infinite number of sidebands niya? So kung infinite, paano ka nga naman makakapag-compute ng bandwidth, 'di ba? So we just need the $99\%$ lang nung bandwidth that is enough to represent the entire message or represent the message itself. So 'yan yung Carson's formula.

**[11:36]** Third way of calculating the bandwidth is tinatawag nating narrowband FM. Narrowband FM happens when modulation index is very, very small or less than $1$. Pag less than $1$ siya... **[10:00]** ...bandwidth is equivalent to $2 f_m$. Kasi magka-cancel out 'tong deviation. Wideband FM naman pag ang modulation index natin is very, very high or greater than $1$, and bandwidth is equal to twice frequency deviation ($\text{BW} = 2 \Delta f$).

**[10:21]** So 'yun yung formula niya. So in short, yung narrowband FM para lang din siyang AM. 'Di ba kasi ito yung formula natin sa AM: $2 f_m$. The difference only is that syempre mas immune 'to sa noise kasi nga yung information natin nakakarga sa frequency change or variation. Unlike in AM, yung information natin nakakarga sa amplitude.

---

## [10:45–13:26] `fm + rx.pdf` (Page 5 of 29) — Power Calculations & FM Spectrum Analyzer

**Slide / PDF Text:**
- Handwritten whiteboard page titled **`Power Calculations`** (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top-left:**
  - Title: `Power Calculations`
  - Boxed equation: $P_T = \text{constant}$ (double-underlined under `constant`).
  - Below it: $P = \frac{V^2}{R}$, with $V^2$ circled and an arrow pointing right to `Amp` (underlined twice), indicating constant amplitude.
  - Bottom-left boxed equation:
    $$P_C = \frac{{E_c}^2}{2R}$$
    with a double-lined arrow pointing to it from the bottom.
- **Top-right note:**
  - `FM info is contained in freq. variation` (with `in freq.` underlined twice).
- **Center Spectrum Analyzer (`s.a.`) plot:**
  - Horizontal frequency axis centered at $f_C$.
  - Seven vertical spectral lines symmetrically placed around $f_C$:
    - Center: $J_0$
    - First pair: $J_1$ (left and right)
    - Second pair: $J_2$ (left and right)
    - Third pair: $J_3$ (left and right)
- **Bottom-right braced list of component powers:**
  - $P_c = {J_0}^2 P_T$
  - $P_1 = {J_1}^2 P_T$
  - $P_2 = {J_2}^2 P_T$
  - $\vdots$
  - $P_N = {J_N}^2 P_T$
- **Bottom equation:**
  $$P_T = P_c + 2(P_1 + P_2 + P_3 + \dots + P_N)$$

**Diagram Description:**
- Center-bottom shows a schematic spectrum analyzer display (`s.a.`) of an FM signal centered at $f_c$, with Bessel-function amplitudes $J_0$ (carrier) and sideband pairs $J_1, J_2, J_3$, paired with the total transmitted power summation formula.

![FM Power Calculations and Spectrum Analyzer](module-10-frames/p1_06_power_calculations.jpg)

### Verbatim Transcript

**[10:51]** Let me go to page...

**[10:55]** So yung power calculations naman. Sa power, let us recall that power in AM is calculated as $P_t = P_c (1 + \frac{m^2}{2})$. In short, yung power transmitted ng AM depende sa modulation index, yung $m$. Ngayon yung $m$ natin is the ratio of $\frac{E_m}{E_c}$. So pagka nilalakihan natin yung $E_m$, lalaki din syempre yung $m$. Lumaki yung $m$, lalaki yung $P_t$.

**[11:28]** Not with FM. Sa FM kasi, power is constant. Syempre yung figure ng FM natin, 'di ba, na signal constant yung amplitude, 'di naman nabago yung amplitude. Ang pinapabago natin, frequency ng carrier signal. So dahil 'di mo naman binago yung amplitude, natural, constant ang power. Kasi $P = \frac{V^2}{R}$. At itong $V^2$ na 'yan has something to do with amplitude. So since hindi natin binago, 'di constant siya. And we compute power of the carrier as $\frac{E_c^2}{2R}$.

**[12:12]** And to compute for the total power in FM, that will be equal to power of the carrier plus power of the sidebands, twice the sum of the sidebands. Bakit? Kasi in FM, as we have mentioned again, FM's information is contained in frequency variation. And kung ito yung ating spectrum analyzer output, yung $J_0$ nire-represent siya ni carrier, relative amplitude ng carrier. $J_1$, relative amplitude of first pair. Second pair is represented by $J_2$. $J_3$ is the third pair of sideband.

**[12:56]** So i-mu-multiply lang muna natin bago mo ma-compute yung total transmitted power na ito. Kailangan mong ma-compute yung $P_c$. Since yung $P_c = J_0^2 \times P_t$ (P transmitted). Yung $J$ na 'to, ito yun, galing sa Bessel function table. Yung $P_1$, that's the first pair $J_1$, ito yun, again galing yung amplitude niya sa Bessel function table, and then $P$ transmitted. Yung $P$ transmitted, $P$ carrier din yun kasi nga constant yung amplitude ng carrier, 'di ba?

**[13:34]** So ngayon, pag in-add natin lahat 'tong components na 'to, 'yan isa-isa, ito yung formula niya. 'Di ba? Tapos pag in-add natin lahat 'yan, dapat yung summation ng carrier plus all the sideband components, dapat equal siya dito, yung $P_c$ or $P$ transmitted. Okay? Kasi nga constant lang yung amplitude.

---

## [13:27–14:11] `fm + rx.pdf` (Page 6 of 29) — Carrier Swing ($C.S.$) and Frequency Swing ($F.S.$)

**Slide / PDF Text:**
- Handwritten whiteboard page (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top-left boxed formula:** `C.S. = 2δf` ($C.S. = 2\Delta f$)
- **Top-right boxed formula:** `F.S. = ± δf` ($F.S. = \pm\Delta f$)
- **Middle-left frequency line diagram:**
  - Horizontal axis with three vertical ticks: $f_{\min}$ (left), $f_c$ (center), $f_{\max}$ (right).
  - Arrows pointing outward from $f_c$ to $f_{\min}$ and $f_{\max}$.
  - Dimension spans above labeled $-\delta f$ (left) and $+\delta f$ (right).
- **Bottom-left derivation:**
  $$f_{\max} = f_c + \delta f$$
  $$f_{\min} = f_c - \delta f$$
  $$CS = f_{\max} - f_{\min}$$

![Carrier Swing and Frequency Swing](module-10-frames/p1_07_carrier_freq_swing.jpg)

### Verbatim Transcript

**[14:04]** And let's go to number six. So, since our carrier is swinging between—yung carrier natin ay nag-su-swing between maximum and minimum, and we say $\text{maximum} = f_c + \Delta f$, and $f_{\min} = f_c - \Delta f$. So ang carrier swing is equal to maximum minus minimum ($\text{CS} = f_{\max} - f_{\min}$). Kasi nga yung carrier mo nag-su-swing between maximum and minimum. And substituting these two—these values to this, it will give us $\text{carrier swing} = 2 \Delta f$ (twice frequency deviation).

**[14:46]** Pag frequency swing ang pinag-uusapan natin, gagawin mo lang siyang positive-negative frequency deviation ($\pm \Delta f$). Ito, carrier swing yung buo kinuha natin, 'di ba? One frequency deviation, another one frequency deviation, so kaya twice frequency deviation.

---

## [14:12–15:08] `fm + rx.pdf` (Page 7 of 29) — Silicon Diode Review (Rectifier, Switch, Clipper, Clamper)

**Slide / PDF Text:**
- Handwritten whiteboard page (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top-left diode symbol & labels:**
  - Diode schematic symbol with `P` (anode) and `N` (cathode), electron symbol `e` on the left, and a unidirectional current arrow pointing right labeled `I`.
  - To the right: `rectifier`, `switch`, `Si`.
- **Bottom-left $I_F$ vs. $V_F$ characteristic curve:**
  - Vertical axis: $I_F$; horizontal axis: $V_F$.
  - Curve stays near zero until $V_F = 0.7$, then rises sharply vertically.
- **Top-right rectifier configurations:**
  - `1) Series`
  - `2) Shunt`
  - Brace connecting them to a diode symbol and `HW` (half-wave), `FW` (full-wave), `CT` (center-tapped) with a checkmark `✓`.
- **Bottom-right diode wave-shaping circuits:**
  - `clipper → remove / limit` (underlined)
  - `clamper → reference` (underlined)

**Diagram Description:**
- Left: Silicon diode symbol (`P–N`) and forward $I_F$–$V_F$ characteristic curve showing the $0.7\text{ V}$ barrier potential knee.
- Right: Summary of series/shunt rectifier topologies (`HW`, `FW`, `CT`) and clipper (remove/limit amplitude) vs. clamper (shift DC reference) functions.

![Silicon Diode Review: Characteristic Curve, Rectifier, Clipper, Clamper](module-10-frames/p1_08_diode_review.jpg)

### Verbatim Transcript

**[15:08]** So, ito naman yung nabanggit ko dito is about the ano eh... about the diode. Nag-review lang ako time na 'to sa mga students. Pero for sa inyo hindi ko na 'yan, 'di ko na na-discuss kasi na-discuss ko na 'to previously. About the operation of the diode, silicon diode: forward bias, it acts as a rectifier or as a switch, tapos yung current, unidirectional, depende sa arrow na 'to. Tapos ito yung forward current, and then the forward voltage. There will be current the moment na ma-trigger yung $0.7$—barrier potential na $0.7$, tataas na yung kuryente.

**[15:52]** 'Yan. Tapos syempre yung diode, pwede siyang series, pwede rin siyang shunt connection. Then yung clipper, of course ginagamit siya to limit or to clip off or to remove portions of the amplitude. Yung clamper, iniiba mo yung reference.

---

## [15:09–16:38] `fm + rx.pdf` (Page 8 of 29) — Guard Band & Commercial FM Channel Allocation

**Slide / PDF Text:**
- Handwritten whiteboard page titled **`Guard band`** (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top line:** `Guard band` | `less interference` (underlined) | `Commercial FM stations.`
- **Upper frequency-allocation number line (in red & black):**
  - Stations marked with dots and vertical red lines: `90.7` (circled, with arrow `→ f_c`), `91.5`, and `92.3 MHz`.
  - Between `90.7` and `91.5`, four channels are marked: `1 ch 200`, `1 ch 200`, `1 ch 200`, `1 ch 200`.
  - Below the gap between `90.7` and `91.5` (in red): `0.8 MHz = 800 kHz`.
- **Lower single-channel bandwidth breakdown:**
  - Left annotation: `δf_max = 75 kHz`
  - Center carrier axis: `f_c`
  - Inner deviation spans: `-75 kHz` (left) and `+75` (right)
  - Outer guard bands (shaded/marked in red on both sides): `25 kHz` (left) and `25 kHz` (right)
  - Bottom formula (in red):
    $$\text{BW} = 25 + 75 + 75 + 25 = \boxed{200\text{ kHz}}$$

**Diagram Description:**
- Top diagram illustrates Philippine NTC commercial FM station spacing ($0.8\text{ MHz} = 800\text{ kHz}$, i.e., four $200\text{ kHz}$ channels between $90.7\text{ MHz}$, $91.5\text{ MHz}$, and $92.3\text{ MHz}$).
- Bottom diagram zooms into a single $200\text{ kHz}$ FM channel: $\pm 75\text{ kHz}$ maximum deviation ($150\text{ kHz}$) plus $25\text{ kHz}$ guard bands on both sides.

![FM Guard Band and Commercial FM Channel Allocation](module-10-frames/p1_09_guard_band_fm.jpg)

### Verbatim Transcript

**[16:17]** And then we also have what we call guard band sa FM. So sa guard band, ang purpose niya is that less interference with the adjacent. In commercial FM stations, of course ito yung $90.7$ hanggang $92.3$, sa illustration ko lang na 'to, but of course yung atin ay $88$ to $108\text{ MHz}$.

**[16:40]** So ang isang channel, equivalent siya sa $200\text{ kHz}$: $200\text{ kHz}, 200\text{ kHz}, 200\text{ kHz}, 200$. So in the Philippine setup, yung one station, let's say $90.7$, to another station, we have a channel or station spacing which is equivalent to $800\text{ kHz}$. Kasi nga nag-allocate si NTC ng four channels. And since ang one channel ay $200\text{ kHz}$ ang isa, kaya nag-i-increment siya ng $0.8$ bago ka makapunta sa susunod na station. Saan galing yung $200\text{ kHz}$ na 'yun per channel? Dito siya galing.

**[17:27]** Since ang ating carrier is yun yung reference mo, tapos ang maximum frequency deviation sa FM broadcasting ay $75$, so ito yun, $-75$ and $+75$, giving us a total of $150$. Tapos yung tinatawag nating guard band for FM is $25\text{ kHz}$ on both sides. So $25$ dito tsaka $25$, giving us a total of $200\text{ kHz}$, kaya $150 + 50 = 200$. Ito yung ating bandwidth per channel.

---

## [16:39–17:14] `fm + rx.pdf` (Page 9 of 29) — AM Channel Allocation ($9\text{ kHz}$ Spacing)

**Slide / PDF Text:**
- Handwritten whiteboard page titled **`AM`** (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top-left:** `AM` (underlined twice in red).
- **Upper frequency-allocation number line (red):**
  - Stations marked at `630`, `666 kHz`, and `702 kHz`.
  - Four channels marked between `630` and `666 kHz`: `1 ch`, `1 ch`, `1 ch`, `1 ch`.
  - Underbrace spanning from `630` to `666 kHz` labeled `36`.
- **Lower single-channel bandwidth diagram:**
  - Horizontal axis with three vertical lines: $f_{\text{LSF}}$ (left), $f_0$ (center), $f_{\text{USF}}$ (right).
  - Double-headed arrow between $f_{\text{LSF}}$ and $f_{\text{USF}}$, with `9 kHz` circled above it.

**Diagram Description:**
- Shows Philippine AM broadcast spacing of $36\text{ kHz}$ between stations ($630\text{ kHz} \to 666\text{ kHz} \to 702\text{ kHz}$), corresponding to four $9\text{ kHz}$ channels, with each $9\text{ kHz}$ channel centered at $f_0$ between $f_{\text{LSF}}$ and $f_{\text{USF}}$ ($\pm 4.5\text{ kHz}$).

![AM Channel Spacing and 9 kHz Bandwidth](module-10-frames/p1_10_am_channel_spacing.jpg)

### Verbatim Transcript

**[18:06]** Sa AM naman, 'di ba ang ginagamit natin is $9\text{ kHz}$? So apat na channel pa rin ang separation from one station to another. Kaya yung sa DZMM—yung susunod na AM station ay $666$, galing naman siya dito sa four channels. Ang isang channel ay $1\text{ kHz}$. So ito yung ating carrier frequency, tapos yung above and below $4.5$ ang dito, and also dito, kasi nga we have $0$ to $4\text{ kHz}$ as the nominal voice channel, 'di ba? $0$ to $4$. Tapos may guard band din siya, so kaya naging $9\text{ kHz}$ 'yan.

---

## [17:15–18:08] `fm + rx.pdf` (Page 10 of 29) — Pre-Emphasis

**Slide / PDF Text:**
- Handwritten whiteboard page titled **`Pre-Emphasis.`** (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top-left:** `Pre-Emphasis.`
- **Bullet checkmarks:**
  - `✓ high freq.`
  - `✓ Amp.`
- **Bottom frequency-domain plot (Amplitude vs. $f$):**
  - Vertical axis (amplitude) and horizontal axis labeled `f`.
  - Left spike (red): low-frequency signal with tall amplitude.
  - Middle spike (black, with blue arrow pointing to it): labeled `noise`, taller than the unamplified high-frequency signal.
  - Right spike (circled in black): original small-amplitude high-frequency signal (orange tick near the base) amplified upward in purple/black so its amplitude exceeds the noise spike.

**Diagram Description:**
- Amplitude-versus-frequency plot illustrating why FM pre-emphasis boosts high-frequency modulating signals before transmission so they rise above high-frequency channel noise.

![Pre-Emphasis Amplitude vs Frequency Diagram](module-10-frames/p1_11_pre_emphasis.jpg)

### Verbatim Transcript

**[18:56]** And then we also discussed the pre-emphasis. So yung pre-emphasis ang gagawin niya, yung high frequency i-a-amplify niya, 'di ba? So kung ito yung signal natin na low frequency, tapos ito yung high frequency signal, kasi ang reference natin dito ay frequency. 'Yan. So amplitude versus frequency ng signal. And then pumasok ang noise, mas mataas amplitude niya kaysa dito sa isang 'to, 'di ba? So ang nangyari is ito yung i-pi-pick up, si noise. Kasi nga si FM, pini-pick up niya yung stronger signal.

**[19:41]** So kaya ang ginawa, si pre-emphasis circuit i-a-amplify niya yung itong signal natin. So yung makikita niyo dito, yung may orange, 'yan yung maliit na amplitude. Nung in-amplify siya, ito na yun, naka-pre-emphasize na siya. So mas malakas na, siya na yung pi-pick upin.

---

## [18:09–23:08] `fm + rx.pdf` (Page 11 of 29) — Transistor Configuration Comparison Table (CB, CC, CE)

**Slide / PDF Text:**
- Handwritten whiteboard table titled **`LFR HFR.` | `transistor Configuration`** (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Table Transcription:**
- **Header annotations above columns:**
  - `CB` (`B` circled in red, arrow pointing to `Boltahe` in blue)
  - `CC` (`C` circled in red, `Current` highlighted in orange above it)
  - `CE` (`E` circled in red, `Enerhiya` written above-right)
- **Complete Comparison Table:**

| Parameter | CB (Common Base) | CC (Common Collector) | CE (Common Emitter) |
| :--- | :--- | :--- | :--- |
| **$A_V$** | **H** *(circled, ✓)* | L | M |
| **$A_I$** *(circled in orange)* | L | **H** *(circled in orange)* | M |
| **$A_P$** *(circled in black)* | M | L | **H** *(circled in black)* |
| **$Z_{\text{in}}$** | L | H | M |
| **$Z_{\text{out}}$** | H | L | M |
| **Phase** | $0^\circ$ | $0^\circ$ | $180^\circ$ |

**Diagram Description:**
- Color-coded $6 \times 3$ comparison matrix of BJT amplifier configurations (`CB`, `CC`, `CE`) across voltage gain ($A_V$), current gain ($A_I$), power gain ($A_P$), input impedance ($Z_{\text{in}}$), output impedance ($Z_{\text{out}}$), and phase shift, highlighting the highest gain for each configuration (`CB` $\to A_V$, `CC` $\to A_I$, `CE` $\to A_P$) and the `"Hala, moderate lang ha!"` / `"Oo... 180°"` mnemonic.

![Transistor Configuration Comparison Table](module-10-frames/p1_12_transistor_config_table.jpg)

### Verbatim Transcript

**[19:41 (cont.)]** Ito naman, shinare ko lang dito sa mga students ko last time about the transistor configuration. Sa transistor configuration, meron tayong common base, common collector, and then common emitter.

**[20:20]** And yung base, 'di ba, letter B? So pag common base ang pinag-uusapan, boltahe yun. Ay, ma-e-explain ko ito sa... Kapag letter C naman, collector 'yan, current, 'di ba, current letter C. Tapos yung E, common emitter, enerhiya. Ngayon, meron daw isang VIP—'di ba lagi ko sinasabi sa inyo, lagi nating, lagi nating kino-compute sa circuits or sa electronics: yung voltage, current, and power. Since ito ay transistor configuration, ibig sabihin yung ating transistor ay nag-a-act as amplifier. Kaya meron ka diyang gain: yung $A_v, A_i$, tsaka $A_p$.

**[21:06]** 'Yan, so voltage gain, current gain, and power gain. Tapos nagko-compute din tayo ng $Z_{\text{in}}$ and $Z_{\text{out}}$, 'di ba? Input impedance tsaka output impedance, tsaka yung phase ng signal.

**[21:19]** So I've learned this from one of my fellow reviewee nung time na nagre-review ako way back 2009. So shinare niya 'tong sabi sa tropa. Sabi niya, ganito lang yun: meron daw isang VIP na in and out sa phase—sa Phase Beerhouse. So arrange mo lang 'to alphabetical: common base, common collector, common emitter. So syempre kapag ka beerhouse, ano bang gagawin? 'Di mag-iinuman, 'di ba? So sabi nung friend niya dun sa isang VIP na kaibigan niya, eh ang lakas uminom eh. Sabi sa kanya, "Hala, moderate lang ha!" Ayun, so... **[20:00]** "Hala, moderate lang ha!" Tapos sabi nung VIP na 'yon, "Oo," daw. Oo. So ito, oo. Tapos inulit niya kasi hindi naman, inom pa rin ng inom eh. Sabi nung friend ulit, "Moderate lang ha." Okay? So ayan, sabi niya moderate. Eh hindi pa rin nakinig. So bumaligtad na siya. 'Di ba pag lasing ka nagbabaligtad ka ng $180^\circ$? Na diretso pa yung lakad mo eh $0^\circ, 0^\circ$, tapos $180^\circ$.

**[20:39]** Tapos paano mo i-pa-populate yung iba? So ayun, "Hala, moderate lang ha." Tapos moderate lang. So ito, i-o-opposite mo na lang. Ano bang opposite ng high? 'Di low. Ito, anong opposite ng low? Eh 'di high. Ito, ito naman, na-populate na 'to kasi "Moderate lang ha." Ito: low, opposite high. Tapos yung high, opposite low. So yung dulo, paano mo makukuha yung sagot nun, 'di ba? So 'di, high, low—anong nawawala? 'Di M, M. Tapos ito M, M, 'di ba?

**[21:19]** Ayun, so ganun siya. Ito naging helpful 'to sa akin nung board exam kasi halimbawa, sinabi dun sa exam, "What's the voltage gain of common base?" So do-drawing ko lang 'tong table na 'to or pina-populate ko lang 'tong table na 'to. So common base, voltage gain is high. 'Di ba? Pag tinanong naman, "What is the current gain of common emitter?" So puntahan ko yun: ito, letter M, moderate. Tapos okay, "What's the power gain of common emitter?" High. "What is the output phase for common emitter?" So puntahan ko ulit yun: $180^\circ$ out of phase. Pag nagpasok ka ng sine wave na common emitter configuration, ang lalabas $180^\circ$ out of phase. So ganun siya nag-wo-work, 'di ba?

**[22:18]** Tapos yung sinabi ko sa inyong boltahe—ito, common base, boltahe yun, letter B, so pinakamataas sa kanya boltahe. So tingnan mo, yung voltage gain, ang highest si boltahe. Dito naman, common collector, ang highest sa kanya si kuryente, 'di ba? Ano ba yung kuryente? Ito, current, M, current, so high. Ito naman, common emitter, enerhiya. Ano ba yung enerhiya? 'Di ba power yun? So kaya ang pinaka-highest niya ay power, so $A_p$ ang highest. So that's how it works.

**[22:58]** And mapapansin niyo, 'di ba kapag ka nagko-compute tayo kay Ma'am Ailene, nakikita niyo lagi binibigay niya na circuit, 'di ba yung voltage divider, tapos yung $R_1, R_2$, tapos meron kang bypass capacitor, coupling capacitor, tapos yung configuration na ginagawa niya ay common emitter. Bakit? Kasi yun yung pinaka-stable eh. Sa lahat, kita niyo moderate, moderate, 'di ba? Moderate, moderate. In short, siya yung pinakamaganda yung performance. 'Yan.

---

## [23:09–24:05] `fm + rx.pdf` (Page 12 of 29) — CE Voltage Divider Bias Load Line & Q-Point

**Slide / PDF Text:**
- Handwritten whiteboard page titled **`CE → VDB`** | **`Switch / amp.`** (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top:** `CE → VDB` (Common Emitter $\to$ Voltage Divider Bias), and `Switch / amp.` (underlined in red, purple, green).
- **Axes & Characteristic Curves:**
  - Vertical axis: $I_C$; horizontal axis: $V_{CE}$.
  - Base current curves: $I_B = 20\ \mu\text{A}$, $I_B = 10\ \mu\text{A}$, $I_B = 0\ \mu\text{A}$.
- **DC Load Line (red diagonal line):**
  - Upper-left y-intercept (red dot): `ON = I_{C sat}` ($I_{C\text{sat}}$).
  - Lower-right x-intercept (red dot): `V_{CE cut-off} = OFF`.
  - Center region (red arrow): `ACTIVE REGION`.
  - Midpoint on load line: `Q-point` (in light blue/green), with a sine wave centered at the Q-point inside the active region, and another sine wave drawn near $I_{C\text{sat}}$ at the top-left showing clipping/distortion when the Q-point is placed too high.

**Diagram Description:**
- Collector characteristic curves ($I_C$ vs. $V_{CE}$) with a red DC load line between saturation (`ON`) and cutoff (`OFF`), illustrating why the Q-point is centered in the active region to avoid clipping distortion.

![CE Voltage Divider Bias Load Line and Q-Point](module-10-frames/p1_13_ce_vdb_qpoint.jpg)

### Verbatim Transcript

**[23:39]** Okay po? Nakakasunod po ba tayo? Nasa page... nandito pa lang... 'Yan. And then let's go to number twelve. So 'yan, so ito pinakita ko lang dito yung operation nung common emitter na voltage divider bias. Ito yung $V_{CE}$, tapos meron tayong $I_C$, 'di ba? Tapos pina-plot natin si $I_C$ saturated na naka-on yung transistor mo, and then walang kuryente, naka-off yung transistor mo. Kaya on and on, and then in between the region, that's the active region for the amplification, and yung midpoint is the Q-point, tapos dun mo ilalagay yung signal mo.

**[24:25]** Kapag ang Q-point mo nandito sa bandang itaas—let's say ito—so ngayon, dahil common emitter ginamit mo, may phase reversal, so nagkaroon na ng distortion sa section na 'to. So ganun din, nilalagay mo dito yung signal na malapit sa cutoff region, so dito naman siya ma-ku-cutoff, 'di ba, yung other end ng signal? Kaya nilalagay natin yung Q-point sa gitna.

---

## [24:06–29:59] `fm + rx.pdf` (Page 13 of 29) — CE-VDB Schematic, DC Biasing vs. AC Analysis, and Capacitor/Inductor ("Giant vs. Dwarf") Analogy

**Slide / PDF Text:**
- Handwritten whiteboard page titled **`dc biasing`** / **`AC Analysis`** | **`CE - VDB`** (no pre-printed PDF text).

**Teacher's Handwritten Annotations & Derivations:**
- **Top-left labels:** `dc biasing` (circled in red) and `AC Analysis` (in bold orange).
- **Title:** `CE - VDB`
- **Left-to-center Circuit Schematic:**
  - AC input source $V_{\text{in}}$ (grounded) $\to$ input coupling capacitor $C_1$ (annotated `L_f` pointing down, with small red "dwarf" and orange "giant" stick figures).
  - Voltage-divider bias stage (circled in red for DC analysis): supply $V_{CC}$ at top, $R_1$ and $R_2$ at the base (grounded), $R_C$ at the collector, $R_E$ at the emitter (grounded), and an NPN BJT in the center.
  - Collector output $\to$ output coupling capacitor $C_2$ (circled, with stick figures) $\to$ load resistor $R_L$ (grounded).
  - Emitter bypass capacitor $C_3$ in parallel with $R_E$ (circled, with stick figures) to ground.
- **Top-right "Giant vs. Dwarf" Analogy:**
  - Labels: `AC` (large) and `dc` (small), with large stick figure (giant = AC) and small stick figure (dwarf = DC).
  - **Capacitor ("river") diagram:** A vertical gap ("river") with the giant stepping across and the dwarf unable to cross:
    - `allows AC` (with `AC` circled in orange)
    - `blocks dc`
  - **Inductor ("tunnel") diagram:** A coiled inductor labeled `tunnel` below, with the dwarf walking through and the giant blocked:
    - `blocks dc` *(written at top-right; teacher explains inductor blocks AC / allows DC)*
    - `allows dc`
- **Bottom-right frequency response sketch:**
  - Bandpass/amplifier response curve labeled `Active` and `LF Amplifier`.

**Diagram Description:**
- Left: Complete common-emitter voltage-divider-bias (CE-VDB) amplifier schematic showing $V_{\text{in}}$, $C_1$, $R_1$, $R_2$, $R_C$, $R_E$, $C_2$, $C_3$, $R_L$, and $V_{CC}$, with the DC-biasing core circled in red and capacitors highlighted in orange for AC analysis.
- Right: Pedagogical "Giant (AC) vs. Dwarf (DC)" river-and-tunnel analogy comparing capacitor and inductor behavior, plus a small amplifier frequency-response curve at bottom-right.

![CE-VDB Schematic, DC/AC Analysis, and Giant vs Dwarf Analogy](module-10-frames/p1_14_ce_vdb_schematic_analogy.jpg)

### Verbatim Transcript

**[24:53]** Ito pinakita ko lang dito yung—tawag dito?—yung sa common emitter voltage divider: ito yung $R_1$, ito yung $R_2$, tapos naka-connect siya dito sa ground. So we have $R_C$, tapos yung $R_E$, tapos meron tayo dito, of course yung transistor natin. Ito yung coupling capacitor connected dun sa input voltage. Itong input voltage, 'yan yung ating i-a-amplify, 'di ba? So pagpasok, itong input mo pag pumasok na dito sa amplifier, dapat lalabas na dito amplified version, kasi nga amplifier. Then we have coupling capacitor dito sa $R_C$, tapos yung $R_L$ mo, tapos may coupling ulit—bypass capacitor dito sa $C_3$. Tapos ito yung bias voltage natin represented by $V_{CC}$, 'di ba?

**[25:53]** So ngayon, may mga capacitor diyan. Of course, ano ba yung function ng capacitor natin, 'di ba, sa basic electronics natin? Nag-i-store siya ng energy. Actually, inductor din naman nag-i-store ng energy, magkaiba lang sila ng way ng pag-i-store ng energy. So to differentiate yung capacitor natin at saka yung inductor, ginamit ko 'tong illustration na 'to. So this one I've learned sa co-faculty ko sa FEU. Sabi niya, "Ganito lang 'yan ma'am para matandaan mo yung characteristic nung capacitor at saka nung inductor."

**[26:41]** Sabi niya, "Isipin mo si AC signal, giant. Tapos si DC signal naman ay dwarf. So ngayon, pag magkakaroon tayo dito ng capacitor, let's say si capacitor natin ay isipin mo siya ay isang river—isang river. So kung ang dadaan doon ay dwarf, hindi siya makakatawid, 'di ba, kasi river ang layo, malulunod siya. Pero kung si giant yung dadaan dun, ilalagay lang niya yung paa niya sa magkabila, makakatawid siya dun sa river."

**[27:23]** So yung giant natin, it represents AC signal, itong DC natin, dwarf. In short, dahil nakatawid itong giant, 'di ba yung drawing natin, it allows AC. 'Yan. Si ano naman, si dwarf, si DC, it blocks DC. So yung capacitor allows AC, blocks DC. Okay? In short, hindi makakatawid.

**[27:52]** 'Di ba nung nag-biasing tayo kay Ma'am ano, kay Ma'am Ailene, meron kasi tayong kino-compute na $r'_e$, 'di ba yung first part dun is nag-compute kayo ng—tawag nito?—dito sa common emitter configuration, voltage divider bias, 'di ba may $\beta R_E$ 'yan? $\beta R_E$ should be greater than at least $10$ times $R_2$, tapos i-i-ignore mo and so on, para dun sa base resistance.

**[28:26]** Ngayon, sa DC analysis, or DC biasing—DC analysis, 'di ba tinatanggal niyo 'tong mga capacitor na 'yan? Tama ba? Nagiging open siya, open circuit. So parang wala, ito lang yung section na maiiwan, yung sa gitna. So kino-compute niyo 'to si $V_{CC}$, may $R_1$, may $R_2$, $R_C$, tapos itong transistor, tapos $R_E$, tapos nako-compute niyo na si $r'_e$. Tama ba?

**[28:59]** So na-so-solve niyo si $I_E = I_C$ (approximately equal to $I_C$; actually $I_E = I_C + I_B$, right?). So tapos yun, nagko-compute kayo ng $I_B$, $\beta I_B$, and so on. Tapos hanggang ma-solve niyo si $r'_e$. Yung $r'_e = \frac{26\text{ mV}}{I_E}$. Tama ba? Yun yung computation niyo. So pag na-compute niyo na yun, so 'di meron ka nang $r'_e$. Bakit mo ba kino-compute si $r'_e$? Kasi gagamitin mo sa voltage gain. Kasi yung voltage gain nitong common emitter is equal to $R_E$ na malaki over $r'_e$ ($\frac{R_E}{r'_e}$), right? Ganun.

**[29:47]** Next. So since tinanggal mo na 'yan, mga open na 'yan, naka-open, ito lang yung analysis sa DC. Sa AC analysis naman, nagiging naba-bypass niya, 'di ba? O ayun, nakakatawid siya. Kaya pansin niyo pag nag-AC analysis kayo, nagiging shorted 'to, 'di ba, capacitor? Nilalagpasan lang 'yan, shorted, tapos ito shorted 'yan, so parang $R_C$ is directly connected dito sa $R_L$. Ngayon din itong $R_E$ mo, dahil may capacitor ka dun, meron kang bypass capacitor, so nagiging short 'yan, shorted. So pag shorted 'yan, syempre less resistance, yung kuryente pupunta dito. Kaya siya tinawag na bypass capacitor kasi bina-bypass niya si $R_E$.

**[30:35]** Kasi yung common emitter—kung ano yung common, ibig sabihin, common siya sa input at sa output. 'Di ba itong emitter mo, common siya sa input side—dito, dahil nag-a-analyze kayo dito eh—at saka common din siya sa output side. Kaya siya tinawag na common emitter. At saka kaya din siya tinawag na common emitter kasi yung emitter directly connected to the ground. In this case, akala mo hindi siya directly connected to the ground kasi meron siyang resistor. Yung emitter terminal dapat connected directly to the ground. But because of bypass capacitor, na-bypass niya 'yan, parang diretso na yung current ng emitter dumiretso dito sa ground, kaya siya tinawag na common emitter.

**[31:25]** 'Yun. So pag tinawag mo namang common collector, ibig sabihin yung collector mo, collector side, naka-connect sa ground, tapos common siya sa input, common siya sa output. Yung common base, pag sinabi mong common base, yung base terminal ng transistor, common siya sa input, common siya sa output, kaya tinawag na common base. Tapos yung base directly connected to the ground. 'Yan.

**[31:52]** Ngayon, another nag-i-store ng energy is inductor, 'di ba? So balikan natin kung si AC at saka si DC. Si AC malaki siya, giant. Ito naman si...

---

### [30:00–31:43] Amplifier Review: Coupling/Bypass Capacitors, Inductors & Frequency Response (`fm + rx.pdf`, Page 13 of 29)

**Visual / Whiteboard Content (`fm + rx.pdf`, p. 13/29):**
- **Top-left headers:** `dc biasing` (red/pink ink, `dc` circled), `AC Analysis` (orange highlighter), `CE - VDB` (Common-Emitter Voltage-Divider Bias, blue/teal ink, `CE` underlined).
- **Left-center schematic (CE-VDB Amplifier):**
  - Input AC source $V_{\text{in}}$ (sine wave symbol in circle, bottom grounded) feeding through input coupling capacitor $C_1$ (circled; orange stick-figure/arrow labeled `LF` pointing down from $C_1$) into the base of an NPN BJT.
  - Voltage-divider resistors $R_1$ (top, connected to $+V_{CC}$ rail) and $R_2$ (bottom, grounded).
  - Collector resistor $R_C$ from $V_{CC}$ to collector; emitter resistor $R_E$ from emitter to ground.
  - The DC biasing core ($V_{CC}$, $R_1$, $R_2$, BJT, $R_C$, $R_E$) is enclosed in a red oval.
  - Output coupling capacitor $C_2$ (circled, with a small stick figure on top) connects the collector to the load resistor $R_L$ (grounded).
  - Emitter bypass capacitor $C_3$ (circled, with a small stick figure on top) connects the emitter in parallel with $R_E$ to ground.
- **Top-right analogies (Capacitor vs. Inductor):**
  - Stick figures labeled `AC` (tall stick figure) and `dc` (small stick figure / `DC dwarf`).
  - **Capacitor ("river" analogy):** A river/gap drawn with two parallel plates; labeled `river` at top. The tall `AC` figure steps across (`allows AC`, `AC` circled in orange), while the small `dc` figure cannot cross (`blocks dc`).
  - **Inductor ("tunnel" analogy):** A coiled inductor drawn as loops forming a tunnel. The small `dc` figure walks through the tunnel (`allows dc`), while the tall `AC` figure cannot fit (`blocks dc` — *teacher notes in speech this is a typo on the board and should say "blocks AC"*).
- **Bottom-right graph (Frequency Response / Bandwidth):**
  - Axes showing gain vs. frequency with a flat-topped bandpass response curve (`Active` region pointed to under the flat top), labeled `HF` / `LF` at the roll-offs and `Amplifier` below the horizontal axis.

![Amplifier AC Analysis, Capacitor/Inductor Analogies, and Frequency Response](module-10-frames/mod10_ep047_amp_ac_analysis.jpg)

**Verbatim Lecture:**
> **[30:00]**
> ...tawag dito, si DC dwarf. So since, imagine-in mo na tunnel naman daw 'to. So 'pag tunnel 'yan syempre makakalusot sa butas, 'di ba, si DC. Tapos si AC hindi magkakasya 'yung ulo niya sa tunnel kasi nga giant siya, so hindi siya makakapasok. In short, 'pag inductor 'yung pinag-uusapan natin, it allows DC, it blocks... it blocks AC, 'yan. 'Di makakadaan, AC 'to ha, na-typo error lang. So allows DC, blocks AC.
>
> **[30:38]**
> And sa ating tawag dito, amplifier, meron din tayong tinatawag na frequency response. Wait, saglit lang.
>
> **[31:05]**
> So 'yan. Ito 'yung bandwidth, 'di ba? So sa bandwidth natin, merong tinatawag na low frequency response at high frequency response. So again, ko-compute-in niyo 'yan dito sa transistor. So may merong formula para makuha niyo itong mga values na 'to, 'yung cutoff—lower cutoff frequency tsaka upper cutoff frequency. So kino-compute 'yan sa Electronics, I think Electronics 2.

---

### [31:43–32:49] Amplifier Review: DC Analysis & Voltage Gain (`fm + rx.pdf`, Page 14 of 29)

**Visual / Whiteboard Content (`fm + rx.pdf`, p. 14/29):**
- **Top-left header:** `dc analysis`
- **Left schematic:** Voltage-divider biased NPN BJT with $V_{CC}$ at top, $R_1$, $R_2$ to ground, $R_C$, $R_E$ to ground, and $\beta =$ next to the transistor.
- **Left handwritten condition & question:**
  - $\beta R_E \ge 10 R_2$
  - $\checkmark I_B = ?$ (double-underlined)
- **Bottom-left label:** `AC analysis`
- **Right-side DC & AC gain derivations:**
  - $\checkmark I_B$
  - $\checkmark I_C = \beta I_B$ (with a checkmark above $\beta$)
  - $\checkmark I_E = I_C + I_B$
  - $r'_e = \frac{26\text{ mV}}{I_E}$ ($r'_e$ and $26\text{ mV}$ circled; $I_E$ below)
  - $A_V$ (circled), with $A_I$ and $A_P$ listed below it
  - $\checkmark A_V = \frac{R_C \parallel R_L}{r'_e}$ ($R_C$ and $r'_e$ circled)

![Amplifier DC Analysis and Voltage Gain Derivation](module-10-frames/mod10_ep046_amp_dc_analysis.jpg)

**Verbatim Lecture:**
> **[31:43]**
> Mhm. So 'yun 'yung—pinakita ko lang dito 'yung DC analysis. So story view time na 'yon. So 'yun 'yung $\beta R_E$ should be greater than $10 \times R$... tsaka 'yung—that's 'yung voltage gain, tapos ito 'yung $r'_e$, which is $26\text{ mV} / I_E$, tapos 'yung voltage gain na dito sa analysis na 'yan, $R_C \parallel R_L / r'_e$. So kaya kayo nag-solve ng DC analysis kasi nga sa $r'_e$, gagamitin mo for the voltage gain calculation. So 'yung $R_C$ parallel to $R_L$, kasi kung babalikan niyo 'di ba 'yung circuit dito kanina, bypass na 'to eh, bypass itong capacitor. So, in short, itong $R_C$ parallel na siya dito, hahatak-in mo 'yung wire dito. So 'di parallel na silang dalawa—dalawa, si $R_C$ parallel to $R_L$. So itong supply mo na 'yan, magiging grounded na 'yun eh. So gano'n 'yung analysis.
>
> **[32:49]**
> 'Yan. And then, of course, let's go to radio receiver. May katanungan po ba tayo? Nakasunod po ba ang lahat? Okay, proceed with this one. Sige. Thank you.

---

### [32:49–33:38] Module 10 — Radio Receivers: Objectives (Slide 3)

*(Teacher briefly switches from `fm + rx.pdf` to PowerPoint `Module 10 - Radio Receiver...` in slide sorter view, then opens Slide 3.)*

**Exact Slide Text:**
> **OBJECTIVES**
> 1. Define radio receiver.
> 2. Discuss the parameters used in radio receivers.
> 3. Discuss the two types of radio receiver
> 4. Explain the theory of superheterodyne.
> 5. Illustrate and identify the parts of a simple superheterodyne receiver.

*(Background image on left: communications tower with parabolic dish antennas against a blue sky; PUP 1904 watermark behind the text.)*

**Verbatim Lecture:**
> **[33:16]**
> So for our radio receiver. Objectives for today: define radio receiver, discuss the parameters used in radio receivers, and then discuss the two types of radio receiver, explain the theory of superheterodyne, and illustrate—ay, identify the parts of radio receiver.

---

### [33:38–36:22] Radio Receiver Definition & Communication System Diagram (Slide 4)

**Exact Slide Text:**
> **RADIO RECEIVER**
> - is an equipment used to **received modulated radio waves** and **convert them to original intelligence**.
> - is a collection of electronic devices that **transform the transmitted message back into a form understandable by human**.

**Handwritten Annotations & Drawings (Red and Purple Ink):**
- **Title & Text:** `RADIO RECEIVER` underlined in red; key phrases underlined in red/purple (`is an equipment used to received modulated radio waves`, `is a collection of electronic devices that transform the transmitted message back into a form understandable by human`).
- **Top-right (Communication System Block Diagram):**
  - `info` $\rightarrow$ `Tx` (circled, antenna tower sketch) $\rightarrow$ `CC` (circled, Communication Channel) $\rightarrow$ `Rx` (circled, antenna tower sketch) $\rightarrow$ `info`.
  - Downward arrow from `CC` to `noise` (underlined).
  - Downward arrow from `Tx` to `AM`, `FM`, `PM` stacked vertically.
- **Bottom-left to bottom-center (Modulation Block):**
  - Inputs $e_m(t)$ (from left) and $e_c(t)$ (from bottom) entering a rectangular modulator box, outputting $e_{AM}(t)$ and $e_{FM}(t)$ (circled).
- **Bottom-right (Waveforms & Frequency Spectra in Purple/Red):**
  - **AM time-domain waveform** (circled in purple): amplitude-modulated carrier envelope.
  - **FM time-domain waveform** (below AM): constant-amplitude sine wave alternating between compressed (high-frequency) and stretched (low-frequency) cycles.
  - **AM frequency spectrum** (above right): 3 vertical spectral lines (lower sideband, carrier, upper sideband).
  - **FM frequency spectrum** (below right): central carrier line with multiple symmetric sideband pairs on both sides.

![Radio Receiver Slide with Communication System, Modulation, and AM/FM Waveform Annotations](module-10-frames/mod10_ep052_radio_receiver_annotated.jpg)

**Verbatim Lecture:**
> **[33:38]**
> So, babalikan natin 'yung ating elements of the communication system. 'Di ba meron tayong elements ng transmitter, of course the goal is to convert it into a form suitable over the medium. 'Yung medium natin, 'yung information dito nanggaling. Tapos meron tayo ditong receiver. So dito sa receiver, ang goal niya is to convert the information back to original format. Nag-discuss tayo dito sa transmitter side. Ano 'yung diniscuss natin diyan? 'Yung AM tsaka 'yung FM, 'di ba? And just a little bit of PM, or phase modulation. Dito naman sa communication channel natin, we discussed all about noise. Tama? 'Yung sa different types of noise. Tapos dito na tayo ngayon sa receiver.
>
> **[34:27]**
> So sa receiver, or radio receiver, is an equipment used to receive modulated radio waves. 'Ba nag-modulate tayo dito sa transmitter side, ating inputs: this is the modulating signal, and then this is the carrier signal function of time. And then this is our modulated signal, $E_{\text{AM}}$ function of time and $E_{\text{FM}}$ function of time. 'Yan. And then it's a collection—so, and converts, so receive modulated—so ito 'yung mare-receive doon ng receiver side natin. Nire-receive niya 'yan. So kung AM, ganito 'yung mare-receive na signal. FM naman, syempre, high frequency, low frequency, high frequency. 'Yan. And kung frequency component naman, syempre ang itsura ng AM natin, tatlo lang naman, 'di ba? Lower, upper, tsaka carrier. Kung 'yan naman ay FM, so meron tayong carrier, first pair, second pair, third pair, et cetera, and et cetera.
>
> **[35:30]**
> And it's a collection of electronic devices that transform the transmitted message back into the form understandable by the listener. So 'yun 'yung objective niya: makabalik siya sa format na kaya nating maintindihan. Ano ba 'yung mga kaya nating maintindihan na format? Syempre 'pag nakita mo 'tong waveform na 'yan, hindi mo naman mai-interpret 'yan eh, 'di ba? Tapos ito din hindi mo rin mai-interpret kahit 'yung PM, 'di mo mai-interpret. Ano 'yung naiintindihan mo? Naiintindihan mo 'yung text. Naiintindihan mo 'yung sound. Naiintindihan mo 'yung picture, et cetera. 'Di ba? 'Yun 'yung mga naiintindihan natin. So 'yun ang goal ng receiver. So since we're talking about radio receiver, eh 'di syempre radio signal, right? Ang dadaan sa... ang ating i-interpret or tatanggapin.

---

### [36:22–37:08] Functions of Radio Receiver (Slide 5)

**Exact Slide Text:**
> **FUNCTIONS OF RADIO RECEIVER**
> A. ***S***election
> B. ***R***eception
> C. ***D***etection
> D. ***R***eproduction

*(First letters S, R, D, R are highlighted in red bold italics; communications tower photo on left.)*

**Verbatim Lecture:**
> **[36:22]**
> So what are the functions of radio receiver? So I've made it this way. So hinighlight ko, 'di ba, 'yung apat diyan. So 'yung letter S, 'yung letter R, 'yung letter D, and letter R. Or in short, senior doctor. Senior, SRDR. So S stands for selection, R reception, detection, and reproduction. 'Yan 'yung functions ng radio receiver in chronological order. Hindi pwedeng mauna si reproduction, 'di pwedeng mauna si reception; dapat selection muna. Tapos susunod si reception, tapos pupunta kay detection, tapos pupunta kay reproduction. So that's the function of radio receiver.

---

### [37:08–38:28] Selection (Slide 6)

**Exact Slide Text:**
> **SELECTION**
> - is the ability of the receiver to **select a particular frequency** of a station from all other station frequencies appearing at the antenna of the receiver.

**Handwritten Annotations & Drawings (Purple Ink):**
- `SELECTION` circled; `select a particular frequency` and remaining lines underlined.
- **Right side (FM Band Frequency Axis):**
  - Header: `88 - 108 MHz`
  - Horizontal frequency line with vertical spectral spikes labeled below: `90.7`, `91.9`, `101.1`, `101.9` (with arrows pointing from `SELECTION` / `88 - 108 MHz` down to the spikes).
  - Non-selected stations (`91.9`, `101.1`, `101.9`) are crossed out with X marks, while `90.7` is circled to show selection of the desired station.

![Selection Slide with 88–108 MHz FM Station Selection Annotations](module-10-frames/mod10_ep059_selection_annotated.jpg)

**Verbatim Lecture:**
> **[37:08]**
> So let's take a look at the following functions one by one. So when we say selection, it's the ability of the receiver to select—from the word selection, select. Ano 'yung ise-select niya? A particular frequency of a station from all other station frequencies appearing at the antenna of the receiver. Let's say, sa FM broadcasting, 'di ba nag-re-range siya ng $88$ to $108\text{ MHz}$. So bawat station doon, si $90.7$, si $91.9$, si $101.1$, $101.9$, et cetera. So lahat sila, itong mga stations na 'yon, nagsesend 'yan ng kani-kanilang information or data, or nagbo-broadcast, in short, nagbo-broadcast sila. So 'pag nag-broadcast sila, 'di ba, ang goal nung antenna nito—antenna nito, ito, ito—pi-pick up lang 'yung naka-allocate sa kanila. Wala kang pakialam dito. Wala din siyang pakialam diyan, wala din siyang pakialam diyan. So ang kailangan lang niyang ma-pick up 'yung assigned sa kanya. So that's the process of selection. So select all the others and reject those that are not intended for it.

---

### [38:28–39:22] Reception (Slide 7)

**Exact Slide Text:**
> **RECEPTION**
> - occurs when transmitted **electromagnetic wave** passes through the receiver antenna and **induces a voltage** in the antenna.

*(Background image on right: large parabolic dish antenna against a sunset sky.)*

**Verbatim Lecture:**
> **[38:28]**
> So reception occurs when the transmitted electromagnetic waves—remember, 'yung nagta-travel na radio frequency signal natin, we call that electromagnetic waves. Kaya nga meron kayong E-mags subject. So 'yung electric field and magnetic field. Passes through the receiver antenna and induces a voltage in the antenna. So 'pag na-pick up na 'yon ng antenna, 'yung EMW natin, so mag-i-induce daw 'yun ng voltage. So the receiver antenna and induces a—induces a voltage in the antenna. So 'pag nag-induce ng voltage 'yon, 'yung na-pick up ni antenna, ang tawag doon sa process na 'yon ay reception. Pinili na niya, 'di ba? Na-select niya na lahat, ang daming signal na nagta-travel, so ano lang 'yung para sa kanya, pipiliin niya, so selection. Napili niya, induce—convert to voltage, so that's reception.

---

### [39:22–40:00] Detection (Slide 8)

**Exact Slide Text:**
> **DETECTION**
> - is the action of **separating the low** (audio) frequency intelligence from the **high (radio) frequency carrier**.

**Handwritten Annotations & Drawings (Purple Ink):**
- `DETECTION` circled and underlined; `separating the low` and `high (radio) frequency carrier` underlined.
- **Top-center (Transmitter / Modulator sketch):**
  - $e_m$ and $f_m$ (circled) feeding into a rectangular modulator box, with $f_c$ (circled and crossed out) entering from the bottom.
- **Center-right (AM Spectrum):**
  - Three vertical spectral lines (circled) representing $f_c - f_m$, $f_c$, and $f_c + f_m$.
- **Bottom-center:**
  - $f_c$ (crossed out), `info` (between sidebands), and $f_m$ extracted at the far right.

![Detection Slide with Carrier Separation Annotations](module-10-frames/mod10_ep060_detection_annotated.jpg)

**Verbatim Lecture:**
> **[39:22]**
> And then detection, it's the action of separating the low—or the audio frequency intelligence from the high frequency. 'Di ba sa ating transmitter side pinagsama natin 'tong $E_m$ at saka 'yung $E_c$, in terms of, of course, amplitude. So 'yan 'yung ating difference for AM. And frequency naman nitong $E_m$ is $f_m$, ito ay $f_c$. Kaya ang ma-produce natin 'di ba, $f_c$, $f_c - f_m$, tsaka $f_c + f_m$. Pero ang talagang information natin, $f_m$ lang. Wala tayong information dito, wala namang laman 'yan. Carrier, sakayan lang 'yan. So ano'ng ginagawa ni detection? Tatanggalin niya 'yung carrier component. In short, i-e-extract niya dito sa lower side at saka sa upper side. Kasi ang naglalakbay $f_c - f_m$, $f_c$, tsaka $f_c + f_m$, eh ang gusto lang niya $f_m$. So extract $f_m$ from the three components. So ang process na 'yon ay tinatawag natin na detection. It's the action of separating the low—the low frequency, or the audio—from the high frequency carrier.

---

### [40:00–44:07] Reproduction (Slide 9)

**Exact Slide Text:**
> **REPRODUCTION**
> - is the action of **converting the electrical signal to sound waves**, which can then be interpreted by your ear as speech, music and the like.

**Handwritten Annotations & Drawings (Purple Ink):**
- `REPRODUCTION` circled.
- **Bottom (Transmitter-to-Demodulator Flow):**
  - Left: $f_m \rightarrow$ modulator box (with $\uparrow f_c$ entering from bottom) $\rightarrow$ 3-line `AM` spectrum $\rightarrow$ `Demod` box (with $\uparrow f_c$ entering from bottom) $\rightarrow$ $f_m$ (circled) and $E_m$ (circled).
- **Top-right (Time-Domain Audio Signal):**
  - Sine wave with vertical amplitude labels $+E_m$ (top) and $-E_m$ (bottom), and one period marked $T = 1/f_m$ along the horizontal axis.

![Reproduction Slide with Demodulator Flow and Time-Domain Sine Wave Annotations](module-10-frames/mod10_ep062_reproduction_annotated.jpg)

**Verbatim Lecture:**
> **[40:36]**
> Okay. So next is, senior doctor tayo, so reproduction. So, it's the action of converting the electrical signal to sound waves, waves which can then be interpreted. So 'di ba kanina ulit, ito 'yung $f_m$ natin, ito 'yung $f_c$. In terms of frequency pinasabi ko ha. Ganyan sa transmitter side natin na AM... naglalakbay 'yan, tapos meron tayo ditong demodulator or detector. Ito 'yung three components, tapos meron siya diyang $f_c$ para lumabas dito ay $f_m$. 'Yan ang goal. Tapos syempre, frequency 'yan, hindi natin maintindihan, tapos in terms of amplitude, may amplitude siya na $E_m$. So para ma-convert siya, or ma-reproduce siya into a form or sound, voice, in terms of $E_m$, tawag do'n reproduction. 'Pag naintindihan na natin 'yung electric signal. Kasi electric signal 'to, converting the electric signal with an amplitude of $E_m$ and a frequency of $f_m$. So amplitude niya 'yan, ito 'yon, 'di ba? $+E_m$, $-E_m$. Tapos 'yung frequency niya, ito naman, 'yan, period. Period is $f_m$, one period is $1 / f$.
>
> **[41:11]**
> So that's reproduction. So again, the functions of radio receiver include senior doctor: selection, reception, detection, and reproduction. Okay po? So may tanong po ba tayo? May clarification? Nabilis ba ako? Nauunawaan po ba? Pa-emoticon nga po ako kung nakakasunod ang lahat, or what. Sige. Wait lang ha.

---

### [44:07–45:02] Radio Receiver Parameters (Slide 10)

**Exact Slide Text:**
> **RADIO RECEIVER PARAMETERS**
> 1. **S**ELECTIVITY
> 2. **S**HAPE FACTOR
> 3. **S**ENSITIVITY
> 4. **B**ANDIWDTH IMPROVEMENT *(sic: typo in slide)*
> 5. **N**OISE FIGURE IMPROVEMENT
> 6. **D**YNAMIC RANGE
> 7. **F**IDELITY
> 8. **I**NSERTION LOSS
> 9. **N**OISE TEMPERATURE EQUIVALENT

*(First letters S, S, S, B, N, D, F, I, N are highlighted in red; communications tower photo on right.)*

**Verbatim Lecture:**
> **[44:07]**
> Okay, let's continue. So now let's proceed to radio receiver parameters. So ibig sabihin 'pagka kanina, functions ng radio receiver: senior doc. Ito naman, mga parameters na ginagamit natin para maintindihan 'yung functions ng radio receiver. So ano 'yon? So I memorize it naman as SSS BAD DFIN. 'Yan, so kaya hinighlight ko diyan. SSS BAD, which stands for selectivity, shape factor, sensitivity, bandwidth improvement, noise figure improvement, dynamic range, fidelity, insertion loss, and noise temperature equivalent. So tingnan natin isa-isa into details ano ibig sabihin ng mga parameters na 'yan.

---

### [45:02–46:15] 1. Selectivity (Slide 11)

**Exact Slide Text:**
> **1. SELECTIVITY**
> - the measure of the ability of a receiver **to accept a given band** of frequencies and **rejects all other**.
> - the measure of the extent to which a receiver can **differentiate between the desired information signals** and **disturbances or information signal at other frequencies**.

**Verbatim Lecture:**
> **[45:02]**
> So number one is selectivity. So, from the function of selection, 'di ba? So ano ba 'yon? So the measure of the ability of a receiver to accept a given band of frequencies and reject all others. 'Di ba 'yun 'yung sabi ko kanina? So kung kailangan niya si $90.7$ lang, nakikinig ka sa radyo mo, $90.7$ ang gusto mong tune-in, so ire-reject mo 'yung ibang stations. Ang ise-select mo lang 'yung $90.7$. $101.1$, eh 'di $101.1$ lang, tapos reject mo 'yung iba. So ang tawag do'n ay selectivity.
>
> **[45:45]**
> And it says, the measure of selectivity is the measure of extent to which a receiver can differentiate between the desired information signals and disturbances or information signals at other frequencies. So in short, 'yung selectivity, 'yun din ang nagsasabi kung ito lang 'yung desired frequency ko. 'Yung iba ire-reject ko 'yan, hindi ko 'yan papapasukin sa receiver.

---

### [46:15–47:22] Quality Factor (Slide 12)

**Exact Slide Text:**
> **QUALITY FACTOR**
> - determines the **selectivity**
> - is the ratio of **inductive reactance to resistance**

**Verbatim Lecture:**
> **[46:15]**
> So it says also that it's a function of quality factor. Ano ba 'yung quality factor? 'Yung quality factor determines the selectivity. And also quality factor, it's the ratio of the inductance to resistance. So ano ba 'yung inductance? 'Di ba sa basic electronics natin kay Ma'am C—ay magkabareho pera—'di ba $X_L$ 'yun eh. $X_L = 2\pi f L$. 'Yung $f$ do'n 'yun 'yung resonant frequency, 'di ba kino-compute natin. Tapos 'yung $X_L$ 'yun 'yung inductance—in short, resistance ng inductor. Tapos to resistance. So quality factor is the ratio of inductance to resistance, and determines the selectivity. So in short, para malaman mo daw pala kung gaano ka-selective 'yung radio receiver, ang titingnan mo sa kanya 'yung $Q$ factor, quality factor. Okay?

---

### [47:22–48:55] Selectivity Curve — Tuned Circuit (Slide 13)

**Exact Slide Text:**
> **SELECTIVITY CURVE**
> **TUNED CIRCUIT**

**Diagram Description:**
- Bell-shaped resonance/selectivity curve plotting **Attenuation** (vertical axis) vs. **Frequency** (horizontal axis).
- Peak at $0\text{ dB}$ corresponds to carrier/resonant frequency $f_c$ (vertical red dashed line).
- Horizontal red dashed line at $-3\text{ dB}$ intersects the curve at lower cutoff frequency $f_1$ and upper cutoff frequency $f_2$.
- A double-headed horizontal arrow between the $f_1$ and $f_2$ vertical dashed lines indicates the $-3\text{ dB}$ bandwidth of operation.

![Selectivity Curve of a Tuned Circuit](module-10-frames/mod10_ep067_selectivity_curve_tuned.jpg)

**Verbatim Lecture:**
> **[47:22]**
> So ito 'yung selectivity curve. So sa selectivity curve natin, meron tayong carrier frequency or resonant, 'yan, and then meron siyang lower cutoff frequency tsaka upper cutoff. Ito ay, dito, selectivity curve ng tuned circuit. 'Yung tuned circuit meron siyang inductor tsaka capacitor. So dito sa $f_1$, 'yan 'yung lower side frequency or lower cutoff. 'Yan, dito sa $-3\text{ dB}$. Tapos 'yung ating carrier, 'yun naman 'yung $0\text{ dB}$. 'Di ba 'pag sinabi nating $0\text{ dB}$, whatever the input, 'yun 'yung out—or no gain, no gain or loss. Ito, $-3\text{ dB}$ naman, half power, so naging kalahati 'yung ano mo, 'yung power. And again, this curve is computed using do'n sa electronics, 'yun ang sinasabi ko sa'yo, Electronics 2, 'no? Nade-derive 'yan kung ano'ng value nitong $f_1$, nitong $f_2$, tapos at $3\text{ dB}$ point, 'yan. So ito po 'yon, sa lower. Tapos 'yung $f_1$ and $f_2$, diyan natin kinukuha 'yung bandwidth of operation ng tuned circuit. So at $3\text{ dB}$, $-3\text{ dB}$. Okay? So that's the selectivity curve.

---

### [48:55–49:16] Selectivity Curve — Ideal (Slide 14)

**Exact Slide Text:**
> **SELECTIVITY CURVE**
> **IDEAL**
> $\text{BW} = f_2 - f_1$

**Diagram Description:**
- Rectangular ("brick-wall") passband curve plotting **ATTENUATION IN DECIBELS** (vertical axis labeled `0`, `10`, `20`, `30`, `40`, `50`, `60`, `70`, `80`, `90` downward) vs. **FREQUENCY $\longrightarrow$** (horizontal axis).
- Vertical walls rise straight up at $f_1$ and $f_2$ with a dashed center line and `BW` arrow across the top; labeled $\text{BW} = f_2 - f_1$ on the right and `IDEAL` below.

![Ideal Selectivity Curve](module-10-frames/mod10_ep068_selectivity_curve_ideal.jpg)

**Verbatim Lecture:**
> **[48:55]**
> And the selectivity curve ideal, ito 'yung itsura niya. So diretsong-diretso 'yung line natin, 'di ba? $f_1$ tapos $f_2$. But of course, it doesn't happen, but for the purpose of illustration, this is how it looks like. So 'yan 'yung bandwidth of operation. Ito 'yung actual or practical.

---

### [49:16–49:37] Reminder: High-Q Tuned Circuits (Slide 15)

**Exact Slide Text:**
> **REMINDER:**
> *"High – Q tuned circuits are used **to keep the BW narrow** to ensure that **only the desired signal is passed**."*

**Verbatim Lecture:**
> **[49:16]**
> So high-$Q$ tuned circuits are used to keep the bandwidth narrow. Ibig sabihin 'pag mataas 'yung $Q$, mababa 'yung tawag dito—or narrow bandwidth. Ibig sabihin, highly selective siya, 'di ba, choosy. 'Yun, so ibig sabihin choosy siya, to ensure that only the desired signal is passed.

---

### [49:37–51:21] Whiteboard: Selectivity, Quality Factor & Bandwidth Relationship (`fm + rx.pdf`, Pages 15–16 of 29)

**Visual / Whiteboard Content (`fm + rx.pdf`, p. 15/29):**
- **Header:** `Radio Rx Parameters.`
- `1) Selectivity` (circled and underlined)
  - $\rightarrow$ `accept a certain freq band`
  - $\rightarrow$ `reject all others`
  - $\rightarrow$ `it is a fxn of Quality factor` (`fxn` and `Quality factor` underlined)
- **Formulas:**
  - $Q = \frac{X_L}{R} = 2\pi f L$
  - $f_R = Q\,\text{BW}$ ($f_R$ and $\text{BW}$ double-underlined; mnemonic: "from Cubao")
  - $\uparrow Q = \frac{f_R}{\text{BW} \downarrow}$

**Visual / Whiteboard Content (`fm + rx.pdf`, p. 16/29):**
- **Left side:**
  - $f_R = Q\,\text{BW}$
  - $\uparrow Q = \frac{f_R}{\text{BW} \downarrow}$
  - Narrow bell-shaped curve labeled `Selective`
- **Right side:**
  - $\downarrow Q = \frac{f_R}{\text{BW} \uparrow}$
  - Wide flat-topped curve with a steepness/skirt arrow below.

![Whiteboard Selectivity and Quality Factor Formulas](module-10-frames/mod10_ep073_selectivity_q_formula.jpg)

![High-Q Narrow Bandwidth vs Low-Q Wide Bandwidth Curves](module-10-frames/mod10_ep078_q_vs_bw_curves.jpg)

**Verbatim Lecture:**
> **[49:37]**
> So let's have an example. Lipat lang ako ha, para maintindihan niyo 'yung sinasabi ko.
>
> **[49:50]**
> Okay. So ito 'yung radio receiver parameter natin, 'yung number one, selectivity: it accepts a certain frequency band and rejects the other, rejects all other. And we say it is a function of quality factor. 'Yung quality factor $Q$ is represented by $X_L$—dito sa definition kanina, 'di ba? It's the ratio of $X_L$, reactance, over tawag dito, resistance. 'Yung reactance kasi dalawa, pwede siyang inductive reactance and capacitive reactance, but we're talking about here is the inductive reactance or $X_L$. And we know that $X_L = 2\pi f L$. And 'yung formula natin ng resonant, itong $f$ na 'to, that's resonant frequency. I learned this also from one of my colleagues, sabi niya, "Ganito lang 'yan, Joan: to memorize the resonant frequency $f_r$, from Cubao." Para siyang Cubao. So resonant frequency is equal to $Q \cdot \text{BW}$. And we're solving for $Q$, quality factor kasi. Quality factor, so manipulating the equation, that will be $f_r$, tapos itong bandwidth ilipat sa other side, so that will be bandwidth. In short, bakit niya ba sinabi na 'yung selectivity, it's a function of the quality factor? So ito 'yung quality factor. Ngayon, kung 'yung bandwidth mo ay mababa, 'di ba, mababa, ibig sabihin itong $Q$ mataas. So 'pag mababa 'yung bandwidth, eh narrow. 'Pag narrow, eh 'di selective 'yung circuit mo, 'yung receiver mo. So hindi niya—kasi ang selectivity, 'di ba, ia-accept lang niya 'yung certain band tapos ire-reject niya 'yung others. Kaya factor siya ng $Q$, 'yung quality factor.
>
> **[51:58]**
> Nauunawaan po ba? Pa-type nga po ako ng "yes" kung nakakasunod kayo sa pinapaliwanag ko. Okay, sige. Thank you.
>
> **[50:00]** *(chunk_05 continuation)*
> Okay. So it's the formula. So from Cubao, solve for $Q$: $f_r / \text{BW}$. So ngayon, kung malaki naman 'yung bandwidth, eh 'di lahat pinapasok mo. So 'yung $Q$ mo bababa naman. Malaki 'yung bandwidth na—wide bandwidth, ibig sabihin pati 'yung noise, unwanted signals papasok, kasi nga mababa 'yung quality factor. Let's go to number 16.
>
> **[50:36]**
> So this is the illustration. So 'pag high $Q$, mataas na $Q$, narrow bandwidth—ito 'yun, narrow bandwidth, so selective 'yung receiver natin. Ito namang isang illustration natin, wide 'yung bandwidth niya, so poor 'yung quality factor niya. So lahat naman ng signal, ayan, wide, pinapasok mo. That's it. And from our illustration—teka lang—example natin.

---

### [51:21–56:22] Example Problem: Tuned Circuit Resonant Frequency, Q, Bandwidth, LSF & USF (Slide 16 + `fm + rx.pdf`, Pages 17–19 of 29)

**Exact Slide Text (Slide 16):**
> **EXAMPLE**
> Assume that a $10\text{ }\mu\text{H}$ coil with a resistance of $20\text{ }\Omega$ is connected in parallel with a $101.4\text{ pF}$ variable capacitor. Determine the resonant frequency, bandwidth, upper and lower side frequency and $Q$.

**Handwritten Solution (`fm + rx.pdf`, pp. 17–19/29):**
- **Page 17/29 (`ep_081`):**
  - **Given:** $R = 20\text{ }\Omega$, $L = 10\text{ }\mu\text{H}\ (\checkmark)$, $C = 101.4\text{ pF}\ (\checkmark)$
  - **Req'd:** $Q$, $f_R$, $\text{LSF}$, $\text{USF}$, $\text{BW}$
  - **Setup:**
    - $a)\ Q = \frac{X_L}{R} = \frac{2\pi f_R L}{R}$ (checkmarks on $f_R L$ and $R$)
    - $f_R = Q\,\text{BW}$ (with X marks over $f_R$, $Q$, $\text{BW}$ indicating $Q$ and $\text{BW}$ are both unknown)
    - $f_R = \frac{1}{2\pi\sqrt{LC}} = \frac{1}{2\pi\sqrt{(10\text{ }\mu\text{H})(101.4\text{ pF})}}$
- **Page 18/29 (`ep_082`):**
  - $a)\ f_R = \underline{\underline{5\text{ MHz}}}$
  - $b)\ Q = \frac{X_L}{R} = \frac{2\pi f L}{R} = \frac{2\pi(5\text{ MHz})(10\text{ }\mu\text{H})}{20\text{ }\Omega}$
  - Boxed answer: $\boxed{Q = 15.71}$
  - Unit check: $f_R = Q\,\text{BW} \implies Q = \frac{f_R}{\text{BW}} = \frac{\cancel{\text{Hz}}}{\cancel{\text{Hz}}}$ (unitless)
- **Page 19/29 (`ep_083`):**
  - $c)\ \text{BW} = \frac{f_R}{Q} = \frac{5\text{ MHz}}{15.71} = \underline{\underline{318.27\text{ kHz}}}$ (with $f_R = Q\,\text{BW}$ noted below)
  - $d)\ \text{LSF} = f_c - \frac{318.27\text{ kHz}}{2} \implies \boxed{\text{LSF} = 4.84\text{ MHz}}$
  - $e)\ \text{USF} = f_c + \frac{318.27\text{ kHz}}{2} \implies \boxed{\text{USF} = 5.16\text{ MHz}}$
  - **Frequency spectrum sketch (right):** Horizontal frequency axis (`MHz`) with three vertical lines for $\text{LSF}$, $f_R\ (5)$, and $\text{USF}$, and a double-headed arrow across the top labeled $318.27\text{ k}$.

![Example Solution Page 17: Given, Required, and Resonant Frequency Setup](module-10-frames/mod10_ep081_example_given_fr.jpg)

![Example Solution Page 18: Resonant Frequency and Quality Factor](module-10-frames/mod10_ep082_example_q.jpg)

![Example Solution Page 19: Bandwidth, LSF, USF, and Spectrum Sketch](module-10-frames/mod10_ep083_example_bw_lsf_usf.jpg)

**Verbatim Lecture:**
> **[51:21]**
> So, assume that a $10\text{ }\mu\text{H}$ coil with a resistance of $20\text{ }\Omega$—so meron tayong inductor na $10\text{ }\mu\text{H}$ and resistance of $20\text{ }\Omega$—is connected in parallel with a $101.4\text{ pF}$ variable capacitor. So naka-parallel 'yun. So in short, we're talking about tuned circuit, kasi meron kang inductor tsaka capacitor. And then, determine the resonant frequency, so 'yun 'yung $f_r$, bandwidth, upper and lower side frequency, and the $Q$. So 'yan 'yung mga ide-determine natin. So balik tayo dito.
>
> **[52:06]**
> So given natin is resistor $20\text{ }\Omega$, inductor $10\text{ }\mu\text{H}$, capacitor is $101.4\text{ pF}$. And you are asked to solve for the quality factor, the resonant frequency, the lower side frequency, the upper side frequency, and the bandwidth. So let's start with letter A, $Q$. Quality factor is equal to the ratio of $X_L / R$. And $X_L = 2\pi f L / R$. So, meron ba another formula of $f_r$? $f_r = Q \cdot \text{BW}$, 'di ba? From Cubao. Kasi meron tayong—'yung $2\pi$ constant, 'yung inductor meron tayong given, 'yung resistor given, kaya lang 'yung $f$ wala. 'Di natin pwedeng gamitin 'tong formula na from Cubao, kasi wala ka namang quality factor, wala ding bandwidth. So ano'ng susunod? Resonant frequency is also equal to $\frac{1}{2\pi \sqrt{LC}}$, 'di ba? Sa basic electronics part natin 'to. So 'yung inductor given, 'yung capacitor given, i-substitute mo, maso-solve mo na 'yung resonant frequency: $\frac{1}{2\pi \sqrt{10\text{ }\mu\text{H} \cdot 101.4\text{ pF}}}$. With that, 'yung ating resonant is equivalent to $5\text{ MHz}$.
>
> **[53:44]**
> Now, we can solve for $Q$. $Q = X_L / R$. Again, $X_L$ is $2\pi f L / R$. So na-solve na natin $f$, which is $5\text{ MHz}$, then $2\pi$, inductor is $10\text{ }\mu\text{H}$, and then $R = 20$. So solving for this, it will give you $15.71$. Okay? Now, from Cubao ulit 'yung formula natin, 'di ba? So we want to solve for $Q$. Bakit walang unit 'yun? Kasi $f_r$, resonant frequency, is hertz 'yung unit niya. Si bandwidth, syempre 'yung formula ng bandwidth mo, 'yung unit na ito is also hertz. So cancel-cancel, kaya unitless ang ating quality factor.
>
> **[54:40]**
> Next is bandwidth. So 'yung formula natin na from Cubao, we want to solve for bandwidth. Alam na natin 'yung $f_r$, 'di ba? Tsaka 'yung quality factor. So solving for bandwidth: $f_r / Q$. $f_r$ is $5\text{ MHz}$ and $Q$ is $15.71$. So you have a bandwidth of $318.27\text{ kHz}$.
>
> **[55:04]**
> Now you are asked to solve for lower side frequency. 'Di ba ang ating bandwidth ito 'yon, entire, meron kang resonant sa gitna, lower sideband sa dito tapos upper sideband. This is equal to $f_c$ or $f_r$ minus, tapos ito $f_r$ plus $f_m$. So in short, 'yung bandwidth natin, di-divide lang natin sa $2$ para makuha mo 'tong lower side at saka upper side. Ia-add mo—ima-minus tapos ia-add sa resonant. So solving for lower side, that will be $f_c$, which is $5\text{ MHz}$, minus 'yung ating bandwidth na dinivide sa $2$, kasi hahati sila, 'di ba, sa upper sideband tsaka sa lower sideband. So lower sideband is $4.84$. Then upper sideband, we have $f_c + 318.27 / 2$, or $5.16$. And of course, when we subtract $5.16\text{ MHz} - 4.84\text{ MHz}$, that will be equal to $318.27$. Upper side minus lower side frequency equals bandwidth. Same lang 'yun. Okay?
>
> **[56:22]**
> So next is, let's go to the next parameter. Unless you have questions in mind. Meron po ba tayong question, clarification? Wala naman? Okay.

---

### [57:42–58:26] Reminder: Improved Selectivity (Slide 17)

**Exact Slide Text:**
> **REMINDER**
> *"Improved **SELECTIVITY** is achieved by cascading tuned circuits or by using crystal or mechanical filters."*

*(Communications tower photo on left.)*

**Verbatim Lecture:**
> **[57:42]**
> So in this slide, we have a reminder. It says: improved selectivity is achieved by cascading tuned circuits or by using crystal or mechanical—so filter. Syempre 'pag filter, 'di ba nili-limit mo lang 'yung makakapasok do'n sa bandwidth of operation. So para daw ma-improve natin 'yung selectivity, pwede kang mag-cascade—two ways: isa, mag-cascade ka ng tuned circuit; pangalawa, use ka ng crystal or mechanical filters. Gano'n. Susunod.

---

### [58:26–59:28] Tuned Radio Frequency (TRF) Receiver Circuit Diagram (Slide 18)

**Exact Slide Text:**
> **TUNED RADIO FREQUENCY RECEIVER CIRCUIT DIAGRAM**

**Diagram Description:**
- Receiving antenna at far left connected to a chain of **3 RF amplifiers** in series, followed by a **Detector** (diode + shunt resistor and capacitor to ground), **2 Audio amplifiers** in series, and a **Speaker** at far right.
- Four parallel LC tank circuits (each with a variable capacitor and inductor to ground) are tapped at the antenna and after each RF amplifier stage, enclosed in a blue dashed oval labeled `CASCADED TUNED CIRCUIT`.
- Dashed mechanical linkage lines at the bottom connect all four variable capacitors, labeled `Tuning capacitors mechanically ganged`.

![Tuned Radio Frequency (TRF) Receiver Circuit Diagram](module-10-frames/mod10_ep086_trf_circuit_diagram.jpg)

**Verbatim Lecture:**
> **[58:26]**
> So this is the tuned circuit—this is tuned radio frequency, or TRF, receiver circuit diagram. So ito 'yung ating tuned circuit, may capacitor and inductor. So 'yan, ka-cascade ka. 'Di ba 'pag sinabi mong cascade, 'yung isa connected do'n sa pangalawa, so stage 1—stage 1 connected to stage 2, stage 3, to stage 4. Parang amplifiers lang, ito may cascaded amplifier: stage 1, stage 2, stage 3, kung gusto mong palakihin 'yung signal, 'yung ating, tawag dito, na-receive na signal, so you have that cascaded amplifier. So in the same manner, 'pag nag-cascade ka ng tuned circuit, mai-improve mo 'yung selectivity. So tingnan natin what will be the effect of cascading this tuned circuit.

---

### [59:28–60:08] TRF Selectivity Curve (Slide 19)

**Exact Slide Text:**
> **TRF SELECTIVITY CURVE**

**Diagram Description:**
- Three nested selectivity curves centered on $f_r$ along the horizontal `FREQUENCY` $\longrightarrow$ axis:
  - **Black curve (widest):** `1 TUNED CIRCUIT`
  - **Pink/Magenta curve (narrower):** `2 TUNED CIRCUITS`
  - **Blue curve (narrowest):** `3 TUNED CIRCUITS`

![TRF Selectivity Curve for 1, 2, and 3 Tuned Circuits](module-10-frames/mod10_ep087_trf_selectivity_curve.jpg)

**Verbatim Lecture:**
> **[59:28]**
> So ito 'yung TRF, or tuned radio frequency, selectivity curve. 'Yung kulay itim, 'pag isa lang 'yung tuned circuit, so 'di ganyan kalaki 'yung bandwidth niya, 'di ba? 'Pag dalawa naman 'yung tuned circuit, so 'yung kulay pink, lumiit na 'yung bandwidth. Ito naman 'yung kulay blue, tatlo na 'yung tuned circuit mo—circuits—so maliit na 'yung bandwidth of operation niya. So depende sa design, so kung ilan ba 'yung—ano ba 'yung target bandwidth, so 'yun 'yung number of tuned circuit na ilalagay.
>
> **[60:08]**
> So number two parameter is the... it's shape factor.

---

### [60:36–62:43] 2. Shape Factor & Practical Selectivity Curve Example (Slides 20–22 + `fm + rx.pdf`, Page 20 of 29)

**Exact Slide Text (Slide 20):**
> **2. SHAPE FACTOR**
> - a measure of the steepness of the skirts, or the skirt selectivity of a receiver.
> - is the ratio of the $60\text{-dB-down}$ bandwidth to the $6\text{-dB-down}$ bandwidth of a tuned circuit or filter.
>
> $$\text{SHAPE FACTOR} = \frac{f_4 - f_3}{f_2 - f_1}$$

**Diagram Description (Slide 21 — `SELECTIVITY CURVE: PRACTICAL`):**
- Plots **Attenuation in dB** vs. **Frequency**.
- Upper horizontal red dashed line at `6 dB` intersects the red skirt curve at `f1` and `f2` (with a brown dashed arc connecting the top).
- Lower horizontal blue dashed line at `60 dB` intersects the flared skirts at `f3` (left of `f1`) and `f4` (right of `f2`).

**Exact Slide Text (Slide 22):**
> **EXAMPLE**
> Assume the $60\text{-dB}$ bandwidth is $12\text{ kHz}$ and the $6\text{-dB}$ bandwidth is $3\text{ kHz}$. Determine the Shape Factor.

**Handwritten Solution (`fm + rx.pdf`, p. 20/29):**
- $2.)\ \text{SF} = \frac{\text{BW}_{60\text{ dB}}}{\text{BW}_{6\text{ dB}}} = \frac{12\text{ kHz}}{3\text{ kHz}} = \boxed{4.0}$
- *(Preview at bottom of page for next topic: `3) Sensitivity` $\rightarrow$ `weak signals`, $\rightarrow$ `fxn gains`, $\longrightarrow$ `AM Rx` / `Selective FM Rx`.)*

![Practical Selectivity Curve Showing 6 dB and 60 dB Bandwidths](module-10-frames/mod10_ep091_shape_factor_curve.jpg)

![Shape Factor Example Solution on Whiteboard](module-10-frames/mod10_ep097_shape_factor_solution.jpg)

**Verbatim Lecture:**
> **[60:36]**
> Okay, so next is 'yung shape factor. So shape factor is a measure of the steepness of the skirts, and—or the skirt selectivity of a receiver. And it is the ratio of $60\text{ dB}$ down bandwidth to the $6\text{ dB}$ down bandwidth. So dalawa 'yung binanggit niyang bandwidth: $60\text{ dB}$ tsaka $6\text{ dB}$. Tingnan natin. To compute for the shape factor, that will be $(f_4 - f_3) / (f_2 - f_1)$. Ano bang ibig sabihin ng $(f_4 - f_3) / (f_2 - f_1)$, shape factor? So ito 'yon. So the selectivity curve, practical of course, ito 'yung $6\text{ dB}$, ito 'yung $60\text{ dB}$. We're talking about the attenuation of the signal, kaya kumbaga ito $6$, tapos ito 'yung $-60$, I'm sorry, $-60$. Ito $-6$. So 'yung $f_3$ tsaka $f_4$, 'di ba 'yun 'yung numerator natin, so $f_4 - f_3$. Ayon, so $f_4$, 'yung mas malaking bandwidth, 'yung kulay blue, $60\text{ dB}$ bandwidth, 'yan 'yung mas—'yung wider, over $6\text{ dB}$ bandwidth. So ito naman 'yung $6\text{ dB}$ bandwidth: $f_2 - f_1$. So 'yung ratio, 'di ba sabi natin kanina, ideally, 'yung diretso lang ito, itong skirt na 'to, nakapunta 'yan dito sa... 'di ba? So 'yung selectivity curve. Of course, shape factor. So 'yung shape factor natin, it looks like a skirt, mukha siyang palda. And of course, the objective is itong portion na 'to, 'yung laylayan ng palda, mapunta siya dito sa $f_2$. Itong $f_3$ mapunta siya sa $f_1$. Mas selective 'yung circuit mo.
>
> **[62:43]**
> So example: assume the $60\text{ dB}$ bandwidth is $12\text{ kHz}$ and the $6\text{ dB}$ bandwidth is $3\text{ kHz}$, determine the shape factor. So directly substitute lang 'yung formula natin, balikan natin dito. Shape factor: bandwidth at $60\text{ dB}$, 'yun 'yung malaki, over bandwidth at $6\text{ dB}$. So in the formula, we have $12\text{ kHz}$, 'yung $60\text{ dB}$, tapos 'yung $6\text{ dB}$ is $3\text{ kHz}$, so shape factor is $4.0$. Syempre 'yung gusto nating shape factor is equivalent to $1.0$. Ibig sabihin, nag-meet, nag...

---

## Part 3 (60:00–89:59)

> **[60:00]**
> ...parehas sila, 'di ba? So, yung ideal na selectivity curve ang na-produce natin.

---

### [60:12–60:24] Slide 22 — Example: Shape Factor Calculation (PowerPoint Slide)

- **Exact Slide Text:**
  - Title: `EXAMPLE`
  - Body: `Assume the 60-dB bandwidth is 12 kHz and the 6-dB bandwidth is 3 kHz. Determine the Shape Factor.`
- **Visual / Layout Description:**
  - Slide 22 of 91 in `Module 10 - Radio Receiver...` (initially shown in PowerPoint Slide Sorter view at `060:12`, then presented full-screen at `060:15`–`060:18`).
  - Left side contains the title and problem statement; right side displays a photo of two telecommunications lattice towers with microwave dish antennas against a blue sky, overlaid with the translucent PUP (Polytechnic University of the Philippines 1904) seal watermark.
  - *(Note: The handwritten solution to this example in `fm + rx.pdf` is shown later at `064:30`: $SF = \frac{BW_{60\text{dB}}}{BW_{6\text{dB}}} = \frac{12\text{ kHz}}{3\text{ kHz}} = 4.0$.)*

---

### [60:24–61:28] Slides 23 & 24 — 3. Sensitivity & Common Values (PowerPoint Slides)

- **Exact Slide Text (Slide 23, `060:18`–`060:39`):**
  - Title: `3. SENSITIVITY`
  - Body: `- ability of the receiver to pick up weak signals and is a function of gain.`
- **Exact Slide Text (Slide 24, `060:39`–`061:12`):**
  - Title: `COMMON VALUES`
  - Body:
    - `FM RECEIVERS`
      - `- 5 to 10 µV`
    - `AM RECEIVERS`
      - `- 100 µV or more`
- **Visual / Layout Description:**
  - Slide 23 shows the title and definition on the left, with a cell tower photo and PUP 1904 seal watermark on the right.
  - Slide 24 places `COMMON VALUES` inside a bordered white card on the left with the FM and AM receiver sensitivity bullet points, and a photo of two radio towers against a blue sky (with PUP 1904 seal watermark) on the right.

> **[60:24]**
> So next is, next parameter, so S-S-S, nakadalawa na tayong S. Selectivity number one, shape factor number two, pangatlong S, S-S-S: Sensitivity. So ability of the receiver to pick up weak signals, and it's a function of gain. So siyempre kung weak yung signal, anong gagawin mo? A-amplify mo, kaya siya tinawag ditong function of gain.
>
> And common values for FM receivers, na sensitivity, pinaka-common 5 to 12, 10 microvolts. And then AM receivers, 100 microvolts or more. Ayan. Actually, highly sensitive yung AM kasi 'di ba kahit noise napi-pick niya. Tapos si FM naman, highly selective kasi yung noise nire-reject, so pinipili lang niya yung papapasukin niya. So 'pag we're talking about sensitivity, AM 'yon. Kapag selective, FM 'yon.

---

### [61:12–62:38] Slide 25 — 4. Bandwidth Improvement (PowerPoint Slide)

- **Exact Slide Text & Equations:**
  - Title: `4. BANDWIDTH IMPROVEMENT`
  - Body: `- the noise reduction ratio is achieved by reducing the bandwidth.`
  - Equation:
    $$BI = \frac{BW_{RF}}{BW_{IF}}$$
- **Visual / Layout Description:**
  - Slide 25 of 91 (briefly shown in PowerPoint Slide Sorter view at `061:15`, full-screen at `061:12` and `061:21`–`062:15`).
  - Top banner card with orange left accent bar contains `4. BANDWIDTH IMPROVEMENT`. Below it is the bullet definition, the equation $BI = \frac{BW_{RF}}{BW_{IF}}$ on the lower left, and a telecom tower photo at sunset with the PUP 1904 seal watermark on the lower right.

> **[61:28]**
> So next. Next parameter is the bandwidth improvement, or denoted by $B_i$. It's the noise reduction ratio, is achieved by reducing the bandwidth, or it's the bandwidth of RF over bandwidth IF ($B_i = \frac{BW_{RF}}{BW_{IF}}$). RF stands for radio frequency, IF stands for intermediate frequency. So since we talk about bandwidth improvement, ibig sabihin bababaan natin yung bandwidth. Kasi nga, yung formula natin ng $P_n$, 'di ba? $P_n$ is equal to temperature bandwidth constant ($P_n = kTB$). Ngayon, kung malaki yung bandwidth, malaki yung noise power. So kung binabaan natin yung bandwidth, bababa yung noise power. Kaya siya tinawag na bandwidth improvement. Kasi from RF, gagawin mo siyang IF, pababa. Dahil bumaba yung bandwidth, nag-improve, 'di ba? 'Yun yung ibig sabihin.

---

### [62:15–64:12] Slide 26 — 5. Noise Figure Improvement (PowerPoint Slide + Live Purple Annotations)

- **Exact Slide Text & Equations:**
  - Title: `5. NOISE FIGURE IMPROVEMENT` (with an orange horizontal line beneath it)
  - Equation:
    $$\text{NF}_{\text{IMPROVEMENT}} = 10 \log BI$$
- **Teacher's Handwritten Annotations (Purple Ink, `063:45`):**
  - **Top-left amplifier block diagram:**
    - A circled fraction $\frac{S_i}{N_i}$ on the far left.
    - A horizontal line leading into a triangle labeled $\text{Amp}$ (amplifier symbol), with an output line going to a circled fraction $\frac{S_o}{N_o}$ on the right.
    - An arc arrow drawn above from $\frac{S_i}{N_i}$ to $\frac{S_o}{N_o}$, and a lower horizontal arrow beneath $\text{Amp}$ pointing right toward $\frac{S_o}{N_o}$.
  - **Center annotations around slide text:**
    - Large purple oval circling `5. NOISE FIGURE IMPROVEMENT`.
    - Upward purple arrow `↑` on the far left pointing to the orange underline under `IMPROVEMENT`.
    - To the right of the printed equation: $\frac{(S/N)_i}{(S/N)_o}$ (partially overlapping the tower image, with double slash marks near the `=` / fraction).
  - **Bottom annotations:**
    - Downward purple arrow `↓` next to a circled `NF` (underlined with diagonal hatch strokes), followed by `=` and $\left(\frac{S}{N}\right)_o \uparrow$ and the word `better` (underlined twice).
- **Visual / Layout Description:**
  - Left side holds the title and formula; right side shows a telecom tower silhouette against a blue-orange dusk sky with the PUP 1904 seal watermark.

![Slide 26: 5. Noise Figure Improvement with handwritten purple amplifier SNR diagram and NF vs NF_improvement annotations](module-10-frames/ep_106_noise_figure_improvement_annotated.jpg)

> **[62:38]**
> Next is noise figure improvement. So which is computed as $10 \log$ of bandwidth improvement ($NFI = 10 \log(B_i)$). So bakit siya tinawag na noise figure improvement? Remember in our discussion under noise, may amplifier tayo diyan. Tapos meron tayong signal input, noise input, may signal output, noise output, right? And we have noise figure, which is the ratio of signal-to-noise ratio at the input to signal-to-noise ratio at the output ($NF = \frac{(S/N)_{in}}{(S/N)_{out}}$). And then we say that ang gusto nating signal-to-noise ratio sa output, 'yun yung mataas, 'di ba? So 'pag mataas 'to, in short mababa yung gusto nating noise figure.
>
> Noise figure 'yan. Kasi noise figure talks about signal degradation. So yung nag-travel 'tong signal mo sa system, eto yung lumabas. Of course nagde-degrade yung system, eh. 'Di ba? Wala namang ideal system na walang losses, laging may loss. And noise figure, so the lower the value, the better. Ulitin ko ha, kapag noise figure ang pinag-uusapan natin, the lower the value, the better. But 'pag radio receiver na, noise figure improvement. Okay? Improvement ang pinag-uusapan. So since improvement 'yan, noise figure improvement, the higher the value, the better. Pero 'pag wala yung word na "improvement", the lower the value, the better. Malinaw po ba?

---

### [64:12–66:33] Slide 27 — Example: Noise Figure Improvement & Handwritten Notes Review (`fm + rx.pdf`)

- **Exact Slide Text (Slide 27, `064:15`–`064:30`):**
  - Title: `EXAMPLE`
  - Body: `Determine NF_improvement in the noise figure for a receiver with an BW_RF = 200 kHz and BW_IF = 10 kHz.`
- **Teacher's Handwritten Notes in `fm + rx.pdf` (`064:30`–`065:06`):**
  1. **Page 20 (`064:30`) — Shape Factor & Sensitivity Summary:**
     - `2.)` $SF = \frac{BW_{60\text{dB}}}{BW_{6\text{dB}}} = \frac{12\text{ kHz}}{3\text{ kHz}} = \boxed{4.0}$ (boxed with double tick/underline).
     - `3.) Sensitivity`
       - `→ weak signals`
       - `→ fxn gain` (underlined with double slash)
       - Arrow pointing right to `AM Rx` (double underlined with `//`), and below it: `Selective FM Rx` (double underlined with `//`).
  2. **Page 21 (`064:33`) — Bandwidth Improvement & Noise Figure Improvement Summary:**
     - `4)` $BI = \frac{BW_{RF}}{BW_{IF}}$ (underlined) — to the right: `Radio freq.` and `Intermediate freq.`
     - Below: $\downarrow P_N = T B \downarrow K$ (downward arrow before $P_N$ and downward arrow next to $B$).
     - `5)` $NF_{\text{improvement}} = 10 \log BI$ (`improvement` double underlined, upward arrow `↑` underneath pointing to `improvement` with `better` next to it; on the right: crossed-out `X NF` `↑` `the worst` with `NF` double underlined).
  3. **Page 22 (`064:36`–`065:06`) — Worked Example for Slide 27:**
     - `Ex.`
     - $NF_{\text{improvement}} = 10 \log \frac{200\text{ kHz}}{10\text{ kHz}}$
     - $NF_{\text{improvement}} = 13.01\text{ dB}$ (double underlined).
- **Visual / Layout Description:**
  - The teacher briefly switches from PowerPoint (`Slide 27`) via the Windows taskbar (`064:30`) to the handwritten PDF notebook `fm + rx.pdf`, scrolling through pages 20, 21, and 22 before returning to PowerPoint Slide Sorter (`065:03`–`066:33`).

![Whiteboard notes in fm + rx.pdf: Shape Factor (SF = 4.0) and Sensitivity (AM Rx vs Selective FM Rx)](module-10-frames/ep_109_shape_factor_sensitivity_notes.jpg)

![Whiteboard notes in fm + rx.pdf: Bandwidth Improvement (BI) and Noise Figure Improvement (NFI) comparison](module-10-frames/ep_110_bi_nfi_notes.jpg)

![Whiteboard worked example in fm + rx.pdf: NF_improvement = 13.01 dB](module-10-frames/ep_111_nfi_example_solution.jpg)

> **[64:44]**
> So yung noise figure natin sa amplifier, yung sa transmitter side, na nag-discussion tayo ng noise, noise figure lang 'yon. So the lower, the better. 'Pag sa radio receiver na, noise figure improvement kasi nga improvement na 'yung ginawa mo sa system. So the higher the value, the better.
>
> **[65:12]**
> Next, let's have this example. So determine the noise figure improvement in the noise figure for a receiver with a bandwidth RF 100 and bandwidth IF 10k.
>
> So ito yung given natin. So bandwidth improvement, nakita ko na 'to... So the higher the better 'pag improvement. And then noise figure improvement, so $10 \log$ of bandwidth improvement, and bandwidth improvement is RF over IF ($B_i = \frac{BW_{RF}}{BW_{IF}}$). Ito yung RF natin, $200\text{ kHz}$, intermediate frequency $10\text{ kHz}$. We get the $10 \log$, that will be $13.01$. 'Yan yung ating noise figure improvement.

---

### [66:33–68:23] Slide 28 — 6. Dynamic Range (PowerPoint Slide)

- **Exact Slide Text & Equations:**
  - Title: `6. DYNAMIC RANGE`
  - Body:
    - `- the difference in decibels between the minimum input level necessary to discern a signal and the input that will overdrive the receiver and produce distortion.`
    - `- Input power range over which the receiver is useful.`
  - Equations (revealed sequentially: voltage formula at `066:36`, both voltage and power formulas by `067:00`):
    $$DR_{dB} = 20 \log \frac{V_{\text{max\_input}}}{\text{Sensitivity}_{\text{Volts}}} \qquad DR = 10 \log \frac{P_{\max}}{P_{\min}}$$
- **Visual / Layout Description:**
  - Slide 28 of 91: clean white slide with orange left accent bar next to `6. DYNAMIC RANGE`, two bullet points, and the two formulas at the bottom over the centered PUP 1904 seal watermark.

> **[66:33]**
> So next parameter, so S-S-S-B-A-N-D... sa letter D na tayo: Dynamic Range. So from the word "dynamic" and "range", dynamic moving, range siyempre may start ka, may end. So it's the difference in decibels between the minimum input level necessary to discern a signal and the input that will overdrive the receiver and produce distortion. And it's the input power range over which the receiver is useful.
>
> In formula, dynamic range is equal to $20 \log$ of $V_{\max}$ input over $V_{\text{sensitivity}}$ input ($DR = 20 \log\left(\frac{V_{\max}}{V_{\text{sensitivity}}}\right)$). 'Di ba yung sensitivity sabi natin, 'yun yung minimum signal. So in short, $V_{\max}$ over $V_{\min}$. 'Yan yung dynamic range. Maximum, 'yun yung pinakamalakas na signal. Minimum, ito 'yon, yung sensitivity. So in terms of power, that will be $10 \log\left(\frac{P_{\max}}{P_{\min}}\right)$. So that's the dynamic range. Yung range na mag-o-operate yung signal mo. So between the minimum to maximum, minimum voltage to maximum voltage, na hindi siya basag. 'Di ba kapagka sa, yung speaker 'di ba, tapos may microphone ka, sina-adjust mo yung amplifier. Tapos ayaw mo na yung basag, meron kasing hindi na maintindihan sa sobrang lakas nung loudspeaker mo, hindi na maintindihan. So ang hinahanap yung maganda yung reproduction nung signal. So 'yun yung sa dynamic range.

---

### [68:23–69:42] Slide 29 — Example: Dynamic Range in Power (`P_max`) + Handwritten Solution (`fm + rx.pdf`)

- **Exact Slide Text (Slide 29, `067:03`):**
  - Title: `EXAMPLE`
  - Body: `A receiver has a dynamic range of 85 dB. It has 1.5 nW sensitivity(threshold).Determine the maximum allowable input signal.`
- **Teacher's Handwritten Solution in `fm + rx.pdf` (Page 23, `067:06`–`068:45`):**
  - Header: `6.) Dynamic Range   D.R.`
  - Left column (`Given:`):
    - $DR_{dB} = 85\text{ dB}$
    - $P_{\text{sen}/\min} = 1.5\text{ nW}$
    - $P_{\max} = ?$
  - Right column (calculation & final answer):
    - $85\text{ dB} = 10 \log \frac{P_{\max}}{1.5\text{ nW}}$
    - Boxed answer: $\boxed{P_{\max} = 474.34\text{ mW}}$ (double underlined at the bottom right).
- **Visual / Layout Description:**
  - Slide 29 displays a stylized telecom tower illustration on the left and the problem text on the right over the PUP 1904 seal watermark. The teacher switches to `fm + rx.pdf` (page 23) to walk through the substitution and boxed result.

![Whiteboard worked example in fm + rx.pdf: Dynamic Range calculation yielding P_max = 474.34 mW](module-10-frames/ep_121_dynamic_range_solution.jpg)

> **[68:23]**
> So example. A receiver has a dynamic range of $85\text{ dB}$. It has $1.5\text{ nanowatts}$ sensitivity, so in short ito yung minimum natin. Determine the maximum allowable input. So hinahanap natin $P_{\max}$. So ang gagamitin nating formula is $10 \log$ kasi power 'to, nanowatts. Okay, so ano daw yung $P_{\max}$ natin?
>
> Dynamic range $DR$, given natin dynamic range is $85\text{ dB}$. $P_{\text{sensitivity}}$ or $P_{\min}$ is $1.5\text{ nanowatts}$. $P_{\max}$, 'yan yung hinahanap natin. Formula is $85\text{ dB} = 10 \log\left(\frac{P_{\max}}{P_{\min}}\right)$. So we just substitute: $85\text{ dB}$ [is] $DR$, $10 \log$ of $P_{\max}$ ang hinahanap, given $1.5$. And upon calculating, this will give you $474.34\text{ milliwatts}$. So yung allowable doon sa receiver natin para mag-produce ng $85\text{ dB}$ is from $1.5\text{ nanowatts}$ up to $474.34\text{ milliwatts}$. So that's the dynamic range.

---

### [69:42–71:56] Slide 30 — Example: Blocking Dynamic Range (`0.6 µV`, `60 dB`) & Student Chat Responses

- **Exact Slide Text (Slide 30, `068:48`–`070:00`):**
  - Title: `EXAMPLE`
  - Body: `A receiver has a sensitivity of 0.6 µV and a blocking dynamic range of 60 dB. What is the strongest signal that can be present along with a 0.6 µV signal without blocking taking place?`
- **Visual / Screen Activity (`069:03`–`070:30`):**
  - Slide 30 shows the problem statement on the left and a tall lattice tower against a twilight sky on the right (with PUP 1904 seal watermark).
  - Zoom chat notification popups appear at the bottom center as students submit answers:
    - `069:03`: `From 2-5 | GIRON, CARL HENSON O. to everyone: 0.6mV`
    - `069:21`: `From CRESENCIO, Christopher James to everyone: 0.6mV`
    - `069:45`: `From 2-3 SONGCAYAWON, CLYDE J. to everyone: 0.6mV`
  - At `069:57`–`070:30`, while looking for the written solution in her PDFs, the teacher briefly flips through `rx part 2 lec.pdf` (showing unrelated Image Frequency Rejection Ratio $IFRR = 16.99\text{ dB}$ and AM superheterodyne $f_s = 630\text{ kHz}$ / `DZMM` pages) and `fm + rx.pdf` (showing `Types of RRx: 1) TRF RRx`), realizing she does not have the solution written down and her stylus battery is dead, so she decides to skip it for now.

> **[69:42]**
> Another example. So this time, so a receiver has a sensitivity of $0.6\text{ microvolts}$ and a blocking dynamic range of $60\text{ dB}$. Siyempre bina-block niya, 'di ba? Papapasukin lang niya yung minimum to maximum voltage. What is the strongest signal—so ang tanong dito $V_{\max}$—that can be present along with $0.6\text{ microvolts}$ signal without blocking taking place?
>
> Okay, so can you give me the answer for this? Fastest finger tayo. I don't know kung napakita ko ba yung sagot kanina, but give me the answer. Pa-type dito sa ating GC. Fast, fastest.
>
> **[70:37]**
> Okay, let me see your answer. 60 volts, 0.6... So let me go...
>
> **[70:00]** *(continued in chunk_07)*
> In this case, we have... Ay, hindi ko pala na-stop. Hehehe. Wala palang sagot dito. Magkano 'to dito? Tignan natin. Okay. Wait lang ha. Sa'n ba 'to? Walang...
>
> **[71:32]**
> 'Di lang ah, walang battery 'yung ano ko. Sige, mamaya natin sagutan ha, sorry. Ayaw gumana nung akin. Time ko dumating 'yung anak ko. Okay, sige. Let me skip this for a while, and I'll go back later for the answer, ha.

---

### [71:56–72:41] Slide 31 — 7. Fidelity (PowerPoint Slide)

- **Exact Slide Text:**
  - Title: `7. FIDELITY`
  - Body: `- measure of the ability of a communications systems to produce, at the output of the receiver, an exact replica of the original source information.`
- **Visual / Layout Description:**
  - Slide 31 of 91 (`070:30`–`073:03`): `7. FIDELITY` in top banner card with orange left accent bar; left side has a photo of a cell tower with glowing concentric radio wave rings; right side has the definition over the PUP 1904 seal watermark.

> **[71:56]**
> So next parameter is fidelity. So for fidelity, it's the measure of the ability of communications system to produce at the output of the receiver an exact replica of the source information. So 'di ba kung na-produce natin ay $100$ — $1\text{ kHz}$, $5\text{ volts peak-to-peak}$, so siyempre sa receiver side—I mean sa transmitter side 'yun yung tini-transmit nating $1\text{k}$, dapat 'nung ma-receive mo rin $1\text{ kHz}$... hindi kilohertz. So that is fidelity.

---

### [72:41–73:38] Slide 32 — 8. Insertion Loss (PowerPoint Slide)

- **Exact Slide Text & Equations:**
  - Title: `8. INSERTION LOSS`
  - Body: `- the ratio of the power transferred to the load to the power at the source.`
  - Equation:
    $$IL = 10 \log \frac{P_{out}}{P_{in}}$$
- **Visual / Layout Description:**
  - Slide 32 of 91 (`073:03`–`073:36`): `8. INSERTION LOSS` in top banner card with orange left accent bar, bullet definition below, and $IL = 10 \log \frac{P_{out}}{P_{in}}$ centered over the PUP 1904 seal watermark.

> **[72:41]**
> Next parameter is insertion loss. So SSS-BAND-FIN, letter I na tayo. It's the ratio of the power transferred to the load to the power at the source. So siyempre from the source going to the load, lalakbay yung signal mo, definitely magkakaroon ng loss along the transmission line. So 'yun yung insertion loss. And it's calculated as $10 \log$ of $P_{\text{out}}$ over $P_{\text{in}}$ ($IL = 10 \log\left(\frac{P_{\text{out}}}{P_{\text{in}}}\right)$). Kaya siya naging loss kasi nga mas malaki yung power at the load—ay, I mean, power at the source compared at the load. So yung load yung output side, yung source 'yun yung input side, kaya siya tinawag na insertion loss.

---

### [73:38–75:15] Slide 33 — 9. Noise Temperature Equivalent (PowerPoint Slide + Live Purple Derivation)

- **Exact Slide Text & Equations:**
  - Title (left): `9. NOISE TEMPERATURE EQUIVALENT`
  - Equations (right):
    $$F = \frac{T_{eq}}{290} + 1$$
    $$T_{eq} = 290 (F - 1)$$
- **Teacher's Handwritten Annotations (Purple Ink, `074:21`):**
  - **Bottom derivation (from $T_{eq} = 290(F - 1)$):**
    - Writes $\frac{T_{eq}}{290} = \frac{290}{290}(F - 1)$, with `290` in numerator and denominator crossed out/canceled, and `(F - 1)` circled.
    - Draws a curved purple arrow from the `- 1` / `(F - 1)` area up and to the left (with a small bracket/hook), leading to the top-center equation.
  - **Top-center rearranged equation:**
    - Writes $\frac{T_{eq}}{290} + 1 = F$.
  - **Center highlight:**
    - Large purple loop circling the printed formula $F = \frac{T_{eq}}{290} + 1$.
- **Visual / Layout Description:**
  - Two-column slide divided by a faint curved vertical line, with the title on the left and the two equations over the PUP 1904 seal watermark on the right.

![Slide 33: 9. Noise Temperature Equivalent with handwritten purple algebraic derivation](module-10-frames/ep_138_noise_temp_equiv_annotated.jpg)

> **[73:38]**
> So next parameter is noise temperature equivalent, which we have calculated using... during the time ng discussion natin under noise. And that is NF, or yung $F$ natin 'di ba: $F = \frac{T_{\text{eq}}}{290} + 1$. Actually, ang formula natin is $T_{\text{eq}} = 290(F - 1)$, 'di ba? So since we're solving for $F$ dito, so din-erive lang niya. So lipat mo 'to sa other side, divided by $290$, so ma-cancel 'to, 'di ba? Tapos eto yung so-solve mo, so lilipat na 'to sa other side. That will be $\frac{T_{\text{eq}}}{290} + 1 = F$. Ito 'yun, formula.
>
> **[74:37]**
> Okay? And we have... So FIN, tapos na yung formula, 'no? So we have SSS-BAND-FIN.
>
> So before we proceed sa types of radio receiver, again medyo mahaba na ito. Let's have a 10 minutes break muna. Ano? Let's have a 10 minutes break before I proceed, ha? Kailangan ba? 10 minutes break. So time check 3:22, balik tayo ng 3:32.

---

### [75:15–79:36] Break & Transition to Slide 34 — Types of Receiver

- **Screen Activity (`075:15`–`079:36`):**
  - At `075:15`, Slide 34 (`TYPES OF RECEIVER`) is shown briefly.
  - From `075:18` to `079:12`, screen sharing pauses (showing Zoom avatar `J` / `Jo-Ann Magsumbol has started screen sharing`) during the break.
  - At `079:15`–`079:36`, PowerPoint Slide Sorter view returns (highlighting Slide 34 of 91), then Slide 34 is opened full-screen.
- **Exact Slide Text (Slide 34, `079:36`):**
  - Title: `TYPES OF RECEIVER`
  - Body:
    1. `Tuned Radio Frequency (TRF) Receiver`
    2. `Superheterodyne Receiver`
- **Visual / Layout Description:**
  - Slide 34 has `TYPES OF RECEIVER` and the numbered list on the left, and a space/satellite image above Earth on the right with the PUP 1904 seal watermark.

> **[79:04]**
> Mahaba-haba pa 'to. Kasi we have a total of 91 slides. So nasa slide 30...
>
> Keep going. So there are two types of radio receiver. So yung TRF, which stands for super—ah, tuned radio receive—tuned radio frequency receiver yung TRF, and the superheterodyne receiver.
>
> Yung TRF natin, or tuned radio frequency receiver, is comprised of these stages. So we have the antenna...

---

### [79:48–80:33] Slide 35 — Tuned Radio Frequency Receiver (Block Diagram)

- **Exact Slide Text:**
  - Title: `TUNED RADIO FREQUENCY RECEIVER`
  - Block labels (left to right): `1ST RF AMPLIFIER` → `2ND RF AMPLIFIER` → `DETECTOR` → `AUDIO AMPLIFIER` → speaker symbol
  - Dashed ganged control line: `GANGED` (connecting `1ST RF AMPLIFIER`, `2ND RF AMPLIFIER`, and `DETECTOR`)
  - Bottom caption: `BLOCK DIAGRAM`
- **Visual / Layout Description:**
  - A receiving antenna symbol feeds into a blue block (`1ST RF AMPLIFIER`), followed by a green block (`2ND RF AMPLIFIER`), a purple block (`DETECTOR`), an orange block (`AUDIO AMPLIFIER`), and a speaker icon on the right. Dashed black lines drop from the first three blocks to a shared horizontal dashed line labeled `GANGED`.

![Slide 35: Tuned Radio Frequency Receiver Block Diagram](module-10-frames/ep_146_trf_block_diagram.jpg)

> **[80:00]**
> ...the RF amplifier. In this case, we have two cascaded amplifiers kaya meron siya diyang first RF amplifier, second RF amplifier. Of course, the purpose is to amplify the weak signal. Then followed by detector, audio amplifier, and then speaker. So, this is ganged together. So later on we will see what does this mean.

---

### [80:21–80:45] Slide 36 — Tuned Radio Frequency Receiver (Circuit Diagram)

- **Exact Slide Text:**
  - Title: `TUNED RADIO FREQUENCY RECEIVER`
  - Labels:
    - Top bracket over three amplifier triangles: `RF amplifiers`
    - Diode stage: `Detector`
    - Top bracket over two amplifier triangles: `Audio amplifiers`
    - Output: `Speaker`
    - Bottom left (dashed connections to variable capacitors): `Tuning capacitors mechanically ganged`
    - Bottom right (blue arrow pointing to dashed oval): `CASCADED TUNED CIRCUIT`
  - Bottom caption: `CIRCUIT DIAGRAM`
- **Visual / Layout Description:**
  - Detailed schematic starting with an antenna feeding a chain of three RF amplifier triangles, each coupled with a parallel LC tank circuit (variable capacitor + inductor to ground, color-coded blue, green, purple, blue—four LC tank stages total) enclosed in a blue dashed oval labeled `CASCADED TUNED CIRCUIT`. Dashed mechanical linkage lines connect all four variable capacitors (`Tuning capacitors mechanically ganged`). After the third RF amplifier, a diode (`Detector`) feeds a shunt resistor and shunt capacitor to ground (envelope detector), followed by two cascaded `Audio amplifiers` driving a `Speaker`.

![Slide 36: Tuned Radio Frequency Receiver Circuit Diagram](module-10-frames/ep_147_trf_circuit_diagram.jpg)

> **[80:33]**
> And for our tuned radio frequency receiver a while ago, so we have cascaded amplifiers, can also cascade the tuned circuit. So ito yung first tuned circuit, second tuned circuit, third tuned, fourth, and so on and so forth. So tuning capacitors mechanically ganged. So actually, I memorized the tuned radio frequency receiver as ARDAS. Wait lang ako dito ha.

---

### [81:05–83:34] Handwritten Receiver Mnemonics (`fm + rx.pdf` — ARDAS, ARMIDAS, ARMILDAS)

1. **Page 24 (`081:06`) — TRF Radio Receiver (`ARDAS`):**
   - Header: `Types of RRx`
   - `1) TRF RRx` (with `1` circled)
   - **Block diagram (left to right):** Antenna triangle labeled `A` → box `R` → box `D` → box `A` → speaker icon `S`.
   - **Legend on the right:**
     - `Antenna`
     - `R - RF Amp.`
     - `D - Detector`
     - `A - Audio Amp.`
     - `S = Speaker`

![Whiteboard notes in fm + rx.pdf: TRF Radio Receiver (ARDAS)](module-10-frames/ep_151_trf_ardas_notes.jpg)

2. **Page 25 (`081:54`) — Superheterodyne AM Radio Receiver (`ARMIDAS`):**
   - Header: `2) Superheterodyne RRx` (`2` circled, `heterodyne` double underlined)
   - Subheader: `AM RRx`
   - **Block diagram (left to right):** Antenna triangle `A` → `R` → `M` (with an upward arrow from a circled `X` labeled `LO` below it) → `I` → `D` → `A` → speaker `S`.
   - **Center label:** `LO = local oscillator`
   - **Legend on the right:**
     - `A = antenna`
     - `R = RF Amp.`
     - `M = mixer`
     - `I = IF Amp.`
     - `D = Detector`
     - `A = Audio Amp`
     - `S = Speaker`

![Whiteboard notes in fm + rx.pdf: Superheterodyne AM Receiver (ARMIDAS)](module-10-frames/ep_152_superhet_am_armidas_notes.jpg)

3. **Page 26 (`082:39`) — Superheterodyne FM Radio Receiver (`ARMILDAS`):**
   - Header: `Superhet. FM RRx`
   - **Block diagram (left to right):** Antenna triangle `A` → `R` → `M` (connected below to circled `LO`, both `M` and `LO` enclosed in a vertical oval loop) → `I` → `L` → `D` → `A` → speaker `S`.
   - **Center label:** `LO = local oscillator`
   - **Legend on the right:**
     - `A = antenna`
     - `R = RF Amp.`
     - `M = Mixer`
     - `I = IF Amp.`
     - `L = limiter`
     - `D = Detector`
     - `A = Audio Amp.`
     - `S = Speaker`

![Whiteboard notes in fm + rx.pdf: Superheterodyne FM Receiver (ARMILDAS)](module-10-frames/ep_153_superhet_fm_armildas_notes.jpg)

> **[81:05]**
> Ayan. Types of radio receiver, TRF, so ARDAS. 'Yan, para madali niyong matandaan. So A stands for antenna, R is the RF amplifier, D is for the detector, A is for the audio amplifier, and S is the speaker.
>
> **[81:28]**
> Tapos, superheterodyne receiver naman, I memorized this as ARMIDAS. Meron kasing artista noon, panahon ni Fernando Poe Jr., may si Armida Siguion-Reyna. So ito 'yun: Armida Siguion-Reyna, yes. Tapos Reyna, receiver. So ARMIDAS.
>
> **[81:54]**
> And for A, again stands for antenna, the R is for the RF amplifier, yung M, mixer. So 'pag mixer, may imi-mix ka, kaya may kasama si mixer. 'Yun, may local oscillator. And then followed by I, IF amplifier, D is detector, A is audio amplifier, and then S is speaker. So 'yan yung ating AM radio receiver, stands for ARMIDAS.
>
> **[82:35]**
> And for FM radio receiver, superheterodyne, since sabi natin yung FM meron siyang additional circuit, yung limiter, kaya ARMILDAS naman siya. Kanina ARMIDAS, sa FM ARMILDAS. A stands for antenna, R stands for RF amplifier, M mixer together with the local oscillator, so may vine pa dito... I intermediate frequency amplifier, L limiter, 'di ba? Limiter circuit sa FM. D detector, sometimes it is referred to as discriminator. A audio amplifier, and then S speaker. So 'yan po yung ating... anong tawag dito, radio receiver. Now let me go back to our powerpoint presentation.

---

### [83:34–84:12] Slides 37 & 38 — Advantages and Disadvantages of TRF (PowerPoint Slides)

- **Exact Slide Text (Slide 37, `082:45`):**
  - Title: `ADVANTAGES OF TRF`
  - Body:
    1. `Good Sensitivity`
    2. `Simple Circuitry`
- **Exact Slide Text (Slide 38, `083:03`):**
  - Title: `DISADVANTAGES OF TRF`
  - Body:
    1. `Poor Selectivity`
    2. `Instability`
    3. `Requires multi-stage tuning`
- **Visual / Layout Description:**
  - Slide 37 shows a satellite in orbit on the left and the two advantages on the right over the PUP 1904 seal watermark.
  - Slide 38 shows the three disadvantages on the left (separated by a thin horizontal line and curved divider) and an array of parabolic satellite dishes on the right over the PUP 1904 seal watermark.

> **[83:34]**
> So for our TRF, at the advantages ng TRF: ARDAS, so simple. Circuitry is simple. You just have the antenna, the RF amplifier, the detector, the audio amplifier, and the speaker, ARDAS. Good sensitivity. Kasi nga kahit weak signal kaya niya agad i-pick up. What are the disadvantages? Poor selectivity, instability, and requires multi-stage tuning.

---

### [84:12–89:02] Slide 39 & Worked Derivation (`fm + rx.pdf`) — TRF Bandwidth at Low and High Ends ($Q = 54$)

- **Exact Slide Text (Slide 39, `083:24`):**
  - Title: `EXAMPLE` (underlined in orange)
  - Body: `For an AM commercial broadcast band receiver of an input filter Q factor of 54. Determine the bandwidth at the low and high ends of the RF section.`
- **Teacher's Handwritten Notes in `fm + rx.pdf`:**
  1. **Page 27 (`083:48`) — Problem Setup:**
     - `Example:` (underlined)
     - `AM broadcast band` $\rightarrow$ circled `535` `kHz` $\rightarrow$ circled `1605` `kHz`
     - $Q = 54$
     - $BW = \text{low end}$, $\text{high end}$ (grouped with a brace to `RF` $\rightarrow$ `radio freq.` $\rightarrow$ $f_s$)

  ![Whiteboard notes in fm + rx.pdf: TRF AM broadcast band example setup (535 kHz to 1605 kHz, Q = 54)](module-10-frames/ep_159_trf_q54_example_setup.jpg)

  2. **Page 28 (`084:24`) — Low End vs. High End Bandwidth Calculation:**
     - **Left side (`@ low end`):**
       - Frequency axis from `535` (marked with an asterisk/star) to `540` (circled in red) and `545`, with tick marks continuing right. A double-headed arrow labeled `BW` spans from `535` to `545` centered at `540` (`535 kHz` written underneath).
       - Formula: $f_R = Q\, BW$ (with checkmarks above $f_R$ and $Q$, and `?` above $BW$).
       - $BW = \frac{f_R}{Q} = \frac{540\text{ kHz}}{54}$
       - Boxed: $\boxed{BW = 10\text{ kHz}}$
       - Middle note: $Q = ?$ (double underlined in purple).
     - **Right side (`@ high end`):**
       - Frequency axis labeled `1585`, `1590`, `1595`, `1600` (thick red center line, pointed to by a teal/blue arrow), `1605`, `1610`, `1615`. Red horizontal arrows span outward from `1600` to `1585` on the left and `1615` on the right (`15 kHz` on each side).
       - $BW = \frac{f_R}{Q} = \frac{1600\text{ kHz}}{54}$
       - $BW = 29.67\text{ kHz}$
       - Boxed: $\boxed{BW \cong 30\text{ kHz}}$

  ![Whiteboard derivation in fm + rx.pdf: TRF bandwidth at low end (10 kHz) and high end (approx 30 kHz) for Q = 54](module-10-frames/ep_163_trf_q54_low_high_end.jpg)

  3. **Page 29 (`086:48`) — Adjusting $Q$ to $160$ and Effect on Low End:**
     - Top: `adjust Q = 54 X` $\rightarrow$ `BW = 29.67 kHz` (crossed out with a large red `X`).
     - Left side (adjusting $Q$ for high end):
       - $f_R = Q\, BW$ (underlined)
       - $Q = \frac{f_R}{BW} = \frac{1600\text{ kHz}}{10\text{ kHz}}$
       - Boxed: $\boxed{Q = 160}$ (double underlined with red `//`).
     - Right side (`@ low end` with $Q = 160$):
       - $BW = \frac{f_R}{Q} = \frac{540\text{ kHz}}{160}$
       - Boxed: $\boxed{BW = 3.33\text{ kHz}}$ (arrow from $Q = 160$ pointing up-right toward this calculation).

  ![Whiteboard derivation in fm + rx.pdf: Adjusting Q = 160 for 10 kHz at high end shrinks low-end BW to 3.33 kHz](module-10-frames/ep_164_trf_q_adjust_160.jpg)

> **[84:12]**
> So para maintindihan natin 'tong mga disadvantages ni TRF, let's have an example. Paano natin mapapatunayan na poor yung selectivity niya, na unstable siya, tapos requires multi-stage tuning.
>
> For an AM commercial broadcast band receiver of an input filter Q factor of 54, so meron tayong Q factor na 54, sa AM commercial broadcast band. You are asked to determine the bandwidth at the low end and at the high ends of the RF section.
>
> **[84:53]**
> So punta ako ulit dito sa PDF. So meron tayong AM broadcast band. 'Di ba ang AM broadcast band natin operates from $535$ to $1605\text{ kHz}$. Tapos yung quality factor niya ay $54$, given dun sa statement of the problem. Pinapakuha sa atin yung bandwidth sa low end at saka sa high end ng RF section—ng radio frequency. So ito 'yun, bandwidth dito daw sa ibaba sa $535$, at saka yung bandwidth sa taas.
>
> **[85:32]**
> Sorry. Ayan, let me go. Ito. So we have to identify low end and high end. So paano? Low end muna tayo. We will start from the formula ng from $Q$-$BW$. Ngayon, ang pinapahanap sa atin ay bandwidth, eh ilipat natin 'tong $Q$ sa kabila. So $BW = \frac{f_r}{Q}$.
>
> Saan galing 'tong $540$? Siyempre 'di ba ang bandwidth natin sa AM... sa pag-etong... typically ginagamit sa Philippine setup yung $9\text{ kHz}$, sa international $10$, $10\text{ kHz}$. So kung $10\text{ kHz}$ yung bandwidth na standard, hatiin mo sa gitna, 'di $5\text{ kHz}$. $5\text{ kHz}$ sa lower side, $5\text{ kHz}$ sa upper side. Kaya kinuha ko yung $540$ kasi 'di ba magsisimula tayo sa $535$. $535$ ang starting point natin, so ang $+5$ eh, so that will be $540\text{ kHz}$. $540\text{ kHz}$, 'yun yung carrier natin, yung gitna, 'di ba? Tapos yung upper side niya $545$. Kaya ito ay $\frac{540\text{ kHz}}{54}$. $54$, 'yun yung $Q$. So with that, bandwidth is equal to $10\text{ kHz}$. So pasok, pasok siya sa standard, 'di ba, na $10\text{ kHz}$.
>
> **[86:57]**
> Ngayon punta tayo sa high end. Sa high end, 'di $1605$ yung dulo, 'di ba? Siyempre hindi ko pwedeng gamitin yung $1605$. 'Pag ginamit ko $1605$, pagpa-plus $5$ ako, 'di $1610$ na 'yun at saka $1600$. So lumagpas na ako sa operating frequency range ng AM broadcasting. So uurong ako ng $5$. So ang pipiliin ko $1600$. Kaya yung formula dito is $\frac{f_r}{Q} = \frac{1600\text{ kHz}}{54}$. And that will give us a bandwidth of $29.67\text{ kHz}$, approximately $30\text{ kHz}$. In short, $15$ sa upper side, $15$ sa lower side. So kung pinili ko kanina yung $1600$, magdadagdag ako ng $15$ sa taas: $1605$, $1610$, hanggang $1615$. Tapos ang kabilang side naman: $1595$, $1590$, $1585$. So 'yan yung bandwidth of operation niya, which is beyond the standard, kasi $30\text{ kHz}$ 'to eh, kapag ang quality factor na ginamit natin ay $54$. 'Di ba ang standard sa AM ay $10\text{ kHz}$ lang? Ito kinain niya na yung bandwidth ng adjacent, nung dito sa katabi niyang station at saka yung outside.
>
> **[88:19]**
> So anong gagawin natin? Eh 'di i-adjust natin 'tong quality factor. So paano? So adjust $Q$, $54$ 'yun yung binigay sa atin, so from $Q$-$BW$ ulit yung formula natin: $Q = \frac{f_r}{BW}$. Kasi yung $Q$ yung hinahanap natin. Yung $f_r$ siyempre $1600$ pa rin yung gagamitin natin. Yung bandwidth i-set natin sa $10$, kasi yung $10$ yung standard. So ang kailangan nating $Q$ ay $160$. So 'pag $160$ na yung ating quality factor, makukuha ko yung bandwidth sa upper, sa high end na $10\text{ kHz}$.
>
> Now, the problem will be at the low end. Eh $BW = \frac{f_r}{Q}$. $f_r$ natin $540$ pa rin, yung $Q$ nabago na, $160$, kasi yung $160$ ang gagamitin natin sa high end eh para makuha natin yung $10\text{ kHz}$ bandwidth. So kung $160$ 'yan, bandwidth natin $3.33$ na lang. So in short, sinaktan natin yung signal kasi ang kailangan $10\text{ kHz}$, tapos ang papadaanin lang natin ay $3.33$. So anong gagawin? Eh 'di a-adjust na naman natin ulit yung quality factor, balik tayo sa $54$. So in short, paulit-ulit, 'di ba? Kada palit mo ng resonant frequency, magche-change ka nang magche-change ng quality factor. So 'yun yung disadvantage na sinasabi dito.

---

### [88:03–89:22] Slide 38 (Revisited) & Slide 41 — Superheterodyne Receiver Introduction

- **Exact Slide Text (Slide 38, `088:03`):**
  - `DISADVANTAGES OF TRF`: 1. `Poor Selectivity`, 2. `Instability`, 3. `Requires multi-stage tuning`
- **Exact Slide Text (Slide 41, `088:36`):**
  - Title: `SUPERHETERODYNE RECEIVER` (underlined in orange)
  - Body:
    - `- Invented by Major Edward Armstrong that down converts the incoming RF signal to IF before the extraction of the information signal.` *(Note: Slide text prints "Major Edward Armstrong" in red; speaker says "Major Edwin Armstrong".)*
    - `- In radio using the principle, all signal frequencies are converted typically to a constant lower frequency before detection. This constant frequency is called the Intermediate Frequency, or IF` (`constant lower frequency`, `Intermediate Frequency`, `IF` highlighted in red)
- **Visual / Layout Description:**
  - Slide 41 places the two bullet points on the left and a satellite-in-orbit photo over Earth on the right (with PUP 1904 seal watermark).

> **[89:02]**
> Ayan. Poor selectivity, instability, and requires multi-stage tuning. So ang pinakita ko pa lang sa inyong illustration yung high end at saka low end. Dalawa yung quality factor natin: sa low end gamit tayo ng $54$, sa high end gamit tayo ng $160$. In short, kada palit natin ng resonant frequency or carrier frequency, compute ka nang compute ng quality factor para ma-comply natin yung bandwidth requirement ng international standard, which is $10\text{ kHz}$. So that's the disadvantage of TRF. Kaya po tayo nagkaroon ng tinatawag na superheterodyne receiver.
>
> **[89:22]**
> So superheterodyne receiver was invented by Major Edwin Armstrong, that down converts the incoming RF signal into IF. Kaya kanina 'di ba sabi ko ARMIDAS? Meron tayong RF amplifier, meron tayong IF amplifier. Tapos isa sa parameter ng radio receiver is yung bandwidth improvement. So from RF, radio frequency, to IF, intermediate frequency. So before the extraction of the information signal. So in short, ida-down convert lang natin yung frequency. Hindi pa natin i-e-extract yung information.
>
> And in radio receiver, using the principle, all signal frequencies are converted typically to a constant lower frequency before detection. That constant frequency is called the intermediate frequency or IF. So yung RF gagawin nating IF, intermediate frequency. So again, hindi pa tayo nag-e-extract ng information, dina-down convert lang natin.

---

### [89:39–89:59] Slide 42 — Superheterodyne Receiver Block Diagram

- **Exact Slide Text:**
  - Title: `SUPERHETERODYNE RECEIVER`
  - Bullet Points:
    - `Most popular type of radio receiver.`
    - `Use for AM, FM, & TV broadcasting, cellular and satellite systems, radars, GPS, etc.`
    - `Main Idea: Down convert the RF signal to some fixed lower intermediate frequency (IF), then amplify it and detect it.`
  - Source link at bottom: `Source : https://www.site.uottawa.ca/~sloyka/elg3175/Lec_9_ELG3175.pdf`
- **Block Diagram Description:**
  - Red sinusoidal arrow labeled `Incoming EM filed` [sic] points to the `Antenna` ($f_c$) → `RF amplifier` ($f_c$) → `Mixer` ← `Local oscillator` ($f_{LO}$, with a dashed double-headed mechanical/ganged tuning line linking the `Local oscillator` and `RF amplifier`).
  - Output of `Mixer` ($f_{IF}$) → `IF amplifier` ($f_{IF}$) → `Detector` → `Baseband output: voice, video, data`.
  - Feedback loop from `Detector` back to `IF amplifier` labeled `AGC / Automatic volume control`, and note below: `AFC may be used`.

![Slide 42: Superheterodyne Receiver Block Diagram with AGC and Local Oscillator](module-10-frames/ep_168_superhet_block_diagram.jpg)

> **[89:52]**
> So how? So superheterodyne receiver, most popular type of radio receiver for AM, FM, and TV broadcasting, cellular, and satellite system, radars, GPS. So the main idea is to down convert the RF signal to some fixed lower intermediate frequency or IF, then amplify it and detect it. So 'yan yung ating ARMIDAS, 'di ba? Antenna...

---

# Module 10 — Radio Receivers (Part 4: 90:00–119:59)

---

### [90:00 – 90:39] Superheterodyne Receiver Overview (Continuation)

> **[90:00]**
> ...na yung incoming signal mapipick-up ng antenna, tapos meron tayo ditong RF amplifier. Yung radio frequency kasi yung nareceive diba? So yun yung ia-amplify mo. Tapos dito nagmi-mix tayo together with the local oscillator. Yung frequency nitong galing sa RF, icombine dito sa local oscillator, isama sa mixer. Pag namix na sila together, magpoproduce daw yan ng IF, intermediate frequency. Constant yan, fixed yan. After nun, saka mo pa lang ipapasok sa IF amplifier, tapos hanggang marecover yung signal.

---

### [90:39 – 92:09] Slide: SUPERHETERODYNE AM RECEIVER (`ep_169`)

- **Exact Slide Text:**
  - Title: `SUPERHETERODYNE AM RECEIVER`
  - Block labels: `antenna`, `RF Amplifier`, `Mixer`, `IF Amplifier`, `Demodulator`, `Audio Amplifier`, `speaker`
  - Bottom labels: `Local Oscillator`, `ganged tuning`, $f_c + 455\text{ kHz}$
- **Annotations / Drawings:**
  - None (clean slide).
- **Diagram & Waveform Description:**
  - A color-coded block diagram showing the signal flow of a Superheterodyne AM Receiver from left to right:
    1. **antenna** (Y-shaped symbol) feeds into a light-blue triangle (**RF Amplifier**). Above the wire between RF Amplifier and Mixer is an amplitude-modulated (AM) high-frequency carrier waveform.
    2. **Mixer** (green square with an $\times$ inside) receives two inputs: the RF Amplifier output from the left, and the **Local Oscillator** (pink square with a crystal resonator symbol) from below. Feeding into the Local Oscillator from the right is a constant-amplitude unmodulated sine wave labeled $f_c + 455\text{ kHz}$. A dashed black line labeled `ganged tuning` connects the Local Oscillator's tuning control to the RF Amplifier.
    3. Above the wire between **Mixer** and **IF Amplifier** (purple triangle) is a down-converted AM waveform (same envelope shape, visibly lower/more spread-out carrier frequency, slightly larger amplitude).
    4. Above the wire between **IF Amplifier** and **Demodulator** (cyan square with a diode symbol) is an amplified AM IF waveform (larger vertical amplitude, same envelope and carrier spacing).
    5. Below the wire between **Demodulator** and **Audio Amplifier** (orange triangle) is the recovered low-frequency baseband modulating signal (single-line wavy curve, carrier removed).
    6. Below the wire between **Audio Amplifier** and **speaker** (yellow speaker icon with three sound-wave arcs) is an amplified version of the low-frequency audio waveform.

![Superheterodyne AM Receiver Block Diagram and Waveforms](module-10-frames/ep_169_start_090m39s.jpg)

> **[90:40]**
> So ito yung itsura nun. Superheterodyne AM receiver, so ARMIDAS tayo diba? Antenna, RF, mixer, IF, demodulator, audio, and speaker, so ARMIDAS. So pick up ni antenna, punta kay RF amplifier. Ito yung itsura ng AM, kasi AM signal pinag-uusapan natin. Pasok kay mixer, so nakita niyo dito yung itsura niya, amplified version pero magkamukha sila pero mas mukhang mababa yung frequency nito, mas spread out kumpara dito yung itsura. So ayun ang magiging output ni mixer. Minix natin yung carrier frequency na galing kay local oscillator. So ito si carrier plus $455$, minix daw dito sa pagpasok ni RF, lalabas ito itsura.
>
> Itong signal na 'to na AM pa rin na amplified version, nadown-convert lang yung frequency, pasok kay IF amplifier. So amplifier 'to, in short inamplify niya. Mas malaki yung amplitude nito pero parehas pa rin sila ng itsura, naretain niya. Then we have demodulator, since demodulator na 'to, tatanggalin natin yung carrier component. So dito, ang output niya makita niyo ito na, modulating signal. Tapos meron tayong audio amplifier papasok dito, so amplified version ito. Ayan, so sa audio amplifier, amplified version nitong signal na nademodulate natin, and then irereproduce ng speaker. So that's how it works.

---

### [92:09 – 92:30] Slide: ADVANTAGES OF SUPERHETERODYNE RECEIVER (`ep_170`)

- **Exact Slide Text:**
  - Title: `ADVANTAGES OF SUPERHETERODYNE RECEIVER`
  - List:
    1. `Good Selectivity`
    2. `Sufficient Image Frequency Rejection`
- **Annotations / Drawings:**
  - None (decorative orange horizontal rule under title; right-side background satellite image with Polytechnic University of the Philippines 1904 watermark).

> **[92:10]**
> Advantages of superheterodyne receiver: good selectivity and sufficient image frequency rejection ratio. So kung matatandaan niyo during the discussion natin ng noise, may binanggit ako sa inyo dun na image frequency. So ito na yun, ito na yung image frequency. So advantages niya, good selectivity and sufficient image frequency rejection ratio.

---

### [92:30 – 92:42] Slide: DISADVANTAGES OF SUPERHETERODYNE RECEIVER (`ep_171`)

- **Exact Slide Text:**
  - Title: `DISADVANTAGES OF SUPERHETERODYNE RECEIVER`
  - List:
    1. `Moderate Sensitivity`
    2. `Complex Circuitry`
- **Annotations / Drawings:**
  - None (decorative orange horizontal rule under title; right-side parabolic dish photo with PUP 1904 watermark).

> And disadvantages: moderate sensitivity and of course complex circuit, kasi mas madami tayong inadd diba? Unlike kanina ARDAS lang, ito may mixer ka na, tapos may limiter pa diba? Ayan.

---

### [92:42 – 93:18] Slide: HETERODYNE (`ep_172`)

- **Exact Slide Text:**
  - Title: `HETERODYNE`
  - Bullets:
    - `- to mix two frequencies together in a non-linear device to translate one frequency to another` (with `mix` and `to translate one frequency` highlighted in red)
    - `- the process of combining signals to produce a fixed frequency called IF.`
- **Annotations / Drawings:**
  - None (decorative orange horizontal rule under title; right-side satellite in orbit photo with PUP 1904 watermark).

> **[92:49]**
> So heterodyne, so ano ba ibig sabihin ng heterodyne? When you say heterodyne, it means to mix two frequencies together in a nonlinear device to translate one frequency to another. So frequency translation ang ginagawa ni heterodyne. The process of combining signals to produce fixed frequency, or intermediate frequency. So in short, pag sinabi mong heterodyning process, magda-down-convert tayo tapos magpoproduce siya ng constant na fixed or fixed frequency. Ang tawag sa fixed frequency na yun ay intermediate frequency or IF.

---

### [93:18 – 93:45] Slide: HETERODYNING PROCESS (`ep_173`)

- **Exact Slide Text:**
  - Title (bottom banner): `HETERODYNING PROCESS`
  - Diagram labels: `RF Amplifier`, `Mixer`, `IF Amplifier`, `Demodulator`, `Audio Amplifier`, `Local Oscillator`, `gang tuned`, $f_c + 455\text{ kHz}$
- **Annotations / Drawings:**
  - A blue dotted oval/circle highlights the **Mixer** block, with a blue dotted arrow pointing to it from the lower-right labeled `HETERODYNING` in bold blue text.
- **Diagram & Waveform Description:**
  - Same Superheterodyne AM Receiver block diagram and waveforms as `ep_169`, with the Mixer stage explicitly circled and labeled `HETERODYNING` to show where frequency translation/down-conversion occurs.

![Heterodyning Process Highlighted on Superheterodyne Block Diagram](module-10-frames/ep_173_start_093m18s.jpg)

> **[93:30]**
> So ito yung heterodyning process, saan nangyayari? So again yung ARMIDAS natin: antenna, RF, mixer, IF, demodulator, audio, and amplifier. So heterodyning process happens at the mixer. Kasi dito tayo magda-down-convert. Kasama si local oscillator kasi input ni mixer si local oscillator tsaka si RF. Paglabas ni mixer, IF na yun, constant na yung frequency.

---

### [93:45 – 93:57] Slide: ANTENNA (`ep_174`)

- **Exact Slide Text:**
  - Title: `ANTENNA`
  - Bullet:
    - `- picks up all radiated signals and fed them into the RF amplifier.` (with `picks up all radiated signals` highlighted in red)
- **Annotations / Drawings:**
  - None (decorative orange horizontal rule under title; right-side parabolic dish photo with PUP 1904 watermark).

> **[94:00]**
> So let's take a look at the details of the stages ng ating superheterodyne. So it starts with antenna that picks up all the radiated signal and fed them into the RF amplifier.

---

### [93:57 – 95:00] Slide: RF SECTION (`ep_175`)

- **Exact Slide Text:**
  - Title: `RF SECTION`
  - First bullet: `- Generally, consists of a pre-selector and an amplifier stage.` (with `pre-selector` in red)
  - Subheading: `PRE-SELECTOR`
  - Second bullet: `- provides enough initial band limiting to prevent a specific unwanted radio frequency (image frequency) from entering the receiver.` (with `initial band limiting` in bold)
- **Annotations / Drawings:**
  - None (right-side antenna mast photo with PUP 1904 watermark).

> So sa RF section, it generally consists of preselector and an amplifier stage diba? Meron kang first stage amplifier, second stage, etc. So itong RF, radio frequency, ibig sabihin ng preselector, yung selection process ang sabi natin, selectivity is the ability of the receiver to pick up the desired and reject the undesired. Ngayon, kapagka naglagay tayo ng cascaded tuned circuit, lumiliit yung bandwidth. Nagiging selective siya, kaya siya tinawag na preselector stage.
>
> **[94:57]**
> Okay, so preselector provides the initial band limiting to prevent specific unwanted frequency, the unwanted frequency is called the image frequency, from entering the receiver. So kung mare-recall niyo kanina, yung dinrawing ko, isang tuned circuit, dalawang tuned circuit, tatlong tuned circuit. So paliit ng paliit yung bandwidth of operation, kada nagka-cascade ng circuit.

---

### [95:00 – 95:33] Slide: RF AMPLIFIER (`ep_176`)

- **Exact Slide Text:**
  - Title: `RF AMPLIFIER`
  - Bullets:
    - `• Determines the sensitivity of the receiver.`
    - `• Amplifies the weak incoming RF signal coming out of the antenna.`
    - `• Rejects the image frequency.`
    - `• Bandwidth: much wider than the signal bandwidth.`
- **Annotations / Drawings:**
  - None (left-side satellite dish photo; PUP 1904 watermark).

> **[95:24]**
> Ito yung RF amplifier advantages pag naglagay tayo ng RF: determines the sensitivity of the receiver; it amplifies the weak incoming RF signal coming out of the antenna, so syempre kung may weak yung signal coming from the antenna, ia-amplify, lagay ka ng RF amplifier; and then nire-reject niya yung image frequency o yung frequency na nagpre-pretend na desired pero hindi siya. So kasi nag-cascade ka through the RF amplifier. And then bandwidth much wider than the signal bandwidth.

---

### [95:33 – 96:00] Slide: ADVANTAGES OF INCLUDING AN RF AMPLIFIER (`ep_177`)

- **Exact Slide Text:**
  - Title: `ADVANTAGES OF INCLUDING AN RF AMPLIFIER`
  - List:
    1. `Greater gain, thus better sensitivity`
    2. `Better signal-to-noise ratio`
    3. `Better selectivity`
    4. `Improved image-frequency rejection`
- **Annotations / Drawings:**
  - None (left-side circular mesh dish photo; PUP 1904 watermark).

> **[96:02]**
> So advantages of including an RF amplifier: greater gain because of cascading the amplifier; thus better sensitivity; and then better signal-to-noise ratio kasi nga inamplify mo yung signal so mas malakas siya kaysa sa noise, and since mas malakas siya kaysa sa noise, so ibig sabihin better signal-to-noise ratio; better selectivity kasi nga naglagay tayo ng tuned circuit, cascaded; and with that, improved image frequency rejection ratio. So ano yung ganged tuning?

---

### [96:00 – 96:57] Slide: GANGED TUNED (`ep_178` / `ep_181`)

- **Exact Slide Text:**
  - Title: `GANGED TUNED`
  - Text: `- is the process used to tune two or more circuits with a single control`
  - Diagram labels: `RF Amplifier`, `Mixer`, `IF Amplifier`, `Demodulator`, `Audio Amplifier`, `Local Oscillator`, `gang tuned`, $f_c + 455\text{ kHz}$
- **Annotations / Drawings:**
  - A large blue dashed oval encircles the front-end tuning section: Antenna, RF Amplifier, Mixer, and Local Oscillator (`gang tuned`).
  - A solid green arrow points diagonally from the demodulator output area down-left toward the `gang tuned` label/dashed control line.
- **Diagram & Waveform Description:**
  - Same Superheterodyne AM Receiver block diagram as `ep_169`, with the blue dashed oval emphasizing that the RF Amplifier and Local Oscillator are tuned together via a single mechanical/electrical control (`gang tuned`). *(Note: at 96:45–96:51, `ep_179` and `ep_180` briefly flashed forward to the next two slides before returning to `ep_181` GANGED TUNED at 96:54.)*

![Ganged Tuned Highlighted on Superheterodyne Block Diagram](module-10-frames/ep_178_start_096m00s.jpg)

> **[96:36]**
> So when we say gang-tuned, it's the process used to tune two or more circuits with a single control. So nangyayari yung ganged tune dito sa section na 'to. Ito, ito, ayan, diyan. So sa RF papasok yung radio frequency dito sa mixer, tapos yung local oscillator magpapasok diyan. Ngayon ina-adjust 'tong local oscillator frequency, ito kasi diba? Necessary frequency nag-iiba-iba yan depende sa ipi-pick up ni antenna. So pag-pick up niya diyan, ia-adjust nito yung ipi-feed niya para paglabas dito laging constant. Kahit anong ifeed ni RF kay mixer, laging constant yung lalabas dito, kasi ang mag-aadjust si local oscillator. So that's the ganged tune.

---

### [96:57 – 97:18] Slide: MIXER/CONVERTER SECTION (`ep_182`)

- **Exact Slide Text:**
  - Title: `MIXER/CONVERTER SECTION`
  - Bullets:
    - `▪ Includes a local oscillator and a radio-frequency oscillator stage.` (with `local oscillator` in bold and `radio-frequency` in red)
    - `▪ Heterodyne takes place in the mixer stage and radio frequencies are down-converted to intermediate frequencies.` (with `down-converted to intermediate frequencies.` in red)
    - `▪ Often referred to as 1st detector.` (with `1st detector.` in red)
- **Annotations / Drawings:**
  - None (right-side dish photo with city lights and PUP 1904 watermark).

> **[97:27]**
> Next stage is the mixer, ito yung mixer. So mixer includes local oscillator and a radio frequency input signal, so yun nga. Ito yung may local oscillator tayo papasok dun sa mixer. And then heterodyne takes place in the mixer stage when radio frequencies are down-converted to intermediate frequencies. Yung mixer, nirerefer din siya sa first detector. Okay, so yun first detector. Actually hindi pa naman talaga siya nag-e-extract yung original pero it's referred to as the first detector, mixer.

---

### [97:18 – 97:39] Slide: FREQUENCY CONVERSION (`ep_183`)

- **Exact Slide Text:**
  - Title: `FREQUENCY CONVERSION`
  - Text: `- is the process of translating a modulated signal to a higher or lower frequency while still retaining all originally transmitted information.` (with `translating a modulated signal to a higher or lower frequency` in red)
- **Annotations / Drawings:**
  - None (decorative orange rule under title; right-side blue waveform graphic with PUP 1904 watermark).

> **[98:06]**
> Frequency conversion, it's the process of translating a modulated signal to a higher or lower frequency. So in short, pwedeng magproduce ng sum at saka ng difference, kasi higher or lower eh diba, while still remaining all the originally transmitted information. So wala kang babaguhin sa characteristic nung information.

---

### [97:39 – 98:12] Slide: LOCAL OSCILLATOR (`ep_184`)

- **Exact Slide Text:**
  - Title: `LOCAL OSCILLATOR`
  - Text: `Allows tuning the receiver to a desired channel (frequency).`
- **Annotations / Drawings:**
  - None (blue keypad/navigation icon on the left; PUP 1904 watermark in the center).

> **[98:29]**
> So local oscillator allows tuning the receiver to a desired channel or frequency. Diba yung dati kasi pag naglilipat ka ng ano, ng manual, diba potentiometer yung ginagamit natin pag naglilipat tayo ng tuner? Yung mga parents niyo siguro, ganun. Naglilipat din ng tuner, wala pang ganung control nun, so hawakan lang nila yung potentiometer, tapos malilipat na yung, ah tawag dito, yung station sa AM or FM. So local oscillator yung nagche-change internally ng frequency.

---

### [98:12 – 98:39] Slide: MIXER (`ep_185`)

- **Exact Slide Text:**
  - Title: `MIXER`
  - Diagram labels: $f_s$, $f_0$, $\text{GANGED TUNING}$, $f_0 + f_s$, $f_0 - f_s$
- **Annotations / Drawings:**
  - None (decorative orange rule under title; PUP 1904 watermark behind diagram).
- **Diagram Description:**
  - A circular mixer symbol containing a large $\times$:
    - Horizontal input arrow from the left labeled $f_s$ (desired signal frequency).
    - Vertical input arrow from below labeled $f_0$ (local oscillator frequency).
    - Dashed triangular/cornered line connecting the $f_s$ path and $f_0$ path, labeled `GANGED TUNING`.
    - Horizontal output arrow to the right labeled with the sum and difference frequencies:
      $$f_0 + f_s$$
      $$f_0 - f_s$$

![Mixer Block Diagram Showing Ganged Tuning and Sum/Difference Outputs](module-10-frames/ep_185_start_098m12s.jpg)

> **[99:06]**
> So mixer, so from the word mixer, magmi-mix nga siya ng two frequencies: yung signal, ito $f_s$, desired signal, and $f_o$, local oscillator. Sabi natin kanina down and up convert diba? So kapag up convert, kunin natin yung sum, dalawa, tapos yung difference. So ganged tune, sabay yan, pag inadjust mo 'to, automatic diba sabay silang nache-change para maproduce yung desired.

---

### [98:39 – 100:12] Slide: Superheterodyne Receiver Tuning Process Example (`ep_186`)

- **Exact Slide Text:**
  - Header: `The following example shows the Super heterodyne Receiver tuning process:`
  - Numbered steps:
    1. `Select an AM station, i.e., 640 kHz.`
    2. `Tune the RF amplifier to the lower end of the AM band.`
    3. `Tune the RF amplifier. This also tunes the local oscillator to a predetermined frequency of 1095 kHz.`
    4. `Mix the 1095 kHz and 640 kHz. This produces the following signals at the output of the mixer circuit; these signals are then fed to the IF amplifier:`
       - `▪ 1.095-MHz local oscillator frequency`
       - `▪ 640-kHz AM station carrier frequency`
       - `▪ 445-kHz difference frequency` *(note: slide typo says `445-kHz`; $1095 - 640 = 455\text{ kHz}$)*
       - `▪ 1.735-MHz sum frequency`
- **Annotations / Drawings:**
  - None (right-side close-up photo of an analog tuning dial/knob with PUP 1904 watermark).

> Now, the following example shows the superheterodyne receiver tuning process. So select an AM station, let's say daw $640\text{ kHz}$. Then tune the RF amplifier to the lower end of the AM band. Then tune the RF amplifier, this also tunes the local oscillator to the predetermined frequency of $1095\text{ kHz}$. And then mix the $1095$ and $640\text{ kHz}$, this produces the following signals at the output of the mixer circuit. These signals are then fed to the IF amplifier.
>
> **[99:55]**
> Ngayon kapag AM ang pinag-uusapan natin, ang intermediate frequency, or IF, intermediate frequency value sa AM is $455\text{ kHz}$. In short, ito yung desired natin, local oscillator, ito yung $f_s$, signal frequency, ito yung local oscillator, ito yung $f_{IF}$. So si $f_{IF}$ diba sabi kanina is local oscillator minus desired or local oscillator plus the desired signal. Ang ginagamit natin sa radio receiver, yung local, yung down-convert, ay ito yung ginagamit. Ito iba yung application, so dito lang tayo magfofocus. Ayan, sa minus.
>
> **[100:00]**
> So paano nakuha yung mga yan? Next.
>
> **[100:09]**
> Sige na.

---

### [100:12 – 100:33] Screen Transitions to Whiteboard PDF (`ep_187` – `ep_192`)

- **Screen Activity:**
  - `ep_187` (100:12): Briefly displays Slide 58 (`EXAMPLE`: *"FM signal at 107.1 MHz is translated by an FM radio receiver to an IF of 10.7 MHz for amplification and detection. Determine the output of the local oscillator."*).
  - `ep_188`–`ep_189` (100:15–100:18): Exits slideshow to PowerPoint Slide Sorter view (`Module 10 - Radio Receiver...`, slides 52–60) and switches windows via taskbar preview between `fm + rx.pdf` and `rx part 2 lec.pdf`.
  - `ep_190` (100:21): Briefly shows `fm + rx.pdf` (previous $Q$ and $BW$ notes: $f_r = Q\cdot BW$, $Q = \frac{1600\text{ kHz}}{10\text{ kHz}} = 160$, `@ low end`: $BW = \frac{540\text{ kHz}}{160} = 3.33\text{ kHz}$).
  - `ep_191`–`ep_192` (100:27–100:30): Briefly shows `rx part 2 lec.pdf` Page 9 (image frequency & IFRR example: $Q=100$, $f_{IF}=455\text{ kHz}$, $f_s=1000\text{ kHz}$, $f_i = 1910,\; 90\text{ kHz}$, $\rho = 1.39$, $\text{IFRR} = 42.86\text{ dB}$) before scrolling to Page 1 of 10.

---

### [100:33 – 102:27 / 102:13 – 104:32] Whiteboard (`rx part 2 lec.pdf`, Page 1 of 10): Radio Rx & Radio Rx Parameters (`ep_193`)

- **Handwritten Whiteboard Transcription & Spatial Layout:**
  - **Left Column — `Radio Rx`** (underlined):
    - `1) Selection`
    - `2) Reception`
    - `3) Detection`
    - `4) Reproduction`
    - To the right of `Reception` / `Detection` is a small vertical bandpass filter sketch (two vertical lines with a flat top and curved skirts) next to a small circle `o`.
  - **Right Column — `Radio Rx Parameters`** (separated by a vertical divider line):
    - `1) Selectivity -> Q = X_L / R ; f_r = Q BW` with upward/downward arrows: `↑Q | ↓ = f_r / ↓BW ↑`
      $$Q = \frac{X_L}{R}, \qquad f_r = Q \cdot BW, \qquad Q = \frac{f_r}{BW}$$
    - `2) Sensitivity -> Gain ;`
    - `3) Shape Factor -> BW_{60dB} / BW_{6dB} = ↓SF -> 1 (unity)`
      $$\text{Shape Factor} = \frac{BW_{60\text{ dB}}}{BW_{6\text{ dB}}} \quad (\downarrow SF \to 1 \text{ unity})$$
    - `4) BI = BW_{RF} / BW_{IF} ↑`
      $$BI = \frac{BW_{RF}}{BW_{IF}}$$
    - `5) NF = 10 log BI ↑` (bracketed with item 4 and labeled `} better`)
      $$NF_{\text{imp}} = 10 \log(BI)$$
    - `6) DR = 10 log (P_max / P_sen) ; 20 log (V_max / V_sen)`
      $$DR = 10 \log\left(\frac{P_{\max}}{P_{\text{sen}}}\right) = 20 \log\left(\frac{V_{\max}}{V_{\text{sen}}}\right)$$
    - `7) Fidelity ; Amp, Freq, Phase.`
    - `8) Insertion Loss = 10 log (P_load / P_source)` (with `P_load` circled)
      $$\text{Insertion Loss} = 10 \log\left(\frac{P_{\text{load}}}{P_{\text{source}}}\right)$$
    - `9) Noise temp Eq =`

![Whiteboard Review of Radio Receiver Functions and Parameters](module-10-frames/ep_193_start_100m33s.jpg)

> **[102:13]**
> Ayan, sige, irereviewhin lang muna natin 'tong 70. Yung nadiscuss natin. So for the radio receiver function, we have selection, reception, detection, and reproduction. And the radio receiver parameters include selectivity which is a function of $Q$, and $Q$ is the ratio of $X_L$ over $R$, and we have the formula of from Kubaw. And the quality factor will determine the bandwidth. So kapag ang bandwidth natin mataas, quality factor mababa. Pag mababa yung bandwidth natin, quality factor is high or select. Sensitivity is a factor of gain, and shape factor is the ratio of the $60\text{ dB}$ bandwidth to $6\text{ dB}$ bandwidth. And of course, the lower the shape factor the better, as it is approaching $1$ or unity. Kasi ibig sabihin itong $60\text{ dB}$ bandwidth mo lumalapit dito sa desired.
>
> **[103:15]**
> Then we have the bandwidth improvement, which is the ratio of bandwidth RF over bandwidth IF, and the higher the value the better kasi nga improvement yung pinag-uusapan. For the noise figure improvement, that is $10\log$ of bandwidth improvement. Since improvement ito, again, the higher the value is the better. We have the dynamic range, which is the ratio of $10\log(P_{\max}/P_{\min})$. $P_{\min}$ is the same as $P_{\text{sensitivity}}$, kasi sensitivity is the weakest signal. And in terms of voltage, you have $20\log(V_{\max}/V_{\text{sensitivity}})$ or $V_{\min}$.
>
> **[104:01]**
> Fidelity, so amplitude, frequency, and phase of the signal transmitted should be as much as possible the same. Of course, we cannot identify yung change in phase kasi delay lang naman yun, but then ma-identify natin sa amplitude and frequencies. Insertion loss, it's the ratio of $10\log$ of $P$ at the load over $P$ at the source. The noise temperature equivalent, of course we discussed that already.

---

### [102:27 – 103:21 / 104:33 – 105:30] Whiteboard (`rx part 2 lec.pdf`, Page 2 of 10): 2 Types of Radio Rx (`ep_194`)

- **Handwritten Whiteboard Transcription & Spatial Layout:**
  - Title (top left): `2 Types of Radio Rx.`
  - Item 1 (left): `1) TRF -> ARDAS`
    - Diagonal line from `ARDAS` up-right to a list of disadvantages on the right side:
      - `Poor Selectivity`
      - `Instability`
      - `Requires Multi Stage tuning`
  - Item 2 (bottom left, underlined): `2) Superheterodyne Rx.`
    - `a) AM` `ARMIDAS` — downward arrow from `M` to circled `LO`
    - `b) FM` `ARMILDAS` — downward arrow from `M` to circled `LO`
    - A diagonal line connects `ARMIDAS` up-right toward the disadvantage/transition notes.

![Whiteboard Comparison of TRF (ARDAS) and Superheterodyne (ARMIDAS / ARMILDAS) Receivers](module-10-frames/ep_194_start_102m27s.jpg)

> **[104:33]**
> And the two types of receiver: we have the TRF, which is ARDAS, which stands for antenna, RF amplifier, detector, audio amplifier, and speaker. And the disadvantages includes poor selectivity, instability, it requires multi-stage tuning, that's why it leads to superheterodyne receiver which is of course developed by Edwin Armstrong. With the two types of radio receiver, we have the AM, which stands for ARMIDAS, the mixer together with the local oscillator, so antenna, RF amplifier, mixer, IF amplifier, detector, audio amplifier, and speaker. And then for the FM, we have ARMILDAS: antenna, RF amplifier, mixer together with the local oscillator, IF amplifier, limiter, detector or discriminator, audio amplifier, and speaker.

---

### [103:21 – 106:18 / 105:31 – 109:04] Whiteboard (`rx part 2 lec.pdf`, Page 3 of 10): FM Broadcasting Station Example (`ep_195` – `ep_197`)

- **Handwritten Whiteboard Transcription & Spatial Layout:**
  - **Header (top left, underlined):** `FM broadcasting stn:`
  - **Given & Unknown (left column):**
    - $f_s = 107.1\text{ MHz}$
    - $f_{IF} = \underline{\underline{10.7\text{ MHz}}}$
    - $f_{LO} = \text{?}$
  - **Mixer Diagram (top center-right):**
    - Circle with $\times$ inside.
    - Input from left: $f_s = 107.1\text{ MHz}$.
    - Input from bottom: $f_{LO}$ (`?`).
    - Output to right: $f_{IF}$ (`10.7 MHz`), with two candidate formulas written to the right: $f_{LO} - f_s$ (with a checkmark) and $f_{LO} + f_s$.
  - **Constants Reference (middle right):**
    - `10.7 MHz = FM_IF`
    - `455 kHz = AM_IF`
  - **Derivation (bottom left):**
    - Curved arrow showing transposition of $-f_s$ to the right-hand side:
      $$f_{LO} - f_s = 10.7\text{ MHz}$$
      $$f_{LO} = 10.7\text{ MHz} + 107.1\text{ MHz}$$
      $$\boxed{f_{LO} = 117.8\text{ MHz}}$$

![FM Broadcasting Station Local Oscillator Derivation](module-10-frames/ep_195_start_103m21s.jpg)

> **[105:31]**
> Then for this, so for example, gamitin ko na lang dito yung sa illustration na 'to is yung sa... dito sa FM. So sa FM, we have kung ang $f_s$ natin... ang $f_{IF}$ or intermediate frequency kapag AM, it's $455\text{ kHz}$, constant yan. Kapag ka FM, $10.7\text{ MHz}$. Ay, remember that.
>
> **[106:11]**
> So let's say yung FM broadcasting station natin naka-tune in siya sa $107.1\text{ MHz}$. In short, nakikinig ka sa istasyon na yan. So ito yung ating mixer. Mixer natin dalawa yung input: yung signal which is $107.1$, tapos yung local oscillator. Ano daw yung local oscillator dapat na value para maproduce si $10.7$, kasi FM broadcasting tayo? Again, constant 'to ha, magda-down-convert tayo. Ayan, $10.7\text{ MHz}$. Diba dalawa yung formula natin? Sabi ko pagka pinasok mo sa mixer yung dalawang signal na 'to, $f_L - f_s$ at saka $f_L + f_s$, but of course we are just after this portion. Okay? Kasi ito yung magpoproduce ng $10.7\text{ MHz}$ pag FM broadcasting.
>
> **[107:10]**
> So substitute natin. Ito yung $f_L - f_s$, kinopya ko lang, ayun. Tapos equal daw yun sa $10.7\text{ MHz}$, kasi constant 'to diba? Kasi nagda-down-convert tayo. Sabi nung process ng heterodyning, it will down-convert kahit anong pagsamahin ko, ito yung desired signal mo, tapos ito yung nag-aadjust para lumabas 'to. Okay? So ito yung formula natin, $f_L$ (local oscillator) minus desired equals $10.7$. And ito yung hinahanap natin, given 'to diba? Lipat mo sa kabilang side ng equation, so we have $10.7 + 107.1\text{ MHz}$. In short, ang kailangan nating local oscillator value ay $117.8\text{ MHz}$. So kung ito ay $117.8\text{ MHz}$, tapos minix mo yan kay $107.1$, lalabas dun yung $10.7\text{ MHz}$ na constant. Okay po? Nasundan po natin? Nasundan ba? So yun yung process ng heterodyning.

- **Live Annotations (`ep_196` at 106:12):**
  - While explaining AM vs. FM intermediate frequencies, the teacher marks up the slide in purple and blue ink:
    - Underlines `FM` in blue and writes `455 kHz` in blue over `10.7 MHz` to show how the problem would change for AM broadcasting.
    - Circles $f_s$, $f_{LO}$, $117.8\text{ MHz}$, $f_{LO} - f_s$, $10.7\text{ MHz}$, and the $\text{FM}_{IF}$ / $\text{AM}_{IF}$ table in purple.
    - Writes at the bottom right in purple: `AM` | `FM` with $f_{IF} = 455\text{ kHz}$ and circled `10.7 MHz`.

![Live Purple and Blue Annotations Comparing AM and FM IF Values](module-10-frames/ep_196_start_106m12s.jpg)

> **[108:30]**
> So ngayon kung ang gagamitin naman natin ay AM broadcasting, eh papalitan mo 'to. Kung AM broadcasting naman yan, so gagamit tayo, hindi na $10.7$, $455\text{ kHz}$. So dapat kabisado niyo rin yan kasi yan ay constant, hindi babanggitin sa board exam. Sasabihin lang niya yung application, so dapat alam mo. Po.

---

### [107:21 – 114:12 / 109:05 – 116:39] Whiteboard (`rx part 2 lec.pdf`, Page 4 of 10): Seatwork — Determine $f_s$ (`ep_198` – `ep_209`)

- **Handwritten Whiteboard Transcription & Spatial Layout:**
  - **Prompt (top):** `Det. the f_s (stations where you are tuned in):`
  - **Left Column (Problem List):**
    1. `1) f_LO = 1085 kHz`
    2. `2) f_LO = 1157 kHz -> ejanda`
    3. `3) f_LO = 1121 kHz -> legaspi`
    4. `4) f_LO = 101.4 MHz -> torres`
    5. `5) f_LO = 113.4 MHz -> commendador` (written as `commendalor` / `commendador`)
  - **Student Chat Popups Observed (`ep_198`–`ep_207`):**
    - `ep_200` (108:09): `2. 702kHz` (Baldovino, Jehoshaphat JP G.)
    - `ep_201` (108:27): `630 kHz` (Dumdum, Red Colby S.)
    - `ep_203` (109:00): `4. 90.7 MHz` (Kayla F. Saturnino)
    - `ep_207` (109:36): `5. 102700 kHz` (Boyonas, Abcedei Sean O.)
  - **Teacher's Live Color-Coded Solution Annotations (`ep_209`):**
    - **Top right (blue):** Mixer diagram with $f_s = \text{?}$ entering from the left, `1085` entering from below, `455` exiting to the right, and $f_{LO} - f_s = 455 \implies f_{LO} - 455 = 630\text{ kHz}$ (underlined in red).
    - **Item 2 (red):** `702 kHz` written next to `ejanda`.
    - **Item 3 (green):** `666 kHz` written next to `legaspi`.
    - **Item 4 (green):** `10.7 MHz` written above `101.4 MHz` (underlined in green), and `90.7 MHz` written next to `torres`.
    - **Item 5 (purple):** `102.7 MHz` written at the bottom right next to item 5.

![Seatwork Problems and Color-Coded Solutions for Station Frequencies](module-10-frames/ep_209_start_111m09s.jpg)

> **[109:05]**
> Let's say, okay, may binigay ako dito, this is an excitation. So for this particular, you are asked to determine the $f_s$ or stations where you are tuned in. So saan ka nakikinig? So ito yung local oscillator niya: $1085\text{ kHz}$. So pag kilohertz ang pinag-uusapan natin, ibig sabihin naka-tuned in ka sa AM station. So ang local oscillator mo naman ay $1157\text{ kHz}$, so saan ka nakikinig ulit na station? Give me the frequency station. Ito naman local oscillator mo ay $1121\text{ kHz}$, again saan kang station nakikinig? Local oscillator mo ay $101.4\text{ MHz}$ naman 'to, so in short nasa FM tayo, no? $f_{LO} = 113.4$. So fastest finger tayo, give me your answer.
>
> **[110:00]**
> Ah, station frequencies no ang ibibigay niyo sa akin. So babalikan natin mamaya 'tong ano... ito, yung sa dynamic range.
>
> **[112:35]**
> Okay, let's check. Let me see your work. $702\text{ kHz}$, $666\text{ kHz}$, number three $630\text{ kHz}$, $102.7$, okay let's check.
>
> **[113:02]**
> Ayan, nandito sa una. Sa local oscillator natin, ano? Ito yung $1085$. Ito yung hinahanap natin na ano... tapos dapat ang sagot natin $455\text{ kHz}$. Tapos ang formula is $L_O - f_s = 455$. Ito yung hinahanap, so lipat ko sa kabila, in short ia-add ko lang... ia-add ko yung $455$ at saka ito, no? So we have $455 + 1085$. Ay wait lang... teka lang, nagbu-buffer. Minus $455$, $630$. And... First is $630$. So dun siya naka-tuned in, no? Dun siya naka-tuned in.
>
> **[114:52]**
> So this is $f_{LO} - f_s$, tsaka $f_{LO} + f_s$, equals $455\text{ kHz}$. Ito yung hinahanap. Lipat siya dun, lipat dito, kaya we have $f_{LO} - 455$. Yan yung gagamitin nating formula. So for the second, we have $1157$ minus... so yung station is $702$. This is $702$, can be found... nasa strenta ($630$)... Sunod we have $1121 - 455$, so $666\text{ kHz}$ yung next station natin. And then dito naman, since ito ay megahertz, minus mo ng $10.7\text{ MHz}$. So we have $101.4 - 10.7$, $90.7$ ka nakikinig sa radyo. $113.4 - 10.7$, so $102.7\text{ MHz}$. Okay. I think tama naman yung mga sagot ano? $102.7$, $90.7$, $630$, $702$, tsaka si $666$, no? Okay. So let's continue. Here it is.

---

### [114:45 / 116:40] Whiteboard (`rx part 2 lec.pdf`, Page 5 of 10): Solution for Item #1 (`ep_210`)

- **Handwritten Whiteboard Transcription & Spatial Layout:**
  - **Top:** Circled `1)`, $f_s = \text{?}$, `AM` written above a mixer circle ($\times$).
  - **Mixer Diagram:** $f_s$ enters from the left, $f_{LO} = 1085\text{ k\underline{\underline{H}}z}$ enters from below, and $455\text{ kHz}$ exits to the right.
  - **Derivation (bottom):**
    $$f_{LO} - f_s = f_{IF}$$
    $$1085\text{ kHz} - f_s = 455\text{ kHz}$$
    $$\boxed{f_s = 630\text{ kHz}} \longrightarrow \underline{\underline{\text{DZMM}}}$$

![Whiteboard Solution for Item 1 (f_s = 630 kHz, DZMM)](module-10-frames/ep_210_start_114m45s.jpg)

> **[116:40]**
> Ito yan, so ito yung solution. We have $f_s$, $f_{LO}$: $1085$, $630$, DZMM, no?

---

### [114:48 – 117:57 / 116:45 – 119:04] Whiteboard (`rx part 2 lec.pdf`, Page 6 of 10): AM Mixer Sideband Down-Conversion Example (`ep_211` – `ep_213`)

- **Handwritten Whiteboard Transcription & Spatial Layout:**
  - **Top Left:** `AM` (double-underlined).
  - **Top Modulator Diagram:** Circle labeled `AM` with input $f_m = 1\text{ kHz}$ from the left and $f_c = 1000\text{ kHz}$ from below.
  - **Top Right Box (AM Output Components):**
    - `999 kHz` — $f_c - f_m$
    - `1000 kHz` — $f_c$
    - `1001 kHz` — $f_c + f_m$
  - **Bottom Left (Receiver Mixer Input):**
    - Stacked frequencies labeled $f_s$: `999`, `1000`, `1001` (underlined), feeding into a mixer circle ($\times$) with local oscillator input $f_{LO} = 1455$ (circled).
  - **Bottom Right (Mixer Output):**
    - Formulas above output: $\checkmark\; f_{LO} - f_s$ (overlined/separated from) $f_{LO} + f_s$.
    - Difference column (left of vertical bar, in $\text{kHz}$): `454`, `455` (boxed), `456`.
    - Sum column (right of vertical bar, in $\text{kHz}$): `2454`, `2455`, `2456`.
  - **Live Color Annotations (`ep_212_end`):**
    - Purple `Rx` written above the `999, 1000, 1001` inputs (circled in green/purple); purple `455` written above the mixer output arrow; purple checkmark above `454, 455, 456`.
    - Pink labels to the right of `454, 455, 456` / `2454, 2455, 2456`: `LSF` (for `454`), `f_c` (for `455`), and `USF` (for `456`).
    - Green X/cross drawn over the sum column (`2454, 2455, 2456`) to indicate they are rejected/not used in the receiver.

![AM Sideband Down-Conversion Example with Live Annotations](module-10-frames/ep_212_end_117m57s.jpg)

> Number six... So another example dito na pinakita ko, so using AM. So sa AM, let's say ang information daw natin ay $1\text{ kHz}$. Tapos yung carrier natin ay $1000\text{ kHz}$. So mapoproduce natin diba, $f_c$, $f_c - f_m$, $f_c + f_m$. So that will be $1000 - 1 = 999\text{ kHz}$; $1000$ carrier; $1000 + 1 = 1001\text{ kHz}$. So ito yung tatlong frequency component: $999$, $1000$, $1001$. Yan yung maglalakbay. So sa receiver side, ito yung receiver side natin, ito yung... tapos local oscillator. Diba laging sabi natin $455$ dito, na down-convert no? Ayan, so ang formula natin ito.
>
> **[117:52]**
> So we have $1455$ minus... ito yung pinakita ko dito yung minus at saka yung plus. Diba ang output ng mixer mo is yung minus at saka plus? So kapag minus, we have $1455 - 999 = 456$; $1455 - 1000 = 455$; $1455 - 1001 = 454$. So ito meron tayo dito: $454$, $455$, and $456$. Next, pag inadd naman natin using this formula, we have $1455 + 999$, that will be $2454$, ito yun. $1455 + 1000 = 2455$. $1455 + 1001$, that's $2456$. So again sabi natin hindi naman natin 'to gagamitin sa receiver, ito lang yung gagamitin natin. So mag-stay tayo dito sa $454$, $455$, and $456$. So from the original, let's say na high frequency na-down-convert natin dito sa $454$, $455$, tsaka $456$. So diba ang hinahanap natin si $455$, yung constant na diyan. And of course, when we get the difference of this, it will give us parang lumalabas ito yung ating $454$, yan yung ating lower side... yung lower sideband, diba? LSF. Ito yung carrier, tapos ito yung upper side frequency. Naretain niya, na-down-convert mo from this up to this, pero yung properties naretain kasi ang difference nito $1\text{ k}$, $1\text{ k}$. So yun yung ibig sabihin dun ng down-convert.

---

### [118:03 – 118:06] Whiteboard (`rx part 2 lec.pdf`, Page 7 of 10): Image Frequency Numerical Example (`ep_214`)

*(Briefly displayed during the transition from `rx part 2 lec.pdf` back to the PowerPoint slides.)*

- **Handwritten Whiteboard Transcription & Spatial Layout:**
  - **Left Side (Derivation):**
    $$f_s = 20\text{ MHz}$$
    $$f_{IF} = 500\text{ kHz} = 0.5\text{ MHz}$$
    $$f_i = f_s \pm 2 f_{IF} = 20\text{ MHz} \pm 2(0.5\text{ MHz})$$
    $$f_i = 20 \pm 1\text{ MHz}$$
    $$f_i = 19\text{ MHz} \text{ and } 21\text{ MHz}$$
  - **Right Side (Frequency Spectrum Diagram):**
    - Horizontal frequency axis pointing right, labeled `MHz`.
    - Solid vertical line at `20` labeled $f_s$ below the axis.
    - Two dashed vertical lines symmetrically placed at `19` and `21`, each labeled $f_i$ below the axis.

![Image Frequency Numerical Example and Frequency Spectrum Sketch](module-10-frames/ep_214_start_118m03s.jpg)

---

### [118:12 – 118:51 / 119:05 – 119:59] Slides: IMAGE FREQUENCY (`ep_215` – `ep_221`)

*(At 118:09–118:48, `ep_215`–`ep_220` switch back to PowerPoint Slide Sorter and cycle through Slide 60 `IMAGE FREQUENCY` text, Slides 58–59 `EXAMPLE`, and Slide 61 `IMAGE FREQUENCY` diagram.)*

- **Exact Slide Text (Slide 60 — `IMAGE FREQUENCY`, `ep_216` / `ep_220`):**
  - Title: `IMAGE FREQUENCY`
  - Bullets:
    - `▪ Local oscillator frequency will produce the same IF.` (with `same IF` in red)
    - `▪ The understand [undesired] signal that produces an IF output, this undesired signal has a frequency different from the desired frequency.`
- **Exact Slide Text & Equations (Slide 61 — `IMAGE FREQUENCY`, `ep_219` / `ep_221`):**
  - Title: `IMAGE FREQUENCY`
  - Formula (bottom left): $f_i = f_s \pm 2f_{IF}$
  - Legend (right):
    - `Where:`
    - $f_s$ `- Desired signal frequency`
    - $f_{IF}$ `- Intermediate frequency`
    - $f_i$ `- Image frequency`
    - $f_o$ `- Oscillator frequency`
- **Annotations / Drawings:**
  - None.
- **Diagram Description (`ep_221`):**
  - A circular mixer symbol ($\times$) with two frequencies entering from the left ($f_s$ above the arrow, $f_i$ below the arrow), the oscillator frequency $f_o$ entering from below, and $f_{IF}$ exiting to the right. Both $f_s$ and $f_i$, when mixed with $f_o$, produce the same $f_{IF}$.

![Image Frequency Mixer Diagram and Formula](module-10-frames/ep_221_start_118m51s.jpg)

> **[119:05]**
> Let's go to image frequency.
>
> **[119:10]**
> So image frequency... local oscillator frequency will produce the same IF. So in short, pretend na desired. Akala mo si $630$, akala mo si $702$, akala mo si $90.7$, pero hindi pala. Kasi pag minix mo daw siya sa local oscillator, ang lalabas $455\text{ kHz}$ o kaya $10.7\text{ MHz}$ (spoken as "kilohertz"). So nandito yung receiver, pinick up niya, pinapasok niya. So yun si image frequency. So nagpre-pretend siya na siya yung... ayan, siya yung desired signal. Kasi nga magpoproduce siya ng same IF. So let's take a look at this one. So image frequency, ito yung desired, ito yung image, tapos again si local oscillator, nandiyan si mixer. So dun sa nangyayari yun dito. So image frequency is calculated as $f_s + 2f_{IF}$. Diba yung intermediate frequency natin dalawa naman ang output nito: pag AM receiver $455$, pag FM receiver $10.7$. Ngayon, yun ay pag si $f_s$ minix mo kay local oscillator, lalabas $455$. Si $f_s$ minix mo kay local oscillator, lalabas $10.7\text{ MHz}$ for FM receiver. Now, pag yung image frequency daw minix mo kay local oscillator, sa radio receiver ng AM, lumabas $455$ din! Si image, minix mo kay local oscillator, paglabas dito $10.7\text{ MHz}$! Kaya siya pinapayagan pumasok sa circuit, itong image na 'to, kasi kinokopya niya, kinokopya niya yung si $f_s$. Nagpapanggap siya. So that's the...

---

# Module 10: Radio Receivers — Part 5 (120:00–151:04)

---

### [120:00] Slide 62: RELATIONSHIP OF THE SIGNAL AND IMAGE FREQUENCY (ep_222)

**Exact Slide Text & Equations:**
- Title: `RELATIONSHIP OF THE SIGNAL AND IMAGE FREQUENCY`
- Labels above vertical lines: `IMAGE`, `DESIRED SIGNAL`, `IMAGE`
- Labels on horizontal frequency axis:
  - Left dashed line: $f_i = f_s - 2 f_{\text{IF}}$
  - Center solid line: $f_s$
  - Right dashed line: $f_i = f_s + 2 f_{\text{IF}}$
- Distance arrows between $f_s$ and each image line: $2 f_{\text{IF}}$ (left), $2 f_{\text{IF}}$ (right)

**Diagram Description:**
A horizontal frequency-axis spectrum diagram with a solid vertical line at the center labeled **DESIRED SIGNAL** ($f_s$). Two dashed vertical lines sit symmetrically on either side: one to the left labeled **IMAGE** at $f_i = f_s - 2f_{\text{IF}}$, and one to the right labeled **IMAGE** at $f_i = f_s + 2f_{\text{IF}}$. Double-headed horizontal arrows span the distance from $f_s$ to each image frequency, each labeled $2f_{\text{IF}}$.

![Relationship of the signal and image frequency](module-10-frames/ep_222_signal_image_relationship.jpg)

> **[120:00]**
> ...concept of image frequency. So again, napakatandaan yung formula: $f_{\text{image}} = f_s \pm 2 f_{\text{IF}}$. So this is the desired signal $f_s$. Saan makikita si image frequency? Dito sa lower end, which is equal to $f_s - 2 f_{\text{IF}}$. Tapos sa upper side naman, $f_{\text{image}} = f_s + 2 f_{\text{IF}}$. So ang distance ng $f_s$ is twice $f_{\text{IF}}$, so doon nag-o-occur si image frequency.

---

### [120:42] Slide 63: EXAMPLE — $20\text{ MHz}$ Signal & $500\text{ kHz}$ IF (ep_223)

**Exact Slide Text:**
- Title: `EXAMPLE`
- Problem Statement:
  > The receiver is designed to pick up a signal at 20 MHz. The IF is 500 kHz, determine the image frequency.

> **[120:42]**
> So example: The receiver is designed to pick up a signal at $20\text{ MHz}$. So ito yung desired natin. The IF is $500\text{ kHz}$, ano daw yung image frequency? So lipat lang ako ulit.

---

### [121:05] Whiteboard (`rx part 2 lec.pdf`, p. 7): Image Frequency Example Solution (ep_225)

**Handwritten Annotations, Derivations & Spatial Layout:**
- **Left side (Given & Derivation):**
  - Top-left:
    $$f_s = 20\text{ MHz}$$
    $$f_{\text{IF}} = 500\text{ kHz} = 0.5\text{ MHz}$$
  - Middle-left:
    $$f_i = f_s \pm 2 f_{\text{IF}}$$
    $$= 20\text{ MHz} \pm 2(0.5\text{ MHz})$$
  - Bottom-left:
    $$f_i = 20 \pm 1\text{ MHz}$$
    $$f_i = 19\text{ MHz} \text{ ; } 21\text{ MHz}$$
- **Right side (Hand-drawn Spectrum Sketch):**
  - A horizontal frequency axis with a rightward arrow labeled `MHz`.
  - Three vertical markers along the axis:
    - Left dashed vertical line: labeled `19` above and $f_i$ below.
    - Center solid vertical line: labeled `20` above and $f_s$ below.
    - Right dashed vertical line: labeled `21` above and $f_i$ below.

![Whiteboard solution for 20 MHz image frequency example](module-10-frames/ep_225_image_freq_example_20mhz.jpg)

> **[121:05]**
> Desired frequency $20$, intermediate frequency $5\text{ kHz}$—$500\text{ kHz}$. $500\text{ kHz}$ is the same as $0.5\text{ MHz}$. $f_{\text{image}}$ is calculated as $f_s \pm 2 f_{\text{IF}}$. So $20 \pm 2$ ng intermediate, ito ay—I mean, yan ang intermediate natin, so which is $0.5\text{ MHz}$. Saan mag-o-occur ang ating image? $20 \pm 1$, so $19\text{ MHz}$ and $21$. So ito yung desired, nasa $20$ siya, yung image nasa $19$ at saka nasa $21$. So that's how we determine the image frequency.

---

### [121:51] Slide: DESIRED SIGNAL, LO SIGNAL AND IMAGE SIGNAL IN A SUPERHETERODYNE RECEIVER (ep_228–ep_230)

**Exact Slide Text & Equations:**
- Title: `DESIRED SIGNAL, LO SIGNAL AND IMAGE SIGNAL IN A SUPERHETERODYNE RECEIVER`
- Diagram Labels:
  - Left dashed line: `DESIRED SIGNAL`, $f_s$
  - Center solid line: `LOCAL OSCILLATOR`, $f_o$
  - Right dashed line: `IMAGE`, $f_i$
  - Distance arrows: $f_{\text{IF}}$ (between $f_s$ and $f_o$), $f_{\text{IF}}$ (between $f_o$ and $f_i$)

**Teacher's Handwritten Annotations (in purple ink, ep_228_end to ep_229_end):**
- Below $f_s$: wrote `20` (underlined).
- Below $f_o$: circled `f_o`, and below it wrote `20.5` (circled and underlined).
- Below $f_i$: circled `21` (with an underline).
- To the right of `21`: wrote `MHz`.
- Double-headed arrow drawn between `20` and `20.5` (with `0.5` circled above it), and a rightward arrow from `20.5` pointing to `21`.
- Above the left $f_{\text{IF}}$ arrow: wrote `0.5` (circled and double-underlined).
- Above the right $f_{\text{IF}}$ arrow: wrote `0.5` (circled and double-underlined).

**Diagram Description:**
A frequency-axis diagram showing `DESIRED SIGNAL` ($f_s$) on the left, `LOCAL OSCILLATOR` ($f_o$) in the middle, and `IMAGE` ($f_i$) on the right, each separated by $f_{\text{IF}}$. The teacher's purple annotations plug in the numbers from the previous example ($f_s = 20\text{ MHz}$, $f_o = 20.5\text{ MHz}$, $f_i = 21\text{ MHz}$, with $f_{\text{IF}} = 0.5\text{ MHz}$ on both sides) to illustrate how both $20\text{ MHz}$ and $21\text{ MHz}$ mix with $20.5\text{ MHz}$ to produce the same $0.5\text{ MHz}$ IF.

![Desired signal, LO signal, and image signal in a superheterodyne receiver with annotations](module-10-frames/ep_229_desired_lo_image_annotated.jpg)

> **[121:51]**
> Okay, lipat ako dito. So ayan yung ating desired, so ito yung $19$, di ba? Tapos yung $f_{\text{image}}$ natin dito $21$—ah ito yung $20$ pala, sorry, $20$, yan yung desired natin, tapos dito yung image natin na $21$, tapos yung local oscillator. So lagyan natin ng values. Ito yung $20\text{ MHz}$, ito yung $21$. Di ba ang ating $f_{\text{IF}}$ ay $0.5, 0.5$, all in $\text{MHz}$. In short, yung local oscillator, $20.5$. Kasi $20$, ito yung reference mo, $+ 0.5$, so $20.5$. Pag kinuha ko yung difference nito, $0.5$ yan, na local oscillator. Ito rin, pag kinuha ko yung difference nitong image at saka nitong $20.5$, $0.5$ pa rin. So in short, papapasukin niya 'to kasi parehas na magbibigay ng $0.5$. Kasi ang hinahanap ni receiver ay $0.5\text{ MHz}$ frequency for the intermediate. Kaya kumbaga naloko siya, di ba, ng image frequency na 'to kasi akala niya si $20$ yun, akala niya desired pa rin yun, pero the truth is image frequency siya. Kasi nga nung minix natin kay local oscillator, parehas sila ng sagot. Okay? So yun yung local—yun yung image frequency.

---

### [123:12] Slide: HIGH-SIDE INJECTION (ep_231)

**Exact Slide Text & Equations:**
- Title: `HIGH-SIDE INJECTION`
- Equations:
  $$\text{IM} = \text{LO} + \text{IF}$$
  $$\text{IM} = \text{RF} + 2\text{IF}$$
- Legend:
  - `Where:`
  - `IM - image frequency`
  - `LO - local oscillator frequency`
  - `IF - intermediate frequency`
  - `RF - radio frequency`

**Diagram Description:**
A horizontal frequency axis labeled `f` with three upward vertical arrows in order from left to right: `RF`, `LO`, and `IM`. The spacing between `RF` and `LO` is labeled `IF`, and the spacing between `LO` and `IM` is labeled `IF`.

![High-side injection frequency spectrum](module-10-frames/ep_231_high_side_injection.jpg)

---

### [123:27] Slide: LOW-SIDE INJECTION (ep_232)

**Exact Slide Text & Equations:**
- Title: `LOW-SIDE INJECTION`
- Equations:
  $$\text{IM} = \text{LO} - \text{IF}$$
  $$\text{IM} = \text{RF} - 2\text{IF}$$
- Legend:
  - `Where:`
  - `IM - image frequency`
  - `LO - local oscillator frequency`
  - `IF - intermediate frequency`
  - `RF - radio frequency`

**Diagram Description:**
A horizontal frequency axis labeled `f` with three upward vertical arrows in order from left to right: `IM`, `LO`, and `RF`. The spacing between `IM` and `LO` is labeled `IF`, and the spacing between `LO` and `RF` is labeled `IF`. (A thin red line is drawn under the orange title underline.)

![Low-side injection frequency spectrum](module-10-frames/ep_232_low_side_injection.jpg)

> **[123:39]**
> So high-side injection, again, this is our RF or yung desired, tapos ito si local oscillator, $f_{\text{IM}}$ image. Ito si $20$, ito si $20.5$, ito si $21$. So yung image high-side injection. And then sa low-side injection, so ito yung $20$, ito si $19$, ito si $19.5$. So again, difference nila $0.5, 0.5$. So low-side injection kasi sa low side siya naka-inject.

---

### [123:42] Slide: TUNED-CIRCUIT BANDWIDTH IS SUCH THAT IT ALLOWS THE IMAGE TO GET TO THE MIXER (ep_233)

**Exact Slide Text & Labels:**
- Title: `TUNED-CIRCUIT BANDWIDTH IS SUCH THAT IT ALLOWS THE IMAGE TO GET TO THE MIXER`
- Graph labels:
  - `-3 dB` (horizontal dashed line intersecting the selectivity curve at the two cutoff points)
  - `BW = 2 MHz` (between the two vertical dashed cutoff lines)
  - Left vertical dashed line: `19 MHz`
  - Center-left solid vertical line: `Signal`, $f_s = 20\text{ MHz}$
  - Center-right solid vertical line: $f_o = 20.5\text{ MHz}$
  - Right vertical dashed line: `Image`, $f_i = 21\text{ MHz}$

**Diagram Description:**
A bell-shaped frequency-response (selectivity) curve centered around $f_s = 20\text{ MHz}$. A horizontal dashed line marks the `-3 dB` half-power level, intersecting the curve at `19 MHz` on the left and $f_i = 21\text{ MHz}$ on the right, giving `BW = 2 MHz`. Because the passband is wide enough to include $21\text{ MHz}$ (and $19\text{ MHz}$), the image frequency passes through the tuned circuit into the mixer.

![Tuned-circuit bandwidth allowing the image frequency to reach the mixer](module-10-frames/ep_233_tuned_circuit_bandwidth.jpg)

> **[124:17]**
> So, for our tuned circuit bandwidth, it says that it allows the image to get to the mixer. Ito yung desired na $20$, tapos yung local oscillator natin $20.5$, yung image nasa $21$, another image nasa $19$. Eh pasok siya sa bandwidth of operation kasi di ba kunin natin yung lower cutoff at saka upper cutoff at $-3\text{ dB}$ or half-power point. $-3\text{ dB}$, $19$ yun. Dito sa kabilang side naman, $21$. So in short, papasok talaga siya. So anong gagawin? Mag-cascade ka. Di ba pag nag-cascade, di uurong 'to. Liliit yung ating tuned, yung curve, yung selectivity curve. So that's the solution. Kaya naglalagay tayo ng series of RF amplifiers. Kaya sabi natin kanina yung RF amplifier is also a pre-selector stage. Kasi doon nagkakaroon ng initial selection.

---

### [124:42] Slide: EXAMPLE — Superheterodyne Receiver with $455\text{ kHz}$ IF & $1570\text{ kHz}$ Image Interference (ep_234–ep_238)

**Exact Slide Text:**
- Title: `EXAMPLE`
- Problem Statement:
  > A super heterodyne receiver has an IF of 455 kHz and is experiencing image-channel interference on a frequency of 1570 kHz. The receiver is tuned to ____ .

*(Note: During the student response pause at 125:34–128:32, Zoom chat popups in ep_235 and ep_237 show students Baldovino, Jehoshaphat JP G. and Ruma, Jessamine Elara D. answering `660 kHz`.)*

**Teacher's Live Handwritten Annotations (in purple ink, ep_238_end):**
- **Top-left (above `EXAMPLE`):**
  - $f_i = \underline{\underline{f_s}} \pm 2 f_{\text{IF}}$
  - $f_i \mp 2 f_{\text{IF}} = f_s$
- **Bottom-left (below `EXAMPLE`):**
  - $1570 \mp 2(455)$
  - $f_s = 660 \text{ (circled)} / 2480 \text{ (circled)} \text{ kHz}$
- **Right side (over and below problem text):**
  - `AM` written in large letters above the problem text.
  - `455` circled; `1570 kHz` underlined.
  - Below the problem text, a frequency-band line is drawn from `535` to `1605 kHz`, with an arrow curving past `1605` to the right to show `2480` is outside the AM broadcast band.

![Live annotations on the AM superheterodyne image interference example slide](module-10-frames/ep_238_am_image_example_live_annotations.jpg)

> **[125:34]**
> Another example: A superheterodyne receiver has an IF of $455\text{ kHz}$ and is experiencing image frequency channel interference on a frequency of $1570$. The receiver is tuned to... Can you give me kung saan ka nakikinig na station? Okay, type nga po dito. Saan tayo nakikinig na station?

> **[128:32]**
> Saan nakikinig? Let me see your answer. $660\text{ kHz}$. So this is correct, $660\text{ kHz}$. So bakit? I-solve natin. $f_{\text{IF}} = 455$, and then experiencing image at $1570$. So yung formula natin di ba $f_{\text{image}} = f_s \pm 2 f_{\text{IF}}$. Ito yung hinahanap natin. So $f_{\text{image}} \mp 2 f_{\text{IF}}$ = the desired. So $f_{\text{image}}$ is $1570$, then minus plus... $f_s$. So $660\text{ kHz}$ at saka ilan yan? $455 \times 2 + 1570 = 2480$. So $2480\text{ kHz}$. So bakit ito yung tamang sagot? Syempre, nakikinig ka daw sa superheterodyne, $455$ eh AM yan. Di ba ano ba yung bandwidth ng AM—I mean yung operating broadcast band ng AM? From $535$ to $1605$ lang. So itong istasyon na 'to, $660$, pasok siya dito. Itong $2480$, outside na yan. So hindi mo na mapapakinggan yan kasi ang pwede ka lang mag-tune in hanggang $1605$.

---

### [129:15] Whiteboard (`rx part 2 lec.pdf`, p. 8): AM Station Example Solution (ep_241_end)

**Handwritten Annotations, Diagrams & Spatial Layout:**
- **Top-left:**
  - $f_{\text{IF}} = 455\text{ kHz}$
  - $f_i = 1570\text{ kHz}$
  - $f_s = ?$
- **Top-center:** `AM Station` (boxed in orange), with `535 - 1605 kHz` written in thick orange marker below it.
- **Bottom-left (Mixer Block Diagram):**
  - Circle with `X` inside (mixer).
  - Left inputs: arrow from $f_s = ?$, and $f_i = 1570\text{ kHz}$ (highlighted in orange).
  - Bottom input: upward arrow from $f_{\text{LO}} =$.
  - Right output: arrow to $f_{\text{IF}} = 455$.
- **Right side (Derivation & Final Answer):**
  - $f_i = f_s \pm 2 f_{\text{IF}}$ (with $f_s$ circled)
  - $f_s = f_i \mp 2(f_{\text{IF}})$
  - $= 1570 \mp 2(455\text{ kHz})$
  - Boxed at bottom-right:
    - $f_s = 660\text{ kHz}$ (highlighted in orange, with an orange checkmark ✓ to the right)
    - $f_s = 2480\text{ kHz}$ (with an orange `X` to the right)

![Whiteboard solution for AM station image-channel interference example](module-10-frames/ep_241_am_image_example_whiteboard.jpg)

---

### [130:00] Slide 69: SOME POPULAR IF (ep_242–ep_243)

**Exact Slide Text & Table:**
- Title: `SOME POPULAR IF`

| SYSTEM | IF |
| :--- | :--- |
| AM Broadcast | 455 kHz |
| AM Broadcast (automobiles) | 262.5 kHz |
| FM Broadcast | 10.7 MHz |
| FM two-way radios | 21.4 MHz |
| Picture IF | 41.25 MHz |
| Sound IF | 45.75 MHz |
| Radar Rx/Tx | 30 or 60 MHz |
| Satellite Rx | 70 MHz |

> **[130:00]**
> Okay? So let's continue. So these are some of the popular IF. So dapat again kabisado niyo lahat 'to. Sa AM broadcast, yung IF niya $455$. Sa AM broadcast automobiles, $262.5$. FM broadcast, $10.7$. FM two-way radios, $21.4$. Picture ng IF, $41.25$—sound IF, $45.75$. Radar, $30$ or $60\text{ MHz}$, and satellite radio receiver. So yan, hindi yan sinasabi sa board exam, sasabihin lang sa'yo yung application. So dapat kabisado niyo. So yung FCC rules nung frequency deviation maximum na sinabi ko last time dapat kabisado niyo. So another set of table that you need to memorize.

---

### [130:55] Slide 70: IMAGE FREQUENCY REJECTION RATIO (ep_244–ep_245)

**Exact Slide Text & Equations:**
- Title: `IMAGE FREQUENCY REJECTION RATIO`
- Bullet:
  - `- Ratio of the ` **`gain at the signal frequency`** ` to the ` **`gain at the image frequency`** `.` *(red bold text)*
- Equations:
  $$\text{IFRR} = \sqrt{1 + Q^2 \rho^2}$$
  $$\text{IFRR}_{dB} = 20 \log \text{IFRR}$$
  $$\rho = \frac{f_i}{f_s} - \frac{f_s}{f_i}$$
- Legend: `Where: Q - quality factor of the tuned circuit`

**Teacher's Handwritten Annotations (in purple ink, ep_245):**
- Circles $\rho$ on the right-hand equation, then traces down-and-across over $f_i / f_s$ and $f_s / f_i$ (circling $f_s$ and underlining $f_i$) to illustrate his "easy" ($i, s, s, i$) reading mnemonic.

![Image frequency rejection ratio slide with mnemonic annotations](module-10-frames/ep_245_ifrr_formula_annotated.jpg)

> **[130:55]**
> Okay, so next. So let's go to image frequency rejection ratio. So the ratio, it's the ratio of the gain at the signal frequency to the gain at the image frequency. Or it is computed as $\text{IFRR} = \sqrt{1 + Q^2 \rho^2}$. In dB, it is $20 \log(\text{IFRR})$. And of course $Q$ is the quality factor of the tuned circuit. $I$ is the image, $S$ is the signal. So ganun natin kino-compute yung $\rho$. So easy ano? So $I, S, S, I$. So ganun ko siya binabasa pababa. Easy. Basahin niyo siya ng paganito, easy. $I, S$, so yan yung $\rho$, yung formula.

> **[131:55]**
> Okay, so ratio of the gain—ratio of the gain at the signal frequency to the gain at the image. So signal frequency and image, yan ang pinag-uusapan.

---

### [132:08] Slide 71: EXAMPLE — IFRR Calculation at $1000\text{ kHz}$ and $25\text{ MHz}$ (ep_246)

**Exact Slide Text:**
- Title: `EXAMPLE`
- Problem Statement:
  > In a broadcast superheterodyne receiver having no RF amplifier, the loaded Q of the antenna coupling circuit (at the input to the mixer) is 100. If the intermediate frequency is 455 kHz, calculate:
  >
  > (a) the image frequency and its rejection ratio at 1000 kHz
  > (b) image frequency and its rejection ratio at 25 MHz

> **[132:08]**
> Let's continue. So example: In a broadcast superheterodyne receiver having no RF amplifier—so sinabi niya walang RF amplifier. So ngayon, walang RF amplifier, chances are papasok ang image kasi nga wala kang pre-selection stage. The loaded $Q$ of the antenna coupling circuit at the input to the mixer—so kita niyo sinabi niya dumiretso na agad sa mixer yung RF, kasi nga wala tayong RF amplifier, diretso na siya sa mixer—is $100$. So yun yung $Q$. If the intermediate frequency is $455$, calculate: letter A, image frequency and its rejection ratio at $1000\text{ kHz}$; image frequency and its rejection ratio at $25\text{ MHz}$.

---

### [133:01] Whiteboard (`rx part 2 lec.pdf`, p. 9): IFRR Example — Part (a) at $1000\text{ kHz}$ (ep_249)

**Handwritten Annotations & Derivations:**
- **Top row:** `a)` $Q = 100$, $f_{\text{IF}} = 455\text{ kHz}$, $f_s = 1000\text{ kHz}$ (boxed in red/blue with double red slash marks)
- **Second row (Image frequency):**
  $$f_i = f_s \pm 2 f_{\text{IF}}$$
  $$f_i = 1000\text{ kHz} \pm 2(455\text{ kHz})$$
  - Boxed result: $f_i = 1910, 90\text{ kHz}$
- **Third row (IFRR in dB):**
  $$\text{IFRR} = 20 \log \sqrt{1 + Q^2 \rho^2} = 20 \log \sqrt{1 + (100)^2 (1.39)^2}$$
- **Bottom row ($\rho$ and final IFRR):**
  $$\rho = \frac{f_i}{f_s} - \frac{f_s}{f_i} = \frac{1910}{1000} - \frac{1000}{1910}$$
  - Boxed at bottom-left: $\rho = 1.39$
  - Boxed and circled in red at bottom-right (double-underlined): $\therefore \text{IFRR} = 42.86\text{ dB}$

![Whiteboard solution for IFRR example part (a)](module-10-frames/ep_249_ifrr_example_part_a.jpg)

> **[133:01]**
> So punta tayo dito sa kabila. So ito yung given natin: quality factor is $1000$, tapos pinapa-compute sa atin yung image frequency, which is $f_s + 2 f_{\text{IF}}$. Kaya lang dalawa yung scenario natin, di ba? Yung $f_s$ nung isa ay $1000\text{ kHz}$ tapos yung isa ay, tawag dito, $25$. So dito muna tayo sa $1000\text{ kHz}$. So $f_{\text{image}}$, along this formula, $f_{\text{image}} = 1000 \pm 2(455)$. So dalawa yung makukuha nating value: $f_{\text{image}}$ na $1910$ at saka $90\text{ kHz}$. So we use the higher value. Okay? So kasi pag yung higher value ginamit mo, pasok na 'tong isa, yung $90\text{ kHz}$, technically.

> **[133:56]**
> So $\text{IFRR} = 20 \log\left(\sqrt{1 + Q^2 \rho^2}\right)$. Di pa natin alam yung $\rho^2$, solve muna natin. $\rho = \text{easy}$: image is $1910$, $f_s$ is $1000$—di ko na nilagay yung $\text{kHz}$, anyway magka-cancel lang—minus $f_s$, $1000$ over $1910$. So ang ating $\rho$ ay $1.39$. So we substitute here: $20 \log\left(\sqrt{1 + 1000^2 \times 1.39^2}\right)$. So the $\text{IFRR}$ is $42.86\text{ dB}$. In short, ito yung amount na magre-reject sa image frequency natin na $1910$. So ang laki, $42.86$.

---

### [134:54] Whiteboard (`rx part 2 lec.pdf`, p. 10): IFRR Example — Part (b) at $25\text{ MHz}$ (ep_252)

**Handwritten Annotations & Derivations:**
- **Top row:** `b)` $Q = 100$, $f_s = 25\text{ MHz}$ (boxed in orange with two red slash marks), $f_{\text{IF}} = 455\text{ kHz}$
- **Second row (Image frequency):**
  $$f_i = 25\text{ MHz} \pm 2(455\text{ kHz}) = 25.910\text{ MHz} \text{ / } 24.09\text{ MHz}$$
- **Third row (IFRR in dB):**
  $$\text{IFRR} = 20 \log \sqrt{1 + (100)^2 (0.07)^2} = 16.99\text{ dB}$$
  - `16.99 dB` is boxed in black and circled in red.
- **Bottom rows ($\rho$):**
  $$\rho = \frac{25.91}{25} - \frac{25}{25.91}$$
  - Boxed at bottom-left: $\rho = 0.07$

![Whiteboard solution for IFRR example part (b)](module-10-frames/ep_252_ifrr_example_part_b.jpg)

> **[134:54]**
> Now, punta tayo doon sa pangalawa. So $Q$ again is $100$ and $f_s$ is $25\text{ MHz}$, so ang laki naman ng signal frequency natin. And $f_{\text{IF}}$ niya $455$ pa rin. So again, let's compute for the image: $25 \pm 2(455\text{ kHz})$, and that will give us $25.91$ at saka $24.09\text{ MHz}$. Solving for $\rho$ muna, we have $25.91$—pipiliin ulit natin yung mataas, di ba, kasi ito pasok na 'to sa spec. So $25.91 / 25 - 25 / 25.91$. So the $\rho = 0.07$. Substituting the value: $20 \log\left(\sqrt{1 + 100^2 \times 0.07^2}\right)$, that is only $16.99\text{ dB}$. So ang laki nung ibinaba ng signal natin, di ba, nung amount na pang-reject nung image. So ang point dito is dapat hanapin mo yung, tawag dito, value ng intermediate frequency that will reject—so technically in this, it is too small to reject the frequency, image frequency dito, in comparison with this one. So $42$, di ba, ang laki nung amount na ibinaba ng ating image frequency rejection ratio.

---

### [136:33] Slide 72: SELECTION OF IF & Slide: REMEDY (ep_253–ep_254)

**Exact Slide Text (Slide 72 — `SELECTION OF IF`):**
- Title: `SELECTION OF IF`
- Bullets:
  - `"If low frequency, bad image rejection (simple circuit)."`
  - `"If high frequency, bad image rejection (complex circuit)."`

**Exact Slide Text (`REMEDY`):**
- Title: `REMEDY`
- Bullets:
  - `✓ Choose MEDIUM value of IF`
  - `✓ Improve the front-end SELECTIVITY of the receiver.`

> **[136:33]**
> And then next, so ito yung conclusion: So selection of IF. If low frequency, bad image rejection ratio, simple circuit lang. If high frequency naman, bad image rejection, eh complex yung circuit natin. So ang point is, the remedy is choose medium value of intermediate frequency and improve the front-end selectivity of the receiver. Kasi yung receiver natin kanina di ba wala siyang pre-selector stage or wala siyang RF. Kaya yun yung naging effect: papasok yung image. Kasi kung yung image frequency rejection ratio na hindi enough to reject the signal, the image frequency.

---

### [137:28] Slide: IF SECTION (ep_255)

**Exact Slide Text:**
- Title: `IF SECTION`
- Bullets:
  - `• Consists of a series of IF amplifiers and bandpass filters and is often called the ` **`IF strip`** `.` *(red bold)*
  - `• Most of the ` **`receiver gain`** ` is achieved in this section.` *(red bold)*
  - `• Amplifies the IF signal significantly (up to 10^6) and rejects adjacent channel signals and interference (frequency selectivity) . Its bandwidth is the same as the signal bandwidth.`

> **[137:28]**
> IF section: it consists of the series of IF amplifiers and bandpass filter and is called the IF strip. Most of the receiver gain is achieved in this section. So kung mare-recall niyo yung figure natin kanina, di ba, nung dumaan siya ng IF section or IF amplifier, nag-amplification nang mas malaki compared sa previous stages. IF section amplifies the IF signal significantly up to $10^6$ and rejects adjacent channel signals and interference. Its bandwidth is the same as the signal bandwidth.

---

### [138:10] Slide: DOUBLE SPOTTING (ep_256)

**Exact Slide Text:**
- Title: `DOUBLE SPOTTING`
- Bullet:
  - `- occurs when a receiver picks up the same station at two nearby points on the receiver dial caused by poor front-end selectivity or inadequate image-frequency rejection.`

> **[138:10]**
> So double spotting: so occurs when a receiver picks up the same station at nearby points on the receiver dial and caused by poor front-end selectivity or inadequate image frequency rejection ratio. So yun nga, yung dalawang pinick-up, yung desired signal at saka yung image frequency. So sabay niyang pinick-up dahil nga parehas sila ng local oscillator output. So ang tawag doon double spotting.

---

### [138:44] Slide: RECEIVER CONTROL CIRCUITS (ep_257)

**Exact Slide Text:**
- Title: `RECEIVER CONTROL CIRCUITS`
- List:
  1. `AUTOMATIC GAIN/VOLUME CONTROL`
     - `a. Reverse AGC`
     - `b. Forward AGC`
  2. `AUTOMATIC FREQUENCY CONTROL`
  3. `SQUELCH CIRCUIT`
  4. `BLANKING CIRCUIT`
  5. `S-METER`

> **[138:44]**
> Receiver radio control circuits: ito yung mga radio receiver control circuits. We have the automatic gain control and the volume control. Automatic gain control is also as the volume control. And then automatic frequency control, blanking circuit—squelch circuit, blanking circuit, and S-meter.

---

### [139:11] Slide: 1. AGC (ep_258)

**Exact Slide Text:**
- Title: `1. AGC`
- Bullets:
  - `▪ Also referred to as ` **`automatic volume control`** *(red bold)*
  - `▪ It is used ` **`to limit unwanted variations in the output of the receiver`** ` caused by variations in strength of the received signal input.` *(red bold)*
  - `▪ Adjust the IF amplifier gain according to the signal level (to keep the average signal amplitude almost constant).`

> **[139:11]**
> So automatic gain control, it's also referred as automatic volume control, and it is used to limit the unwanted variations in the output of the receiver, caused by variations in the strength of the signal received. Syempre di ba minsan malakas yung signal na mapi-pick up, minsan mahina. So si automatic gain control, siya na yung nagko-control kung ano yung gain na ibibigay niya base sa strength ng input signal. So in short, it adjusts the IF amplifier gain according to the signal level to keep the average signal amplitude almost constant.

---

### [140:00] Slide: 2. AFC (ep_259)

**Exact Slide Text:**
- Title: `2. AFC`
- Body Text:
  > A type of circuit that sense the **difference between the actual oscillator frequency and the frequency that is desired** *(red bold)* and produces a control voltage proportional to the difference.

> **[140:00]**
> AFC, or automatic frequency control, is a type of circuit that senses the differences—difference between the actual oscillator, yung local oscillator natin, and the desired. So naka-assign doon si AFC, di ba kanina automatic magche-change si local oscillator depende doon sa desired signal, saan ka magtu-tune in. So ang responsible doon is yung AFC.

---

### [140:28] Slide: 3. SQUELCH CIRCUIT (ep_260)

**Exact Slide Text:**
- Title: `3. SQUELCH CIRCUIT`
- Body Text:
  > The sensitivity of a receiver is maximum, when no signal is being received. This condition occurs, for example, when a receiver is being tuned between stations. The purpose of a squelch circuit is **to quiet a receiver in the absence of a received signal**. *(red bold)*

**Teacher's Handwritten Annotations (in purple ink, ep_260_end):**
- Underlined `SQUELCH CIRCUIT` in the title and underlined lines across the body paragraph.
- Below the text, drew a horizontal line between two station dots labeled `90.7` (left) and `91.5` (right), with a scribbled noise hump/vertical ticks in the gap between them representing static/noise when tuning between stations.

![Squelch circuit slide with teacher's tuning-between-stations sketch](module-10-frames/ep_260_squelch_circuit_annotated.jpg)

> **[140:28]**
> Squelch circuit: the sensitivity of a receiver is maximum when no signal is being received. So this condition occurs, for example, when the receiver is being tuned between stations. The purpose of a squelch circuit is to quiet a receiver in the absence of a received signal. So before kasi, di ba, ang ginagamit namin pag nagta-transfer kami from one station to another, potentiometer. So dadaanan niya lahat yung ano, yung tawag dito, frequency. So for example, magtu-tune in ako kay $90.7$, lilipat ako kay $91.8$—$0.5$ di ba? $0.5$. So kung remote control, i-input mo lang yan eh, or up-down. Ngayon kapag potentiometer, dadaan ka sa $90.8, 90.9$ and so on and so forth, lahat ng frequency na madadaanan mo. So in short, wala namang station na nagbo-broadcast dito sa in-between of these two stations. So may maririnig ka diyan na frequency, maingay. So ang ginagawa ni squelch circuit, miniminimize niya yan, sabi diyan di ba: the sensitivity of the receiver is maximum when no signal is being received—so wala namang signal dito eh. This condition occurs, for example, when a receiver is being tuned between stations, ito yun. The purpose of a squelch is to quiet the receiver in the absence of a signal. Yun ang ginagawa ni squelch. Pagka digital naman, hindi naman masyadong ma-observe. Pero kapag manually mong nililipat, di ba ina-up and down—parang pag sa TV, yung manual na TV na ni-re-remote control, di ba lilipat mo sa channel 2, channel 3. Pero pwede mo ring i-type yung $02$, kaya channel 7, $07$, o kaya anumang channel ka lilipat, lipat-lipat ng station. Pero kung ginamit mo yung arrow up, arrow down, di ba may makikita ka sa TV na, tawag dito, basta may nakikita ka sa TV. So yun yung tinatawag na wala naman talagang tina-transmit pero may mare-receive pa rin. So ang nagpapa-minimize ng noise is squelch circuit sa radio receiver.

---

### [143:20] Slide: 4. BLANKING CIRCUIT (ep_262)

**Exact Slide Text:**
- Title: `4. BLANKING CIRCUIT`
- Body Text:
  > In essence, a blanking circuit detects the occurrence of a high-amplitude, short duration noise spike, then **mutes the receiver by shutting off a portion of the receiver** *(red bold)* for the duration of the pulse.

> **[143:20]**
> Okay, that's this one is the blanking circuit. So in essence, a blanking circuit detects the occurrence of a high-amplitude, short-duration noise spike, then mutes the receiver by shutting off a portion of the receiver for the duration of the pulse. So si blanking circuit naman, kapag may nade-detect siyang noise.

---

### [143:48] Slide: 5. S-METER (ep_263)

**Exact Slide Text:**
- Title: `5. S-METER`
- Body Text:
  > Is designed to indicate **signal strength for comparison and to aid in tuning the receiver** *(red bold)* and sometimes in adjusting the antenna.

> **[143:48]**
> Then S-meter is designed to indicate the signal strength for comparison and to aid in tuning the receiver, and sometimes in adjusting. So ginagamit naman 'to sa pagme-measure ng signal strength.

---

### [144:05] Slide: DETECTOR, Slide: AUDIO SECTION & Slide: SUPERHETERODYNE FM RECEIVER (ep_264–ep_266)

**Exact Slide Text (`DETECTOR`):**
- Title: `DETECTOR`
- Body Text: `Convert the ` **`IF signals back to the original source`** ` of information` *(red bold)*

**Exact Slide Text (`AUDIO SECTION`):**
- Title: `AUDIO SECTION`
- Body Text: `Comprises of several cascaded audio amplifiers and is used to drive a speaker or earphones`

**Exact Slide Text & Block Diagram (`SUPERHETERODYNE FM RECEIVER`, ep_266):**
- Title: `SUPERHETERODYNE FM RECEIVER`
- Blocks (left to right):
  - `antenna` $\rightarrow$ `RF Amplifier` (blue triangle) $\rightarrow$ `Mixer` (green square with `X`) $\rightarrow$ `IF Amplifier` (purple triangle) $\rightarrow$ `Limiter` (red square with limiting curve) $\rightarrow$ `Discriminator` (teal square with diode/detector symbol) $\rightarrow$ `Audio Amplifier` (orange triangle) $\rightarrow$ Speaker icon
  - Below `Mixer`: `Local Oscillator` (pink square with crystal symbol), connected by a dashed line labeled `gang tuned` to `RF Amplifier`.
- **Waveforms Shown Above/Below Signal Path:**
  - At `antenna`: small-amplitude FM wave (varying frequency).
  - After `RF Amplifier`: amplified FM wave with same frequency variations.
  - After `Mixer`: down-converted IF FM wave (lower frequency, nearly constant amplitude).
  - After `IF Amplifier`: largely amplified IF FM wave (tall amplitude, with slight amplitude variations).
  - After `Limiter`: constant-amplitude clipped FM wave (amplitude variations removed).
  - After `Discriminator`: recovered low-frequency baseband audio waveform.
  - After `Audio Amplifier` (below arrow): amplified baseband audio waveform driving the speaker.
  - Beside `Local Oscillator`: constant-amplitude, constant-frequency sine wave.

![Superheterodyne FM receiver block diagram with stage-by-stage waveforms](module-10-frames/ep_266_superheterodyne_fm_receiver.jpg)

> **[144:05]**
> And then detector, so next stage, converts the IF back to the original source of information. The audio section comprises of several cascaded audio amplifier and used to drive the speaker or earphones. And lastly, of course, ito yung ating superheterodyne FM. So ganito yung itsura ng FM circuit natin: kita mo may low frequency, may high frequency, pick up ni antenna, papasok kay RF amplifier. So makikita niyo, amplified version pero yung frequency parehas pa rin sila. Pasok kay mixer, and so na-down-convert lang pero constant pa rin yung amplitude niya, almost the same. Pagpasok niya kay IF amplifier, nakita niyo dito, lumaki na siya, di ba? Kasi sabi natin most of the amplification happens in the IF section, so kaya ito na yun. Tapos si limiter, ililimit niya yung amplitude, so tatanggalin niya yung...

---

### [145:12] Slide: LIMITER & Slide: DISCRIMINATOR (ep_267–ep_268)

**Exact Slide Text (`LIMITER`):**
- Title: `LIMITER`
- Body Text:
  > A circuit found in FM receiver, that eliminates any amplitude variations on the received signal before the demodulation process.

**Exact Slide Text (`DISCRIMINATOR`):**
- Title: `DISCRIMINATOR`
- Body Text:
  > Is a circuit designed to respond to frequency shift variations.
  > Extracts the audio frequency component.

> **[145:12]**
> Tapos si discriminator or detector, tatanggalin niya yung carrier component kaya ito na yung desired signal. Si audio amplifier, palalakasin yung signal mo kaya ito yun. Tapos finally, ire-reproduce na yan na sound ni speaker. So that's the superheterodyne. So limiter: a circuit found in FM receiver that eliminates any amplitude variations on the received signal before the demodulation process. Discriminator is a circuit designed to respond to frequency shift variations. So I have mentioned a while ago, it extracts the audio frequency component.

---

### [145:57] Slide: BASIC SSB RECEIVER — Simplified & Detailed Transceiver Diagrams (ep_269–ep_270)

**Exact Slide Text & Diagram (`BASIC SSB RECEIVER` — Simplified, ep_269):**
- Title: `BASIC SSB RECEIVER`
- Blocks:
  - Main path: Antenna $\rightarrow$ `RF Amplifier` (blue triangle) $\rightarrow$ `Mixer` (green square) $\rightarrow$ `IF Amplifier` (purple triangle) $\rightarrow$ `Detector` (teal square) $\rightarrow$ `Audio Amplifier` (orange triangle) $\rightarrow$ Speaker.
  - Lower control/oscillator row: `Local Oscillator` (pink square, `gang tuned` via dashed line to `RF Amplifier` and feeding `Mixer`) $\leftarrow$ `AFC Circuits` (yellow square, fed from `IF Amplifier` output) $\rightarrow$ `Carrier Reinsertion Oscillator` (red square, feeding `Detector`).

![Basic SSB receiver block diagram with AFC and carrier reinsertion oscillator](module-10-frames/ep_269_basic_ssb_receiver.jpg)

**Exact Slide Text & Diagram (`BASIC SSB RECEIVER` — Detailed Transceiver, ep_270):**
- Title: `BASIC SSB RECEIVER`
- **Upper Receive (`RX`) Path:** Antenna $\rightarrow$ `RX`/`TX` switch $\rightarrow$ `RF amplifier` $\rightarrow$ `First mixer` (fed by `LO 3`) $\rightarrow$ `Second mixer` (fed by `LO 2`) $\rightarrow$ `RX` switch (`In`) $\rightarrow$ `Crystal filter` $\rightarrow$ `RX` switch (`Out`) $\rightarrow$ `IF amplifier` (two cascaded stages) $\rightarrow$ `Product detector` (fed by `LO 1`) $\rightarrow$ `Audio amplifier` $\rightarrow$ `Speaker`.
- **Lower Transmit (`TX`) Path:** `Microphone` $\rightarrow$ `Audio amplifier` $\rightarrow$ `Balanced modulator` (fed by `LO 1`) $\rightarrow$ `TX` switch (`In`) $\rightarrow$ `Crystal filter` $\rightarrow$ `TX` switch (`Out`) $\rightarrow$ amplifier $\rightarrow$ `First transmitter mixer` (fed by `LO 2`) $\rightarrow$ `Second transmitter mixer` (fed by `LO 3`) $\rightarrow$ `Driver` $\rightarrow$ `Linear power amplifier` $\rightarrow$ `TX`/`RX` switch $\rightarrow$ Antenna.
- **Legend at bottom:**
  - `RX - receiver`
  - `TX - transmitter`

![Detailed SSB transceiver block diagram sharing crystal filter and local oscillators](module-10-frames/ep_270_detailed_ssb_transceiver.jpg)

> **[145:57]**
> And then this is the basic SSB receiver. So parang midas pa rin naman siya, kaya lang dito nagkaroon tayo dito ng AFC, automatic frequency control, and carrier reinsertion oscillator. So bakit nagkaroon ng carrier reinsertion oscillator? Remember, sa SSB di ba naggagamit tayo ng balanced modulator, nagsusuppress ng carrier. So dahil sinuppress natin yung carrier, dapat sa receiver side ibalik natin, kaya meron ka diyang carrier reinsertion. This is the more detailed, of course, circuitry for the SSB receiver.

---

### [146:42] Slide: SEATWORK & Closing Announcements (ep_271–ep_273)

**Exact Slide Text (`SEATWORK`, ep_271):**
- Title: `SEATWORK`
- Problems:
  1. `The local FM stereo rock station is at 96.5 MHz. What must be the local oscillator frequency?`
  2. `A super heterodyne is tuned to 2738 kHz. The IF is 475 kHz. What is the image frequency?`
  3. `What might cause a 120-MHz aircraft transmission to be received on an FM broadcast band receiver with a 10.7 MHz IF?`
  4. `An AM receiver is tuned to broadcast station at 600 kHz. Calculate the image rejection ratio in dB, if the input filter consists of one tuned circuit with a Q of 60. (ECE BOARD EXAM NOV 2004).`
  5. `A receiver has two uncoupled tune circuit before the mixer, each with a Q of 75. The signal frequency is 100.1 MHz. The IF is 10.7 MHz. The local oscillator uses high-side injection. Calculate the image rejection ratio in dB. (ECE BOARD EXAM NOV 2004)`

> **[146:42]**
> And with that, that concludes our discussion today. Do you have any questions or clarifications? Pasensya na tinapos ko yung dalawang meeting kasi naghahabol tayo dahil wala tayong meeting nung nakaraan. Okay po, any questions, clarifications? Hindi ko na kayo bibigyan ng ano, ng seatwork for that particular discussion. Okay po? Wala na? Wala na?

> **[147:20]**
> So... wala tayong meeting sa Thursday, tama ba? And this coming Saturday. Right? I will give you an asynchronous task for 28. Okay, so 26, di ba nagpaalam kayo din sa akin? So sa 28, I'll give you the asynchronous task, so yun yung topic ng multiplexing. Okay, so that will be the last topic for the multiplexing. Ibibigay ko yung PowerPoint so for you to read it and study for it as synchronous. And then December 3, December 3 tayo magmi-meet na susunod di ba? November 30 is holiday, so I cannot meet you on November 30. So ang next meeting natin ng face-to-face will be December 3. So on December 3, you'll have Long Quiz number 3 that covers FM and radio receiver. Okay? Nasusundan po? December 3 tayo no.

> **[148:45]**
> And then December 5, I will not meet you on December 5. So I'll meet you on December 10. December 10—December 7 I will not meet you. December 4 to 7 nasa Leyte ako, meron akong conference na aattendan, so I cannot meet you on December 4 to 7, but use that time to prepare for your final exam. Okay po? So final exam. Or I can give you an option, we can do it this way: pwedeng December 3 doon tayo mag-e-experiment, laboratory experiment muna tayo ng AM at saka ng FM. Tapos December 10, doon kayo mag-long quiz. Pili kayo, so let me know ASAP ha. Tapos December 17, Monday kasi syempre di ko naman kayo bibigyan ng exam ng 14. December 17, that will be final exam. Okay, para December 19—yung isang section kasi wala akong choice, imi-meet ko sila ng Saturday, but these two sections, mami-meet ko kasi kayo ng ano, December, ng Thursday. So I'll be meeting you December 17 for the final exam. Or after that, so no more meeting. So let me know kung preferred niyo ba sa December 3 mag-long quiz or pagbalik na, pagbalik ko na ng December 10, so mag-experiment muna tayo ng December 3.

> **[150:22]**
> Okay? So paki-coordinate na lang sa akin, President, kung ano yung maging decision ng... no? It's either December 3 tayo mag-experiment or December 10 tayo mag-experiment. But long—final exam is December 17. And for the other section, and yung Saturday class ko, that will be December 19, Saturday din. So para makauwi din kayo kaagad, di ba, sa inyong mga probinsya kung may uuwian man. Okay po? So any more questions or clarifications?

> **[151:04]**
> Wala na? So kung wala na, maraming salamat and see you on... we don't have meeting again. Petsa ngayon, 23. No meeting on 26. Asynchronous on 28. No meeting on November 30, holiday. Thursday, December 3, experiment or long quiz. Okay? December 10, experiment or long quiz. So either, you exchange the two. 17, final exam. Thank you everyone and bye.
