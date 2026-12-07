# ECEN 202 — Module 9: FM Theory (Verbatim Lecture & Slide Capture)

- **Source Video:** `Copy of 11-14-2026.mp4` (`1:51:00`, 111 minutes)
- **Instructor:** Engr. Jo-Ann V. Magsumbol, PECE, AER, CSSYB, ACPE, PhD ECE
- **Format:** Chronological clean-verbatim lecture transcript interleaved with exact slide text, LaTeX equations, diagram/waveform descriptions, teacher handwritten annotations, and embedded keyframe snapshots.
- **Note on Phase 1:** Per your request, nothing is summarized or omitted—every spoken explanation, tangent, Tagalog/Taglish aside, student Q&A, slide bullet, and handwritten annotation is preserved verbatim.

---

# Module 9: FM Theory — Part 1 (00:00–29:59)

---

## Slide 1 (00:00–02:12): MODULE 9 — FM THEORY (Title Slide)

**Frames:** `ep_001_start_000m00s.jpg` – `ep_003_start_000m06s.jpg`

### Exact Slide Text
- **MODULE 9**
- **FM THEORY**
- **COMPILED BY:** JO-ANN V. MAGSUMBOL, PECE, AER, CSSYB, ACPE, PHD ECE
- *(Polytechnic University of the Philippines 1904 watermark in the background; `ep_001`–`ep_002` also show a temporary overlay: `ECEN 202 / November 14, 2026` and a small recorder's note: `small recorder's note: natutulog ako nung buong klase sorry 💔💔💔`)*

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript
**[00:00]** Let's go to Module number 9, which is all about FM Theory. So during the midterm period, we have discussed the basic elements of the communication system, which includes, of course, the transmitter, the communication channel, and the receiver. And also, along the communication channel, we discussed noise, and we mentioned that noise is generally categorized into two: we have the correlated and uncorrelated. And for the uncorrelated type of noise, that is further subdivided into internal and external type of noise.

**[00:46]** And then we have different ways of transferring the information from one point to another. And the first thing that we have discussed during the midterm period is the amplitude modulation. So in amplitude modulation, we have the modulating signal that will ride over the carrier signal so that it can go to farther places. So for the AM, we have different forms of AM: we have the A3E, which is called the double sideband full carrier; we have the H3E, which is single sideband full carrier; we also have the R3E, single sideband reduced carrier; we have C3F, which is vestigial sideband; we have B8E, twin sideband; and the J3E, of course, the single sideband suppressed carrier.

**[01:40]** And since we mentioned that the carrier does not have any information and it consumes two-thirds of the total transmitted power, so we suppress it. We suppress it by using a balanced modulator. So we have the same inputs: the modulating signal and the carrier signal. However, the corresponding output will be the two sidebands and the suppressed carrier. So with that, we are able to conserve power through the use of balanced modulator.

---

## Slide 2 (02:12–02:33): OBJECTIVES

**Frames:** `ep_004_start_002m12s.jpg` – `ep_005_end_002m21s.jpg`

### Exact Slide Text
**OBJECTIVES:**
1. Define and explain the process of Frequency Modulation
2. Analyze and [an] FM signal with respect to modulation index and sidebands
3. Illustrate an FM wave

*(Note: Slide text literally reads "Analyze and FM signal" on `ep_005_end_002m21s.jpg`.)*

### Handwritten Annotations / Drawings
- None (yellow fingerprint graphic on the left).

### Verbatim Lecture Transcript
**[02:13]** So this time, for the final period, we will be discussing all about FM Theory. So to start with, these will be our objectives for today:
- Define and explain the process of frequency modulation;
- Analyze an FM signal with respect to the modulation index and sidebands; and
- Illustrate an FM wave.

---

## Slide 3 (02:33–05:15): ANGLE MODULATION

**Frames:** `ep_006_start_002m33s.jpg` – `ep_007_start_002m36s.jpg`

### Exact Slide Text
**ANGLE MODULATION**
- Is a type of analog modulation wherein the **frequency or phase** of the carrier is varied in accordance with the **instantaneous amplitude** of the modulating signal.

*(Note: "frequency or phase" and "instantaneous amplitude" are highlighted in red text on the slide; left half of the slide shows a close-up photo of an audio mixer fader.)*

### Handwritten Annotations / Drawings
- None captured in `ep_007_start_002m36s.jpg` (teacher verbally references the modulator block diagram and carrier equation $E_c \sin(\omega_c t + \theta)$ / $E_c \sin(\omega_c t + \phi(t))$ during this segment).

### Verbatim Lecture Transcript
**[02:39]** Saglit lang ha. [Teacher pauses / coughs; silent/quiet period until ~03:27]

**[03:27]** So let us define what is angle modulation. So let us recall that in modulation, we have the two inputs. So this is our modulator, and the two inputs are: this is the modulating signal with respect to time, and this is the carrier signal with respect to time—specifically, which is equal to $E_c \sin(\omega_c t + \theta)$ [spoken as: $E_c \sin(\omega_c + p(t))$ / function of time], wherein this is, of course, the amplitude, and $\omega_c = 2\pi f_c$, and this is the frequency, of course, of the signal, and lastly, we have the phase.

**[04:17]** And as clearly seen here in our equation, if I change the $\omega_c$, indirectly it changes the phase, and vice versa. That's why we have angle modulation. So, angle modulation is a type of analog modulation—because again, our information here is still analog—wherein the frequency or the phase, in short, expect that we can change the frequency or we can change the phase, of the carrier (again, this is the carrier) is varied in accordance—so it will be changed, varied, change, or modify—in accordance with the instantaneous amplitude. So this is the one that will change the frequency or the phase.

**[05:13]** And just like our amplitude modulation, it is the amplitude of the modulating signal that changes AM, right? So here, in angle modulation, it is still the amplitude—amplitude of the modulating signal—that will change the carrier. And let's continue.

---

## Slide 4 (05:15–07:51): 2 TYPES OF ANGLE MODULATION

**Frames:** `ep_008_start_005m15s.jpg` – `ep_010_start_007m48s.jpg`

![2 Types of Angle Modulation with AM review and phase shift annotations](module-9-frames/ep_008_end_007m42s.jpg)

### Exact Slide Text
**2 TYPES OF ANGLE MODULATION**
1. **FREQUENCY MODULATION**
   - angle modulation where the instantaneous **frequency of a carrier** is caused to vary by an amount proportional to the modulating signal amplitude.
2. **PHASE MODULATION**
   - angle modulation where the **phase angle of a carrier** is caused to depart from its reference value by an amount proportional to the modulating signal amplitude

*(Note: "frequency of a carrier" and "phase angle of a carrier" are highlighted in yellow text.)*

### Handwritten Annotations / Drawings (Red Ink, `ep_008_end_007m42s.jpg`)
- **Top-left (AM review diagram):**
  - Leftmost: A sine wave inside a circle labeled $+E_m$ above and $-E_m$ below, with an arrow pointing right into a rectangular modulator box.
  - Below the modulator box: An upward arrow pointing into the box from a carrier wave labeled $+E_c$ above and $-E_c$ below, with high-frequency oscillations sketched inside.
  - Right of the modulator box: An arrow pointing right to an amplitude-modulated (AM) waveform with envelope $+E_c$ / $-E_c$ showing the modulating sine wave riding on top and bottom of the high-frequency carrier.
- **Bottom-left (Phase Modulation reference/departure sketches):**
  - Three small sine-wave/phase-reference sketches drawn below the yellow wireless-icon graphic: a standard sine wave starting at $0^\circ$, a phase-shifted wave (departing from $0^\circ$ to $90^\circ$ / $180^\circ$), and another shifted waveform beside it.
- **Right side (over slide text):**
  - Underlines under "frequency of a carrier", "modulating signal amplitude" (circled), "phase angle of a carrier" (circled), and "modulating signal amplitude" (underlined).
  - Between items 1 and 2: Handwritten equation $e_m = E_m$ (with $E_m$ circled).

### Verbatim Lecture Transcript
**[05:37]** For our two types of angle modulation, as we mentioned a while ago, we have the frequency and the phase. So, we say it frequency modulation: it is an angle modulation where the instantaneous frequency of the carrier—so it is only the frequency of the carrier that will be changed—is caused to vary by an amount proportional to the modulating signal amplitude. Again, we are emphasizing here that it is the amplitude—in short, $E_m$, $E_m$, the amplitude of the modulating signal—that will change the carrier frequency.

**[06:16]** 'Di ba sa AM natin, ito 'yung modulating signal, which is $+E_m$ and $-E_m$. And then we have the carrier here, which is $+E_c$ and $-E_c$, and then the reference is $E_c$: $+E_c$, $-E_c$. Tapos ito 'yung lalagay mo sa ibabaw, 'yung amplitude niyan ilagay doon sa ibabaw at saka sa ilalim. So ang nagbago sa ating carrier—kaya nabago 'yung amplitude ng carrier—dahil sa amplitude nito. Ayun, nilagay natin sa ibabaw. In short, kaya magbabago 'yung frequency ni carrier dahil din sa amplitude ni modulating signal. And we will see that as we go along.

**[07:03]** So whereas phase modulation, it's an angle modulation where the phase of the angle of a carrier—phase angle naman ang mababago dito, 'no? So kanina frequency, this time phase angle—is caused to depart from its reference value, kasi may reference 'di ba? So ito 'yung ating, let's say, ating signal, reference niya $0^\circ$. So kapag binago natin 'yung angle, naging $90^\circ$ siya, ito 'yon. Pwede rin namang $180^\circ$, may reference ka—to depart from its reference value by an amount proportional to the modulating signal amplitude. Ibig sabihin, itong mga pagbabago ng phase natin, nakadepende ulit sa amplitude. So 'yan, so kung itong amplitude, itong amplitude niya, so mababago natin 'yung phase: ganito, tapos iba ito. Malinaw po ba? Nakakasunod tayo? Pa-emoticon nga po para malaman ko kung nasusundan natin. Okay. Sige, salamat.

---

## Slide 5 (07:51–11:36): HOW FM SIGNAL IS PRODUCED

**Frames:** `ep_011_start_007m51s.jpg` – `ep_013_start_011m30s.jpg`

![How FM Signal Is Produced with annotated waveforms](module-9-frames/ep_011_end_011m24s.jpg)

### Exact Slide Text
**HOW FM SIGNAL IS PRODUCED**

### Diagram / Waveform Description
Three vertically aligned time-domain waveforms:
1. **Top waveform (Carrier Signal):** Constant-amplitude, constant-frequency, constant-phase triangular/sinusoidal carrier wave.
2. **Middle waveform (Modulating Signal):** Initially flat at zero ("No Signal" between the vertical axis and the first dashed line), followed by a sine wave oscillating through positive peak ("Maximum Positive deviation"), zero crossing, negative trough, zero crossing ("Zero deviation"), positive peak, and negative trough ("Maximum Negative deviation").
3. **Bottom waveform (FM Signal):** Constant-amplitude waveform whose frequency varies with the modulating signal amplitude:
   - "No Frequency Change" during the "No Signal" interval (matches carrier frequency).
   - Compressed (highest frequency) at the positive peak of the modulating signal.
   - Spread out (lowest frequency) at the negative trough of the modulating signal.
   - Returns to carrier frequency at zero crossings.

### Handwritten Annotations / Drawings (Red Ink, `ep_011_end_011m24s.jpg`)
- **Left margin labels for the three rows:**
  - Top row: $E_c$ / $e_c(t)$ `a)`
  - Middle row: $e_m(t)$ `b)`
  - Bottom row: $e_{FM}(t)$ `c)`
- **Above top waveform:** `carrier signal`, `fmax`, with horizontal lines bounding the constant top and bottom amplitude peaks, and circles highlighting individual carrier cycles.
- **Above/on middle waveform:** `mod signal`, `fmin` (pointing to the negative/positive cycle transitions); the modulating sine wave is traced in red with dots at peaks and zero crossings, and circles around the negative trough and positive peaks.
- **On/below bottom waveform:** `FM signal` written at the bottom; vertical ovals/circles drawn around the compressed (high-frequency) and spread-out (low-frequency) regions of the FM wave, plus a circle around the "No Frequency Change" region on the left.

### Verbatim Lecture Transcript
**[08:13]** So let's continue. So how FM signal is produced? So napakita ko kanina 'yung ating—nire-review natin 'yung AM kung paano nagpo-produce. So paano ba nagpo-produce ang FM naman? So in this particular figure, you will see a triangular wave: constant amplitude, constant frequency, and constant phase. So this is our carrier, carrier signal.

**[08:43]** Ngayon, ito naman 'yung ating modulating signal, modulating signal. So walang signal, tapos nagkaroon ng positive, negative, positive, negative. So let's evaluate. This is our FM signal, 'yung huli. 'Yan 'yung ating FM signal. So 'yung letter A, that is the carrier, or ating $e_c$, or specifically $e_c(t)$. And then letter B is the modulating signal, that is $e_m(t)$. And then itong ating letter C, that's FM, $e_{FM}(t)$, ibig sabihin FM signal na ito.

**[09:26]** Paano nag-produce 'yon? Sundan natin. Ang goal natin sa FM signal is babaguhin ang frequency. Asan ba 'yung frequency? 'Di itong nasa loob, 'di ba constant 'yan? Constant 'yung frequency niya. Okay, so kailangan nating mabago. First scenario, wala ka pang information. In short, walang mababago kasi wala kang information, 'di ba? So kinopya lang natin 'yan as is, parehas.

**[09:50]** Ngayon, pagdating dito sa scenario na 'to, naging positive. Remember, sabi ko kanina, mababago natin ang frequency base sa amplitude ng modulating signal. 'Pag tumaas 'yung amplitude, anong mangyayari sa frequency na 'to? Kita n'yo naging compressed siya. 'Pag na-reach niya 'yung maximum positive, 'yung frequency maximum, sobrang dikit, naging compressed, 'di ba? Habang bumababa naman siya, nagiging—pababa siya, nagde-decrease—kita n'yo, nagiging spread out din siya. Pagbalik niya dito...

**[10:00]** sa zero, kung ano 'yung value no'n, 'yun din 'yun. Kasi nga, zero eh, no information. Pag-cross niya ng negative, 'di bumaba 'yung amplitude naging less or negative, nag-spread out 'yung frequency, 'di ba? Pagdating dito, aakyat ulit siya, pagbalik sa zero, 'di as is ulit siya sa carrier. Pagpunta niya sa positive, magiging dikit-dikit ulit sila. Pagdating sa maximum positive, maximum 'yung frequency niya, and so on and so forth.

**[10:46]** In short, 'yung frequency change ng FM signal nakadepende sa amplitude. The higher the amplitude, the greater the frequency change. The negative the amplitude, the lower the frequency change. So nag-s-swing siya between maximum frequency—ito 'yung magkakaroon ka ng maximum frequency, sa amplitude na 'to, diyan siya magkakaroon ng minimum frequency. Ito 'yung minimum frequency mo, ito 'yung maximum frequency. Okay? At zero point, siyempre, 'yun 'yung carrier frequency mo. Malinaw po ba?

**[11:25]** Malinaw? Nakakasunod tayo? Tatlo lang ba ang nakakasunod? Apat? What about the rest? Okay, sige, salamat.

---

## Slide 6 (11:36–13:24): FREQUENCY MODULATION (Three Scenarios Comparison)

**Frames:** `ep_014_start_011m36s.jpg` – `ep_016_start_013m24s.jpg`

![Frequency Modulation three-scenario comparison with annotations](module-9-frames/ep_015_end_013m15s.jpg)

### Exact Slide Text
**FREQUENCY MODULATION**
- **(A)** HIGH-AMPLITUDE AUDIO-FREQUENCY MODULATING SIGNAL AND FREQUENCY-MODULATED CARRIER
- **(B)** LOW-AMPLITUDE AUDIO-FREQUENCY MODULATING SIGNAL AND FREQUENCY-MODULATED CARRIER
- **(C)** HIGH-FREQUENCY AUDIO-FREQUENCY MODULATING SIGNAL AND FREQUENCY-MODULATED CARRIER

### Diagram / Waveform Description
Three pairs of modulating signal and FM carrier waveforms:
- **(A) Top-right:** Divided into intervals $0, 1, 2, 3, 4, 5, 6$. Interval $0$–$1$ has zero modulating signal (carrier at center frequency); $1$–$3$ is positive half-cycle (FM carrier compressed, peaking at $2$); $3$–$5$ is negative half-cycle (FM carrier spread out, widest at $4$); $5$–$6$ returns to zero (center frequency).
- **(B) Bottom-left:** Lower-amplitude modulating sine wave compared to (A), producing a smaller frequency swing (less extreme compression/expansion) in the FM carrier.
- **(C) Bottom-right:** Higher-frequency modulating sine wave (two cycles visible), producing faster alternation between compressed and spread-out regions in the FM carrier while maintaining constant amplitude throughout.

### Handwritten Annotations / Drawings (Red Ink, `ep_015_end_013m15s.jpg`)
- **Left of (A):** Labels $e_m(t)$ next to the modulating signal and $e_{FM}(t)$ next to the FM carrier.
- **On (A), (B), (C):** Modulating sine waves are traced in red; horizontal red lines bound the constant top and bottom amplitudes of the FM carriers; ovals/circles highlight the no-signal, compressed (high-frequency), and spread-out (low-frequency) regions; captions `(A)` and `(B)` are underlined/circled.

### Verbatim Lecture Transcript
**[11:56]** So let's continue to the next slide. So frequency modulation. Meron tayo ditong iba't ibang scenario. So for the first scenario, letter A, it says high amplitude audio frequency modulating signal and frequency modulated carrier. So in short, 'yung nasa taas, ito, ito 'yung modulating signal natin. Itong baba, ito 'yung FM, ito 'yung $E_{FM}$ function of time. Ito 'yung $E_m$ function of time, modulating signal 'tsaka FM. Walang signal, carrier. Tumaas ang signal, tataas ang frequency. Maximum, maximum frequency. Baba, bababa 'yung frequency. Negative, lalong bumaba 'yung frequency. Babalik, tataas ulit 'yung frequency as compared to this one, 'di ba? So and wala ulit, so center frequency.

**[12:55]** Next letter, it says low amplitude audio frequency. So in comparison with letter A, mas mataas 'yung amplitude nito, 'di ba? Ito mas mababa. So produce daw natin ulit 'yung FM. FM natin. So again, walang information, so carrier. Tumaas, tataas 'yung frequency. Bumaba, bababa 'yung frequency. Wala ulit, so carrier. So gano'n din dito. Mataas, 'di ba? Tumaas ang amplitude, tataas ang frequency. Bababa ang amplitude, bababa frequency. Taas, tataas ulit. Bababa, baba ulit. So with that, we're able to vary the frequency. So pansinin ninyo, 'yung amplitude niyan constant all throughout, constant. Ang binago lang natin, it's the frequency. Kasi nga frequency modulation ang pinag-uusapan natin. Okay? So let's continue.

---

## Slide 7 (13:24–14:36): FM APPLICATIONS

**Frames:** `ep_017_start_013m27s.jpg` – `ep_021_end_014m33s.jpg`

![Transmission of Sound Signal in Standard TV showing TV Signal Spectrum](module-9-frames/ep_020_start_014m27s.jpg)

### Exact Slide Text
**FM APPLICATIONS** (`ep_017_end_013m30s.jpg`)
1. FM broadcasting
2. Private land-mobile radio systems
3. Direct Satellite broadcasting
4. Transmission of the sound signal in standard TV
5. Cordless and Cellular telephone system

**Subsequent Visual Slides (`ep_018`–`ep_021`):**
- `ep_018_start_014m18s.jpg`: **FM BROADCASTING** (studio microphone & radio station logo "YES! the BEST 101.1")
- `ep_019_end_014m24s.jpg`: **PRIVATE LAND MOBILE RADIO SYSTEMS** (handheld two-way radios / walkie-talkies)
- `ep_020_start_014m27s.jpg`: **TRANSMISSION OF SOUND SIGNAL IN STANDARD TV** (TV Signal Spectrum diagram + person holding remote in front of TV)
- `ep_021_end_014m33s.jpg`: **CORDLESS AND CELLULAR TELEPHONE SYSTEM** (classic cellphones and cordless landline phone)

### Diagram Description (`ep_020_start_014m27s.jpg` — TV Signal Spectrum)
- **Total Signal Bandwidth:** $6\text{ MHz}$
- **Lower vestigial/picture region:** $1.25\text{ MHz}$ leading to the **Picture carrier (AM)** inside the **Full Upper Sideband** ($4.5\text{ MHz}$ separation between picture carrier and sound carrier).
- **Upper audio region:** **Sound Carrier (FM)** with $\pm 25\text{ kHz}$ / $50\text{ kHz}$? (labeled `50 KHz` or `80 KHz`—specifically `80 KHz` bandwidth slot on the right) using FM.

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript
**[13:55]** So what are some of the applications of FM theory? Number one, it is used in FM broadcasting. Kaya 'pag nakikinig kayo sa radio station, 'di ba sabihin mo, "Oh, mag-tune in tayo, makinig tayo sa FM station na 90.7." Ayan, FM broadcasting. Also, it is used in private land mobile radio systems, direct satellite broadcasting, transmission of sound signal in standard TV. 'Di ba last time we mentioned na 'yung picture sa TV, ang transmission na ginagamit niya ay AM, 'yung picture, 'yung video, I mean. Pagdating naman sa sound, ang ginagamit niyang pagta-transmit ng sound, it's the FM theory. And then of course 'yung cellular—'yung cellphone, it uses the principle of course of FM din. And it just shows the pictures here for FM broadcasting, private land mobile radio systems, direct satellite broadcasting, transmission of sound signal in standard TV, and cordless and cellular telephone system.

---

## Slide 8 (14:36–16:57): FREQUENCY DEVIATION (Part 1 — Definition & AM Modulation Index Review)

**Frames:** `ep_022_start_014m36s.jpg` – `ep_023_end_016m48s.jpg`

![Frequency Deviation Part 1 with AM modulation index review annotations](module-9-frames/ep_022_end_016m06s.jpg)

### Exact Slide Text
**FREQUENCY DEVIATION**
- The **amount of frequency change** from the carrier center frequency.

*(Note: "amount of frequency change" is highlighted in yellow; two opposite-pointing yellow horizontal arrows are on the left.)*

### Handwritten Annotations / Drawings (Red Ink, `ep_022_end_016m06s.jpg`)
- **Top-left (AM review):**
  $$m = \frac{E_m}{E_c}$$
  (with $E_m$ and $E_c$ circled).
- **Middle-left (below the top yellow arrow):**
  - `under` (under modulation)
  - `no mod` (no modulation)
  - `100%` (100% modulation)
  - `overmod` (over modulation)
- **Center/Bottom-right (over the faint unrevealed second bullet):**
  - A modulating sine wave drawn above a horizontal axis, and below it an FM waveform oscillating from compressed (high frequency) to spread-out (low frequency) and back to compressed, demonstrating frequency deviation.
  - Symbol $\delta f$ / $\Delta f$ sketched near the upper-right of the text.
  - Title `FREQUENCY DEVIATION` and `amount of frequency change` underlined.

### Verbatim Lecture Transcript
**[15:35]** Okay, so next. So kung sa ating AM, pinag-usapan natin 'yung modulation index. 'Di ba 'yung modulation index natin is equal to the ratio of $\frac{E_m}{E_c}$ ($E_m$ over $E_c$). So 'yung carrier 'yung binabago natin base sa amplitude of the modulating signal. So we call that depth of modulation. 'Pag nakita natin 'yung $m$, malalaman agad natin kung siya ay under modulation, 'di ba, base sa value? Kung no modulation, kung $100\%$ modulation, or over modulation. Value pa lang ng $m$ kita na natin. Kasi ito nga 'yung nagdi-dictate sa atin ng amount of change done to the carrier. So amount of change ng amplitude.

**[16:48]** Now, since FM na tayo, ibig sabihin, frequency naman ang pag-uusapan natin. So ang tawag do'n ay frequency deviation. 'Yung frequency nagkakaroon ng deviation. When you say deviation, change. 'Di ba 'yung sa derivative, 'yun, deviate, nagde-deviate siya. It is defined as the amount of frequency change from the carrier's center frequency. 'Di ba 'yung drawing natin kanina sa amplitude na ganyan? Tapos 'pag dinrawing natin si FM, depende dito. 'Pag tumaas 'yan, tataas 'yung frequency, 'yan hanggang maximum na 'yan. Pagbaba niya, bababa ulit. 'Pag naging negative, lalong bababa, tapos tataas ulit siya, tapos bababa, tatataas. So nagde-deviate between maximum and minimum value. So that change is referred to as frequency deviation. And it is denoted by the symbol deviation, frequency deviation ($\Delta f$). Okay po? So pa-chat nga po ako kung nakasunod po ang lahat. Pa-chat ng "yes." Thank you. Okay, sige, tuloy natin. Okay, thank you.

---

## Slide 9 (16:57–20:51): FREQUENCY DEVIATION (Part 2 — Carrier Swing Derivation)

**Frames:** `ep_024_start_016m57s.jpg` – `ep_026_end_020m48s.jpg`

![Frequency Deviation Part 2 with Carrier Swing derivation](module-9-frames/ep_025_end_020m15s.jpg)

### Exact Slide Text
**FREQUENCY DEVIATION**
- The **amount of frequency change** from the carrier center frequency.
- Is the **difference between the carrier** frequency and the **lowest output frequency** or the difference between the **highest output frequency** and the carrier frequency.

### Handwritten Annotations / Drawings (Red & Green Ink, `ep_025_end_020m15s.jpg`)
- **Top-left (Frequency-domain axis sketch, red ink):**
  - Horizontal frequency axis marked at $f_{min}$ (left), $f_c$ (center), $f_{max}$ (right).
  - Above the axis: A vertical sine-like curve showing negative (`-`) deviation to the left and positive (`+`) deviation to the right, labeled $\delta f$.
- **Bottom-left (Time-domain correspondence sketch, red ink):**
  - Top trace: Modulating sine wave with `max` marked at the positive peak and `min` at the negative trough.
  - Bottom trace: Corresponding FM waveform bounded by horizontal lines, showing compressed cycles under the positive peak and spread-out cycles under the negative trough.
- **Right side (Carrier Swing derivation, green ink):**
  $$CS = f_{max} - f_{min}$$
  $$CS = (f_c + \delta f) - (f_c - \delta f)$$
  $$CS = 2\delta f \quad \text{(boxed)}$$
- **Bottom-center (green & red ink):**
  - Frequency axis showing $-\delta f$ on the left and $+\delta f$ on the right of $f_c$, with `+` and `fmax` circled below.

### Verbatim Lecture Transcript
**[18:10]** So let me clear the drawings. Next one. So it is also defined as the difference between the carrier frequency and the lowest frequency, or the difference between the highest output frequency and the carrier. So kung i-do-drawing ko siya in the frequency domain, 'di ba ang reference natin si center frequency or carrier? Tapos magpo-produce siya ng minimum frequency. Magpo-produce din siya ng maximum frequency. Base again do'n sa drawing ko kanina ha. 'Di ba sabi natin kapag ito 'yung amplitude, 'yan, amplitude, so tataas 'yung frequency. Lagyan ko lang ng linya na ganito. So tataas 'yung frequency dito, dikit-dikit, tapos bababa ulit, tapos bababa, 'yan. So itong portion na 'to ng amplitude, nag-produce siya ng maximum, ito 'yun. Ito namang minimum—hindi, ito 'yung maximum eh. Ito 'yung minimum, negative, I mean, negative. So nag-produce siya ng minimum frequency, so ito 'yun. So in short, kung i-do-drawing ko dito 'yung amplitude, ito 'yung positive, ito 'yung negative, 'di ba? So habang 'yung aking amplitude ay tumataas, 'yung frequency tataas din. Pupunta siya sa direction na 'to. So that change is referred to as frequency deviation. So sige, para mas maayos 'yung drawing natin, ilagay ko dito. $f_c$, tapos ito si $f_{min}$, tapos ito si $f_{max}$. Tapos dito ko lalagay 'yung amplitude ng modulating signal. Ito 'yung positive, ito 'yung negative. So pagka pumupunta siya sa maximum, lumalaki 'yung amplitude mo, magiging maximum frequency. Lumiliit or nagiging negative 'yung amplitude mo, liliit din 'yung frequency. So itong change na 'to from center frequency going to the maximum frequency, that is referred to as frequency deviation. Ito din sa kabilang side, negative naman, frequency deviation. Actually hindi naman negative 'yung frequency. Sinasabi lang niya nag-i-increase tsaka nagde-decrease.

**[19:37]** Okay? So that's frequency deviation. So in short, 'yung ating carrier ngayon—ito 'yung carrier frequency, 'di ba? 'Yung carrier natin is nag-s-swing, so we call that carrier swing. Kasi 'yung carrier nag-s-swing siya between what? Between the maximum value and the minimum value. 'Yan 'yung ating carrier swing. Or simply, carrier swing is equal to—ano ba 'yung max mo? Pa'no makukuha 'yung max? Reference mo si $f_c$, tapos plus, 'di ba kasi nadagdagan, plus frequency deviation, minus—ano ba 'yung minimum natin? $f_c$ ulit

**[20:00]** reference, tapos minus 'yun, minus frequency deviation. In short, maka-cancel lang 'to, 'di ba? Negative, negative, positive. So, our carrier swing is equal to twice frequency deviation ($2\Delta f$). Obvious naman kasi frequency deviation, frequency deviation. Okay? Malinaw po ba? Malinaw? Nakakasunod ang lahat? Pa-type ako ng number one, numerical value na 1, paki-type nga po sa chat for me to know na kung nakakasunod po tayo. Sabihin lamang po kung meron kayong katanungan para bago tayo mag-proceed, maiintindihan po natin. Ayan. Let's continue kung walang tanong.

---

## Slide 10 (20:51–22:51): FREQUENCY DEVIATION (Part 3 — Sine-Wave Frequency Swing Diagram)

**Frames:** `ep_027_start_020m51s.jpg` – `ep_029_start_022m48s.jpg`

![Frequency Deviation diagram with amplitude and frequency proportionality annotations](module-9-frames/ep_028_end_022m45s.jpg)

### Exact Slide Text
**FREQUENCY DEVIATION**

### Diagram Description
A horizontal frequency axis with three vertical dashed reference lines:
- Left dashed line: $f_c - \delta f$ (corresponding to $-V_m$ at the bottom)
- Center vertical solid/dashed axis: $f_c$ (corresponding to $0$ at the bottom)
- Right dashed line: $f_c + \delta f$ (corresponding to $+V_m$ at the bottom)
- Above the axis, double-headed arrows from $f_c$ show $-\delta f$ (to the left) and $+\delta f$ (to the right).
- Below the axis, a vertical sine wave starts at $0$ ($f_c$), swings right to $+V_m$ ($f_c + \delta f$), crosses back through $0$ ($f_c$), swings left to $-V_m$ ($f_c - \delta f$), and returns to $0$ ($f_c$).

### Handwritten Annotations / Drawings (Green, Blue & Pink Ink, `ep_028_end_022m45s.jpg`)
- **On the diagram (green & blue & pink):**
  - $f_c - \delta f$ circled in green and labeled $f_{min}$ below.
  - $f_c$ circled in green.
  - $f_c + \delta f$ circled in green and labeled $f_{max}$ to the right.
  - $-\delta f$ and $+\delta f$ at the top circled in blue/green; pink vertical bracket showing a smaller deviation when amplitude is reduced.
  - $-V_m$ and $+V_m$ at the bottom circled in green and labeled $-E_m$ and $+E_m$.
- **Bottom-left (blue ink):**
  - $\uparrow \delta f \propto \uparrow E_m$ (frequency deviation is directly proportional to modulating signal amplitude)
  - $\delta f \times f_m$ (frequency deviation is unaffected by modulating signal frequency — crossed/contrasted)
- **Bottom-right (blue ink, below the main diagram):**
  - A higher-frequency (compressed) vertical sine wave drawn between the same $-V_m$ and $+V_m$ dashed lines, illustrating that increasing $f_m$ while keeping $E_m$ constant leaves $\delta f$ unchanged.

### Verbatim Lecture Transcript
**[21:02]** So next is, ito 'yung sinabi ko kaninang frequency deviation, 'di ba? Sa maximum 'yung amplitude, 'yun, nagpunta doon, naging maximum. $f_c$ plus—$f_c$ reference mo 'tsaka 'yung dinagdag mo, 'yun. Dito naman 'pag bumaba siya, 'yun 'yung amplitude na minimum, negative. Ito actually positive $E_m$. Ito din 'yun, $f_c - f_m$, so this is $f_{min}$.

**[21:40]** Now, notice na kapag niliitan ko 'yung amplitude, 'yan niliitan ko. Ibig sabihin, ito lang 'yung amount ng deviation. Kasi nga directly proportional siya eh. So ito na 'yung ating bagong frequency deviation. Bagong frequency deviation, negative, ito 'yung positive. 'Pagka parehas ang gagawin ko, parehas do'n sa umpisa, pero tataasan ko 'yung frequency. Mataas na frequency, 'di ba mas compressed? 'Yan. So parehas sila ng amplitude, parehas sila ng amplitude dito. 'Di parehas lang sila ng frequency deviation. Kasi nga, sabi natin kanina, frequency deviation is directly proportional to the amplitude of the modulating signal. So habang tinataas mo 'tong amplitude ng modulating signal, tataas 'yun. Pero 'pag frequency ng modulating signal ang tinaas mo, frequency deviation is unaffected. 'Di ba? Ito oh, tinaasan ko 'yung frequency, pero parehas 'yung amplitude. Wala namang nangyari sa frequency deviation natin eh, parehas lang. Kasi nga amplitude ang pinag-uusapan natin para ma-change 'yung frequency deviation. Malinaw po ba? Malinaw? Nakakasunod? Okay. Thank you.

---

## Slide 11 (22:51–23:36): REST FREQUENCY

**Frames:** `ep_030_start_022m51s.jpg` – `ep_031_start_023m36s.jpg`

![Rest Frequency with underlines and circle](module-9-frames/ep_030_end_023m27s.jpg)

### Exact Slide Text
**REST FREQUENCY**
- IS DEFINED AS THE OUTPUT FREQUENCY WITH NO MODULATING SIGNAL APPLIED

*(Note: The definition text appears in red/salmon uppercase above the large black title "REST FREQUENCY".)*

### Handwritten Annotations / Drawings (Light Blue Ink, `ep_030_end_023m27s.jpg`)
- Underlines beneath `IS DEFINED AS THE OUTPUT FREQUENCY WITH NO` and `MODULATING SIGNAL APPLIED`, with `NO` circled.

### Verbatim Lecture Transcript
**[23:56]** So, rest frequency. Kaya siya tinawag na rest frequency, kapagka wala kang information, the frequency is at rest. In short, carrier frequency din 'yun. It's another way of naming carrier frequency. 'Pagka FM theory ang pinag-uusapan, so we sometimes refer carrier frequency as rest frequency or center frequency. Kasi nga nasa center 'yung frequency mo kapag wala kang modulating signal. Ano, kaya sabi niya, is defined as the output frequency with no modulating signal applied. So whenever there is no—so that's simply unmodulated carrier, or center frequency, or rest frequency.

---

## Slide 12 (23:36–26:18): THE TWO MAJOR CONCEPTS

**Frames:** `ep_032_start_023m39s.jpg` – `ep_034_start_026m15s.jpg`

![The Two Major Concepts with amplitude and frequency deviation sketches](module-9-frames/ep_032_end_025m36s.jpg)

### Exact Slide Text
**THE TWO MAJOR CONCEPTS**
1. The intelligence **amplitude** determines the *amount* of carrier frequency deviation.
2. The intelligence **frequency** ($f_i$) determines the *rate* of carrier frequency deviation.

*(Note: "amplitude" and "frequency" are highlighted in yellow; a yellow head silhouette with two gears is on the left.)*

### Handwritten Annotations / Drawings (Pink, Blue & Green Ink, `ep_032_end_025m36s.jpg`)
- **Over Concept 1 (pink & blue):**
  - `amplitude` circled and labeled $e_m$ above it.
  - `determines` and `amount of carrier frequency deviation` underlined.
- **Over Concept 2 (blue & green):**
  - `intelligence` circled in blue; `frequency` labeled $f_m$ in green above it.
  - `rate of carrier frequency deviation` underlined in blue and green.
- **Left/Bottom-center (over the head icon, pink, blue & green):**
  - Vertical frequency-domain sketch with $f_{min}$, $f_c$, $f_{max}$ labeled in blue, and $\delta f$, $\delta f$ in pink at the top.
  - Blue sine wave showing full-amplitude swing between $f_{min}$ and $f_{max}$, contrasted with a smaller pink inner wave for reduced amplitude.
  - Below in green: A higher-frequency (compressed) sine wave between the same $f_{min}$ and $f_{max}$ bounds, labeled `2 kHz` (blue) vs `fm = 4 kHz` (green) to the right.

### Verbatim Lecture Transcript
**[25:04]** Let's continue. So there are two major concepts in FM that you need to understand. Number one is: the intelligence amplitude determines the amount of carrier frequency deviation. So 'yun 'yung drawing ko kanina, 'di ba? Na meron tayo ditong center frequency, tapos ito 'yung ating amplitude. 'Yan, ito 'yung amplitude, positive, negative. Kapag ito 'yung amplitude mo, amplitude 'yan eh, amplitude determines, so this is our $f_{max}$, and this is the $f_{min}$. Ito 'yung amount no'ng frequency deviation. Ngayon 'pag niliitan natin, gaya no'ng illustration ko kanina, 'di ba niliitan natin 'yung amplitude, liliit din 'yung ating frequency deviation. So ito na lang. So directly proportional siya sa amplitude. So it's the one that determines the carrier frequency deviation.

**[26:20]** So what about the $f_m$? So pa'no naman 'yun? So the intelligence frequency—intelligence is modulating signal, 'di ba? Intelligence frequency or 'yung $f_m$ natin—ito kasi $E_m$ eh, ito $f_m$—determines the rate of carrier frequency deviation. So kanina meron din akong pinakitang illustration na pwedeng parehas sila ng amplitude pero 'yung frequency niya, ayan oh parehas sila ng amplitude, parehas sila ng amplitude, but of course 'yung $f_m$ nito mas mataas. Let's say ito ay $2\text{ kHz}$, itong isa ay $4\text{ kHz}$. So obviously, mas mataas 'yung frequency nito. So ano'ng effect no'n? It says, the intelligence frequency or the $f_m$ determines the rate of carrier frequency deviation. Ibig sabihin, mas mabilis lang siyang magpalit, mag-cycle, kasi frequency has something to do with the rate. Mas mabilis lang siyang mag-change ng frequency, but the frequency deviation has nothing—is not changed. 'Yung rate lang, 'yung bilis lang ng pagpalit. Kumbaga parang 'pag nag-hop ka ng $1\text{ meter}$, humakbang ka ng $1\text{ meter}$ in $1\text{ second}$, kapagka mas mataas ang frequency, half second lang, 'di ba, 'yung pag-hop mo ng $1\text{ meter}$? So 'yun lang 'yun. Pero still, 'yung hop mo $1\text{ meter}$ pa rin. Isa lang, mas mabilis kasi $0.5\text{ seconds}$ mo lang hinakbang, pero 'yung isa, hinakbang mo siya in $1\text{ second}$, mas mabagal. Pero again, parehas silang $1\text{ meter}$. So 'yun po ang ibig sabihin ng two major concepts na ito.

---

## Slide 13 (26:18–27:09): THE SUBTLE DIFFERENCE BETWEEN FM AND PM

**Frames:** `ep_035_start_026m18s.jpg`

### Exact Slide Text
**THE SUBTLE DIFFERENCE BETWEEN FM AND PM**
1. If the instantaneous ***FREQUENCY*** of the signal is directly proportional to the amplitude of the input signal, it is ***FM***.
2. If the instantaneous ***PHASE*** of the signal is directly proportional to the amplitude of the input signal, it is ***PM***.

*(Note: Yellow antenna/transmitter icon on the left.)*

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript
**[28:32]** So the subtle difference between FM and PM. So let's take a look at this statement. It says, if the instantaneous frequency of the signal is directly proportional to the amplitude of the input signal, it's FM. Of the signal is directly proportional to the amplitude of the input signal, it is FM. If the instantaneous phase of the signal is directly proportional to the amplitude of the input signal, it is PM. So para mas maintindihan natin, tignan natin 'yan in terms of graph. Kung ano ba'ng difference. Let me clear this first. Kung pa'no natin malalaman kung AM or—I mean kung PM or—FM or PM.

---

## Slide 14 (27:09–29:59+): DEVIATION EFFECTS ON FM/PM BY INTELLIGENCE PARAMETERS

**Frames:** `ep_036_start_027m09s.jpg` – `ep_036_end_029m39s.jpg`

![Deviation Effects on FM/PM by Intelligence Parameters with annotations](module-9-frames/ep_036_end_029m39s.jpg)

### Exact Slide Text
**DEVIATION EFFECTS ON FM/PM BY INTELLIGENCE PARAMETERS**

### Diagram Description
Two side-by-side line graphs:
- **Graph (a):**
  - Horizontal axis: `Modulating signal amplitude (V_m) ->`
  - Vertical axis: `Frequency deviation (f_d or \delta) ->`
  - Curve: Single diagonal line rising linearly from the origin, labeled `FM or PM`.
- **Graph (b):**
  - Horizontal axis: `Modulating signal frequency (f_m) ->`
  - Vertical axis: `Frequency deviation (f_d or \delta) ->`
  - Curves:
    - Horizontal flat line labeled `FM only` (deviation remains constant regardless of $f_m$).
    - Diagonal line rising linearly from the origin, labeled `PM only` (deviation increases linearly with $f_m$).

### Handwritten Annotations / Drawings (Green, Blue & Red Ink, `ep_036_end_029m39s.jpg`)
- **On Graph (a) (green & blue):**
  - `Modulating signal amplitude (V_m)` underlined; `V_m` circled and labeled $E_m$ in green.
  - `Frequency deviation (f_d or \delta)` circled in green.
  - `FM or PM` circled in green.
  - Numerical example written in green along the diagonal line:
    - `1 kHz - 1 V_p` (bottom-left, with upward arrow to `2 kHz - 2 V_p`)
    - `2 kHz - 2 V_p`
  - Top-right of Graph (a) (blue): Small waveform/amplitude-vs-deviation sketch.
- **On Graph (b) (blue, green & red):**
  - `Modulating signal frequency (f_m)` underlined in green; `f_m` circled in green and blue.
  - `Frequency deviation (f_d or \delta)` circled in green and blue.
  - `FM only` and `PM only` circled in blue.
  - Top-right of Graph (b) (blue): $\text{PM } \begin{array}{c} e_m \\ f_m \end{array} \propto \text{deviation}$ (indicating PM deviation is directly proportional to both $e_m$ and $f_m$).
  - Middle-right (red): $\text{FM } e_m$ (indicating FM deviation depends only on $e_m$).
  - Bottom-right (blue): `1 kHz -> 4 kHz` (both circled), illustrating that increasing $f_m$ from $1\text{ kHz}$ to $4\text{ kHz}$ does not change FM deviation.

### Verbatim Lecture Transcript
**[29:28]** So in this case, makikita niyo amplitude 'yan, 'di ba? Amplitude of the modulating signal. Usually ginagamit natin 'di ba $E_m$. Ito naman modulating signal, $f_m$. Okay? Ito 'yung frequency deviation, ito 'yung frequency deviation. Okay po? So sometimes daw ginagamit $f_d$, sometimes ito, 'yung symbol na 'yun, 'yung deviation.

**[30:03]** Ngayon, both the FM and the PM, 'pag binago mo 'yung amplitude of the modulating signal, 'yung amount ng deviation, frequency deviation or phase deviation, tataas, directly proportional. Basta ang pinag-uusapan natin ay amplitude. Kapagka ang pinag-uusapan naman natin ay $f_m$, 'di ba? Halimbawa ito from $1$, $1\text{ V}_{\text{peak}}$ ginawa mong $2\text{ V}_{\text{peak}}$, 'yan, so tumaas 'yan, ibig sabihin tataas 'yung frequency deviation. Let's say 'yung $1\text{ V}_{\text{peak}}$ bibigyan ka niya ng $1\text{ kHz}$ na change in frequency. 'Pag $2\text{ V}$, that's $2\text{ kHz}$. Applicable siya both sa FM and PM.

**[30:55]** Ngayon kapagka ang pinag-uusapan naman natin ay $f_m$, 'yan 'yung $f_m$ na maliit, 'yung frequency of the modulating signal. Kahit i-increase ko 'to from $1\text{ kHz}$ tapos ginawa ko siyang $4\text{ kHz}$, 'yung frequency deviation in FM—'yan ha, 'yung frequency deviation in FM—baguhin ko man nang baguhin 'yung frequency, modulating signal frequency, constant pa rin 'yung deviation ko. 'Di ba 'yung drawing natin kanina? Balikan ko 'yung drawing. Ganyan, ito 'yung amplitude. Tapos tataasan ko 'yung frequency, gagawin kong compressed. Parehas pa rin naman 'yung frequency deviation. 'Di ba? Sa FM. Ngayon sa PM, hindi. 'Pag tinaasan ko from $1\text{ kHz}$ to $4\text{ kHz}$, tataas din 'yun. Okay? Tataas. So that's the difference. That's the only difference that they have. Sa PM, sa phase modulation, directly proportional siya sa amplitude of the modulating signal and frequency of the modulating signal. So directly proportional 'yung deviation. Okay? Sa AM—ito 'yung sa PM. Sa AM—ay, sa AM—sa FM, $E_m$ directly proportional siya sa deviation. Sulat natin, deviation, deviation 'yan. Directly proportional siya do'n lang. Sa $f_m$, constant lang. Wala siyang pakialam. Kahit taasan mo 'yung frequency of the modulating signal, constant lang siya, unaffected, unbothered.

---

## Part 2 (30:00–59:59)

---

### [30:00] Slide: DEVIATION EFFECTS ON FM/PM BY INTELLIGENCE PARAMETERS (Transition)

**Exact Slide Text:**
> DEVIATION EFFECTS ON FM/PM BY INTELLIGENCE PARAMETERS

**Diagram Description:**
- Two side-by-side line graphs labeled *(a)* and *(b)*:
  - **Graph *(a)*:** Vertical axis labeled **Frequency deviation ($f_d$ or $\delta$)** with an upward arrow; horizontal axis labeled **Modulating signal amplitude ($V_m$)** with a rightward arrow. A single diagonal line rising from the origin is labeled **FM or PM** (showing that frequency deviation increases linearly with modulating signal amplitude for both FM and PM).
  - **Graph *(b)*:** Vertical axis labeled **Frequency deviation ($f_d$ or $\delta$)** with an upward arrow; horizontal axis labeled **Modulating signal frequency ($f_m$)** with a rightward arrow. Two lines are plotted:
    - A horizontal line labeled **FM only** (constant frequency deviation regardless of $f_m$).
    - A diagonal line rising from the origin labeled **PM only** (frequency deviation increases linearly with $f_m$, intersecting the FM line).

**Teacher's Handwritten Annotations:**
- None visible on this frame (slide is about to advance).

![Deviation Effects on FM/PM by Intelligence Parameters](module-9-frames/ep_037_deviation_effects.jpg)

#### Verbatim Lecture Transcript

> **[30:00]** 'di ba? Ay, sorry.

---

### [30:03–34:49] Slide: FM VS. PM (Episodes 38–42)

**Exact Slide Text & Equations:**
> **FM VS. PM**
> $$e(t) = E_c \sin(\omega_c t + \Phi)$$
> - **FIGURE 4-3b** A phase-modulated wave and the modulating wave
> - **FIGURE 4-3a** A frequency-modulated waveform and the modulating wave

**Diagram / Waveform Description:**
- White panel containing two stacked oscilloscope captures (`1 1.00V/ 2 2.00V/`, `0.00s`, `Autoscale Menu`):
  - **Top (`FIGURE 4-3b` — Phase-Modulated Wave):** Shows a low-frequency sinusoidal modulating wave superimposed on a high-frequency carrier. The carrier frequency compresses (increases) at the rising zero-crossing of the modulating wave (negative-to-positive transition) and spreads out (decreases) at the falling zero-crossing (positive-to-negative transition).
  - **Bottom (`FIGURE 4-3a` — Frequency-Modulated Waveform):** Shows the same sinusoidal modulating wave superimposed on an FM carrier. The carrier frequency is highest (most compressed) at the positive peak of the modulating wave ($+V_{\max}$) and lowest (most spread out) at the negative peak ($-V_{\max}$).

**Teacher's Handwritten Annotations (`ep_041`):**
- **Equation at top:** Green circles drawn around $\omega_c$ and $\Phi$ in $e(t) = E_c \sin(\omega_c t + \Phi)$.
- **Left margin:**
  - Large pink handwritten **`PM`** next to `FIGURE 4-3b` (with the text *"phase-modulated"* circled in pink). Below `PM`, a green/blue sketch of positive/negative slopes (`+`, `-`, `/` lines).
  - Large pink handwritten **`FM`** next to `FIGURE 4-3a` (with *"frequency-modulated waveform"* underlined in pink).
- **On `FIGURE 4-3b` (PM oscilloscope plot):**
  - Pink trace drawn along the sinusoidal modulating wave; blue circles marking the zero-crossing points (negative-to-positive and positive-to-negative transitions) with vertical blue arrows pointing downward to the corresponding time instants on `FIGURE 4-3a`.
  - Pink/blue ovals circling the compressed (high-frequency) and expanded (low-frequency) carrier regions around the zero crossings, with `+` and `-` signs and a small rightward arrow.
  - Upper right above the plot (blue handwriting): **`zero crossing point`** written diagonally with an underline.
- **Between the two plots (blue handwriting):** **`± Vmax`** written above the right half of `FIGURE 4-3a`.
- **On `FIGURE 4-3a` (FM oscilloscope plot):**
  - Green trace drawn along the modulating sine wave, with blue/green circles around the negative peak (spread-out carrier, low frequency), zero crossing, and positive peak (compressed carrier, high frequency).

![FM vs. PM Annotated](module-9-frames/ep_041_fm_vs_pm_annotated.jpg)

#### Verbatim Lecture Transcript

> **[30:03]** So FM versus PM. So tignan natin 'tong FM. Dito sa letter A, okay, phase modulated wave, in short, PM. Frequency modulated, in short, FM. Let's see. 'Yung itong section na 'to, 'yan 'yung modulating signal natin, 'di ba? Kapagka nandidito siya, 'di siyempre carrier, carrier signal 'yun. Pagbaba niya diyan, kita niyo 'yung nagche-change 'yung frequency, 'di ba? Until such time dumating siya dito, tapos bumalik siya do'n. Ito ulit zero. So makikita niyo nag-change ulit 'yung frequency. Tapos gano'n ulit, punta siya dito, and so on. Magbabago ulit siya and so on and so forth. Now, let's try to compare it with FM. Sa FM, so ito negative siya. So 'di ba sabi natin kapag negative, mababa 'yung frequency, tapos aakyat siya sa positive, mataas 'yung frequency. Baba ulit, bababa 'yung frequency. Notice, sa FM, it's a different case. Magkamukha sila, parang 'pag tinignan mo at a glance, parang magkamukha lang sila. Kasi nga, ito 'yung equation natin eh. If you change it, indirectly you are changing the other one.
>
> **[32:07]** But if you try to evaluate it closely, dito sa section na 'to, the zero crossing point, 'yan itong—itong zero, 'yan zero crossing point, parehas sila dito sa zero, 'di ba? Makikita mo, iba 'yung frequency nito 'tsaka dito. Kasi, nangyayari ang malaking deviation sa PM 'pag nagko-cross siya sa positive going to negative, or from positive to negative, or negative going to positive. Ito 'yung section na positive siya, ito—I mean, ito 'yung section na maggo-go siya from negative going to positive. So 'yung deviation na malaki, phase deviation will occur at zero crossing point. Zero crossing point. Same manner here, pagdating niya dito sa section na 'to, from positive tapos magko-cross na siya going to zero, to negative, I mean. Magko-cross siya ng zero tapos going to negative. 'Di dito nangyayari 'yung maximum phase deviation. Pero kapag tinignan mo 'yan dito sa FM, hindi siya doon nangyayari. Kasi mangyayari 'yun sa maximum positive and maximum negative. Nakukuha po ba? Okay? So dito, positive negative $V_{max}$ siya mangyayari, 'yung deviation. Dito, mangyayari siya sa zero crossing point. Nasundan po ba natin? Ang difference ng FM at PM? Walang nakasunod?
>
> **[34:41]** Okay, so let's erase this.

---

### [34:50–35:35] Slide: ANGLE-MODULATED WAVE IN THE FREQUENCY DOMAIN (Episodes 43–44)

**Exact Slide Text:**
> **ANGLE-MODULATED WAVE IN THE FREQUENCY DOMAIN**

**Diagram Description:**
- White rectangular diagram on the right half of the slide:
  - Horizontal frequency axis marked at three vertical dashed lines: **$f_c - \delta f$** (left), **$f_c$** (center), and **$f_c + \delta f$** (right).
  - Above the frequency axis, two horizontal arrows extending outward from the center line $f_c$: **$-\delta f$** pointing left to $f_c - \delta f$, and **$+\delta f$** pointing right to $f_c + \delta f$.
  - Below the frequency axis, a vertical sinusoidal waveform (representing the modulating signal) swings horizontally between **$-V_m$** (left dashed line), **$0$** (center dashed line), and **$+V_m$** (right dashed line).

**Teacher's Handwritten Annotations:**
- None on this slide.

![Angle-Modulated Wave in the Frequency Domain](module-9-frames/ep_044_angle_mod_freq_domain.jpg)

#### Verbatim Lecture Transcript

> **[34:50]** So again, ang ating angle modulated wave in the frequency domain, 'yung reference natin is the carrier or center frequency, tapos 'yung amount change done, ito 'yun, frequency deviation, 'pag positive. 'Pag naging negative 'yung ating modulating signal, bababa din 'yung frequency deviation by negative, so this is $f_c - f_m$. So our frequency is swinging between maximum and minimum frequency. So that's the angle wave in the frequency domain. Kaya frequency domain kasi frequency 'yung pinag-uusapan natin.

---

### [35:36–38:11] Slide: ANGLE-MODULATED WAVE IN THE TIME DOMAIN (Episodes 45–48)

**Exact Slide Text:**
> **ANGLE-MODULATED WAVE IN THE TIME DOMAIN**
> - **(a) Phase Changing With Time**
> - **(b) Frequency Changing With Time**

**Diagram Description:**
- **Left side:** Decorative gold/yellow stylized ocean wave icon.
- **Right side (white panel):**
  - ***(a) Phase Changing With Time***: Shows a vertical sinusoidal modulating signal $v_m(t) = V_m \sin \omega_m t$ at the upper right with phase shift intervals $-\Delta \theta$ and $+\Delta \theta$ marked by vertical dashed lines, and three phase-shifted carrier sine waves below it.
  - ***(b) Frequency Changing With Time***: Shows a modulated sine wave whose cycle period varies between $T_{\max}$ (wider, lower-frequency half-cycle/cycle) and $T_{\min}$ (narrower, higher-frequency cycle).

**Teacher's Handwritten Annotations (`ep_046_end`):**
- **Left side (over/around the gold wave icon, in blue and red):**
  - Top left: A frequency-domain spectrum sketch with three vertical lines on a horizontal axis labeled **$f_{\min}$**, **$f_c$**, and **$f_{\max}$**.
  - Top center-left (circled in red): **`Tmin`**.
  - Middle over the wave (blue): **`T = \frac{1}{f_{max}}`** (with `min` written/underlined in blue).
  - Bottom left (blue, underlined and circled in red): **`Tmax = \frac{1}{f_{min}}`** (with red circle around $f_{\min}$).
- **Right side (on the diagrams):**
  - On **(a)**: Blue oval circling the vertical modulating signal and the $-\Delta \theta$ / $+\Delta \theta$ phase-shift region.
  - On **(b)**: Large blue oval enclosing the entire time-domain waveform. Green and red lines trace the envelope/periods $T_{\max}$ (circled in green) and $T_{\min}$ (circled in red below). Blue high-frequency squiggles are sketched inside the shaded envelope to illustrate compressed vs. expanded carrier cycles as seen on an oscilloscope. A small red circle is drawn at the bottom-right margin.

![Angle-Modulated Wave in the Time Domain Annotated](module-9-frames/ep_046_angle_mod_time_domain_annotated.jpg)

#### Verbatim Lecture Transcript

> **[35:52]** Okay. So here, angle modulation in the time domain, ibig sabihin oscilloscope. Since base do'n sa drawing natin kanina, nagpo-produce siya ng $f_c$, tapos meron tayong $f_{max}$, at merong $f_{min}$. And remember, period is equal to $1$ over frequency ($T = \frac{1}{f}$). In short, kapag maximum ito, minimum 'yung period mo, and vice versa. Kapag minimum naman 'to, 'yung frequency mo, ibig sabihin 'yung period maximum. 'Pag sinabi mong $T_{min}$—$T_{min}$, maikli 'yung oras. So 'pag maikli 'yung oras per period, ito 'yun, $T_{min}$. So titingnan natin, so magpo-produce siya ng $T_{min}$, one cycle. So ito si—ito 'yung ating $T_{min}$ 'pag plinat natin siya sa time domain.
>
> **[36:56]** Okay? Tapos ito namang $f_{min}$, $f_{min}$ ibig sabihin, $f_{min}$ tayo, mahaba 'yung oras. So 'pag mahaba 'yung oras, ito 'yung isang i-do-drawing mo, 'yun 'yung mahabang oras, $T_{max}$. So from this portion to this portion. Okay? So in short, makikita niyo ang FM signal sa oscilloscope 'pag nag-experiment kayo, dapat ganito 'yung kanyang itsura. Meron kayong makikitang may ganyang makapal. 'Yan 'yung lalabas sa oscilloscope. Siyempre hindi niyo makikita 'tong frequency domain. Kasi oscilloscope 'yung tinitignan natin. Malinaw po ba? Pa-type nga po ulit naman ng "oo." Type po ako ng "oo."
>
> **[38:02]** Okay, salamat. Kalahati lang ang nakakasunod. 15? 16? Let's continue.

---

### [38:12–41:05] Slide: MODULATION INDEX (Episodes 49–50)

**Exact Slide Text & Equations:**
> **MODULATION INDEX**
> $$m_f = \frac{\delta f}{f_m}$$
> Where:
> - $\delta f$ - frequency deviation
> - $f_m$ - frequency of the modulating signal

**Teacher's Handwritten Annotations (`ep_050_start`):**
- **Title:** Yellow underline beneath `MODULATION INDEX`.
- **On the main equation ($m_f = \frac{\delta f}{f_m}$):**
  - Red upward arrow to the left of $m_f$.
  - Red circle around $\delta f$.
  - Green diagonal tick/mark on $f_m$.
- **Right side (in yellow, comparing with AM):**
  - $\frac{E_m}{E_c} = m \text{ (AM)}$ (with $E_m$ and $E_c$ individually circled in yellow, and $m$ underlined).
  - Below it: $\uparrow P_T = P_c \left(1 + \frac{\uparrow m^2}{2}\right)$ (showing upward arrows next to $P_T$ and $m^2$).
- **Bottom left (in green and red):**
  - Green: **`↑ mf ↑ BW`** (upward arrow before $m_f$, upward arrow before $BW$), underlined in green.
  - Below that: A frequency-spectrum sketch with vertical bars for $f_{\min}$, $f_c$, and $f_{\max}$ (labeled in green along the bottom axis), with red horizontal arrows expanding outward to show the wider bandwidth as deviation increases.

![Modulation Index Annotated](module-9-frames/ep_050_modulation_index_annotated.jpg)

#### Verbatim Lecture Transcript

> **[38:21]** So modulation index. Sa AM, we calculate modulation index simply as the ratio $\frac{E_m}{E_c}$ ($E_m$ over $E_c$). 'Di ba? Kasi nga, babaguhin natin 'yung amplitude ng carrier base do'n sa modulating signal. This is the modulation index for amplitude modulation. Now, it's a different case sa modulation index natin sa FM. In AM, kapagka tumataas 'yung $m$, affected niya 'yung $P_t$, 'yung total transmitted power. Bakit? Kasi 'yung formula natin is $P_c \left(1 + \frac{m^2}{2}\right)$. So every time you increase the modulation index, it means you are increasing the total transmitted power. In FM, again, it's a different case. So the formula for our FM is equal to frequency deviation over modulating signal ($m_f = \frac{\Delta f}{f_m}$). Okay po?
>
> **[39:42]** Sa FM naman, 'pag tinaasan natin ang modulation index, ang tataas ay bandwidth. Mamaya makikita natin bakit tumataas ang bandwidth every time na tinataasan natin 'yung modulation index. Actually, gamitan lang natin ng logic eh, 'di ba? Kasi nga, frequency. Oh, ito 'yung $f_c$ mo. Ito 'yung $f_c$, ito 'yung $f_{max}$, ito 'yung $f_{min}$. Natural, 'pag nilakihan mo 'yung amplitude, 'di ba, 'di lalaki din 'to? Tama? Kasi ito 'yung modulating signal niya. Ngayon, kapag nilakihan mo 'yung modulating signal, 'di tataas, eh 'di lalaki 'yung—tataas 'yung $f_{max}$ mo 'tsaka 'yung $f_{min}$ mo lalaki din, lalaki, magiging wide 'yung nako-cover niyang bandwidth. So technically speaking, 'di ba, obvious na kapagka tinaasan mo 'to, 'yan tinaasan mo 'tong—'to, 'yung deviation, ito 'yun eh, 'yung deviation, 'di ba? So in short, tumataas 'yung modulation index. Tapos base sa graph, lumalaki 'yung bandwidth, 'di ba? So 'yun 'yung logic, logic explanation. But we will see more in the equation.

---

### [41:05–41:27] Slide: FM ANALYSIS (Episodes 50_end–51)

**Exact Slide Text & Equations:**
> **FM ANALYSIS**
> $$e(t) = E_c \sin(\omega_c t + m_f \sin \omega_m t)$$
> where:
> - $e(t)$ – instantaneous voltage
> - $E_c$ – peak value of original carrier wave
> - $\omega_c$ – carrier angular velocity
> - $m_f$ – FM modulation index
> - $\omega_m$ – modulating signal angular velocity

**Teacher's Handwritten Annotations (`ep_051_start`):**
- **Top left (orange/red):**
  - Block diagram labeled **`AM`**: A high-frequency carrier sine wave enters from the left; a lower-frequency modulating wave (circled in orange) enters from the bottom; an AM-modulated waveform exits to the right with vertical amplitude reference lines and **`E_c`** / **`f_c`** labeled.
- **Left of main equation (orange):** **`e_{FM}(t)`** written and underlined/circled.
- **On the main equation ($e(t) = E_c \sin(\omega_c t + m_f \sin \omega_m t)$):**
  - Entire right-hand side underlined in red.
  - $\omega_c$ circled in red with **`2\pi f_c`** written above it.
  - $m_f$ circled in maroon/red.
  - $\sin \omega_m t$ circled in orange.
- **Top right (red):** Sketch of a sine wave (modulating signal) next to the header.
- **Bottom right (maroon/red):**
  - **`\delta f \propto e_m`** (frequency deviation proportional to modulating voltage, $e_m$ double-underlined).
  - Frequency deviation sketch showing a horizontal axis with **`f_c - \delta f`**, **`(f_c)`** (circled), and **`f_c + \delta f`**, with loops/lobes above.
  - Bottom corner: **`m_f = \frac{\delta f}{f_m}`** with $m_f$ and $\delta f$ circled.

![FM Analysis Annotated](module-9-frames/ep_051_fm_analysis_annotated.jpg)

#### Verbatim Lecture Transcript

> **[41:05]** So let's have the FM analysis. So for the formula of FM—ito sa formula of FM function of time, ito FM function of time, hindi ko nalagyan ng $e_{FM}(t)$, is equal to $E_c \sin(\omega_c t + m_f \sin \omega_m t)$. So ito 'yung $2\pi$, 'di ba, $2\pi f_c t$. 'Yan 'yung reference mo. Tapos ano 'yung—pa'no mababago 'yan? 'Di ba modulating signal ito? 'Yan. So 'yung modulating signal, remember in AM, sa drawing natin, balikan ko lang ha. Sa AM, ito 'yung amplitude, 'yung amplitude, ito 'yung carrier. Tapos 'pag nag-drawing tayo, ito 'yung reference mo. 'Yan, so positive $E_c$, tapos—ay sorry, hindi ko pala ito drawing. Okay. 'Yan, tapos do-drawing natin 'to sa ibabaw 'tsaka sa ilalim. So 'yung reference natin lagi 'yung amplitude kasi amplitude modulation 'yung pinag-uusapan natin. So, since ang pag-uusapan natin ngayon dito ay frequency modulation, so ano 'yung reference mo? Eh 'di itong frequency, 'di ba? Carrier frequency, 'yun ang reference mo. Ngayon, pa'no natin siya babaguhin? 'Di ba dito ang reference natin amplitude, tapos binago mo siya base dito sa modulating signal? So in short, para mabago ko 'to, ang gagamitin kong modulating signal—sine wave 'yun oh, 'di ba, sine wave ng modulating signal, ganyan, sine wave ng modulating signal. I-add mo siya do'n sa frequency ng carrier. Tama? Ina-add natin, which is again, kasi dito we have $f_c$, tapos $f_c + \Delta f$ (frequency deviation), $f_c - \Delta f$ (frequency deviation). So, ina-add natin—add to, subtract from. Parang ganoon din dito sa amplitude, add to, subtract from. So kaya nabago mo 'yung center frequency.
>
> **[40:26]** And we have the modulation index. We know that modulation index is equal to the ratio of frequency deviation over $f_m$, $m_f = \frac{\Delta f}{f_m}$. 'Di ba? Kaya nababago itong modulation index na 'yan dahil dito, tapos ito ay directly proportional sa amplitude of the modulating signal. Ito 'yun oh. 'Yun. So in short, modulating signal amplitude pa rin 'yung pinag-uusapan natin kaya mo na-change 'yung carrier frequency. Malinaw po.
>
> **[41:00]** So I will no longer derive the equation for the FM, gagamit ka pa ng integral and derivative, but it will end up to this equation. So in-explain ko na lang sa inyo 'yung logic kung paano lumabas 'yung equation na 'yun.

---

### [41:21–48:59] Slide: EXAMPLE 1 (Episodes 52–59)

**Exact Slide Text:**
> **EXAMPLE 1**
>
> In an FM system, when the audio frequency (AF) is 500 Hz and the AF voltage is 2.4 V, the deviation is 4.8 kHz. If the AF voltage is now increased to 7.2 V, what is the new deviation? If the AF voltage is raised to 10 V while the AF is dropped to 200 Hz, what is the deviation? Find the modulation index.

**Diagram Description:**
- Decorative gold/yellow stylized pulse/waveform graphic on the left half of the slide.

**Teacher's Handwritten Annotations — Phase A: Frequency Deviations (`ep_058_start`):**
- **Top-left to top-right (three columns of given values):**
  - **Column 1 (yellow):**
    $$f_{m1} = 500\text{ Hz}$$
    $$E_{m1} = 2.4\text{ V}$$
    $$\delta f_1 = 4.8\text{ kHz}$$
  - **Column 2 (green):**
    $$f_{m2} = 500\text{ Hz}$$
    $$E_{m2} = 7.2\text{ V}$$
    $$\delta f_2 = ?$$
  - **Column 3 (pink/magenta):**
    $$f_{m3} = 200\text{ Hz}$$
    $$E_{m3} = 10\text{ V}$$
    $$\delta f_3 = ?$$
- **Problem text underlines:** First sentence underlined in yellow; second sentence underlined in green; third sentence underlined in pink.
- **Bottom-left (blue, finding proportionality constant $k$):**
  $$\delta f \propto E_m$$
  $$\delta f = k E_m$$
  $$k = \frac{\delta f}{E_m}$$
  $$k = \frac{4.8\text{ kHz}}{2.4\text{ V}} = \boxed{2\text{ kHz/V}}$$
- **Center (green, solving for $\delta f_2$):**
  $$\delta f_2 = k E_{m2}$$
  $$\delta f_2 = \left(\frac{2\text{ kHz}}{\text{V}}\right)(7.2\text{ V})$$
  $$\boxed{\delta f_2 = 14.4\text{ kHz}}$$
- **Bottom-right (pink/magenta, solving for $\delta f_3$):**
  $$\delta f_3 = \left(\frac{2\text{ kHz}}{\text{V}}\right)(10\text{ V})$$
  $$\delta f_3 = 20\text{ kHz}$$

![Example 1 Deviations Annotated](module-9-frames/ep_058_example1_deviations.jpg)

#### Verbatim Lecture Transcript (Part 1: Deviations)

> **[41:28]** Okay, so let's have an example. So in an FM system, when the audio frequency $f_m$ (AF) is $500\text{ Hz}$ and the voltage is $2.4$, the deviation is $4.8\text{ kHz}$. If the amplitude AF voltage is now increased to $7.2$, what is the new deviation? Okay, and then if the voltage is raised to $10\text{ volts}$, what is the new deviation? So isulat muna natin 'yung mga given.
>
> **[42:10]** An audio frequency of $500\text{ Hz}$, so 'yun 'yung $f_{m1}$, no? $f_{m1}$ is $500\text{ Hz}$. And the audio frequency voltage, ibig sabihin 'yun 'yung $E_{m1} = 2.4\text{ volts}$. And the deviation is $4.8$, so deviation 1 is $4.8\text{ kHz}$. $4.8\text{ kHz}$, frequency deviation.
>
> **[42:49]** Next scenario niya: if the audio voltage is now increased to $7.2$, audio voltage, $E_{m2}$. Ayan, lumaki. So i-expect natin 'yung deviation lalaki, 'di ba? What is the new deviation? So 'yun 'yung tanong niya. What is the new deviation? So it's assumed na as is 'to kasi wala naman siyang binanggit na $f_m$, $500\text{ Hz}$.
>
> **[43:29]** And then if the audio is raised to $10\text{ volts}$, audio is raised to $10\text{ volts}$, so 'yung $E_{m3}$ natin is equal to $10\text{ volts}$, while the audio frequency is dropped, so 'yung $f_{m3}$ is dropped to $200\text{ Hz}$, what is the new frequency deviation? So 'yan 'yung mga tanong sa atin.
>
> **[44:01]** Wait lang. So let's solve. We know that frequency deviation is directly proportional to the amplitude of the modulating signal: $\Delta f \propto E_m$. Base doon sa drawing natin kanina, 'di ba? Habang nilakihan mo 'yung amplitude, lalaki 'yung frequency deviation. So therefore, frequency deviation is equal to $k E_m$, $\Delta f = k E_m$. So I'm removing the proportionality symbol into a constant.
>
> **[44:34]** Or constant $k$, that will be equal to frequency deviation over $E_m$: $k = \frac{\Delta f}{E_m}$. And $k$ or constant is: frequency deviation given dito, $4.8\text{ kHz}$ divided by $E_m$, 'yung $E_m$ natin ay $2.4\text{ volts}$. Therefore, this is equal to $2\text{ kHz/V}$. So ibig sabihin every $1\text{ volt}$ na nag-i-increase, that is equivalent to $2\text{ kHz}$ change.
>
> **[45:17]** So with that, we can compute for this: so frequency deviation, ito frequency deviation 2, susundan ko lang 'yung formula na 'to: $\Delta f_2 = k E_{m2}$. So 'yung frequency deviation 2 ko is constant $2\text{ kHz/V}$ times $E_{m2}$ is $7.2\text{ volts}$. So cancel 'yung volts, frequency deviation 2 is equal to $14.4\text{ kHz}$.
>
> **[45:57]** Okay. And then sa number 3, we have frequency deviation 3 is equal to $k$, which is again $2\text{ kHz/V}$, times amplitude which is $10\text{ volts}$. This will cancel out... Ay hindi. Ay bakit... Wait lang ha. Andito 'yung... So nag-escape. So solving for this, frequency deviation 3, this will cancel out, giving us $20\text{ kHz}$ deviation.
>
> **[47:13]** Okay. Malinaw po? May tanong ba tayo? Questions, clarifications? Wala?
>
> **[47:30]** Okay, so 'yan 'yung ibig sabihin. Now, you're also asked to find the modulation index. So how do we compute for the modulation index? So modulation index is equal to frequency deviation over $f_m$: $m_f = \frac{\Delta f}{f_m}$. Burahin ko muna ha. Burahin ko muna 'tong section na 'to. Pakitandaan na lang 'yung sagot para 'pag ginawa kong...

**Teacher's Handwritten Annotations — Phase B: Modulation Indices (`ep_058_end`):**
*(After erasing the left-hand $k$ derivation while keeping the given columns and $\delta f_2, \delta f_3$ answers)*
- **Above problem text (pink):**
  $$m_f = \frac{\delta f}{f_m}$$
- **Left side (stacked vertically, separated by horizontal lines):**
  - **Red:**
    $$m_{f1} = \frac{4.8\text{ kHz}}{500\text{ Hz}} = 9.6$$
    *(kHz and Hz struck through during unit conversion)*
  - **Green:**
    $$m_{f2} = \frac{14.4\text{ kHz}}{0.5\text{ kHz}} = 28.8$$
    *(kHz canceled out)*
  - **Pink:**
    $$m_{f3} = \frac{20\text{ kHz}}{0.2\text{ kHz}} = 100$$
    *(kHz canceled out)*

![Example 1 Modulation Index Annotated](module-9-frames/ep_058_example1_mod_index.jpg)

#### Verbatim Lecture Transcript (Part 2: Modulation Indices)

> **[48:53]** Okay, let's solve. So 'yung 1 muna 'yung iso-solve ko, ano? So modulation index 1, ayan. Okay. Modulation index 1 is equal to frequency deviation 1, which is $4.8\text{ kHz}$ divided by $f_{m1}$. Ano ba 'yung $f_{m1}$ ko, 'di ba 1 'yan? Ito, $500\text{ Hz}$. $500\text{ Hz}$. So magka-cancel 'to, right? This will be $0.5$ or ita-times 2 ko, 'di ba? $4.8$ or $4800$ divided by $0.5$, or simply times 2. That is equal to $9.6$.
>
> **[49:42]** Modulation index 2 is $14.4$. Modulation index 2 is equal to $14.4$, 'yung na-compute natin, 'di ba? $\text{kHz}$ divided by again $0.5\text{ kHz}$ or $500\text{ Hz}$. $0.5\text{ kHz}$, $500\text{ Hz}$, parehas. So this is $28.8$.
>
> **[50:00]** And then lastly, we have modulation index 3 is equal to 'yung sagot natin $20$. $20\text{ kHz}$ divided by naging $200$ na lang, 'di ba sabi niya? $200$. So, or $0.2\text{ kHz}$. $200\text{ Hz}$ is the same as $0.2\text{ kHz}$. Or times 5, no? So $0.2$ is times 5, $100$. So unitless syempre 'yung modulation index. Okay po? May tanong po ba tayo? Sige.

---

### [49:00–56:19] Slide: EXAMPLE 2 (Episodes 60–68)

**Exact Slide Text & Equation:**
> **EXAMPLE 2**
>
> Find the carrier and modulating frequencies, the modulation index, and the maximum deviation of the FM wave represented by the voltage equation
> $$v(t) = 12 \sin(6 \times 10^8 t + 5 \sin 1250 t).$$
> What power will this FM wave dissipate in a $10\ \Omega$ resistor?

**Teacher's Handwritten Annotations (`ep_067_start`):**
- **Labels on the voltage equation (yellow and pink):**
  - `e_FM(t)` (yellow, above $v(t)$), `E_c` (above $12$), `\omega_c` (pink, above $6 \times 10^8$), `m_f` (pink, above $5$), `\omega_m` (pink, above $1250$, with $1250$ circled in green).
- **Left half of slide (step-by-step solutions):**
  - Top (pink): $\omega = 2\pi f$
  - **a) (pink):** $f_c = \frac{\omega_c}{2\pi} = \frac{6 \times 10^8}{2\pi} = 95.5\text{ MHz}$
  - **b) (green):** $f_m = \frac{\omega_m}{2\pi} = \frac{1250}{2\pi} = 198.94\text{ Hz}$
  - **c) (blue):** $m_f = 5$
  - **d) (blue):** $m_f = \frac{\delta f}{f_m}$ (with checkmarks on $m_f$ and $f_m$), $\delta f = m_f \times f_m = 5 \times 198.94$, and at bottom right: $\delta f = 994.7\text{ Hz}$
- **Top right & middle right (blue):**
  - **e) (blue):** $P_c = \frac{E_c^2}{2R} = \frac{12^2}{2(10\ \Omega)}$, and below the resistor text, circled in blue: $\boxed{P_c = 7.2\text{ W}}$

![Example 2 Annotated](module-9-frames/ep_067_example2_annotated.jpg)

#### Verbatim Lecture Transcript

> **[50:48]** So let's continue. So let's have this example in this one: so you are asked to find the carrier and the modulating frequencies, the modulation index, and the maximum frequency deviation represented by this equation. So ilagay natin 'yung ating equation. So this is the $e_{FM}$ function of time, 'di ba? Equals $E_c$, so ito 'yung $E_c$. This is $\omega_c$. And then this is $m_f$. Then $\omega_m$. Right?
>
> **[51:28]** So the carrier, so letter A tayo, carrier. Ito 'yung kokopyahin ko. $\omega$ is equal to $2\pi f$ ($\omega = 2\pi f$). So if I'm solving for $f_c$, that will be $\omega_c / 2\pi$. $\omega_c$ is $6 \times 10^8$ divided by $2\pi$, and this is $95.5\text{ MHz}$.
>
> **[52:00]** And then letter B, you are asked to determine the modulating frequency. So letter B, $f_m$. Susundan ko lang din 'yung formula: $\omega_m / 2\pi$. $\omega_m$ is ito, $1250$, no? $1250 / 2\pi$, which is equal to $198.94\text{ Hz}$.
>
> **[52:31]** And then modulation index, letter C. So letter C, modulation index, nandoon na sa equation, which is $5$.
>
> **[52:43]** And then letter... next is maximum deviation. So sa ating deviation naman, letter D: we know that modulation index is equal to frequency deviation over $f_m$: $m_f = \frac{\Delta f}{f_m}$. Meron tayo nito, meron ito, maso-solve mo 'yung deviation. So deviation is equal to modulation index times $f_m$: $\Delta f = m_f \times f_m$. $5 \times f_m$ is $198.94$. So modulation... ay deviation, frequency deviation is now equal to $994.7\text{ Hz}$.
>
> **[53:27]** And then lastly, you are asked to determine the power. Ito po. Ito 'yung power, letter E. Power of the carrier is equal to $E_c^2 / 2R$ ($P_c = \frac{E_c^2}{2R}$). $E_c$ natin is $12$: $12^2 / (2 \times R)$, $10\text{ ohms}$, times $10\text{ ohms}$. So power of the carrier is equal to $7.2\text{ watts}$. Ayan po siya.
>
> **[54:04]** Okay, malinaw po? Pa-type nga po ulit ng "YES", all caps, "YES".
>
> **[56:07]** Okay. So thank you. So let's continue. Erase this.

---

### [56:20–56:57] Slide: FM PERCENT MODULATION (Episode 68_end)

**Exact Slide Text & Equation:**
> **FM PERCENT MODULATION**
> $$\%M = \frac{\delta f_{\text{actual}}}{\delta f_{\text{maximum}}} \times 100$$
> Where:
> - $\delta f_{\text{actual}}$ - actual carrier deviation
> - $\delta f_{\text{maximum}}$ - maximum carrier deviation

**Teacher's Handwritten Annotations:**
- None on this slide.

#### Verbatim Lecture Transcript

> **[56:20]** So, percent modulation. Unlike in AM, 'di ba we simply multiply $100\%$ 'yung $m$, and then we were able to get percent modulation. So here, we have the formula of actual deviation over maximum deviation: $\%M = \frac{\Delta f_{\text{actual}}}{\Delta f_{\text{max}}} \times 100\%$. So 'yung actual deviation, 'yun 'yung kinompute niyo. 'Yung maximum deviation, 'yan ay set by FCC. Ibig sabihin standard. Okay, standard. So since standard, dapat kabisado mo. Sample.

---

### [56:58–58:56] Slide: FCC RULES (Episodes 69–70)

**Exact Slide Text & Table:**
> **FCC RULES**

| Service / Application | $\delta f_{\max}$ | $f_{m(\max)}$ |
|---|---|---|
| FM | $75\text{ kHz}$ | $15\text{ kHz}$ |
| TV SOUND | $25\text{ kHz}$ | $15\text{ kHz}$ |
| PUBLIC SAFETY SERVICES | $5\text{ kHz}$ | $3\text{ kHz}$ |
| AMATEUR RADIO | $3\text{ kHz}$ | $3\text{ kHz}$ |

**Teacher's Handwritten Annotations (`ep_070_start`):**
- **Top left (pink):** $m_f = \frac{\delta f}{f_m}$
- **On the table (blue & yellow):**
  - Blue circles around `FM`, `TV SOUND`, `PUBLIC SAFETY SERVICES`, and each of the $\delta f_{\max}$ and $f_{m(\max)}$ entries.
  - Pink circle around the column header $\delta f_{\max}$, with yellow diagonal division lines connecting $\delta f_{\max}$ and $f_{m(\max)}$.
- **Right margin (yellow, extending the table with a new column):**
  - Header: **`D.R`** (top right) and **`mf`** (circled in yellow, aligned with the table header).
  - Computed maximum modulation index values down the rows:
    - FM: **`5.0`**
    - TV SOUND: **`1.67`**
    - PUBLIC SAFETY SERVICES: **`1.67`**
    - AMATEUR RADIO: **`1.0`**
- **Bottom of slide (yellow):**
  $$\frac{\delta f_{\max}}{f_m} = \text{Deviation Ratio} = m_{f\max}$$

![FCC Rules Annotated](module-9-frames/ep_070_fcc_rules_annotated.jpg)

#### Verbatim Lecture Transcript

> **[56:58]** So these are the standards. So during the board exam, hindi binibigay 'yung mga values ng frequency deviation max, at saka 'yung $f_{m(\text{max})}$. Dapat kabisado mo for every application. So let's say FM: 'pag sinabing FM, dapat alam mo ang maximum frequency deviation sa FM ay $75\text{ kHz}$. Tapos ang maximum frequency ng modulating signal is $15\text{ kHz}$. Ganoon din sa TV sound: $25\text{ kHz}$ and then $15\text{ kHz}$. Sa PSS (Public Safety Services): $5\text{ kHz}$ ang maximum deviation, and then $3\text{ kHz}$ naman 'yung kanyang $f_m$. Bakit $3$? Syempre 'yung boses natin, 'di ba $300$ to $3400\text{ Hz}$ lang naman. Eh ano ba 'yung ginagamit mo sa public safety? 'Di boses. Kaya 'yung $f_m$ niya hanggang $3\text{ kHz}$. Eh ma'am, bakit 'yung TV at saka 'yung FM hanggang $15\text{ kHz}$? Syempre, 'yung musical instrument hanggang $15\text{ kHz}$ 'yung frequency na napoproduce nila. Kaya 'yan 'yung maximum niya. So amateur radio, again, boses mo 'yung ginagamit mo, 'di ba? Kaya maximum is $3\text{ kHz}$. So for the frequency deviation, that is also $3\text{ kHz}$.
>
> **[58:23]** So in the board exam, sasabihin lang niya 'yung application. Sabihin niya: "In an FM system..." 'Yan. "So what is the modulation index or percent modulation?" 'Di niya 'to babanggitin, hindi niya 'yan babanggitin. Dapat kabisado mo 'yung mga values na 'yan. Malinaw? Pa-emoticon nga po ako kung nasundan.
>
> **[58:55]** Okay po. So let's compute. Let's compute for the modulation index. So modulation index is equal to frequency deviation over $f_m$: $m_f = \frac{\Delta f}{f_m}$. So ito, idi-divide natin dito. So let's complete the table. So ito ilalagay ko 'yung modulation index. $75$ divided by $15$, so modulation index kapagka FM maximum na allowed ay $5.0$. Idi-divide lang natin, 'di ba? TV sound, the maximum modulation index: $25$ divided by $15$. $25 / 15 = 1.67$, ano? So in short, hindi pwedeng lumagpas dito sa mga values na 'to ha. Sa public safety, so again, this is $1.67$. Sa amateur radio, $1.0$. 'Yan ang mga modulation index.

---

### [58:57–59:02] Slide: EXAMPLE 3 (Episodes 70_end–72)

**Exact Slide Text:**
> **EXAMPLE 3**
>
> An FM broadcast band transmitter has a peak deviation of $\pm 60\text{ kHz}$ for a particular input signal. Determine the $\%M$.

**Teacher's Handwritten Annotations (`ep_071_start`):**
- **On the problem text (green):** Green circle around `FM` (with `broadcast` underlined), and green underlines under `peak`, `± 60`, `signal`, and `%M`.
- **Top center (green):** $\%M = \frac{\delta f_{\text{actual}}}{\delta f_{\max}} \times 100\%$ (with $\delta f$ sketched on the right).
- **Bottom left (green):**
  $$\delta f = 60\text{ kHz}$$
  $$\%M = ?$$
- **Bottom center (green):**
  $$\%M = \frac{60\text{ kHz}}{75\text{ kHz}} \times 100\%$$

*(Note: The spoken walkthrough for Example 3, Deviation Ratio, and FM Spectrum continues in Part 3 starting at 60:00.)*

![Example 3 Annotated](module-9-frames/ep_071_example3_annotated.jpg)

---

### [59:03–59:17] Slide: DEVIATION RATIO, DR OR $\text{MF}_{\text{MAX}}$ (Episodes 72_end–74)

**Exact Slide Text:**
> **DEVIATION RATIO, DR OR $\text{MF}_{\text{MAX}}$**
>
> - wherein the **maximum allowable frequency deviation** and the **maximum modulating frequency** are used in computing the modulating index.
> - expression of the **worst-case modulation index**

**Teacher's Handwritten Annotations:**
- None on this slide.

---

### [59:18–59:59] Slide: CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE (Episodes 75–76)

**Exact Slide Text:**
> **CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE**
>
> 1. FM HAS AN **INFINITE** NUMBER OF SIDEBANDS

**Diagram Description (`ep_076_start`):**
- **Left side:** Decorative gold/yellow stylized radio icon with an angled antenna.
- **Right side (green-bordered spectrum plot):**
  - Vertical spectral lines above a horizontal frequency baseline:
    - Center tallest line labeled **Carrier** at **$f_c$**.
    - Six **Lower side frequencies** to the left of the carrier: $f_c - f_m$, $f_c - 2f_m$, $f_c - 3f_m$, $f_c - 4f_m$, $f_c - 5f_m$, $f_c - 6f_m$.
    - Six **Upper side frequencies** to the right of the carrier: $f_c + f_m$, $f_c + 2f_m$, $f_c + 3f_m$, $f_c + 4f_m$, $f_c + 5f_m$, $f_c + 6f_m$.
  - Sideband amplitudes vary symmetrically around $f_c$ (with $f_c \pm 3f_m$ smaller than $f_c \pm 4f_m$, etc., illustrating Bessel-function amplitude behavior).

**Teacher's Handwritten Annotations:**
- None on this slide.

![Characteristics of Frequency Spectrum of the FM Wave](module-9-frames/ep_076_fm_spectrum_sidebands.jpg)

---

# Module 9: FM Theory — Part 3 (60:00–89:59)

> **Timeline Note:** In `chunk_06.txt`, timestamps `[60:00]`–`[63:21]` wrap up the Deviation Ratio and Percent Modulation discussion from the end of Part 2 (followed by a 5-minute break), while `[64:14]`–`[74:26]` correspond to the *Characteristics of Frequency Spectrum of the FM Wave* slides (`ep_077`–`ep_088`, video timestamps `060m03s`–`070m00s`). From `chunk_07.txt` (`[70:00]`) onward, the audio and video timestamps align (`ep_089` at `070m03s` through `ep_131` at `089m57s`). Every spoken word from `chunk_06.txt`, `chunk_07.txt`, and `chunk_08.txt` is preserved verbatim in chronological order below.

---

## Continuation from Part 2 (60:00–64:14): Deviation Ratio, Percent Modulation Example & Break

### Verbatim Lecture Transcript
**[60:00]** So 'yung maximum, 'pagka ang setup mo ay maximum frequency deviation at saka maximum modulating signal, tapos kinompute mo 'yung modulation index, since parehas silang maximum, 'yan 'yung worst-case scenario. Ano ibig sabihin ng worst-case scenario? Deviation ratio. Okay, deviation ratio. Deviation ratio, or the worst-case scenario na maximum itong modulation index mo. This is... this happens when frequency deviation maximum over $f_m$ maximum: $DR = \frac{\Delta f_{\text{max}}}{f_{m(\text{max})}}$. Ibig sabihin sagad na. 'Di ka pwede mag-go beyond diyan. Bakit? I-o-occupy mo 'yung bandwidth nung ibang istasyon or ibang application. Kaya nga nag-set ng limit, 'di ba? Para hindi ka kakain ng bandwidth ng iba. Okay, so again, dapat kabisado niyo po 'yan.

**[61:06]** So let's have this example. An FM broadcast band has a peak deviation of $\pm 60\text{ kHz}$ for a particular input signal. Determine the percent modulation. So binanggit lang niya 'yung application natin. Application daw natin ay FM broadcast band. Peak deviation of... so peak deviation or 'yung actual na nangyari is $\pm 60\text{ kHz}$ for a particular input signal. Determine $\%m$. 'Yan ang tanong sa atin.

**[61:45]** Now, formula for $\%m$, balikan natin, this is actual over maximum times $100\%$: $\%m = \frac{\Delta f_{\text{actual}}}{\Delta f_{\text{max}}} \times 100\%$. So $\%m$ is equal to actual, 'yun 'yung $60\text{k}$. 'Di ba sa sinabi ko sa inyo, application lang 'yung babanggitin niya, hindi niya bibigay sa inyo 'yung maximum deviation. So dapat kabisado mo. So sa FM, $75\text{ kHz}$ 'yun, times $100\%$. So the percent modulation is equal to $80\%$.

**[62:35]** Okay? May tanong po? So ganoon po 'yun ha, kaya dapat kabisado niyo 'yung application.

**[62:56]** So let's proceed to the next one. So 'yun, nabanggit ko na 'to kanina, deviation ratio or $DR$ or $m_{f(\text{max})}$ happens when maximum allowable frequency deviation and maximum modulating frequency are used in computing the modulation index. Or this is the worst-case modulation index.

**[63:21]** So let's take a look at... Pwede ba tayong mag-5 minutes break before I continue this one kasi medyo mahaba pa ito, ha? Let's have a 5 minutes break muna. Look at the... Pa-thumbs up muna ako kung nandiyan na kayo. Okay ba ang lahat?

**[64:14]** Let's have the following characteristics of FM. So number one: FM has an infinite number of sidebands. 'Di ba sa AM natin ang meron lang $f_c$, tapos $f_c - f_m$, $f_c + f_m$. But in FM [speaker says AM by slip of the tongue], it has infinite number of sidebands. That's the characteristic of FM.

---

## Slide: CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE — Characteristic 2 (`060m03s`–`063m27s`)

**Frames:** `ep_077_start_060m03s.jpg` – `ep_078_start_063m27s.jpg`

![Characteristic 2 of FM Frequency Spectrum with red annotations comparing AM and FM](module-9-frames/ep_077_end_063m03s.jpg)

### Exact Slide Text
- **CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE**
- **2.** The **J coefficients** **eventually decrease** in value as n **increases**, but not in any simple manner.

*(Note: "J coefficients", "decrease", and "increases" are highlighted in yellow. `ep_078_start_063m27s.jpg` shows the clean slide after clearing annotations, with a small pen cursor at the bottom-left.)*

### Diagram Description
The left panel shows a 2×2 grid of four frequency-spectrum bar plots illustrating how FM sidebands change with modulation index $m$:
- **Top-left (`m = 0.5`):** Tall central `carrier` line flanked by 2 pairs of sidebands (inner pair medium, outer pair small).
- **Top-right (`m = 1.0`):** Shorter central `carrier` line flanked by 3 pairs of sidebands.
- **Bottom-left (`m = 2.5`):** Very small `carrier` line near the center, flanked by 5 pairs of sidebands; spacing between adjacent spectral lines is labeled $f_m$.
- **Bottom-right (`m = 4.0`):** Taller `carrier` line again, flanked by 7 pairs of sidebands; horizontal double-headed arrow underneath reads: `Total bandwidth is ~ 2(m + 1)f_m`.

### Handwritten Annotations / Drawings (Red Pen in `ep_077_end_063m03s.jpg`)
- **Top-left (`m = 0.5`):**
  - Circled `m = 0.5` with a horizontal arrow pointing right toward `m = 1.0`.
  - Circled the carrier peak and traced an envelope over the bars; labeled `J_0` at the top, and `J_1`, `J_2` along the left and right sidebands.
- **Top-right (`m = 1.0`):**
  - Circled `m = 1.0`; circled the carrier peak and traced the two sideband lobes; drew a long diagonal arrow from the `m = 0.5` area up to `m = 1.0`.
- **Bottom-left (`m = 2.5`):**
  - Circled `m = 2.5`; drew an upward-curved arrow from `m = 2.5` toward `m = 4.0`.
  - Circled the tiny `carrier` line in the middle and traced envelopes over the left and right sideband groups.
- **Bottom-right (`m = 4.0`):**
  - Circled `m = 4.0`; circled the central `carrier` line and the left and right sideband groups, with a horizontal double-headed line across the spectrum.
- **Top margin above white box:** `J_0` (left) and `freq varying` (above `m = 1.0`).
- **Bottom-left below white box:** Sketched an FM time-domain waveform bounded between $+E_c$ and $-E_c$ (`E_c` above, `-E_c` below), showing constant amplitude and varying frequency.
- **Right side under text #2:**
  - **Time domain AM sketch (top-right under "The J coefficients..."):** Varying-amplitude AM waveform labeled `Time domain` above it.
  - **Frequency domain AM spectrum (middle-right):** Three vertical spectral lines (`f_c - f_m`, `f_c`, `f_c + f_m`) with `E_c` circled above the carrier and `E_c` written to the right; labeled `freq domain` and `AM` at the bottom-right.

### Verbatim Lecture Transcript
**[64:44]** Next one is: the $J$ coefficients eventually decrease in value as $n$ increases, but not in a simple manner. So ma'am, saan nanggaling 'yang $J$ na 'yan? Ba't biglang all of a sudden meron tayong letter $J$? Let's have this given illustration here. So sa AM, ang modulation index natin hindi pwedeng lumagpas ng $100\%$ kasi magkakaroon siya ng overmodulation or distortion. Dapat ganito lang lagi 'yung itsura ng kanyang spectrum: carrier, $f_c - f_m$ at saka $f_c + f_m$, 'yan lang. Ito lang 'yung bandwidth niya. But unlike in FM, that's not the case. So 'yung $m$ mo kapagka $0.5$, ito daw 'yung amplitude ng carrier. 'Di ba ito lagi 'tong $E_c$, tapos $\frac{m E_c}{2}$, $\frac{m E_c}{2}$. So 'yung carrier natin laging constant. Sa frequency domain ha, frequency domain, when we're talking about AM. Sa time domain, 'pag time domain, 'yung AM natin is varying. Kasi 'yung itsura ng AM natin ganyan, 'di ba? 'Yan. So nagva-vary.

**[66:08]** Baliktad sa FM. Sa FM, sa time domain, constant. Constant 'yung $E_c$ at $-E_c$, constant. Dito sa AM, varying. Pagdating naman sa frequency domain—ito frequency domain naman 'tong mga 'to eh, frequency—'yung carrier natin is varying. Malinaw ha, baliktad 'to ha, baliktad kapagka frequency and time domain. So sa AM, ang amplitude niya sa time domain, varying; sa FM, constant. Sa AM, ang kanyang amplitude sa frequency domain ay constant; sa FM, ang frequency niya ay varying [speaker means amplitude of carrier in frequency domain is varying].

**[66:56]** So let's take a look at this one: 'pag modulation index $0.5$, ito 'yung amplitude niya. Ang tawag natin doon sa amplitude ng carrier ay $J_0$. Sa first pair ang tawag natin ay $J_1$. Sa second pair, $J_2$, and so on and so forth. 'Pag naging $1.0$ na from $0.5$, kita niyo dumami 'yung sidebands niya, naging tatlo 'yung pairs. 'Yung carrier lumiit. Kasi 'pag in-add natin lahat 'yung amplitude niyan, dapat constant pa rin. 'Pag in-add natin 'to 'yung amplitude, dapat constant pa rin. From $1.0$ to $2.5$, 'yung carrier mo lalong bumaba, tapos dumami 'yung sidebands. Okay? Again, 'pag in-add natin lahat 'yung amplitude niyan, constant. From $2.5$ to $4.0$, lalong lumaki 'yung bandwidth natin, dumami 'yung sidebands. 'Yung carrier mo ito ulit, tumaas. So in short, hindi predictable 'yung value ni $E_c$ sa frequency modulation. In AM, lagi siyang constant, lagi lang siyang naka-$E_c$. Dito, meron siyang coefficient denoted by $J_0$.

---

## Slide: CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE — Characteristic 3 (`063m30s`–`064m06s`)

**Frames:** `ep_079_start_063m30s.jpg` – `ep_080_start_063m33s.jpg`

![Characteristic 3 symmetrical FM frequency spectrum diagram](module-9-frames/ep_080_start_063m33s.jpg)

### Exact Slide Text
- **CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE**
- **3.** The **sidebands** at equal distances from $f_c$ have **equal amplitudes**, so that the sideband distribution is symmetrical about the carrier frequency.

*(Note: "sidebands" and "equal amplitudes" are highlighted in yellow.)*

### Diagram Description
A chalkboard-style FM spectrum diagram appears on the left in `ep_080_start_063m33s.jpg`:
- Central tall vertical line labeled `Carrier` at $f_c$.
- Left side labeled `Lower side frequencies`: $f_c - f_m$, $f_c - 2f_m$, $f_c - 3f_m$, $f_c - 4f_m$, $f_c - 5f_m$, $f_c - 6f_m$.
- Right side labeled `Upper side frequencies`: $f_c + f_m$, $f_c + 2f_m$, $f_c + 3f_m$, $f_c + 4f_m$, $f_c + 5f_m$, $f_c + 6f_m$.
- Each pair at equal distance $\pm n f_m$ from $f_c$ has identical height, illustrating symmetry about $f_c$.

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript
**[68:15]** So let's continue. Next: the sidebands at equal distances from $f_c$ have equal amplitude, so the sideband distribution is symmetrical. So 'yan, so itong first pair symmetrical, second pair parehas sila ng amplitude, third pair parehas sila ng amplitude, fourth pair parehas sila, fifth pair parehas sila ng amplitude, sixth pair parehas sila. Ito si sixth pair, ito si fifth, and so on and so forth. So symmetrical, equal amplitude.

---

## Slide: CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE — Characteristic 4 (`064m06s`–`065m00s`)

**Frames:** `ep_081_start_064m06s.jpg`, `ep_081_end_064m48s.jpg`, `ep_082_start_065m00s.jpg`

![Characteristic 4 with blue annotations showing mf increases implies J increases](module-9-frames/ep_081_end_064m48s.jpg)

### Exact Slide Text
- **CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE**
- **4.** Looking from the Bessel function, we see, as **mf increases**, so does the value of a particular **J coefficient**.

*(Note: "mf increases" and "J coefficient" are highlighted in yellow. `ep_082_start_065m00s.jpg` shows the slide footer: `PREPARED BY: ENGR. JO-ANN C. VIÑAS` on the bottom-left and `FEU-EAST ASIA COLLEGE / ECE DEPARTMENT / XPRNCOM / 35` on the bottom-right.)*

### Handwritten Annotations / Drawings (Blue Pen in `ep_081_end_064m48s.jpg`)
- Underlined `from the Bessel function, we see, as` and `does the value of a particular`; circled `mf increases` and `J coefficient`.
- Below the text in the center, drew large summary symbols:
  $$\uparrow m_f \quad \uparrow J$$

### Verbatim Lecture Transcript
**[68:53]** Number four: looking from the Bessel function—'di ba meron kayong differential equation tapos meron kayo doong Bessel, 'di ba? So ito 'yun, dito ginagamit 'yun. In the Bessel function table, we see as $m$ increases, so does the value... as $m_f$ increases, so does the $J$ coefficient. So from the Bessel function—sorry ha, medyo maingay lang dito—so looking from the Bessel function, we see as modulation index increases, so does the value of a particular $J$ coefficient. Habang mag-increase daw si modulation index, 'yung coefficient ni $J$ mag-i-increase din. So tingnan natin. So does the value of a particular $J$ coefficient. Not necessarily lahat, but let's check the pattern, pwede ring ganoon.

---

## Slide: TABLE 4-1 — A Table of Bessel Functions of the First Kind (`065m03s`–`067m00s`)

**Frames:** `ep_083_start_065m03s.jpg`

![Table 4-1 A table of Bessel Functions of the first kind](module-9-frames/ep_083_start_065m03s.jpg)

### Exact Slide Text / Table Data
- **TABLE 4-1** A table of Bessel Functions of the first kind
- Columns: $m_f$ (or $n$? left-most column is modulation index $m_f$), followed by $J_0, J_1, J_2, J_3, J_4, J_5, J_6, J_7, J_8, J_9, J_{10}, J_{11}, J_{12}, J_{13}, J_{14}, J_{15}, J_{16}$.
- Key rows visible (left edge slightly cropped):
  - $0.00$: $J_0 = 1.00$, all others `—`
  - $0.25$: $J_0 = 0.98$, $J_1 = 0.12$
  - $0.5$: $J_0 = 0.94$, $J_1 = 0.24$, $J_2 = 0.03$
  - $1.0$: $J_0 = 0.77$, $J_1 = 0.44$, $J_2 = 0.11$, $J_3 = 0.02$
  - $1.5$: $J_0 = 0.51$, $J_1 = 0.56$, $J_2 = 0.23$, $J_3 = 0.06$, $J_4 = 0.01$
  - $2.0$: $J_0 = 0.22$, $J_1 = 0.58$, $J_2 = 0.35$, $J_3 = 0.13$, $J_4 = 0.03$
  - $2.41$: $J_0 = 0$, $J_1 = 0.52$, $J_2 = 0.43$, $J_3 = 0.20$, $J_4 = 0.06$, $J_5 = 0.02$
  - $2.5$: $J_0 = -.05$, $J_1 = 0.50$, $J_2 = 0.45$, $J_3 = 0.22$, $J_4 = 0.07$, $J_5 = 0.02$, $J_6 = 0.01$
  - $3.0$: $J_0 = -.26$, $J_1 = 0.34$, $J_2 = 0.49$, $J_3 = 0.31$, $J_4 = 0.13$, $J_5 = 0.04$, $J_6 = 0.01$
  - $4.0$: $J_0 = -.40$, $J_1 = -.07$, $J_2 = 0.36$, $J_3 = 0.43$, $J_4 = 0.28$, $J_5 = 0.13$, $J_6 = 0.05$, $J_7 = 0.02$
  - $5.0$: $J_0 = -.18$, $J_1 = -.33$, $J_2 = 0.05$, $J_3 = 0.36$, $J_4 = 0.39$, $J_5 = 0.26$, $J_6 = 0.13$, $J_7 = 0.05$, $J_8 = 0.02$
  - $5.53$: $J_0 = 0$, $J_1 = -.34$, $J_2 = -.13$, $J_3 = 0.25$, $J_4 = 0.40$, $J_5 = 0.32$, $J_6 = 0.19$, $J_7 = 0.09$, $J_8 = 0.03$, $J_9 = 0.01$
  - $6.0$: $J_0 = 0.15$, $J_1 = -.28$, $J_2 = -.24$, $J_3 = 0.11$, $J_4 = 0.36$, $J_5 = 0.36$, $J_6 = 0.25$, $J_7 = 0.13$, $J_8 = 0.06$, $J_9 = 0.02$
  - $7.0$: $J_0 = 0.30$, $J_1 = 0.00$, $J_2 = -.30$, $J_3 = -.17$, $J_4 = 0.16$, $J_5 = 0.35$, $J_6 = 0.34$, $J_7 = 0.23$, $J_8 = 0.13$, $J_9 = 0.06$, $J_{10} = 0.02$
  - $8.0$: $J_0 = 0.17$, $J_1 = 0.23$, $J_2 = -.11$, $J_3 = -.29$, $J_4 = -.10$, $J_5 = 0.19$, $J_6 = 0.34$, $J_7 = 0.32$, $J_8 = 0.22$, $J_9 = 0.13$, $J_{10} = 0.06$, $J_{11} = 0.03$
  - $8.65$: $J_0 = 0$, $J_1 = 0.27$, $J_2 = 0.06$, $J_3 = -.24$, $J_4 = -.23$, $J_5 = 0.03$, $J_6 = 0.26$, $J_7 = 0.34$, $J_8 = 0.28$, $J_9 = 0.18$, $J_{10} = 0.10$, $J_{11} = 0.05$, $J_{12} = 0.02$
  - $9.0$: $J_0 = -.09$, $J_1 = 0.25$, $J_2 = 0.14$, $J_3 = -.18$, $J_4 = -.27$, $J_5 = -.06$, $J_6 = 0.20$, $J_7 = 0.33$, $J_8 = 0.31$, $J_9 = 0.21$, $J_{10} = 0.12$, $J_{11} = 0.06$, $J_{12} = 0.03$, $J_{13} = 0.01$
  - $10.0$: $J_0 = -.25$, $J_1 = 0.04$, $J_2 = 0.25$, $J_3 = 0.06$, $J_4 = -.22$, $J_5 = -.23$, $J_6 = -.01$, $J_7 = 0.22$, $J_8 = 0.32$, $J_9 = 0.29$, $J_{10} = 0.21$, $J_{11} = 0.12$, $J_{12} = 0.06$, $J_{13} = 0.03$, $J_{14} = 0.01$
  - $12.0$: $J_0 = 0.05$, $J_1 = -.22$, $J_2 = -.08$, $J_3 = 0.20$, $J_4 = 0.18$, $J_5 = -.07$, $J_6 = -.24$, $J_7 = -.17$, $J_8 = 0.05$, $J_9 = 0.23$, $J_{10} = 0.30$, $J_{11} = 0.27$, $J_{12} = 0.20$, $J_{13} = 0.12$, $J_{14} = 0.07$, $J_{15} = 0.03$, $J_{16} = 0.01$

### Handwritten Annotations / Drawings
- None on `ep_083_start_065m03s.jpg`.

### Verbatim Lecture Transcript
**[69:48]** So ito 'yung Bessel function natin table. So sa Bessel function table, ayan 'yung $n$. Ito 'yung binabanggit nating $J_0$, 'yan 'yung amplitude ni carrier; si $J_1$, first pair; $J_2$, second pair; $J_3$, and so on. Kapag blank po, ibig sabihin walang laman 'yun, 'di ba? So in this case, we have modulation index of... nahatak ba... ayan. We have a modulation index here of $0$, so the $J$ coefficient is $1.0$. In short, wala pang pairs of sideband. Sa $0.25$ na modulation index, $0.98$ 'yung $J_0$ ($J_0$ is the carrier), 'yung first pair ay $0.12$. Pag-increase pa natin sa $0.5$ na modulation index, nadagdagan na naman 'yung pairs, so meron na tayong 1, 2—two pairs na. $1.0$ we have 1, 2, 3. That $n$ is the pairs of sidebands. So in short, habang tumataas ang modulation index, nakikita niyo dumadami 'yung sidebands niya. 'Pag dumami 'yung sideband, 'di lumalaki 'yung bandwidth.

**[71:09]** Ngayon may makikita kayo ditong negative values. Ano 'yung negative values na 'yan? Phase reversal 'yan. 'Di ba 'yung signal natin positive, negative, so ayun 'yung ibig sabihin n'on. Now, there are instances na zero 'yung ating $J$ coefficient or 'yung carrier $J_0$. So nangyari 'yun at modulation index of $2.41$. Another one is at $5.53$, and another $J_0$ is at $8.65$. So this is how we use the Bessel function table. Ngayon during the exam, of course I will be providing the Bessel function table, tapos gagamitin niyo 'yan to solve for the bandwidth requirement.

---

## Slide: CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE — Characteristic 5 (`067m00s`–`068m48s`)

**Frames:** `ep_084_start_067m00s.jpg` – `ep_086_start_068m48s.jpg`

![Characteristic 5 AM vs FM power and bandwidth with blue annotations](module-9-frames/ep_085_end_068m39s.jpg)

### Exact Slide Text
- **CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE**
- **5.** In FM, the **total transmitted power** always **remains constant**, but with *increased depth of modulation* the required *bandwidth is increased*.

*(Note: "total transmitted power" is yellow, "remains constant" is red, "increased depth of modulation" is green, and "bandwidth is increased" is cyan.)*

### Diagram Description
White inset box on the right contains two waveforms stacked vertically:
- **Top waveform:** Amplitude-modulated (AM) wave showing a high-frequency carrier whose peak envelope varies sinusoidally.
- **Bottom waveform:** Oscilloscope-style frequency-modulated (FM) wave showing a modulating sine wave superimposed on a constant-amplitude carrier whose frequency compresses and expands.

### Handwritten Annotations / Drawings (Blue Pen in `ep_085_end_068m39s.jpg`)
- **On waveforms:**
  - Traced over the varying AM envelope on the top waveform.
  - Drew horizontal lines at the top ($+E_c$) and bottom ($-E_c$) of the FM waveform, labeled `E_c` and `-E_c` on the left edge, highlighting constant amplitude.
- **Underlined slide text:** `increased depth of modulation` and `bandwidth`.
- **Bottom-left:**
  $$m_f \uparrow \quad BW \uparrow$$
  (with $m_f$ circled).
- **Bottom-center / right:**
  $$P_T = P_c\left(1 + \frac{m^2}{2}\right) \qquad \frac{E_m}{E_c}$$
  $$P = \frac{V^2}{R} \quad \text{Amp}$$
  (with $P_T$, $m^2/2$, $E_m/E_c$, $P$, and $V^2$ circled/underlined).

### Verbatim Lecture Transcript
**[72:03]** So next characteristic: in FM, the total transmitted power remains constant, but with increased depth of modulation, the required bandwidth is increased. So balikan natin, 'di ba ito 'yung AM? 'Di ba 'yung amplitude nagbabago? Tapos ang total transmitted power in AM is equal to $P_c(1 + m^2 / 2)$ ($P_t = P_c \left(1 + \frac{m^2}{2}\right)$). Now, power formula in circuit is equal to $V^2 / R$ ($P = \frac{V^2}{R}$). $V$ has something to do with the amplitude. Since in AM, 'yung amplitude ay pabago-bago, natural 'yung power pabago-bago. Okay? And itong $m$ na 'to, 'di ba is equal 'yan sa $E_m / E_c$ ($m = \frac{E_m}{E_c}$). Since binabago mo 'to, natural mababago 'yung power kasi nga ayan, pabago-bago 'yung amplitude. But in FM, constant 'yung power mo. Bakit? Eh 'yung amplitude mo constant oh. $+E_c$, $-E_c$, all throughout constant. Right? So kaya since constant 'tong power, walang binago, $E_c$ pa rin siya, constant 'yan. So that's why... that's the characteristic of FM. So ano lang mababago sa FM? So sabi dito: "but with increased depth of modulation, the required bandwidth is increased." Ngayon 'pag in-increase mo daw 'yung $m$ (modulation index), nag-i-increase 'yung bandwidth. Nakita natin 'to kanina, 'di ba, sa Bessel function table. Habang ini-increase natin 'yung $m$, nag-i-increase 'yung bandwidth kasi dumadami 'yung number of sidebands.

---

## Slide: CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE — Characteristic 6 (`068m51s`–`069m18s`)

**Frames:** `ep_087_start_068m51s.jpg`

![Characteristic 6 theoretical infinite bandwidth and FM spectrum examples](module-9-frames/ep_087_start_068m51s.jpg)

### Exact Slide Text
- **CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE**
- **6.** The **theoretical bandwidth** required in FM is **infinite**.

*(Note: "theoretical bandwidth" and "infinite" are highlighted in yellow; left side has a gold router/transmitter icon.)*

### Diagram Description
Two FM frequency spectra centered at $f_c = 500\text{ kHz}$ with $2\text{ kHz}$ sideband spacing:
- **Top spectrum (a):** Frequencies from $492\text{ kHz}$ to $508\text{ kHz}$ (`B = 16 kHz`), with $J$-coefficient amplitudes labeled: $0.51$ at $500$, $0.56$ at $498/502$, $0.23$ at $496/504$, $0.6$ [0.06] at $494/506$, $0.1$ [0.01] at $492/508$.
- **Bottom spectrum (b):** Frequencies from $488\text{ kHz}$ to $512\text{ kHz}$ (`B = 24 kHz`), with amplitudes labeled: $0.26$ at $500$, $0.34$ at $498/502$, $0.49$ at $496/504$, $0.31$ at $494/506$, $0.13$ at $492/508$, $0.4$ [0.04] at $490/510$, $0.1$ [0.01] at $488/512$.

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript
**[73:45]** Next one: the theoretical bandwidth in FM is infinite. Ito 'yung mga $J$ coefficients na sinasabi ko, see? So in this case, $f_c$ is $500$, $0.51$ 'yung kanyang $J_0$, 'yung $J_1$ niya is $0.56$, 'yung $J_2$ is $0.23$, 'yung $J_3$ is $0.6$, 'yung $J_4$ is $0.1$, and so on and so forth. So ganyan ang itsura ng spectrum ng FM. Madami siyang sidebands. Since infinite 'yun, mamaya tingnan natin 'yung paano mag-compute ma'am kung infinite, 'di ba? So there is a way of computing the bandwidth for FM.

---

## Slide: CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE — Characteristic 7 (`069m18s`–`070m00s`)

**Frames:** `ep_088_start_069m18s.jpg` – `ep_088_end_070m00s.jpg`

### Exact Slide Text
- **CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE**
- **7.** In FM, unlike in AM, the **amplitude of the carrier component does not remain constant**. Its J coefficient is $J_o$, which is, of course, a function of $m_f$.

*(Note: "amplitude of the carrier component does not remain constant" is highlighted in yellow.)*

### Handwritten Annotations / Drawings
- None (small pen cursor at bottom-left in `ep_088_end_070m00s.jpg`).

### Verbatim Lecture Transcript
**[74:26]** In FM, unlike AM, the amplitude of the carrier component does not remain constant. So 'yung binanggit ko kanina sa frequency domain. Ito si AM, laging $E_c$ 'to sa AM. Sa FM, pabago-bago, 'di ba? May ganyan siya, o kaya mamaya liliit 'to tapos lalaki 'yung sidebands tapos dadami. 'Yan, so pabago-bago 'yung $J_0$ coefficient natin depende sa case ng modulation index.

---

## Slide: Bessel Function Graph — $J_n(m)$ vs. Modulation Index, $m$ (`070m03s`–`072m06s`)

**Frames:** `ep_089_start_070m03s.jpg`

![Graph of Bessel functions Jn(m) versus Modulation Index m from 0 to 12](module-9-frames/ep_089_start_070m03s.jpg)

### Exact Slide Text / Graph Details
- **Vertical axis:** $J_n(m)$ from $-0.4$ to $+1.0$ in steps of $0.1$.
- **Horizontal axis:** `Modulation Index, m` from $0$ to $12$ in steps of $1$.
- **Plotted curves:** $J_0(m)$, $J_1(m)$, $J_2(m)$, $J_3(m)$, $J_4(m)$, $J_5(m)$, $J_6(m)$, $J_7(m)$, $J_8(m)$ oscillating with decaying amplitude as $m$ increases.
- **Zero crossings of $J_0(m)$:** Near $m \approx 2.41$, $5.53$, $8.65$ (speaker says $8.63$), and $11.79$.

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript
**[70:00]** So ito 'yun. In our graph, meron kang modulation index diyan from 0 going to 12, ito 'yung ating $J_n$, 'di ba? So una, 'pag $J_0$, sabi ko kanina kapag ka $J_0$ at 2.41 ba 'yun? 'Yan, 2.41, 'yung amplitude ng $J_0$ mo is 0. Another one, dito pa siya 'di ba? Ito. At 5.53 ba 'yun, 'no? 0 din siya. Ito pa, isa pa, at 8.63 yata 'to eh. 'Yung table kanina, 8.63. So 'yan 'yung mga $J$ coefficients mo. Pwede siyang mataasan 'no? Modulation, mataas siya, ta's pababa, and so on. 'Yan 'yung sa 'yong $J_0$.

**[70:46]** Next, 'pag ka tiningnan naman natin 'yung $J_1$, ito 'yung $J_1$, so ito rin 'yun. So kukunin natin 'yung intersection, 'di ba? So let's say gusto natin 'yung modulation index 1. Modulation index 1, ang $J_0$ mo, ito. Tapos ang $J_1$ natin, ito 'yung $J_1$, 'di ba? Ta's $J_2$, ito 'yung $J_2$ eh, 'yan. Ito 'yung value ng $J_2$, so kung sa'n sila nag-i-intersect. Tapos $J_3$, meron pa ba? Maliit na lang 'yung $J_3$, 'no? Ito na lang, halos wala na, negligible. Gano'n. Sa modulation index 3 naman, ito, ang value ni $J_1$, whatever it is, 0.3. Ang value ni $J_2$, ito 'yung $J_2$ 'di ba? 'Yun. And so on, and so forth. So gano'n gamitin 'yang graph na 'yan. Malinaw po? Pa-thumbs up kung nakasunod po tayo.

---

## Slide: CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE — Characteristic 8 (`072m06s`–`072m39s`)

**Frames:** `ep_090_start_072m06s.jpg` – `ep_092_start_072m21s.jpg`

### Exact Slide Text
- **CHARACTERISTICS OF FREQUENCY SPECTRUM OF THE FM WAVE**
- **8.** It is possible for the **carrier component** of the FM wave to **disappear completely**. This happens for certain values of the modulation index, called eigenvalues.

*(Note: "carrier component" and "disappear completely" are highlighted in yellow. `ep_090_start_072m06s.jpg` shows thumbs-up reactions on the left; `ep_091`–`ep_092` briefly transition through slide 41 and back to Table 4-1.)*

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript
**[72:10]** Okay. So characteristic number 8: it is possible for the carrier component of the FM wave to disappear completely. This happens for certain values of modulating index called eigenvalues. So nakita na natin 'yun kanina, 'di ba? Na pwede siyang mag-zero, 'yung carrier natin. 'Yan, so these are called eigenvalues. So na-encounter niyo rin 'yan sa Advanced Math, ano? 'Yung eigenvalues.

---

## Slide: BANDWIDTH OF FM — Practical Bandwidth & Carson's Formula (`072m39s`–`073m27s`)

**Frames:** `ep_093_start_072m39s.jpg` – `ep_094_start_072m42s.jpg`

### Exact Slide Text
- **BANDWIDTH OF FM**
- **1.** Practical Bandwidth (using Bessel Functions)
  $$BW = 2f_m \times n$$
  where $n$: Number of Sidebands
- **2.** Carson's Formula
  - The number of sidebands selected should be the minimum number that will result in the transmission of no less than 98% of the total power.
  $$BW = 2(f_m + \delta f) = 2(1 + m_f)f_m$$

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript
**[72:43]** Next is—so now, how do we compute for the bandwidth? So to compute for the bandwidth of FM, we have two methods. We have what we call the exact or the practical bandwidth, and it is calculated as $2 f_m \times n$, where $n$ is the number of sidebands. So sa'n manggagaling 'yung number of sidebands? Gamitin niyo 'yung Bessel function table. Carson's formula is equal to bandwidth times—twice the sum of $f_m$ plus frequency deviation. Or 'pag dinere-derive mo 'yung formula, since modulation index is equal to frequency deviation over $f_m$, so if we are solving this, $m_f + f_m$. So do'n galing 'yung formula na 'yan. Okay po?

---

## Slide: BANDWIDTH OF FM — Narrowband FM & Wideband FM (`073m27s`–`075m00s`)

**Frames:** `ep_095_start_073m27s.jpg` – `ep_095_end_074m57s.jpg`, `ep_096_start_075m00s.jpg`

![Bandwidth of FM Narrowband and Wideband FM with green annotations](module-9-frames/ep_095_end_074m57s.jpg)

### Exact Slide Text
- **BANDWIDTH OF FM**
- **3.** Narrowband FM
  $$BW = 2f_m \quad (m_f < 1 \text{ and } f_m > \delta f)$$
- **4.** Wideband FM
  $$BW = 2\delta f \quad (m_f > 1 \text{ and } f_m < \delta f)$$

### Handwritten Annotations / Drawings (Green Pen in `ep_095_end_074m57s.jpg`)
- **Narrowband FM (top-right):**
  - Boxed $BW = 2f_m$; circled $m_f < 1$ and $f_m > \delta f$.
  - Above/right: $\downarrow m_f$, $\delta f \downarrow \to 0$, $f_m \uparrow$, and $BW = 2(\delta f + f_m)$ with $\delta f$ crossed out pointing to $0$.
- **Wideband FM (bottom-right):**
  - Boxed $BW = 2\delta f$; circled $m_f > 1$ and $f_m < \delta f$.
  - Below/right: $\uparrow m_f = \frac{\delta f \uparrow \uparrow}{f_m \downarrow \downarrow}$ and $BW = 2(f_m + \delta f)$ with $f_m$ crossed out pointing to $0$ and $\delta f$ circled.

### Verbatim Lecture Transcript
**[73:45]** Let's continue. So let's have—another one is narrowband FM and wideband FM. So kailan nangyayari 'yung narrowband FM tsaka wideband FM? Narrowband FM is modulation index is equal to frequency deviation over $f_m$. Since sabi niya 'yung modulation index is very, very small, oh less than 1, so less than 1, very, very small. So ito ay mataas, ito ay mababa din. Since ang formula natin sa Carson's bandwidth is equal to twice frequency deviation plus $f_m$, and if we try to compare, $f_m$ daw is very, very high compared to dito kasi ito small, 'di parang negligible 'to, 'di ba? Ito ay malaki. So dahil negligible 'to, almost zero, ang matitira sa formula ng bandwidth is $2 f_m$. Do'n galing 'yun. Narrowband FM.

**[74:42]** Ngayon 'pag wideband FM naman, modulation index is high, or greater than 1. Again, balikan natin 'yung Carson's formula: twice $f_m$ plus frequency deviation. So since modulation index is equal to frequency deviation over $f_m$, tapos ang condition mataas 'to, 'di mataas din 'to. Ito very, very small, 'di ba? Ito 'yung high. So in short, negligible halos 'yan. Ito mataas. So anong matitira? Ito tsaka 'yung twice frequency deviation for wideband FM. So gano'n ho siya kino-compute.

---

## Slide: FM POWER RELATIONS (`075m03s`–`076m30s`)

**Frames:** `ep_097_start_075m03s.jpg` – `ep_097_end_076m24s.jpg`

![FM Power Relations formulas with green annotations and spectrum sketch](module-9-frames/ep_097_end_076m24s.jpg)

### Exact Slide Text
- **FM POWER RELATIONS**
  $$P_{\text{Trans}} = \frac{E_c^2}{2R}$$
  $$P_C = J_o^2 \times P_{\text{trans}}$$
  $$P_N = J_N^2 \times P_{\text{trans}}$$
  $$P_{\text{total}} = (J_0^2 + 2J_1^2 + 2J_2^2 + 2J_3^2 + \dots) \times P_{\text{trans}}$$

### Handwritten Annotations / Drawings (Green Pen in `ep_097_end_076m24s.jpg`)
- Circled $P_{\text{Trans}} = (E_c^2)/2R$, $P_C = J_o^2 \times P_{\text{trans}}$, and $P_N = J_N^2 \times P_{\text{trans}}$; grouped $P_C$ and $P_N$ with a right brace and three checkmarks ($\checkmark \checkmark \checkmark$).
- Circled $P_{\text{total}}$ and each term inside the parentheses: $J_0^2$, $2J_1^2$, $2J_2^2$, $2J_3^2$, and underlined `...`.
- **Bottom:** Sketched a symmetric frequency spectrum showing a central carrier peak flanked by 3 pairs of sidebands.

### Verbatim Lecture Transcript
**[75:27]** Okay, so let's go to example. So—ah, power muna pala tayo. So sa power, power transmitted, since constant naman 'yung power sa FM, 'di ba? So $\frac{E_c^2}{2R}$ lang 'yan. Kaya lang 'pag ko-compute-in mo 'yung power ng carrier dahil nagbabago, 'di ba, 'yung $J$ coefficients, square mo 'yung $J$ coefficients, multiply mo sa $P_{\text{transmitted}}$. Ito 'yun. So kung gusto mo naman kunin 'yung power ng first pair of sideband, $P_1$, kunin mo 'yung $J$ coefficient niya squared times $P_{\text{transmitted}}$. Pair number 2, edi gawin mo 'tong sub 2 tapos $P_{\text{transmitted}}$. Ngayon 'pag in-add natin 'yung total, ibig sabihin itong carrier, add natin 'yun, plus the first pair, second pair, and so on and so forth. Dapat 'yung makukuha natin dito na summation nitong mga 'to ng carrier tsaka ng lahat ng sidebands, equal siya dito. Okay? So siyempre 'yung carrier, isa lang naman 'yung carrier, center lang eh. 'Yung first pair 'di ba dalawa, 'yung second pair dalawa, 'yung third pair dalawa, and so on and so forth. Si carrier nag-iisa kaya isa lang 'yan. Okay?

---

## Slide: EXAMPLE 4 (`076m30s`–`080m18s`)

**Frames:** `ep_098_start_076m30s.jpg` – `ep_105_end_079m18s.jpg`, `ep_106_start_080m18s.jpg`

![Example 4 initial setup with green annotations](module-9-frames/ep_099_end_077m21s.jpg)

![Table 4-1 Bessel function lookup for Example 4 at mf = 2.0](module-9-frames/ep_101_start_077m30s.jpg)

![Example 4 final solution with Exact Method and Carson's Formula](module-9-frames/ep_105_end_079m18s.jpg)

### Exact Slide Text
- **EXAMPLE 4**
- Determine a bandwidth required to transmit an FM signal with $f_i = 10\text{ kHz}$ and a maximum deviation $\delta f = 20\text{ kHz}$ using Exact Method and Carson's Formula.

*(Note: Background shows a vintage digital clock. In `ep_100`–`ep_104`, the teacher flips back to the Bandwidth of FM slides and Table 4-1 to look up $n$ for $m_f = 2.0$.)*

### Handwritten Annotations / Drawings (Green & Blue Pen across `ep_099_end`–`ep_105_end`)
- **Top-left (green):**
  $$f_m = 10\text{ kHz}$$
  $$\delta f = 20\text{ kHz}$$
- **Top-right (green):**
  $$BW = 2f_m \cdot n$$
  $$m_f = \frac{\delta f}{f_m} = \frac{20\text{ kHz}}{10\text{ kHz}}$$
- **Bottom-left (green):**
  $$m_f = 2.0$$
  $$BW = 2(10\text{ kHz}) \times 3 = \boxed{60\text{ kHz}}$$
- **Table 4-1 (`ep_101`–`ep_102`):** Circled $0.22$ ($J_0$) in the $m_f = 2.0$ row (which has $J_0=0.22$, $J_1=0.58$, $J_2=0.35$, $J_3=0.13$, $J_4=0.03$).
- **Bottom-right (blue, `ep_105_end_079m18s.jpg`):**
  $$BW = 2(\delta f + f_m) = 2(20\text{ kHz} + 10\text{ kHz}) = 60\text{ kHz}$$

### Verbatim Lecture Transcript
**[76:54]** Let's have an example. Determine the bandwidth required to transmit an FM signal if $f_i$, 'pag sinabi mong $f_i$, 'yun 'yung $f_m$ natin, $10\text{ kHz}$, and a maximum deviation of $20\text{ kHz}$. Using exact, so may sinabi siya, and Carson's. So using exact, $\text{bandwidth} = 2 f_m \times n$. Dapat malaman natin 'yung $n$. Malalaman lang natin 'yan 'pag alam mo 'yung modulation index. Modulation index is equal to frequency deviation over $f_m$. Frequency deviation is given, $20\text{ kHz}$, over $f_m$, $10\text{ kHz}$. In short, kailangan natin 'yung number of pairs of sideband for a modulation index of 2. So balikan natin, 'di ba? Balikan natin 'yung 2.0. Ilang pairs of sidebands ba 'yung 2.0? 'Yan. So 2.0 base dito, ito 'yung first, 'yung $J_0$, 1, 2, 3, 4. So four pairs. Four pairs. Saglit lang ha.

**[78:50]** Okay, so base dito we have first pair, second pair, third pair. So $n = 3$, 'no? Kaya—so let's continue. Tandaan ko lang. Kino-compute natin. 'Yan, so three pairs. The bandwidth is equal to $2 f_m$, which is $10\text{ kHz}$, tapos $n$, times $n$, 'yung $n$ natin ay 3 pairs. In short, $20\text{k} \times 3 = 60\text{ kHz}$ bandwidth requirement for FM. 'Yan, $60\text{ kHz}$ ang kailangan natin.

**[79:23]** Next, using Carson's formula. So sa Carson's formula naman, $\text{bandwidth} = 2(\Delta f + f_m)$. So given na ulit: twice, frequency deviation is $20\text{k}$, plus $10\text{k}$ na $f_m$, and this will give you $20 + 10 = 30 \times 2 = 60\text{ kHz}$ din, ano? So using exact formula and using Carson's formula, we have $60\text{ kHz}$. Kung AM ginamit natin, 'di ba ita-times 2 lang natin 'to, $20\text{ kHz}$ lang. Pero since we're talking about FM—sorry, since we're talking about FM... Nadidinig? So sorry ha, medyo maingay lang talaga dito eh. So we're talking about bandwidth na $60\text{ kHz}$, na bandwidth using exact and using Carson's, and using exact. So three times the bandwidth ng AM, kasi 'pag AM nga gagamitin natin ito lang 'no, ta-times 2 lang natin. So that's the trade-off. Mas maganda 'yung quality...

**[80:00]** ...ng signal, pero ang trade-off is greater bandwidth. Nakasunod po tayo?

---

## Slide: EXAMPLE 5 (`080m27s`–`081m51s`)

**Frames:** `ep_108_start_080m27s.jpg` – `ep_112_start_081m27s.jpg`

### Exact Slide Text
- **EXAMPLE 5**
- What is the bandwidth required for an FM signal in which the modulating frequency is $3\text{ kHz}$ and the maximum deviation is $10\text{ kHz}$? Use Carson's Formula.

### Handwritten Annotations / Drawings & Chat Popups
- None on the slide.
- **Zoom Chat Popups:**
  - `ep_109` (`080m45s`–`081m00s`): `From BERNARDO, YUAN KHERBY L. to everyone: 26 kjz` (typo in unit `kjz`).
  - `ep_110` (`081m12s`): `From CRESENCIO, Christopher James to everyone: 26kHz`.

### Verbatim Lecture Transcript
**[80:14]** Okay. So now, it's your turn, so fastest finger tayo ngayon. Ito, burahin ko lang ito. So for our next example, ay sorry. Okay. So given: what is the bandwidth required for an FM signal in which the modulating frequency is $3\text{ kHz}$ and the maximum deviation is $10\text{ kHz}$? Use Carson's formula. So Carson's, fastest time.

**[81:28]** I see. Ano ba ang ating... So the answer for... since ang sabi ko dito ay Carson's, ano, the answer is $26\text{ kHz}$. So sino 'yung unang nakakuha? Kay Christine, 'no? Kasi typo error si ano... ay hindi na, wrong unit ba? Kaya pala sa... sige, good.

---

## Slide: EXAMPLE 6 (`081m51s`–`087m54s`)

**Frames:** `ep_113_start_081m51s.jpg` – `ep_122_start_085m12s.jpg`

### Exact Slide Text
- **EXAMPLE 6**
- An FM signal, $2000 \sin(2\pi \times 10^8 t + 2 \sin \pi \times 10^4 t)$, is applied to a $50\,\Omega$ antenna. Determine:
  - **a)** The carrier frequency
  - **b)** The transmitted power
  - **c)** $m_f$
  - **d)** $f_m$
  - **e)** Bandwidth (by two methods)
  - **f)** Power in the largest and smallest sidebands

*(Note: Left side shows a yellow octagon with a prohibited/circle-slash icon; speaker says "$500\text{ }\Omega$" verbally while the slide text reads "$50\,\Omega$".)*

### Handwritten Annotations / Drawings & Chat Popups
- None on the slide.
- **Zoom Chat Popups:**
  - `ep_114` (`082m45s`): `From 2-3 SULLIVAN, LOUIS PHILIPPE S. to everyone: E. 40kHz`
  - `ep_115` (`083m12s`): `From Vhon Ryan Plandez to everyone: b. 40 kW`
  - `ep_117` (`083m27s`): `From 2-3 SULLIVAN, LOUIS PHILIPPE S. to everyone: F. 72W`
  - `ep_119` (`084m18s`): `From BERNARDO, YUAN KHERBY L. to everyone: f. largest - 13.46kW, smallest - 72W`
  - `ep_120` (`084m33s`): `From VIRTUDEZ, DOMINIC F. to everyone: f. 13.304 kW (largest), 46.24 W (smallest)`
  - `ep_121` (`085m00s`): `From Jo-Ann Magsumbol to everyone: ---------`

### Verbatim Lecture Transcript
**[82:01]** So next, example number 6. So ito lagay niyo kung letter A, letter B, letter C, or letter F 'yung sino-solve niyo, ha. Given an FM signal $2000 \sin(2\pi \times 10^8 t + 2 \sin(\pi \times 10^4 t))$ is applied to $500\text{ }\Omega$ antenna, determine the carrier frequency, transmitted power, modulation index, FM, bandwidth (may two methods), etcetera, etcetera.

**[85:44]** Okay, let me check. So let's check the $f_c$. $f_c$ is $1000\text{ MHz}$? Teka lang, lalagyan ko muna pala ng ano... 'di ba? Madali? $100$ pala yata 'yun. Mali yata ako rito. $100\text{ MHz}$, so asan na 'yun? Dapat tama 'yung ano, 'di ba? 'Yung unit, 'no? Tama ba si... si Kayabyab? Tapos... kilowatts. Ay, tama ba si ano? Nauna si... Paki-check ha. President, paki-check baka mamaya nami-miss out ako. Ay, nauna pala 'tong... Hindi, $40\text{ kW}$ sagot niya. Teka lang, letter... letter E... letter E, 'no, $40\text{ kHz}$.

**[87:16]** Mabatas 'yung isa... $5\text{ kHz}$ FM. Okay. Si C, tama naman 'to, 2. Nandito na agad. So si Christine... tapos... exact 30. So this is correct. Okay. 'Yan. And then $40\text{ kW}$... 'yung largest... largest ba 'yun? $13.\text{something}$ din. $P_T$ 'yung $40\text{ kW}$, and $9$ $P_T$... The smallest... hindi nila hinahanap na natin... $72$... 'Yung power in the largest sideband, $13.\text{something}$... 'Yan, okay, ayan $13.46$ oh, nakita mo 'to? And the smallest, it's... $13.46$ to $16$... $16$. $13.6$ and so... okay, correct. 'Yan, so tinumbs up ko naman, pakitingnan na lang.

---

## Slide: EXAMPLE 7 (`087m54s`–`088m00s`)

**Frames:** `ep_123_start_087m54s.jpg`

### Exact Slide Text
- **EXAMPLE 7**
- For an FM modulator with a peak frequency deviation $\delta f = 10\text{ kHz}$, a modulating-signal frequency $f_m = 10\text{ kHz}$, $V_c = 10\text{ V}$, and a $500\text{-kHz}$ carrier, determine:
  - **a)** Actual minimum bandwidth from the Bessel function table
  - **b)** Approximate minimum [bandwidth...]

*(Note: Slide was flashed briefly and skipped in the lecture.)*

### Handwritten Annotations / Drawings
- None.

---

## Slide: EXAMPLE 8 (`088m00s`–`088m21s`)

**Frames:** `ep_124_start_088m00s.jpg` – `ep_125_start_088m03s.jpg`

### Exact Slide Text
- **EXAMPLE 8**
- An FM transmitter has a power of $10\text{ W}$. If the index of modulation is $1.0$, determine the power in the various frequency components of the signal.

### Handwritten Annotations / Drawings
- None.

---

## Slide: EXAMPLE 9 (`088m21s`–`088m33s`)

**Frames:** `ep_126_start_088m21s.jpg` – `ep_127_start_088m24s.jpg`

### Exact Slide Text
- **EXAMPLE 9**
  1. Determine the permissible range in maximum modulation index for commercial FM that has $30\text{ Hz}$ to $15\text{ kHz}$ modulating frequencies.
  2. Repeat for a narrowband system that allows a maximum deviation of $10\text{ kHz}$ and $100\text{ Hz}$ to $3\text{-kHz}$ modulating frequencies.

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript (covering Examples 8 & 9)
**[88:58]** So next example, so fastest finger tayo ulit. Skip ko 'to. Tayo sa susunod. An FM transmitter has a power of $10\text{ W}$. If the index of modulation is $1.0$, determine the power in the various frequency... Ay, hindi niyo pa lang... kasi wala tayong table. So i-ano na lang natin 'to. Ibigay ko na lang 'to as part ng seatwork itong number na 'to, ha. And also with this one. Paki-screenshot. So that pwede i-ano lang niyo naman 'to.

---

## Slide: CARRIER SWING (`088m33s`–`089m00s`)

**Frames:** `ep_128_start_088m33s.jpg`, `ep_128_end_088m36s.jpg`, `ep_129_start_088m48s.jpg`

![Carrier Swing waveform diagram showing Tmax and frequency variation](module-9-frames/ep_129_start_088m48s.jpg)

### Exact Slide Text
- **CARRIER SWING** (`ep_128`)
  - the **total variation in frequency** from the lowest to the highest
  $$C.S. = f_{\max} - f_{\min}$$
  $$C.S. = 2\,\delta f$$

### Diagram Description (`ep_129_start_088m48s.jpg`)
- Shows a white box with two overlapping sine-like cycles of different periods:
  - Dashed vertical lines mark the widest cycle at the top labeled $T_{\max}$ (corresponding to $f_{\min}$).
  - The narrower cycle's period at the bottom is labeled $T_{\min}$ (partially cropped, corresponding to $f_{\max}$).

### Handwritten Annotations / Drawings
- None.

### Verbatim Lecture Transcript
**[89:20]** Okay, so let's go to carrier swing. So carrier swing is the total variation from the lowest to the highest, which is ito 'yung pinakita ko kanina, 'yung $f_{\max} - f_{\min}$ or equal to twice the frequency deviation. So ito rin 'yung carrier swing na pinakita natin kanina: when period is maximum, $f_{\min}$ 'yun; when period is minimum, then $f_{\max}$ 'yun.

---

## Slide: EXAMPLE 10 (`089m00s`–`089m57s+`)

**Frames:** `ep_130_start_089m00s.jpg`, `ep_130_end_089m54s.jpg`, `ep_131_start_089m57s.jpg`

![Example 10 Carrier Swing problem with blue annotations](module-9-frames/ep_130_end_089m54s.jpg)

### Exact Slide Text
- **EXAMPLE 10**
- ECE BOARD EXAM March 1996
- The carrier swing necessary provide $80\%$ modulation in the FM broadcasting band is `______________`.

*(Note: Left side shows a gold portable radio icon.)*

### Handwritten Annotations / Drawings (Blue Pen in `ep_130_end_089m54s.jpg` & `ep_131_start_089m57s.jpg`)
- **Top-left:** Wrote $CS = 2\,\delta f$.
- **Middle-right:** Circled `carrier swing` in the problem statement and partially circled `80%` on the right.
- **Zoom Chat Popup (`ep_131_start_089m57s.jpg`):** `From VIRTUDEZ, DOMINIC F. to everyone: 120 kHz`.

### Verbatim Lecture Transcript
**[89:20 cont.]** Example, medyo luma na 'to: the carrier swing necessary to provide 80% modulation in the FM broadcasting band. So again, ayan 'yung sinasabi kong hindi binibigay, 'di ba, 'yung value. So kailangan mong alam 'yung mga details for FM broadcasting. Sige, fastest finger tayo, so what's the carrier swing for this?

**[89:50]** Okay, nasundan po ba? Or ako na lang magso-solve nito? Pwede naman, ako na lang mag-solve. So carrier swing: carrier swing is equal to twice frequency deviation, 'di ba? And since ang given dito ay 80%, ibig sabihin percent M 'yung pinag-uusapan...

---

# Module 9: FM Theory — Part 4 (90:00–111:00)

---

## [90:00–90:36] Slide: EXAMPLE 10 (ECE Board Exam March 1996)

### Slide Content
- **Title:** `EXAMPLE 10`
- **Subtitle:** `ECE BOARD EXAM March 1996`
- **Problem Statement:**
  > The carrier swing necessary provide 80% modulation in the FM broadcasting band is \_\_\_\_\_\_\_\_\_\_.
- **Visuals:** Yellow radio receiver icon with telescoping antenna on the left; Polytechnic University of the Philippines (PUP 1904) seal watermark in the center.

### Teacher's Handwritten Annotations (`ep_132_end_090m33s.jpg`)
Written in blue digital ink:
- Circled the words **"carrier swing"** in the problem statement.
- **Top left (above the radio icon):**
  $$CS = 2\delta f =$$
  $$\delta f = 60\text{ kHz}$$
  $$\underline{CS = 120\text{ kHz}}$$
- **Bottom right (below the problem statement):**
  $$\%M = \frac{\delta f_{\text{actual}}}{\delta f_{\max}} \times 100\%$$
  $$80\% = \frac{\delta f_{\text{actual}}}{75\text{ kHz}} \times 100\%$$

![Example 10 handwritten derivation](module-9-frames/ep_132_end_090m33s.jpg)

### Verbatim Lecture
**[90:00]**
...natin, ano? So $\%m = \frac{\text{actual}}{\text{maximum}} \times 100\%$. And since given 'to, $80\%$, tapos 'yung actual 'yung hindi natin alam, 'di ba? Tapos 'yung maximum ay $75\text{ kHz} \times 100\%$, and this will give us a carrier—type frequency deviation of $60\text{ kHz}$. Therefore, $\text{carrier swing} = 120$. So 'yan 'yung sagot natin. Okay?

---

## [90:39–93:15] Slide: EXAMPLE 11

### Slide Content
- **Title:** `EXAMPLE 11`
- **Problem Statement:**
  > A 107.6 MHz carrier is frequency modulated by a 7kHz sine wave. The resultant has a frequency deviation of 50 kHz.
  >
  > Determine:
  > a) Carrier swing (C.S.)
  > b) $f_{\max}$ and $f_{\min}$
  > c) Modulation index ($m_f$)
- **Visuals:** Yellow fingerprint icon on the left ("fastest finger" recitation); PUP 1904 seal watermark in the center.
- **On-Screen Chat Popups Observed:**
  - `1BSECEMATH103 | Cayabyab, Precious to everyone`: `a. 100kHz`
  - `Jo-Ann Magsumbol to everyone`: `------`

### Teacher's Handwritten Annotations (`ep_138_end_093m15s.jpg`)
Written in blue digital ink:
- **In the problem statement:** Circled `107.6 MHz`, circled `7kHz`, and underlined `50 kHz`.
- **Top left (above/over the fingerprint icon):**
  $$f_c = 107.6\text{ MHz}$$ (circled $f_c$)
  $$f_m = 7\text{ kHz}$$
  $$\delta f = 50\text{ kHz}$$ (circled $\delta f$)
- **Right of item a):**
  $$= 100\text{ kHz}$$
- **Bottom left (for item b):**
  $$f_{\min} = 107.55\text{ MHz}$$ (crossed out initial $f_{\max}$ slip and corrected to $f_{\min}$)
  $$f_{\max} = 107.65\text{ MHz}$$
- **Bottom right (for item c):**
  $$m_f = \frac{\delta f}{f_m} = \frac{50\text{k}}{7\text{k}}$$
  $$m_f = 7.14$$

![Example 11 handwritten derivation](module-9-frames/ep_138_end_093m15s.jpg)

### Verbatim Lecture
**[90:36]**
Next one, let's proceed to the next. So example number 11. So ayan, sige, fastest finger tayo dito. 'Yan madali-dali 'to ha. Madali-dali ito. Letter A, letter B. 'Yung B dalawa 'yung sagot ha, kasi madali lang naman eh. Ta's modulating window. Pakilagay ang sagot.

**[92:25]**
Okay, let's check. So may mga sagot na. Okay na ba 'to? Let's see. So the question is... Ito 'yung carrier natin, $107.6\text{ MHz}$. Tapos $7\text{k}$, 'yan 'yung $f_m$. And then deviation is equal to $50\text{k}$, 'no? Carrier swing ita-times 2 ko 'to, so this is $100\text{ kHz}$, 'no? $f_{\max}$, ito tsaka ito, plus-minus, 'no? So $f_{\max}$ is equal to $107.55$, ano? $55\text{ MHz}$. Tapos 'yung minimum—ay sorry, minimum 'to, kasi minus eh. Maximum is $107.65\text{ MHz}$. Modulation index: $\text{modulation index} = \frac{\text{frequency deviation}}{f_m}$. So this will be $50\text{ kHz} / 7\text{ kHz}$. So $\text{modulation index} = 7.14$. So let's see sino 'yung mga nakakuha ng tamang sagot. $100\text{ kHz}$... tapos... Bayonas, letter C... and this is also correct. Okay. Okay, let's proceed to the next example. Clear natin 'to. May good—the next, teka lang. Burahin ko lang ulit, okay.

---

## [93:18–94:48] Slide: EXAMPLE 12

### Slide Content
- **Title:** `EXAMPLE 12`
- **Problem Statement:**
  > What is the mf of an FM signal having a CS of 100 kHz when the modulating signal has a frequency of 8kHz.
- **Visuals:** Yellow wireless router/transmitter icon with radiating waves on the left; PUP 1904 seal watermark in the center.
- **On-Screen Chat Popups Observed:**
  - `Navayra, Eliseo H. to everyone`: `6.25`
  - `2-3_Cacatian, Christien Jofferson O. to everyone`: `6.25`

### Teacher's Handwritten Annotations (`ep_144_end_094m36s.jpg`)
Written in blue digital ink across the left and bottom of the slide:
- **Top left:**
  $$CS = 2\delta f$$ (with $\delta f$ circled)
  $$100\text{ kHz} = 2\delta f$$
  $$\delta f = 50\text{ kHz}$$
- **Bottom:**
  $$m_f = \frac{\delta f}{f_m} = \frac{50\text{ kHz}}{8\text{ kHz}} = \underline{\underline{6.25}}$$ (double-underlined final answer)

![Example 12 handwritten derivation](module-9-frames/ep_144_end_094m36s.jpg)

### Verbatim Lecture
**[94:57]** *(note: audio chunk timestamps drift ~1.5–2.5 min ahead of video frames here)*
So: what is the modulation index of an FM signal having a carrier swing of $100\text{ kHz}$ and the modulating signal has a frequency of $8\text{k}$? Modulation index.

**[96:24]**
Okay, so the answer is $6.25$. I-solve muna natin dapat 'yung ano, 'di ba, frequency deviation. Since ang given dito ay carrier swing: $\text{carrier swing} = 2\Delta f$. Ito 'yung sino-solve natin: $100\text{ kHz} = 2\Delta f$. So $\Delta f = 50\text{ kHz}$. Ngayon ma-solve na natin 'yung modulation index: $\frac{\text{frequency deviation}}{f_m}$. This is $50\text{k} / f_m$ of $8\text{k}$. And this will give us $6.25$ unitless, 'di ba? Okay?

---

## [94:51–95:18] Slide: FREQUENCY SWING

### Slide Content
- **Title:** `FREQUENCY SWING`
- **Equation:**
  $$F.S. = \pm \delta f_{\text{actual}}$$
- **Visuals:** Yellow wind chime icon on the left; PUP 1904 seal watermark in the center.

### Teacher's Handwritten Annotations (`ep_148_start_095m06s.jpg`)
- **Bottom center-left (in blue digital ink, later erased in `ep_148_end_095m18s.jpg`):** A small sketch of a horizontal axis with a vertical axis and a sine-like/pulse deviation curve showing positive deviation (`\delta f`) above the resting carrier frequency line and negative deviation below it.

![Frequency Swing handwritten sketch](module-9-frames/ep_148_start_095m06s.jpg)

### Verbatim Lecture
**[97:13]**
Tingnan ko kung meron pang isa. Let me... Lagyan natin ng boundary, let's see kung meron pang another question. Okay, so let's go to frequency swing. So frequency swing—si carrier swing, twice frequency deviation. Si frequency swing naman, ginamit lang natin 'yung positive-negative of the actual. 'Di ba do'n sa drawing, ito 'yung positive deviation, ito 'yung negative deviation. So si carrier swing binilang natin silang dalawa. Sa frequency swing, you just write $\pm$. 'Yun lang 'yung difference. Eh after all, it's the frequency that's swinging between those values.

---

## [95:21–96:48] Slide: FREQUENCY MODULATION ADVANTAGES (Overview)

### Slide Content
- **Title:** `FREQUENCY MODULATION ADVANTAGES`
- **List:**
  1. Better noise immunity
  2. Noise performance and signal-to-noise improvement
  3. Rejection of interfering signals because of the capture effect
  4. Better power utilization and efficiency
- **Visuals:** Yellow concentric signal-wave arcs icon on the left; PUP 1904 seal watermark in the center.

### Verbatim Lecture
**[97:59]**
So, let's take a look at the advantages of FM. Number 1: better noise immunity. Bakit better noise immunity? Kasi 'yung information mo contained in the frequency deviation or change, 'di ba ganyan? So 'yung information nakakarga dito sa frequency, and we know that noise is amplitude variation. So mas maganda siya, 'di ba? Kasi nga nasa frequency. Noise performance and signal-to-noise ratio improvement. Since better noise immunity, so ang effect, better signal-to-noise ratio. And then we also have what we call rejection of interfering signal because of capture effect. So meron siyang tinatawag na capture effect. Anong ibig sabihin ng capture effect? 'Yung signal ng FM nagla-lock siya sa mas malakas na signal. 'Yun 'yung ipi-pick up niya. 'Pag mahinang signal hindi niya ipi-pick up. So kung noise 'yun na mahina, hindi niya ipi-pick up. And better power utilization and efficiency. So bakit better power utilization? Kasi nga constant 'yung power, 'di ba? Unlike in AM, two-thirds of the total transmitted power wasted in the carrier. Ito, nayu-utilize niya. And better efficiency. Bakit? Kasi ang ginagamit niyang amplifier is Class C. And Class C mataas 'yung efficiency, nasa $80\%$. Unlike in AM 'di ba meron tayong linear at tsaka non-linear. Mababa 'yung ano dito, 'yung efficiency niya.

---

## [96:51–97:00] Slide: NOISE IMMUNITY

### Slide Content
- **Title:** `NOISE IMMUNITY`
- **Body Text:**
  > The noise immunity value gives meaning to the ability of the interface to withstand externally coupled noise without corruption of the perceived logic signal.
- **Footer Citation (yellow):** `Source: Peter Wilson, in The Circuit Designer's Companion (Fourth Edition), 201...`
- **Visuals:** Yellow concentric signal-wave arcs icon on the left; PUP 1904 seal watermark in the center.

---

## [97:03–97:36] Slide: LIMITER

### Slide Content
- **Title:** `LIMITER`
- **Body Text:**
  > Limiter circuit is used in FM receiver **to remove the noise present** in the peaks of the received signal and **to remove any amplitude variation** in the received signal; the output of the limiter has constant amplitude.
- **Visuals:** Yellow concentric signal-wave arcs icon on the left; green-to-blue gradient background with PUP 1904 seal watermark.

---

## [97:39–98:15] Slide: NOISE SUPPRESSION

### Slide Content
- **Title:** `NOISE SUPPRESSION`
- **Diagram (`ep_152_start_097m39s.jpg`):**
  - **Top Path (FM):** An FM modulated waveform with constant amplitude except for a sharp noise spike near the left $\rightarrow$ black arrow $\rightarrow$ block labeled **`FM limiter and detector`** $\rightarrow$ black arrow $\rightarrow$ oscilloscope-style grid showing a **clean recovered sine wave** (noise spike completely removed).
  - **Bottom Path (AM):** An AM modulated waveform with varying envelope and a sharp noise spike near the left $\rightarrow$ black arrow $\rightarrow$ block labeled **`AM detector`** $\rightarrow$ black arrow $\rightarrow$ oscilloscope-style grid showing a **recovered sine wave with the sharp noise spike still present** on its positive peak.

![Noise Suppression comparison between FM limiter/detector and AM detector](module-9-frames/ep_152_start_097m39s.jpg)

### Verbatim Lecture
**[99:38]**
Next. So noise immunity, so nabanggit ko na 'to, noise... Ah, "the noise immunity value gives meaning to the ability to the interface to withstand external coupled noise without corruption of the perceived logic signal." And also, in FM meron tayong tinatawag na limiter. Itong limiter na 'to na-encounter niyo 'to kay Electronics 1, kay Ma'am Noriega. 'Yung clipper. So clipper, kini-clip off niya 'yung portion ng amplitude na unwanted. Kaya tinawag din siyang limiter kasi nga nili-limit niya, nagse-set siya ng threshold. So limiter circuit is used in FM receiver to remove noise present in the peaks of the received signal and to remove any amplitude variation in the received signal. The output of the limiter has constant amplitude. 'Yan. In this case, ito 'yung portion ng noise. FM 'yung ginamit nating theory. Since tatanggalin niya 'yung mga sobra, ito 'yung na-recover niyang signal, malinis. Sa AM ito 'yung noise. Eh wala naman siyang limiter, so dinikode niya or tinanggal niya 'yung signal, so kasama 'yung noise sa kanyang na-recover na signal. In short, in FM meron tayong noise suppression, sa AM wala. Kaya 'pag nakikinig kayo ng radyo, AM 'di ba, pati 'yung background na noise nare-receive, sa FM hindi.

---

## [98:18–99:00] Slide: CAPTURE EFFECT

### Slide Content
- **Title:** `CAPTURE EFFECT`
- **Body Text:**
  > Refers to the case of **two co-channel or adjacent channel** FM signals **being received at the same time** by an FM receiver.
  >
  > Causes the receiver to **lock on the stronger signal** by suppressing the weaker but can fluctuate back and forth when the two are nearly equal.
- **Diagram (`ep_154_start_098m21s.jpg`):**
  - White panel on the right showing two radio broadcast towers transmitting at the same frequency (`90.9 MHz`):
    - Left tower: **`Washington DC 90.9 MHz`**
    - Right tower: **`Baltimore 90.9 MHz`**
  - Between the two towers is a vintage convertible car driving between the two coverage areas, illustrating how a moving FM receiver locks onto whichever co-channel signal is stronger.

![Capture Effect illustration with Washington DC and Baltimore 90.9 MHz towers](module-9-frames/ep_154_start_098m21s.jpg)

---

## [99:03–100:24] Slide: FREQUENCY MODULATION ADVANTAGES — a. Guard Band

### Slide Content
- **Title:** `FREQUENCY MODULATION ADVANTAGES`
- **Body Text (right side):**
  > a. Standard frequency allocations provide a **guard band** between commercial FM stations, thus, there is **less adjacent interference** than in AM.
- **Diagrams (`ep_155_start_099m03s.jpg`, left white panel):**
  - **Top Diagram:** Two adjacent `200 kHz` FM channel allocations side by side (`Carrier 1` and `Carrier 2`), each showing `-75 kHz` and `+75 kHz` deviation limits inside the `200 kHz` channel, leaving `25 kHz` guard bands on each side.
  - **Bottom Diagram:** Three stations (`Station 1`, `Station 2`, `Station 3`) separated by regions labeled **`Not assigned in this area`**. `Station 2` is dimensioned as **`200`** total width, **`150`** active modulation width, and **`25`** guard bands on both the left and right edges.

![FM Guard Band and 200 kHz channel allocation diagram](module-9-frames/ep_155_start_099m03s.jpg)

### Verbatim Lecture
**[101:28]** *(chunk_09)*
Next is 'yung capture effect nga. So "two co-channel or adjacent channel FM signals being received at the same time by the FM receiver. It causes the receiver to lock onto the stronger signal." Kaya pansin niyo 'di ba sa FM station, minsan kapag—lalo na kapag moving 'yung vehicle ta's nakikinig ng radyo, ta's 'pag lumipat ka ng location, from one channel... ng location particularly, nagsu-swing 'yung signal. So kung sa'n 'yung mas malakas, do'n siya magpi-pick up. Tapos nagkakaroon din ng frequency reuse. So 'yun nga, 'yung FM station sa Baguio iba dito sa FM station sa Manila, kasi nga meron siyang tinatawag na frequency reuse din. And so sa FM, since ang sabi natin kanina ang maximum frequency deviation niya ay $\pm 75$. So reference natin 'to. Bakit naging $200\text{ kHz}$ 'yung allocated na bandwidth? Kasi meron pa siyang extrang $25$ diyan. Ang tawag do'n sa $25\text{ kHz}$ na 'yun ay guard band. 'Di ba sa AM, ganyan lang siya? Sa FM meron pa siyang extra dito para mapo-protect niya 'yung signal na hindi talaga siya magko-cause ng interference sa adjacent. Kaya ang total bandwidth per—tawag dito—per station, or per—'yan, per station, is $200\text{ kHz}$. $75 + 75 = 150$, ta's 'yung guard band niya na $200$... ay na $25$, kaya a total of $200$. So ito si station 1, kaya ang increment, kita niyo 'di ba sa FM, si $90.7$, ta's ang susunod sa kanya is $91.5$...

**[100:00]** *(chunk_10)*
ay ito ay equal sa $800\text{ kHz}$ or $0.8\text{ MHz}$. In short meron diyang four channel, four stations na separation or four channels separation per station, four channels. And then...

---

## [100:27–100:42] Slide: FREQUENCY MODULATION ADVANTAGES — b. VHF and UHF Operation

### Slide Content
- **Title:** `FREQUENCY MODULATION ADVANTAGES`
- **Body Text:**
  > b. FM broadcasts operate in the upper VHF and UHF frequency ranges, at which there happens to be **less noise** than in the MF and HF ranges.
- **Visuals:** Yellow broadcast tower icon with radiating waves on the left; PUP 1904 seal watermark in the center.

---

## [100:45–101:00] Slide: FREQUENCY MODULATION ADVANTAGES — c. Line-of-Sight Propagation

### Slide Content
- **Title:** `FREQUENCY MODULATION ADVANTAGES`
- **Body Text (left side):**
  > c. At the FM broadcast frequencies, the space wave is used for propagation, so that the **radius of operation is limited** to slightly more than line of sight.
- **Diagram (`ep_157_start_100m45s.jpg`, right white panel):**
  - Caption: **`Line-of-Sight (LOS) Propagation (Above 30 MHz)`**
  - Shows a curved **`Earth`** surface with a **`Transmit antenna`** on a **`Tower`** on the left and a **`Receive antenna`** on a tower on the right, with a straight horizontal arrow labeled **`Signal propagation`** passing just above the Earth's curvature.

![Line-of-Sight (LOS) Propagation diagram above 30 MHz](module-9-frames/ep_157_start_100m45s.jpg)

### Verbatim Lecture
**[100:25]**
Next is FM broadcast operate in the VHF and UHF, so we know that. Frequency ranges at which there happens to be less noise than in the MF and HF ranges. Syempre 'yung mga industrial noise 'di ba, nasa range ng AM. And radius of operation is limited, line-of-sight ang operation ni AM 'di ba? Kaya nga 'yung mga tower ng, tawag dito, ng Globe, ng Smart ay nasa itaas ng mga building kasi nga line-of-sight dapat.

---

## [101:03–101:33] Slide: FREQUENCY MODULATION DISADVANTAGES

### Slide Content
- **Title:** `FREQUENCY MODULATION DISADVANTAGES`
- **List:**
  1. Wider bandwidth
  2. Complex circuit and costly
  3. Limited to LOS
- **Visuals:** Green-to-blue gradient background with PUP 1904 seal watermark.

### Verbatim Lecture
**[101:02]**
And then disadvantages: greater bandwidth or wider bandwidth, which is nakita natin kung sa example natin kanina $60\text{ kHz}$ 'yung bandwidth kapag FM, 'pag AM $20\text{ kHz}$ lang. Complex circuit and costly, since may mga additional circuit siya like the limiter and the clipper, and then limited to line of sight. 'Yan, so naging disadvantage 'yung limited to line of sight kasi kailangan mo maglagay ng mga repeater 'di ba para ma-extend 'yung pagbato ng signal mo.

---

## [101:36–103:03] Slide: PRE-EMPHASIS

### Slide Content
- **Title:** `PRE-EMPHASIS`
- **Body Text:**
  > A circuit in FM transmitter, used to **amplify more the high frequency audio signals** so as to increase the signal-to-noise ratio.
- **Visuals:** Yellow radio icon on the left; PUP 1904 seal watermark in the center.

### Verbatim Lecture
**[101:40]**
And we also have what we call the pre-emphasis. So ano 'tong pre-emphasis circuit? A circuit in FM transmitter used to amplify more the high frequency audio signal so as to increase the signal-to-noise ratio. 'Di ba ang characteristic ng high frequency mahina. Halimbawa magsasalita ako ng high frequency: "high frequency". So humihina 'yung boses ko kasi hinigh frequency ko. 'Pag low frequency mas malakas. Typically ganoon 'yung logic niya. Ngayon since high frequency ay mahina, nagiging mahina 'yung signal mo, 'pag pumasok 'yung noise mako-contaminate siya. So anong gagawin? Ipi-pre-emphasize mo siya. So paano daw 'yun? Ia-amplify mo 'yung high signals. So kagaya nung high frequency na boses ko kanina, i-amplify mo 'yun, palalakasin mo para 'pag pumasok si noise ang ipi-pick up niya 'yung in-amplified version na high frequency, hindi si noise. Kasi sabi natin kanina si FM meron siyang characteristic na capture effect: kung sino 'yung mas malakas 'yun 'yung pi-pick up-in niya. Ngayon kung mas malakas si noise, 'yun ang ipi-pick up ni FM. Eh since may pre-emphasis circuit siya, mapi-pick up pa rin niya 'yung mas malakas na signal na in-amplify. So that's the pre-emphasis.

---

## [103:06–103:45] Slide: PRE-EMPHASIS CIRCUIT

### Slide Content
- **Title:** `PRE-EMPHASIS CIRCUIT`
- **Circuit Diagram (`ep_162_start_103m06s.jpg`, right circular white panel):**
  - Input line enters a parallel RC network consisting of capacitor **`C`** in parallel with resistor **`R1`**.
  - The node after the parallel $C \parallel R_1$ connects to a shunt resistor **`R1`** (labeled `R1` vertically) going to ground, and feeds into a block labeled **`Frequency Modulator`**.
  - Output arrow is labeled **`Pre-emphasized Output`**.

![Pre-emphasis RC high-pass filter circuit feeding Frequency Modulator](module-9-frames/ep_162_start_103m06s.jpg)

---

## [103:48–104:03] Slide: PRE-EMPHASIS CURVE

### Slide Content
- **Title:** `PRE-EMPHASIS CURVE`
- **Diagram (`ep_163_start_103m48s.jpg`, right circular white panel):**
  - Frequency response plot (gain in dB vs. frequency):
    - Flat at **`0 dB`** for low frequencies below **`2122 Hz`**.
    - Passes through **`3 dB`** at **`2122 Hz`** (vertical dashed line).
    - Rises linearly at a slope of **`6 dB per octave`** (labeled **`Pre-emphasis`**) up to the upper cutoff frequency **`f_u ≥ 30 kHz`** (vertical dashed line), after which it flattens out.

![Pre-emphasis Curve showing 3 dB at 2122 Hz and 6 dB per octave slope](module-9-frames/ep_163_start_103m48s.jpg)

### Verbatim Lecture
**[103:17]**
So this is the pre-emphasis circuit. We have an RC circuit, and combination ng resistor and capacitor that will give us a time constant of $75\ \mu\text{s}$. Okay, $75\ \mu\text{s}$. So 'yun, 'yung value niyan. So paano nangyayari 'yung pre-emphasis? 'Yung below $2122\text{ Hz}$, wala kang gagawing amplification, 'di ba 'pag $0\text{ dB}$ meaning to say whatever the input, that's the output: $10 \log(\text{input}/\text{output})$ 'pag parehas $0\text{ dB}$ 'yun. 'Yung $3\text{ dB}$ naman, do-double. So pagdating niya ng $2122\text{ Hz}$, ibig sabihin do-doublehin mo 'yung strength nung signal, nung high frequency hanggang $30\text{ kHz}$. Pagdating ng $30\text{ kHz}$, 'yun 'yung cut-off frequency. So ito 'yung section from $2122$ to $30\text{ kHz}$ ay do-doublehin mo 'yung signal strength. So in-amplify, that is done by the pre-emphasis sa transmitter side. Okay?

---

## [104:06–104:48] Slide: OCTAVE

### Slide Content
- **Title:** `OCTAVE`
- **Body Text:**
  > -AN INTERVAL REPRESENTING A FREQUENCY RATIO OF 2:1.
- **Visuals:** Yellow eighth-note musical icon inside the circular white panel on the right. *(At 104:21–104:24, the presenter briefly flashed back to the `DE-EMPHASIS` and `PRE-EMPHASIS CURVE` slides before returning to `DE-EMPHASIS`.)*

### Verbatim Lecture
**[104:28]**
Now, anong ibig sabihin nitong octave? Octave is an interval representing a frequency ratio of $2:1$. So every time na dino-double mo 'yung frequency, that means an octave. So $1\text{ kHz}, 2\text{ kHz}, 4\text{ kHz}, 8\text{ kHz}$. And bakit ko sinabi 'yung section na 'yun? Kasi ito 'yung sabi niya diyan: $6\text{ dB}$ per octave. So every time you double the frequency, 'di ba? So that's where pre-emphasis happens.

---

## [104:51–104:57] Slides: DE-EMPHASIS & DE-EMPHASIS CIRCUIT

### Slide Content
- **Title (Slide 1):** `DE-EMPHASIS`
  > a circuit found in FM receivers, which **reduces** the **amplitudes** of the **high-frequency intelligence** signals back to their original level.
  - Background photo of an electronic breadboard with resistors and an IC on the left.
- **Title (Slide 2):** `DE-EMPHASIS CIRCUIT`
- **Diagram (`ep_169_start_104m51s.jpg`):**
  - Input **`FM in`** $\rightarrow$ **`Frequency Demodulator`** block $\rightarrow$ **`De-emphasis Circuit`** (series resistor **`R1`** followed by shunt capacitor **`C`** to ground, forming a low-pass RC filter) $\rightarrow$ **`Audio Output`**.

![De-emphasis RC low-pass filter circuit following Frequency Demodulator](module-9-frames/ep_169_start_104m51s.jpg)

---

## [105:00–105:06] Slide: DE-EMPHASIS CURVE

### Slide Content
- **Title:** `DE-EMPHASIS CURVE`
- **Diagram (`ep_171_start_105m00s.jpg`):**
  - Frequency response plot (gain in dB vs. frequency):
    - Flat at **`0 dB`** for low frequencies up to **`2122 Hz`**.
    - Passes through **`-3 dB`** at **`2122 Hz`** (vertical dashed line).
    - Rolls off linearly downward (labeled **`De-emphasis`**) at high frequencies.

![De-emphasis Curve showing -3 dB at 2122 Hz](module-9-frames/ep_171_start_105m00s.jpg)

---

## [105:09–106:18] Slide: EMPHASIS CURVE

### Slide Content
- **Title:** `EMPHASIS CURVE`
- **Diagram (`ep_172_start_105m09s.jpg`, left white panel):**
  - Combined frequency response plot comparing Pre-emphasis and De-emphasis:
    - Left of **`2122 Hz`**: flat at **`0 dB`** (dashed bounds at `+3 dB` and `-3 dB` at `2122 Hz`).
    - Upper curve (**`Pre-emphasis`**): rises linearly from `2122 Hz` up to **`+17 dB`** at **`15 kHz`**.
    - Lower curve (**`De-emphasis`**): falls linearly from `2122 Hz` down to `-17 dB` at **`15 kHz`** *(note: bottom dashed line has a textbook label typo reading `Pre-emphasis`)*.
    - Horizontal center line from `2122 Hz` to `15 kHz` labeled **`Net effect (0 dB)`**.

![Combined Emphasis Curve showing Pre-emphasis, De-emphasis, and Net effect (0 dB)](module-9-frames/ep_172_start_105m09s.jpg)

### Verbatim Lecture
**[105:06]**
And then de-emphasis is the opposite of pre-emphasis. Kung nag-amplify tayo kanina ng high frequency signal, so this time is ide-de-emphasis natin. Ibig sabihin ia-attenuate, ibabalik mo sa original. Remember the goal of any communication system is to return it back to the original. So that is de-emphasis. So reduces the amplitude of the high frequency intelligence back to their original level. So again, meron tayong de-emphasis circuit with an RC of time constant ng $75\ \mu\text{s}$. So the de-emphasis curve says pagdating ng $2122\text{ Hz}$, ia-attenuate mo na siya or de-emphasize. Nire-reduce 'yung strength. Since sa $2122$ sa transmitter side nangyayari 'yung pre-emphasis, ina-amplify mo, pagdating naman sa receiver side we de-emphasize, ia-attenuate, magkakaroon sila ng net effect na zero, bumalik sa original. So this curve is called the emphasis curve.

---

## [106:21–106:39] Slide: Application vs. Type of Modulation Table

### Slide Content
Full-screen two-column table (with PUP 1904 seal watermark):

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
| Garage door opener | OOK |
| TV remote control | OOK |
| VCR | FM |
| Family Radio service | FM |

### Verbatim Lecture
**[106:22]**
And these are the applications of different type of modulation. So in AM broadcast radio we use AM, FM broadcast radio we use FM, FM stereo multiplex sound, the type of modulation used are DSB AM and FM. TV sound, it's used in FM. TV picture for the video, we use amplitude modulation, the vestigial sideband, remember? TV color signals, we use quadrature DSB AM. Cellular telephony uses FM, FSK, and PSK. FSK and PSK is used in digital communications. Cordless telephone uses FM, fax machine FM din 'yan, marine radio FM din, mobile and handheld radio FM, amateur radio we have FM. And then we have VCR FM, Family Radio Service FM. So these are the applications.

---

## [106:42–111:16] Slides: ASSIGNMENT & SEATWORK (and Closing Logistics)

### Slide Content

#### Slide 75: `ASSIGNMENT` (`ep_174`–`ep_175`)
1. Determine the deviation ratio and bandwidth for the worst case(widest-bandwidth) modulation index for an FM broadcast band transmitter with a maximum frequency deviation of 75 kHz and a maximum modulating-signal frequency of 15 kHz.
2. Determine the deviation ratio and maximum bandwidth for equal modulation index with only half the peak frequency deviation and modulating-signal frequency.

#### Slide 76: `ASSIGNMENT` (`ep_176`)
3. 5-2 Prob – Kennedy and Davis: 3rd edition
4. Section 3; Questions and Problems By Gary Miller – Modern Communication #s 12, 15, 19, 20, 22
5. 4-2, 4-3 – Frenzel; Critical Thinking

#### Slide 77: `SEATWORK` (`ep_177`)
1. A 500 Hz modulating voltage fed into a FM generator produces a frequency deviation of 2.25 kHz. What is the $m_f$? If the amplitude of the modulating signal is kept constant, but its frequency is raised to 6 kHz, what is the new frequency deviation?

*(At 106:48 (`ep_178`), the instructor exits Slide Show mode to PowerPoint Slide Sorter view showing 79 total slides, then closes screen share at 106:51–106:54 (`ep_179`–`ep_180`).)*

### Verbatim Lecture
**[107:20]**
And with that, so paki-include din ito sa inyong, tawag dito, seatwork na lang, 'wag na assignment, 'yung kaninang binanggit ko na dalawa tsaka this one, for your seatwork. And we will check the seatwork on next meeting, ano. So with that, that concludes our discussion for today, and these are the references. Okay po, may tanong po ba tayo? May questions, may clarifications?

**[108:03]**
Well, about radio receiver, so 'pag, tawag dito, wala pala tayong pasok sa Monday, 'no? Tama ba kayo 'yung walang pasok sa Monday? Kasi ang schedule ko sa inyo ay Monday, Saturday. So Saturday ko pa ulit ma-meet. Yes, Jamaica? Question po.

**[108:30]**
**Jamaica:** Good morning po, ma'am. Tanong ko lang po. Meron po kaming event sa SIRA po, sa department po natin sa November 21. Pwede po ma-excuse po 'yung 2-3 no'n? Kasi po supposedly po 'yun po 'yung ano natin, 'yung Long Quiz number 2. Pwede po kaya natin, pwede po kaya kaming sumabay sa ibang section na mag-long—
**Instructor:** Bale kayo na lang naiiwan eh, walang exam. Oo, kayo lang. So pwedeng gawin natin, tawag dito, habang nagkaklase ako ng lecture ng Thursday, pwede kayong mag-take ng quiz. Hihiram na lang tayo ng room.
**Jamaica:** Sige po. Bale November 19 po ba?
**Instructor:** Oo, oo.
**Jamaica:** Sige po, ma'am. Magtanong na lang po ako kila Sir Aaron kung ano pong room ang—
**Instructor:** Oo, kasi I think hindi naman lahat ng prof pumapasok ng face-to-face, 'di ba? Parang konti lang naman kami ng Thursday. Nakikita ko ang daming available na room.
**Jamaica:** Opo, ma'am. I-check ko na lang din po mamaya siguro. Tapos ano po pala ma'am, pwede po kayang mag-ask din po kami ng incentives para po sa mga a-attend sa November 21 po?
**Instructor:** Pwede naman, oo, basta may evidence kayo na um-attend talaga kayo, 'di ba?
**Jamaica:** Sige po, mag-take po kami ng attendance ng time-in, time-out po. 'Yung incentives po ba ma'am sa recitation po namin?
**Instructor:** Doon sa long quiz.
**Jamaica:** Ay, sige po. Thank you po, ma'am.
**Instructor:** Okay. So wala tayong meeting ng 21.
**Jamaica:** Opo, bale po sa 19.
**Instructor:** Okay, sige, sige.
**Jamaica:** Sige po. Thank you po, ma'am.

**[109:40]**
**Instructor:** Anything else? So i-share ko na lang din 'tong i-recording natin so with the other sections as well as sa inyo para you can review. Okay? So susunod na topic natin, bale Monday na 'yun, 'no? November—anong petsa na ba 'yun? Wait lang. November... Natatamaan eh. So November 16 walang pasok, 'di ba? Sa Monday, so I cannot meet you dahil nga sa ASEAN. Tapos 23 magle-lecture ako ng radio receiver. Tama? Tapos 'yung susunod na Sunday no'n is ano na naman 'yun, online na naman 'yung cycle, tama ba? Eh 'di ko na naman kayo makikita. Tapos 30, holiday. Okay, holiday 'yun eh, 30. So hindi ko na naman kayo mami-meet.

**[110:00]** *(chunk_11)*
Kayo talaga 'yung laging natatamaan eh. So magdi-discuss ako sa 23 ng radio receiver. Sa 19, long quiz. 28 naman 'yung Saturday na ano ulit, ano. So dalawang part 'yun, so 23 and 28 ako magdi-discuss ng radio receiver. So pagkita natin ng December, ng susunod na December, Long Quiz number 3 na kayo. 'Yung pagkikita natin ulit, okay? So no choice tayo kasi schedule niyo is parehas na online at cycle.

**[111:16]**
Okay po? Any questions or clarifications? So maraming salamat and see you on 19. Bye-bye.
