# Communication Simulink Toolbox Laboratory Manual
## (ECE23607A)

**Global Academy of Technology**  
*(Affiliated to Visvesvaraya Technological University, Belagavi, recognized by Karnataka, Approved by AICTE, New Delhi)*  
Ideal Homes Township, Raja Rajeshwari Nagar, Bengaluru-560 098  
Ph. No.: 080-28603158 | Telefax: 080-28603157 | Web: [www.gat.ac.in](http://www.gat.ac.in)

**Dept. of Electronics and Communication Engineering**

---

| | |
|---|---|
| **Name:** | __________________________ |
| **USN:** | __________________________ |
| **Semester:** | _________ **Section:** ________ |

---

## Certificate

This is to certify that Mr./Ms. ________________________________ bearing USN ______________ of the department of Electronics and Communication Engineering has satisfactorily completed the course of experiments in **Communication Simulink Toolbox Laboratory** prescribed by the Visvesvaraya Technological University, Belagavi, in the academic year 2025-26.

### Marks Allotted for Practical Work

| Record | /20 | CIE | /30 |
|--------|-----|-----|-----|
| **TOTAL** | | | **/50** |

**Signature of Staff** &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; **Signature of Head of the Department**

**Date:**

---

## Table of Contents

| Sl. No. | Content | Page No. |
|---------|---------|----------|
| | Knowledge and Attitude Profile (WK) | i |
| | Program Outcomes | ii |
| | Program Educational Objectives and Program Specific Outcomes | iii |
| | Syllabus | iv |
| | List of Experiments | v |
| | Scheme of Examination | vi |
| | Evaluation of Lab Marks - RUBRICS | viii |
| | Guidelines | x |
| | Table of Contents | xi |
| | Introduction to MATLAB Simulink | 1–8 |
| 1 | Generation of signals such as Sine, Square, Triangular and Ramp | 9–11 |
| 2 | DPSK Transmitter and Receiver in Simulink | 12–14 |
| 3 | Generate a multiband signal using the Communications Toolbox | 15–16 |
| 4 | Random noise generation using Simulink & display histogram plots of Gaussian and Uniform noise | 17–19 |
| 5 | Perform Equalization, Convolution, and Cyclic Prefix Addition on basic OFDM | 20–23 |
| 6 | QPSK Transmitter and Receiver in Simulink | 24–27 |
| 7 | Design and implementation of Low pass and High pass filter | 28–29 |
| 8 | Design and implementation of Band pass and Band reject filter | 30–31 |
| 9 | Obtain the scatter plots & eye diagrams of a QPSK signal to visualize the signal behavior in presence of AWGN | 32–34 |
| 10 | Perform OFDM modulation and demodulation | 35–38 |

---

## Knowledge and Attitude Profile (WK)

**WK1:** A systematic, theory-based understanding of the natural sciences applicable to the discipline and awareness of relevant social sciences.

**WK2:** Conceptually-based mathematics, numerical analysis, data analysis, statistics and formal aspects of computer and information science to support detailed analysis and modelling applicable to the discipline.

**WK3:** A systematic, theory-based formulation of engineering fundamentals required in the engineering discipline.

**WK4:** Engineering specialist knowledge that provides theoretical frameworks and bodies of knowledge for the accepted practice areas in the engineering discipline; much is at the forefront of the discipline.

**WK5:** Knowledge, including efficient resource use, environmental impacts, whole-life cost, re-use of resources, net zero carbon, and similar concepts, that supports engineering design and operations in a practice area.

**WK6:** Knowledge of engineering practice (technology) in the practice areas in the engineering discipline.

**WK7:** Knowledge of the role of engineering in society and identified issues in engineering practice in the discipline, such as the professional responsibility of an engineer to public safety and sustainable development.

**WK8:** Engagement with selected knowledge in the current research literature of the discipline, awareness of the power of critical thinking and creative approaches to evaluate emerging issues.

**WK9:** Ethics, inclusive behaviour and conduct. Knowledge of professional ethics, responsibilities, and norms of engineering practice. Awareness of the need for diversity by reason of ethnicity, gender, age, physical ability etc. with mutual understanding and respect, and of inclusive attitudes.

---

## Program Outcomes (POs)

Engineering Graduates will be able to:

**PO1: Engineering Knowledge** — Apply knowledge of mathematics, natural science, computing, engineering fundamentals and an engineering specialization as specified in WK1 to WK4 respectively to develop the solution of complex engineering problems.

**PO2: Problem Analysis** — Identify, formulate, review research literature and analyse complex engineering problems reaching substantiated conclusions with consideration for sustainable development. (WK1 to WK4)

**PO3: Design/Development of Solutions** — Design creative solutions for complex engineering problems and design/develop systems/components/processes to meet identified needs with consideration for the public health and safety, whole-life cost, net zero carbon, culture, society and environment as required. (WK5)

**PO4: Conduct Investigations of Complex Problems** — Conduct investigations of complex engineering problems using research-based knowledge including design of experiments, modelling, analysis & interpretation of data to provide valid conclusions. (WK8)

**PO5: Engineering Tool Usage** — Create, select and apply appropriate techniques, resources and modern engineering & IT tools, including prediction and modelling recognizing their limitations to solve complex engineering problems. (WK2 and WK6)

**PO6: The Engineer and The World** — Analyze and evaluate societal and environmental aspects while solving complex engineering problems for its impact on sustainability with reference to economy, health, safety, legal framework, culture and environment. (WK1, WK5, and WK7)

**PO7: Ethics** — Apply ethical principles and commit to professional ethics, human values, diversity and inclusion; adhere to national & international laws. (WK9)

**PO8: Individual and Collaborative Team work** — Function effectively as an individual, and as a member or leader in diverse/multi-disciplinary teams.

**PO9: Communication** — Communicate effectively and inclusively within the engineering community and society at large, such as being able to comprehend and write effective reports and design documentation, make effective presentations considering cultural, language, and learning differences.

**PO10: Project Management and Finance** — Apply knowledge and understanding of engineering management principles and economic decision-making and apply these to one's own work, as a member and leader in a team, and to manage projects and in multidisciplinary environments.

**PO11: Life-Long Learning** — Recognize the need for, and have the preparation and ability for (i) independent and life-long learning, (ii) adaptability to new and emerging technologies and (iii) critical thinking in the broadest context of technological change. (WK8)

---

## Program Educational Objectives (PEOs)

Electronics and Communication Engineering graduates will be able to:

**PEO1:** Acquire technical knowledge of fundamentals of basic sciences, Electronics and Communication Engineering and applied mathematics for the rapid changes in technology.

**PEO2:** Analyze, design, apply, evaluate and solve complex problems in technology and management through engineering skills.

**PEO3:** Demonstrate team spirit by applying ethics and professional behaviour.

**PEO4:** Involve in research and development in the field of electronics and communication engineering and multi-disciplinary areas for lifelong learning.

---

## Program Specific Outcomes (PSOs)

After successful completion of Electronics and Communication Engineering Program, the graduates will be able to:

**PSO1:** Analyze, design and implement emerging electronics and communication systems using devices, subsystems and networking.

**PSO2:** Exhibit technical skills necessary to choose careers in the design, implement and testing, management and operation of Electronics and Communication circuits and systems.

---

## Syllabus

### Communication Simulink Toolbox Laboratory (ECE23607A)

| Subject Code | ECE23607A | CIE Marks | 50 |
|---|---|---|---|
| Hours/Week (L:T:P) | 0:0:2 | SEE Marks | 50 |
| Credits | 1 | Examination Hours | 03 |

### Course Learning Objectives: Student will be taught:

- **CLO1** Simulate discrete time signals.
- **CLO2** DPSK and QPSK Transmitter and Receiver.
- **CLO3** Random noise generation histogram plotting.
- **CLO4** OFDM modulation and demodulation.
- **CLO5** Filtering operations.

### Course Outcomes

| Course Outcome | Description | Mapped POs/PSOs | Cognitive Level | WK | Class Hours |
|---|---|---|---|---|---|
| CO1 | Generate Sine, Square, Triangular and Ramp signals and display waveforms. | PO1, PO2, PO7, PO8, PO11, PSO2 | L3 | WK4, WK6, WK9 | 6 |
| CO2 | Perform DPSK and QPSK modulation and demodulation in presence of noise. | PO1, PO2, PO7, PO8, PO11, PSO2 | L3 | WK4, WK6, WK9 | 6 |
| CO3 | Generate random noise and plot histogram for various types of noise. | PO1, PO2, PO7, PO8, PO11, PSO2 | L3 | WK4, WK6, WK9 | 6 |
| CO4 | Perform various operations on OFDM. | PO1, PO2, PO7, PO8, PO11, PSO2 | L3 | WK4, WK6, WK9 | 5 |
| CO5 | Demonstrate different filtering operations on signals. | PO1, PO2, PO7, PO8, PO11, PSO2 | L3 | WK4, WK6, WK9 | 5 |

---

## List of Experiments

| Sl. No. | Experiments | RBT Level |
|---------|-------------|-----------|
| 1 | Generation of signals such as Sine, Square, Triangular and Ramp. | L4 |
| 2 | DPSK Transmitter and Receiver in Simulink. | L4 |
| 3 | Generate a multiband signal using the Communications Toolbox. | L4 |
| 4 | Random noise generation using Simulink & display histogram plots of Gaussian and Uniform noise. | L4 |
| 5 | Perform Equalization, Convolution, and Cyclic Prefix Addition on basic OFDM. | L4 |
| 6 | QPSK Transmitter and Receiver in Simulink. | L4 |
| 7 | Design and implementation of Low pass and High pass filter. | L4 |
| 8 | Design and implementation of Band pass and Band reject filter. | L4 |
| 9 | Obtain the scatter plots & eye diagrams of a QPSK signal to visualize the signal behaviour in presence of AWGN. | L4 |
| 10 | Perform OFDM modulation and demodulation. | L4 |

### Textbooks

1. W. Y. Yang, Y. S. Cho, J. W. Lee, W. G. Jeon, J. H. Paik, J. K. Kim, M. H. Lee, K. I. Lee, K. W. Park, and K. S. Woo, *MATLAB/Simulink for Digital Communication*, A-Jin Publishing Co., Ltd., 2009.
2. K. C. Raveendranathan, *Communication Systems Modelling and Simulation using MATLAB and Simulink*, 1st ed., Routledge, 2011.

---

## Scheme of Examination

### Continuous Internal Evaluation (CIE)

As part of CIE process, progressive continuous evaluation is done for laboratory work on weekly basis of conduct of experiment by student either individually or in group based on the laboratory.

**TABLE-1: WEEKLY EVALUATION OF CONDUCTION OF EXPERIMENT**

| Sl. No. | Activity | Max Marks |
|---------|----------|-----------|
| 1 | Conduction of experiment and documentation | 10 |
| 2 | Analysis & interpretation of results | 5 |
| 3 | Viva voce | 5 |
| | **TOTAL** | **20** |

**TABLE-2: LAB INTERNAL EXAM**

| Sl. No. | Activity | Max Marks |
|---------|----------|-----------|
| 1 | Detailed write-up about the experiment with relevant procedure and calculation | 5 |
| 2 | Conduction of experiment | 20 |
| 3 | Viva voce | 5 |
| | **TOTAL** | **30** |

**TABLE-3: FINAL CIE CALCULATION**

| Sl. No. | Metrics Used | Max Marks |
|---------|-------------|-----------|
| 1 | Average of all weekly evaluation of conduct of experiment | 20 |
| 2 | LAB Internal Exam | 30 |
| | **TOTAL** | **50** |

### Semester End Examination (SEE)

- All laboratory experiments are to be included for practical examination.
- Students can pick one experiment from the questions lot prepared by the examiners.
- Change of experiment is allowed only once and 20% Marks allotted to the conduction part to be made zero.

**Semester End Examination Evaluation**

| Sl. No. | Activity | Marks |
|---------|----------|-------|
| 1 | Write-up | 15 |
| 2 | Conduction | 70 |
| 3 | Viva Voce | 15 |
| | **TOTAL** | **100** |

> **Note:** The marks scored will be proportionately reduced to 50.

---

## CO-PO and PSO Mapping

| CO | PO1 | PO2 | PO3 | PO4 | PO5 | PO6 | PO7 | PO8 | PO9 | PO10 | PO11 | PSO1 | PSO2 |
|----|-----|-----|-----|-----|-----|-----|-----|-----|-----|------|------|------|------|
| CO1 | 3 | 2 | - | - | - | 1 | 1 | - | - | 1 | - | - | 1 |
| CO2 | 3 | 2 | - | - | - | 1 | 1 | - | - | 1 | - | - | 1 |
| CO3 | 3 | 2 | - | - | - | 1 | 1 | - | - | 1 | - | - | 1 |
| CO4 | 3 | 2 | - | - | - | 1 | 1 | - | - | 1 | - | - | 1 |
| CO5 | 3 | 2 | - | - | - | 1 | 1 | - | - | 1 | - | - | 1 |
| **Average** | **3** | **2** | **-** | **-** | **-** | **1** | **1** | **-** | **-** | **1** | **-** | **-** | **1** |

> Low-1 | Medium-2 | High-3

---

## Evaluation of Lab Marks — RUBRICS

| Sl. No. | Experiment | Engineering Knowledge on Communication (Wtg 1) | Conduction of Experiment (Wtg 2) | Apply Engineering Knowledge (Wtg 1) | Calculation & Results (Wtg 1) | Viva Voce (Wtg 1) | Total (Max 20) |
|---------|------------|---|---|---|---|---|---|
| 1 | Generation of signals such as Sine, Square, Triangular and Ramp. | | | | | | |
| 2 | DPSK Transmitter and Receiver in Simulink. | | | | | | |
| 3 | Generate a multiband signal using the Communications Toolbox. | | | | | | |
| 4 | Random noise generation using Simulink & display histogram plots. | | | | | | |
| 5 | Perform Equalization, Convolution, and Cyclic Prefix Addition on basic OFDM. | | | | | | |
| 6 | QPSK Transmitter and Receiver in Simulink. | | | | | | |
| 7 | Design and implementation of Low pass and High pass filter. | | | | | | |
| 8 | Design and implementation of Band pass and Band reject filter. | | | | | | |
| 9 | Scatter plots & eye diagrams of a QPSK signal in presence of AWGN. | | | | | | |
| 10 | Perform OFDM modulation and demodulation. | | | | | | |

**Average (A) = 20 | Internal Assessment Marks (B) = 30 | Total Marks (A + B) = 50**

---

## Lab Assessment Rubrics

| Performance | Exceptional (Score 3) | Satisfactory (Score 2) | Marginal (Score 1) |
|---|---|---|---|
| **Engineering knowledge on Communication** (Wtg 1) | Effectively applies principles of fundamental engineering to design Simulink model | Effectively applies with minor errors | Does not know how to apply |
| **Conduction of experiment** (Wtg 2) | Ability to demonstrate conduction of experiment by applying engineering knowledge | Able to demonstrate with minor errors | Does not exhibit ability to conduct experiment |
| **Apply the knowledge of engineering to Communication** (Wtg 1) | Effectively apply the engineering knowledge to design Simulink model | Able to apply with minor errors | Does not know how to apply |
| **Calculation and Results** (Wtg 1) | Effectively evaluate the model and obtain simulated output waveforms | Provide inputs to given model to obtain simulated output waveforms | Does not know how to apply inputs or start with the tool |
| **Viva questions** (Wtg 1) | Answers the viva questions using approach of concept | Answered only some of the viva questions | Has not written and answered for the viva questions |

---

## Guidelines

- Student assessed on his/her participation and performance in conduction of lab, on weekly basis.
- The average value considered as final marks for the record/manuals.
- Late comers (after 10 mins) are not allowed to the laboratory.
- Arrive prepared with experiment understanding and get instructor approval before powering circuits.
- Tidy workspace, return equipment/components, and unplug devices after use.
- Avoid mobile phones, eating/drinking, or unauthorized experiments.
- Wear closed-toe shoes to prevent foot injuries; no sandals or open footwear.
- Refrain from handling equipment without permission or leaving powered setups unattended.
- The student is required to wear decent dress code.

---

## Introduction to MATLAB Simulink

Simulink is a software for modelling, simulating, and analysing dynamical systems. It supports linear and nonlinear systems, modelled in continuous time, sampled time or a hybrid of the two. Systems can also be multirate, i.e., have different parts that are sampled or updated at different rates.

For modelling, Simulink provides a graphical user interface (GUI) for building models as block diagrams, using click-and-drag mouse operations. With this interface, you can draw the models just as you would with pencil and paper (or as most textbooks depict them). Simulink includes a comprehensive block library of sinks, sources, linear and nonlinear components, and connectors. You can also customize and create your own blocks.

Models are hierarchical. This approach provides insight into how a model is organized and how its parts interact. After you define a model, you can simulate it, using a choice of integration methods, either from the Simulink menus or by entering commands in MATLAB's command window. The menus are particularly convenient for interactive work, while the command-line approach is very useful for running a batch of simulations.

Using scopes and other display blocks, you can see the simulation results while the simulation is running. In addition, you can change parameters and immediately see what happens, for "what if" exploration. The simulation results can be put in the MATLAB workspace for post-processing and visualization. Because MATLAB and Simulink are integrated, you can simulate, analyze, and revise your models in either environment at any point.

Simulink is a block diagram environment for multi-domain simulation and Model-Based Design. It supports simulation, automatic code generation, and continuous test and verification of embedded systems.

---

### 1. Opening Simulink

**Step 1:** Open MATLAB from the install directory or desktop shortcut. Once open, type `simulink` in the command window or click the Simulink icon.

```
>> simulink
```

> **Figure 1:** MATLAB Command Window — type `simulink` to launch

**Step 2:** Select **File → New → Model**

> **Figure 2:** New Model window — blank Simulink canvas

**Step 3:** Once Simulink opens, you will see the **Library Browser** with all available block libraries.

> **Figure 3:** Simulink Library Browser — left panel shows library tree (Simulink, Communications System Toolbox, DSP System Toolbox, etc.); right panel shows block icons

### 2. Adding Blocks to a New Model

#### 2.1 Adding a Sine Wave Generator

1. In the Library Browser, locate the **Sine Wave** block under **Simulink → Sources** and drag it into your new model window.
2. Under **Simulink → Sinks**, locate the **Scope** block and drag it to the model window.
3. Place the mouse over the output port of the Sine Wave block; the cursor changes to crosshairs. Left-click and drag a wire to the input of the Scope.

> **Figure 4:** Sources library showing Sine Wave, Ramp, Pulse Generator, Random Number, and other source blocks

> **Figure 5:** GUI interface — Library Browser (left) with search "sine wave"; model canvas (right) showing the placed Sine Wave block

**Step 4:** Double-click the **Sine Wave** block and modify parameters:
- Frequency (rad/sec): `500*2*pi`
- Phase (rad): `pi/2`

> **Figure 6:** Source Block Parameters dialog — Sine Wave setup showing Amplitude=1, Bias=0, Frequency=500\*2\*pi, Phase=pi/2, Sample time=0

**Step 5:** Search for "scope" in the Library Browser and drag the **Scope** block into the model. Save the model as `Model`.

> **Figure 7:** Model canvas showing Sine Wave block connected to Scope block with a wire

> **Figure 8:** Completed wiring — Sine Wave → Scope; status bar shows "Ready, 100%, ode45"

4. Double-click the Sine Wave block and change Frequency to `2*pi*200` and Sample time to `1/10000`.

> **Note:** The sample time of `1/10000` (100 µs) means the highest frequency sine wave that obeys the Nyquist Criteria is 5000 Hz. As you approach 5000 Hz the waveform becomes choppier. Try changing the sampling rate and observe the results.

> **Figure 9:** Source Block Parameters — Sine Wave with Frequency=2\*pi\*200 and Sample time=1/10000

5. Click **Ok**, change simulation time to `0.01 secs`, and click **Run**.

> **Figure 10:** Model canvas with simulation stop time set to 0.01, Run button highlighted

6. Double-click the Scope to view the plot.

> **Figure 11:** Scope Plot — approximately 2 full cycles of a 200 Hz sine wave over 0.01 seconds, amplitude ±1

#### 2.2 Add Another Sine Wave Block at 600 MHz

Click **Settings** on the Scope plot and change the number of axes from `1` to `2`. Click **Ok**. A second input appears on the Scope. Wire the new Sine Wave block to it and run the simulation again.

> **Figure 12:** Scope parameters dialog and scope plot — Number of axes set to 2 to accommodate two signals

#### 2.3 Addition of Sine Waves

Sum two sine waves and observe the output. Use a **Sum** block from **Simulink → Commonly Used Blocks** or **Simulink → Math Operators**. Add a third axis to the Scope. To tap off an existing wire, right-click and drag to the new scope input.

> **Note:** "Sum" and "Add" have the same overall function; only the block icon differs.

> **Figure 13:** Model showing two Sine Wave blocks → Sum block → Scope with 3 axes

---

## Experiment No. 1 — Generation of Basic Signals

**Aim:** To generate Sine, Square, Triangular and Ramp signals.

### Theory

In communication systems, several basic signals are commonly used for various purposes including testing, synchronization, modulation, and information transport.

**Sine Wave:** Sine waves are continuous, periodic signals characterized by their smooth, oscillatory waveform. They are fundamental in analog communication systems, serving as carriers for transmitting information through modulation techniques such as Amplitude Modulation (AM), Frequency Modulation (FM), and Phase Modulation (PM).

**Square Wave:** Square waves feature sharp changes in direction between the high and low discrete levels. They are frequently utilized in digital communication systems and are composed of odd harmonics. Square waves are employed as clock signals for synchronizing the transmission and reception of digital data. Additionally, they are employed in encoding processes using pulse width modulation (PWM) in digital-to-analog conversion.

**Triangle Wave:** Triangle waves are characterized by their linearly increasing and decreasing slopes, which combine to form a triangle. They are used in frequency modulation synthesis to create musical tones and in modulation/demodulation processes, particularly in phase-locked loop (PLL) circuits for frequency tracking and synchronization.

**Ramp Signal:** Ramp signals exhibit a linearly increasing or decreasing amplitude over time. They are used in communication systems for pulse shaping, where they shape transmitted pulses to meet specific bandwidth requirements and minimize distortion. Radar systems also use ramp signals to generate linear frequency modulation (LFM) waveforms for estimating target velocity and range.

### Simulink Model

```
┌────────────────────────────────────────────────────────────────────────┐
│                                                                        │
│  Ramp Generator ─────────────────────────────────────────── [1]──┐    │
│                                              Constant(2)          │    │
│  Sinewave Generator ──► Gain(3) ─────────────────────── [2]──────┤    │
│                                                                   │    │
│  Squarewave Generator ──► Gain(5) ──────────────────── [3]───────┼──► Scope │
│                                                        [*, 4]──────┤    │
│  Squarewave Generator ──► Integrator ──► Gain(20) ── [Mux Input]─┘    │
│                                                                        │
│                        Multiport Switch                                │
└────────────────────────────────────────────────────────────────────────┘
```

> **Figure 1a:** Simulink model — Ramp Generator, Sinewave Generator, Squarewave Generator (×2), Gain blocks, Integrator, Multiport Switch, and Scope

### Procedure

1. Aim is to generate basic signals used in communication systems.
2. Using Library Browser, signal generators are chosen. Sinewave, Square wave and Ramp generators are available in the Simulink library.
3. To generate triangular wave, a sinewave is generated and integrated with the help of an **Integrator** block.
4. Generated signals are routed to output through a **Multiport Switch / Multiplexer**. Based on the channel selected in Mux, the signal gets displayed in the oscilloscope.
5. Figure 1a depicts the Simulink model of the experiment.
6. Figures 1b–1e depict the expected Ramp, Sine, Square and Triangular waveforms respectively.

### Expected Waveforms

**Figure 1b — Expected Ramp Output:**
```
Amplitude
    ▲
    │              /
    │            /
    │          /
    │        /
    │      /
    │    /
    │  /
    │/
    └─────────────────────► Time
    0
```

**Figure 1c — Expected Sine Output:**
```
Amplitude
    ▲
    │ /\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\
    │
    └─────────────────────────────────────────► Time
    0
```

**Figure 1d — Expected Square Output:**
```
Amplitude
    ▲
    │ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐
    │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │
    │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │
    └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ ──► Time
    0
```

**Figure 1e — Expected Triangular Output:**
```
Amplitude
    ▲
    │ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\
    │/  \/  \/  \/  \/  \/  \/  \/  \/  \
    └───────────────────────────────────────► Time
    0
```

**Result:**

---

## Experiment No. 2 — Generation and Detection of DPSK Using Simulink

**Aim:** To generate and detect DPSK signals using Simulink.

### Theory

The phase of the modulated signal is shifted in relation to the preceding signal element in Differential Phase Shift Keying (DPSK). Here, no reference signal is considered.

**DPSK Modulator:** DPSK is a technique of BPSK, in which there is no reference phase signal. Here, the transmitted signal itself can be used as a reference signal.

```
                        ┌────────────────────┐
                        │     Balanced       │
              ┌────►  XNOR  ────► Modulator  ├──────► DPSK
              │         └──────────┬─────────┘
Serial        │                    │ (×)
data    ──────┤                Carrier
input         │
              │        ┌─────────┐
              └───────►│ 1-bit   │
                        │  delay  │◄──────────────────┘
                        └─────────┘
```

> **Figure 2a:** DPSK Modulator — Serial data input feeds XNOR gate; output multiplied with carrier via Balanced Modulator; 1-bit delay feeds back to XNOR

**DPSK Demodulator:** In DPSK demodulator, the phase of the reversed bit is compared with the phase of the previous bit.

```
DPSK ─────────┬──────► (×) ──────► LPF ──────► Shaper ──────► Recovered
Signal        │        ▲                                         binary data
              │        │ Balance modulator
              └──────► 1-bit delay
```

> **Figure 2b:** DPSK Demodulator — DPSK signal multiplied with 1-bit delayed version, then passed through LPF and Shaper to recover binary data

### DPSK Modulation/Demodulation Example Table

| | | | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Binary Data** | | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 |
| **Differentially Encoded Data** | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 1 |
| **Phase of DPSK** | 0 | π | 0 | 0 | π | 0 | 0 | π | 0 | 0 | 0 |
| **Shifted Diff. Encoded Data d_(k-1)** | | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| **Phase of shifted Data** | | 0 | π | 0 | 0 | π | 0 | 0 | π | 0 | 0 |
| **Phase Comparison Output** | | - | - | + | - | - | + | - | - | + | + |
| **Detected Binary Seq.** | | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 |

> **Figure 2c:** Example of DPSK Modulation and Demodulation

### Simulink Model

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Z⁻¹ ──────────────────────────► XOR ──────────────────────────────►  │
│  Delay                            ▲     XOR Operation                  │
│                                   │                                     │
│  Bernoulli Binary ──────────────► NOT ──► (×) Gain──────► Add ──► Scope│
│  Generator            │                   Product"0*C"    ▲            │
│                        └───────────────► (×) Product"1*C"─┘            │
│                                                                         │
│  Carrier ──────► (×) Product2 ──► Filter Design ──► Relational ──► Z⁰  │
│  Add1 ──────────────────────────────────────────► Operator   ──► Delay1│
│                                      Constant(0.5)             ──► XOR Operation │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Figure 2d:** Simulink model for DPSK Generation and Detection — includes Bernoulli Binary Generator, XOR, NOT, Gain, Add, Carrier, Product blocks, FIR Filter, Relational Operator, and Delay blocks

### Procedure

1. DPSK involves differential encoding and phase shift keying. Differential encoding is done using an XOR gate (or XNOR gate). Here, an XOR gate is used.
2. **Bernoulli Binary Generator** is used to generate random binary input.
3. Encoded input is multiplied with carrier to get ASK output for binary bits "1". Encoded data is inverted and multiplied with a 180° phase-shifted carrier to get ASK output for encoded "0" bits. Both product outputs are added to get DPSK output.
4. At the decoder end the DPSK output is added with carrier to get ASK output for received bits "1". The resultant signal is multiplied with the carrier and filtered using an FIR filter.
5. The resultant signal is then compared with the threshold to regenerate binary output.
6. The regenerated binary output is differentially decoded to get back the original binary input.

### Expected Output

> **Figure 2e:** Expected Input and Output Waveforms — 5 rows of waveforms showing:
> - **Row 1:** Input signal (binary pulse stream, amplitude ±2)
> - **Row 2:** Encoded Signal (differentially encoded binary pulse stream)
> - **Row 3:** Carrier (high-frequency sinusoidal wave)
> - **Row 4:** DPSK (modulated signal with phase changes)
> - **Row 5:** Recovered Signal (reconstructed binary data matching input)
> - X-axis: Time (seconds) 0–5

**Result:**

---

## Experiment No. 3 — Generate a Multiband Signal Using the Communications Toolbox

**Aim:** To generate a multiband signal using the Communications Toolbox.

### Theory

Multi-band signals are bandlimited signals that possess an additional structure in the frequency domain. The spectral support of a multi-band signal is restricted to several continuous intervals. Each of these intervals is called a **band**, and it is assumed that no information resides outside the bands.

The explosive growth of consumer demand for higher data rates in mobile applications leads to higher transmission rates. Most modern wireless standards include a technique to enhance the data capacity by combining two or more carriers into one data channel. This technique is called **carrier aggregation** in 5G and LTE terminology, and **channel bonding** in Wi-Fi® terminology.

### Types of Carrier Aggregation

```
INTRA-BAND CONTIGUOUS
│←── Frequency Band 1 ──→│   │←── Frequency Band 2 ──→│
│ ▓▓▓▓ ▓▓▓▓▓             │   │                         │
└─────────────────────────────────────────────────────► f

INTRA-BAND NON-CONTIGUOUS
│←── Frequency Band 1 ──→│   │←── Frequency Band 2 ──→│
│ ▓▓▓▓     ▓▓▓▓           │   │                         │
└─────────────────────────────────────────────────────► f

INTER-BAND NON-CONTIGUOUS
│←── Frequency Band 1 ──→│   │←── Frequency Band 2 ──→│
│ ▓▓▓▓     ▓▓▓▓           │   │                         │
└─────────────────────────────────────────────────────► f
```

> **Figure 3a:** Three types of carrier aggregation: Intra-Band Contiguous, Intra-Band Non-Contiguous, Inter-Band Non-Contiguous

### Simulink Model

```
┌───────────────────────────────────────────────────────────────────────┐
│                                                                       │
│  Random Integer ──► QPSK ────────────────────► ↑2 (QPSK) ──────────┐│
│                                                                      ││
│                             ──► Multiband Combiner ──► Spectrum      ││
│                                                        Analyzer  ◄───┘│
│  Bernoulli Binary ──► GMSK ──────────────────► ↑2 (GMSK) ──────────┘│
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
```

> **Figure 3b:** Simulink model — Random Integer Generator → QPSK Modulator → Upsampler (×2); Bernoulli Binary → GMSK Modulator → Upsampler (×2); both feed Multiband Combiner → Spectrum Analyzer

### Procedure

1. Connect the blocks as shown in the diagram.
2. In random generator, use set size of **4**.
3. Set phase offset of **pi/4** for QPSK modulator. Choose input type as **integer**.
4. In the GMSK block: input type = **bit**, phase offset = **0**, pulse length = **4**, samples per symbol = **2**.
5. Observe the output in the Spectrum Analyzer.

### Output

> **Figure 3c:** Spectrum Analyzer output — "QPSK, GMSK, and Combined Signals" plot.
> - X-axis: Frequency (kHz), range −100 to +100
> - Y-axis: Power (dBm), range −120 to +20
> - Three overlapping spectra shown: QPSK (yellow), Multiband Combiner (blue), GMSK (red)
> - QPSK signal concentrated near 0 kHz; GMSK signal spread over wider band
> - RBW = 234.375 Hz, Sample rate = 240 kHz

**Result:**

---

## Experiment No. 4 — Random Noise Generation Using Simulink & Histogram Plots

**Aim:** To generate Random noise using Simulink & display histogram plots of Gaussian and Uniform noise.

### Theory

You can generate noise for communication system modelling using the MATLAB® Function block with a random number generator. This example generates and displays histogram plots of Gaussian, Rayleigh, Rician, and Uniform noise.

```
┌────────────────────────────────────────────────────────────┐
│  ┌──────────────┐     ┌────────────┐   ┌─────────────────┐│
│  │ Gaussian     │──►  │ Histogram  │──►│ Gaussian Noise  ││
│  │ Noise (fcn)  │     │            │   │ Array Plot      ││
│  └──────────────┘     └────────────┘   └─────────────────┘│
│                                                            │
│  ┌──────────────┐     ┌────────────┐   ┌─────────────────┐│
│  │ Rayleigh     │──►  │ Histogram  │──►│ Rayleigh Noise  ││
│  │ Noise (fcn)  │     │            │   │ Array Plot      ││
│  └──────────────┘     └────────────┘   └─────────────────┘│
│                                                            │
│  ┌──────────────┐     ┌────────────┐   ┌─────────────────┐│
│  │ Rician       │──►  │ Histogram  │──►│ Rician Noise    ││
│  │ Noise (fcn)  │     │            │   │ Array Plot      ││
│  └──────────────┘     └────────────┘   └─────────────────┘│
│                                                            │
│  ┌──────────────┐     ┌────────────┐   ┌─────────────────┐│
│  │ Uniform      │──►  │ Histogram  │──►│ Uniform Noise   ││
│  │ Noise (fcn)  │     │            │   │ Array Plot      ││
│  └──────────────┘     └────────────┘   └─────────────────┘│
└────────────────────────────────────────────────────────────┘
```

> **Figure 4a:** Random Noise generation using Simulink — four noise types (Gaussian, Rayleigh, Rician, Uniform), each connected to a Histogram block and Array Plot

For each MATLAB Function block the **Samples per frame** parameter maps to `spf`. Similarly, **Seed** maps to `seed`.

- **Gaussian Noise** MATLAB Function: `y = wgn(spf, 1, p)`
- **Rayleigh Noise** MATLAB Function: `y = abs(alpha * (randn(spf,1) + 1i * randn(spf,1)))`
- **Rician Noise** MATLAB Function:
  - `m1 = sqrt(2*K) * s`
  - `m2 = 0`
  - `y = sqrt((s² * randn(spf,1) + m1)² + (s² * randn(spf,1) + m2)²)`
- **Uniform Noise** MATLAB Function: `y = lb + (ub - lb) * rand(spf, 1)`

### Simulink Model (Gaussian & Uniform Noise)

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ┌──────────────────┐   ┌───────────┐   ┌───────────────┐  │
│  │ Gaussian Noise   │──►│ Histogram1│──►│ Gaussian Noise│  │
│  │ Source           │   │           │   │ (Array Plot)  │  │
│  └──────────────────┘   └───────────┘   └───────────────┘  │
│                                                             │
│  ┌──────────────────┐   ┌───────────┐   ┌───────────────┐  │
│  │ Uniform Noise    │──►│ Histogram │──►│ Uniform Noise │  │
│  │ Source           │   │           │   │ (Array Plot)  │  │
│  └──────────────────┘   └───────────┘   └───────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

> **Figure 4b:** Simulink model — two noise sources (Gaussian and Uniform), each connected to a Histogram block and an Array Plot display

### Procedure

1. Connect the blocks as shown in the diagram.
2. For **Gaussian noise**: source type = Gaussian, mean = 0, variance = 1.
3. For **Uniform noise**: source type = Uniform, mean = 0, variance = 1.
4. Set histogram lower limit = **-5**, upper limit = **5**, number of bins = **50**.
5. Set "Find the histogram over" as **each column**.
6. Observe the output in the Array plot.

### Output

**Figure 4c — Histogram of Gaussian Noise:**
```
Amplitude
 0.08 │              ●●
 0.07 │            ●●●●●
 0.06 │          ●●●●●●●●
 0.05 │        ●●●●●●●●●●●
 0.04 │      ●●●●●●●●●●●●●●
 0.03 │    ●●●●●●●●●●●●●●●●●●
 0.02 │  ●●●●●●●●●●●●●●●●●●●●●●
 0.01 │●●●●●●●●●●●●●●●●●●●●●●●●●●●●
      └─────────────────────────────────► Bin (0–48)
```
> Bell-shaped (Gaussian) distribution, peak near bin 24 (~amplitude 0.07–0.08), tapering off symmetrically on both sides

**Figure 4d — Histogram of Uniform Noise:**
```
Amplitude
 0.21 │                    ████
 0.18 │                    ████
 0.15 │                    ████
 0.12 │                    ████
 0.09 │                    ████
 0.06 │                    ████
 0.03 │                    ████
      └──────────────────────────────────► Bin (0–48)
```
> Flat-top (Uniform) distribution — all amplitude concentrated in 4–5 consecutive central bins (bins ~24–27), near-zero outside that range

**Result:**

---

## Experiment No. 5 — Equalization, Convolution, and Cyclic Prefix Addition on Basic OFDM

**Aim:** To perform equalization, convolution and cyclic prefix addition on basic OFDM.

### Theory

**Equalization** is the reversal of distortion incurred by a signal transmitted through a channel. Equalizers are used to render the frequency response flat from end-to-end. When a channel has been equalized, the frequency domain attributes of the signal at the input are faithfully reproduced at the output. Telephones, DSL lines and television cables use equalizers to prepare data signals for transmission.

**Convolution** is a mathematical way of combining two signals to form a third signal. It is the single most important technique in Digital Signal Processing. Using the strategy of impulse decomposition, systems are described by a signal called the impulse response. Convolution relates the three signals of interest: the input signal, the output signal, and the impulse response.

**Cyclic Prefix (CP)** is a technique used in OFDM systems to mitigate the effects of multipath fading and inter-symbol interference (ISI). CP is a portion of the end of an OFDM symbol that is copied and appended to the beginning of the same symbol. The length of the CP is usually chosen to be equal to or longer than the maximum expected delay spread of the channel.

CP works by creating a circular convolution between the transmitted OFDM symbol and the channel impulse response. This simplifies the equalization process at the receiver, since a simple one-tap frequency-domain equalizer can be applied to each subcarrier.

**Advantages of CP:**
- Requires only a one-tap equalizer per subcarrier
- Preserves the orthogonality of the subcarriers and eliminates ISI
- Enables simple and efficient channel estimation
- Allows flexible and adaptive allocation of subcarriers, power, and modulation schemes

**Disadvantages of CP:**
- Reduces spectral efficiency and data rate (overhead)
- Increases PAPR
- Requires precise synchronization at the receiver

### MATLAB Program

```matlab
clc;
clear;
close all;

u1 = 1:8;
h = [0.4 1 0.4];

figure
subplot(2,1,1)
stem(u1);
axis([0 10 0 10])
title("Input signal")

subplot(2,1,2)
stem(h,'^');
axis([0 10 0 2])
title("Channel impulse response")

N = length(u1);
yl1 = conv(u1,h);
yc1 = cconv(u1,h,N);

figure;
stem(yl1,"x")
hold on;
stem(yc1,"o")
title(["Convolution Results, N=",int2str(N)])
legend ("Linear","Circular","Location","northwest")

L = length(h);           % Length of channel
N = length(u1);          % Length of input signal
ucp = u1(N-L+1:N);       % Use last samples of input signal as the CP
u2 = [ucp u1];           % Prepend the CP to the input signal
yl2 = conv(u2,h);        % Convolution of input+CP and channel
yl2 = yl2(L+1:end);      % Remove CP to compare signals

figure;
stem(yl2,"x")
hold on;
stem(yc1,"o")
title("Convolution Results with Cyclic Prefix")
legend ("Linear","Circular","Location","northwest")

if max(yc1 - yl2(1:N)) < 1e-8
    disp("Linear and circular convolution sequences match.")
else
    disp("Received symbols do not match transmitted symbols.")
end
```

### Output

**Figure 5a — Input and Channel Impulse Response:**
```
Input signal
  10 │                              ●       ●
   8 │                         ●
   6 │                    ●
   4 │               ●
   2 │          ●
   0 │     ●
     └────────────────────────────────────► Index (0–10)

Channel impulse response
   2 │          △           (peak at index 2, value=1)
 1.5 │
   1 │     △                (index 1, value=0.4)
 0.5 │          △           (index 3, value=0.4)
   0 └────────────────────────────────────► Index (0–10)
```

**Figure 5b — Convolution Results (N=8):**
```
  14 │                                  ●  (circular)
  12 │                              ×      (linear)
  10 │                         ●
   8 │                    ●
   6 │               ●
   4 │          ●
   2 │     ×
   0 └────────────────────────────────────► Index (1–10)
  Legend: × Linear   ○ Circular
```

**Figure 5c — Convolution Results with Cyclic Prefix:**
```
  14 │                                  ●  (circular)
  12 │                              ×      (linear+CP)
  10 │                         ●
   8 │                    ●
   6 │               ●
   4 │          ●    ●
   2 │     ●
   0 └────────────────────────────────────► Index (1–10)
  Legend: × Linear   ○ Circular  (now matching after CP)
```

**Result:**

---

## Experiment No. 6 — QPSK Transmitter and Receiver in Simulink

**Aim:** To design a QPSK Transmitter and Receiver by creating a Model in SIMULINK.

### Theory

Quadrature Phase Shift Keying (QPSK) is a variation of BPSK, and it is also a Double Side Band Suppressed Carrier (DSBSC) modulation scheme, which sends two bits of digital information at a time, called **dibits**. Instead of converting digital bits into a series of digital stream, it converts them into bit pairs. This decreases the data bit rate to half, allowing space for other users.

### QPSK Modulator

```
                                PSK_I
                            ┌────(×)────────────────────┐
                            │     ▲ LO (Carrier)        │
  Digital  ┌──────┐  ┌──────────────────────────────┐   │    QPSK
  data ───►│ Odd  │  │                              │   ├──► Output
           │ bits │  │ 2-bit Serial-to-Parallel     │   │
           │ Even │  │ Converter / Bit-Splitter     │   │
           │ bits │  └───────────────────────────────┘   │
           └──────┘           │  Phase Shifter (90°)      │
                              └────(×)────────────────────┘
                                PSK_Q
```

> **Figure 6a:** QPSK Modulator — bit-splitter separates odd/even bits; each multiplied with in-phase and quadrature carrier; outputs summed to produce QPSK

### QPSK Modulated Wave

> **Figure 6b:** QPSK Modulated Wave — carrier/channel sinusoid shown on top row; four modulating conditions (00, 10, 01, 11) producing different phase states; modulated result shown below

```
Carrier / Channel:   /\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/

Modulating:  │──── 0 (00) ────│── 2 (10) ──│── 1 (01) ──│─ 3 (11) ─│

Modulated:   /\/\/\/\ /\/\/\/\/\ /\/\ /\/\/\ /\
             (different phase for each dibit pair)
```

### QPSK Demodulator

```
           PSK_I
           ──►(×)──►[BPF]──►[∫]──────────────┐
                ▲ Local                        │  Odd   Even    Data
QPSK     │──►[∅]  Carrier                     ├──bits──bits──►──
Input    │     │  /\/\                         │  2-bit Parallel-to-serial
           ──►(×)──►[BPF]──►[∫]──────────────┘        Converter
           PSK_Q
```

> **Figure 6c:** QPSK Demodulator — two product detectors, two BPFs, two integrators, and a 2-bit parallel-to-serial converter

### Simulink Model

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Random                                               ┌──────────┐ │
│  Integer ──► QPSK Modulator ──► AWGN ──► QPSK Demod ─┤  Scope   │ │
│  Generator    Baseband          Channel   Baseband    └──────────┘ │
│                                                                     │
│                            ┌─ Sine Wave Function ─►(×)──►Add ─►┐  │
│                            │                        ▲           │  │
│                            │ Complex to Real-Imag ──┘           │  │
│                            │                                     │  │
│                            └─ Sine Wave Function1 ──► Product1 ─┘  │
│                                                         ▲           │
│                                                    Scope1           │
└─────────────────────────────────────────────────────────────────────┘
```

> **Figure 6d:** Simulink Model for QPSK Transmitter and Receiver — Random Integer Generator → QPSK Modulator Baseband → AWGN Channel → QPSK Demodulator Baseband → Scope; additional Sine Wave Function blocks for signal reconstruction

### Output

**Figure 6e — Scope1 (QPSK Modulator output):**
```
Row 1 (digital input): Discrete pulse waveform, amplitude 0–3
│ ┌──┐   ┌───────┐       ┌───┐       ┌──┐
│ │  │   │       │       │   │       │  │
└─┘  └───┘       └───────┘   └───────┘  └──► time (838–852)

Row 2 (modulated RF): Dense sinusoidal QPSK waveform amplitude ±1
│/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/│
└────────────────────────────────────────────► time (838–852)
```

**Figure 6f — Scope (QPSK Demodulator output):**
```
Row 1: Recovered digital signal (matches input)
Row 2: Recovered digital signal with minor noise artifacts
      Both waveforms show pulse patterns from 825–855 time units
```

**Result:**

---

## Experiment No. 7 — Design and Implementation of Low Pass and High Pass Filter

**Aim:** To design and implement Low pass and High pass filter.

### Theory

**Low Pass Filter (LPF):** A low-pass filter is the type of frequency domain filter used for smoothing signals. It attenuates high-frequency components and preserves low-frequency components.

**High Pass Filter (HPF):** A high-pass filter is the type of frequency domain filter used for sharpening signals. It attenuates low-frequency components and preserves high-frequency components.

Low-pass and high-pass filters find applications in audio processing, image processing, communication systems, and biomedical signal processing.

### Frequency Response Diagrams

```
      LPF                              HPF
V_o/V_i                          V_o/V_i
  ▲                                  ▲
  │████████                          │
  │        █                         │         ████████
  │         ██                       │        █
  │           ████                   │       █
  └──────────────────► f             └──────────────────► f
          f_OH                              f_OL
```

> **Figure 7a:** Low Pass Filter response — passes frequencies below f_OH
> **Figure 7b:** High Pass Filter response — passes frequencies above f_OL

### Simulink Model

```
┌──────────────────────────────────────────────────────────────────────┐
│                                                                      │
│  Sine Wave ──────────────────────────────────────────────────────►  │
│               ─► Add ──► Butterworth LPF ──────────────────────────►│ Scope
│  Signal                  (Analog Filter Design)                     │
│  Generator1                                                          │
│                                                                      │
│  Sine Wave1 ─────────────────────────────────────────────────────►  │
│               ─► Add1 ─► Butterworth HPF ──────────────────────────►│
│  Signal                  (Analog Filter Design1)                    │
│  Generator2                                                          │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

> **Figure 7c:** Simulink Model — two signal paths, each with a Sine Wave source, Signal Generator (noise), Adder, and Butterworth Analog Filter (one LPF, one HPF), all feeding a single Scope

### Procedure

1. Sine wave generator and random noise generator are added to produce a noisy sinusoidal signal.
2. **Low pass Butterworth filter** of order 8, with cut-off frequency **30 rad/s** is designed.
3. **High pass Butterworth filter** of order 8, with cut-off frequency **10 rad/s** is designed.
4. The output is observed in the scope.

### Output

> **Figure 7d:** LPF and HPF outputs — 4-panel scope display:
> - **Panel 1 (Input signal LPF path):** Noisy sinusoidal wave, amplitude ±5, time 0–100
> - **Panel 2 (Low pass filtered signal):** Smoother sinusoidal wave, noise partially removed
> - **Panel 3 (Input signal HPF path):** Noisy signal with dense high-frequency components
> - **Panel 4 (High pass filtered signal):** Only high-frequency noise components remain, low-frequency sine removed

**Result:**

---

## Experiment No. 8 — Design and Implementation of Band Pass and Band Reject Filter

**Aim:** To design and implement Band Pass and Band Reject filter.

### Theory

A **band pass filter** is a combination of a high pass and a low pass filter. It allows only a selected range of frequencies to pass through. It is designed such that the cut-off frequency of the LPF is higher than the cut-off frequency of the HPF, allowing only a selected range of frequencies through.

A **band stop filter** (also known as a **notch filter**) is used in circuits that block only a selected range of frequencies and allows others to pass through. It is the inverse of the band pass filter.

### Frequency Response Diagrams

```
    Band Pass Filter                     Band Reject Filter
V_o/V_i                              V_o/V_i
  ▲                                    ▲
  │         ████                       │████           ████
  │        █    █                      │    █         █
  │       █      █                     │     █       █
  │      █        █                    │      ███████
  └───────────────────► F              └────────────────────► F
       f_cL  f_cH                            f_cL f_cH
```

> **Figure 8a:** Band Pass Filter — passes frequencies between f_cL and f_cH
> **Figure 8b:** Band Reject Filter — blocks frequencies between f_cL and f_cH

### Simulink Model

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  Sine Wave ──┐                                                   │
│              ├──► Add ──► Bandpass Filter ──────────────────────►│
│  Signal Gen1─┘                                                   │ Scope
│                           Bandstop Filter ──────────────────────►│
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

> **Figure 8c:** Simulink Model — Sine Wave and Signal Generator (noise) summed; fed into Bandpass Filter and Bandstop Filter in parallel; both outputs to Scope

### Procedure

1. Sine wave generator and random noise generator are added to produce a noisy sinusoidal signal.
2. **Band pass filter** design:
   - HPF: stop band cutoff = 20 Hz, pass band = 30 Hz
   - LPF: pass band = 40 Hz, stop band = 50 Hz
   - Pass band attenuation = 1 dB, stop band attenuation = 80 dB
   - Input sampling rate = 256 samples per second
3. **Band stop filter** design:
   - LPF: stop band cutoff = 25 Hz, stop band = 35 Hz
   - HPF: stop band = 40 Hz, pass band = 50 Hz
   - Pass band ripple = 1 dB, stop band ripple = 60 dB
4. The output is observed in the scope.

### Output

> **Figure 8d:** Output Waveforms of Band Pass and Band Reject filters — 5-panel scope display (time 0–500):
> - **Panel 1 (Sine wave):** Clean sinusoidal signal
> - **Panel 2 (Noise):** Wideband random noise
> - **Panel 3 (Input signal):** Noisy sinusoid (sum of panels 1 and 2)
> - **Panel 4 (Band pass filtered signal):** Predominantly sinusoidal with bandpass frequencies preserved
> - **Panel 5 (Band stop filtered signal):** High-frequency noise remains; sine component removed

**Result:**

---

## Experiment No. 9 — Scatter Plots & Eye Diagrams of a QPSK Signal in Presence of AWGN

**Aim:** To obtain the scatter plots & eye diagrams of a QPSK signal to visualize the signal behaviour in presence of AWGN.

### Theory

The most appropriate modulation and channel coding for a Very Small Aperture Terminal (VSAT) system is Quadrature Phase Shift Keying (QPSK). In this experiment, a Simulink based QPSK system is simulated to study the characteristic performance analysis of Additive White Gaussian Noise (AWGN) channel. Simulation study helps to visualize eye-diagram and Root Raised Cosine (RRC) Filter with scatter plot.

The error rate is calculated by comparing a transmitted data stream with a received data stream with the help of delay introduction. The Bit Error Rate (BER) curve for a Communication system illustrates the relationship between power in the transmitted signal in terms of signal-to-noise ratio (SNR) and the resulting BER for the system.

### Simulink Model

```
┌───────────────────────────────────────────────────────────────────────┐
│                                                                       │
│                                    ┌──────────────────────────────┐  │
│                                    │  Constellation Diagram       │  │
│                                    └──────────────────────────────┘  │
│  Random                                                               │
│  Integer ──► QPSK Modulator ──► AWGN ──► QPSK Demodulator ──► Scope │
│  Generator    Baseband          Channel   Baseband                    │
│                                                                       │
│              ┌─────────────┐          ┌─────────────┐                │
│              │ Eye Diagram │          │ Eye Diagram1│                │
│              └─────────────┘          └─────────────┘                │
│             (before AWGN)              (after AWGN)                   │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
```

> **Figure 9a:** Simulink model for QPSK Modulator and Demodulator with and without noise — Random Integer Generator → QPSK Modulator Baseband → (Eye Diagram before noise) → AWGN Channel → (Eye Diagram after noise) → QPSK Demodulator Baseband → Scope + Constellation Diagram

### Procedure

1. Connect the blocks as shown in the block diagram.
2. For random integer: set size = **4**, sample time = **0.001**, samples per frame = **1**.
3. For QPSK modulator and demodulator: phase offset = **pi/4**, constellation ordering = **Grey**, input type = **integer**.
4. For AWGN: input seed = **67**, SNR = **10 dB**.
5. Output is observed in scope.

### Output

**Figure 9b — Eye Diagram of QPSK signal WITHOUT noise:**
```
Real Amplitude
  1.0 │   /\   /\   /\   /\   /\   /\   /\   /\
  0.8 │  /  \ /  \ /  \ /  \ /  \ /  \ /  \ /  \
  0.6 │ /    X    X    X    X    X    X    X    \
  0.4 │/     |    |    |    |    |    |    |    \
  0.2 │
  0.0 │
 -0.2 │
 -0.4 │
 -0.6 │
 -0.8 │\    /\   /\   /\   /\   /\   /\   /\   /
 -1.0 │ \  / \  / \  / \  / \  / \  / \  / \  /
      └──────────────────────────────────────────► Time (0–0.016)
```
> Clear "eye opening" visible — widely open eye indicates clean signal with good margin for decision

**Figure 9c — Eye Diagram of QPSK signal WITH noise:**
```
Real Amplitude
  2.0 │ Multiple crossing paths — eye partially closed
  1.5 │ ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
  1.0 │ /\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\
  0.5 │ Many overlapping trajectories visible
  0.0 │
 -0.5 │
 -1.0 │ /\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\
 -1.5 │ ≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈≈
      └──────────────────────────────────────────► Time (0–0.016)
```
> Eye is more closed due to AWGN — multiple noisy trajectories reduce the eye opening

**Figure 9d — Transmitted and Received QPSK signal with noise:**
```
Input signal:   Discrete pulse stream (amplitude 0–3), time 3.42–3.56
Output signal:  Near-identical pulse stream with minor noise distortions
```

**Figure 9e — Constellation Diagram of QPSK signal with noise:**
```
Quadrature Amplitude
  1.4 │
  1.2 │
  0.8 │        +               +
  0.6 │   (ideal QPSK points at ±0.7, ±0.7)
  0.4 │
  0.2 │
  0.0 │
 -0.2 │
 -0.4 │
 -0.8 │        +               +
 -1.0 │
      └──────────────────────────────────────────► In-phase Amplitude
           -2.8                              2.8
```
> 4 constellation points at 45°, 135°, 225°, 315° (Grey encoded); with SNR=10dB, points remain tightly clustered

**Result:**

---

## Experiment No. 10 — Perform OFDM Modulation and Demodulation

**Aim:** To perform OFDM Modulation and Demodulation.

### Theory

Orthogonal Frequency Division Multiplexing (OFDM) is a type of multicarrier modulation technique in which a higher data stream is divided into a number of lower data streams and transmitted over a large number of subcarriers. Various digital modulation techniques can be combined with OFDM for enhancing performance. This experiment focuses on the MATLAB Simulink model of BPSK, QPSK and QAM based OFDM system which calculates the BER.

### OFDM System Block Diagram

```
        f₀ = 1/T_sym
Bit ──► PSK/QAM ──► S/P ──► X[0] ──(×)f₀──────────────────────────────► Y[0] ──► P/S ──► Demapper ──► Bit
stream  (mapper)           X[1] ──(×)f₁                                  Y[1]                          stream
                           X[2] ──(×)f₂         OFDM Symbol              Y[2]
                           X[3] ──(×)f₃    ──────────────────          Y[3]
                           X[4] ──(×)f₄   T_sym: OFDM symbol duration  Y[4]
                           X[5] ──(×)f₅──────────────────────────────► Y[5]
```

> **Figure 10a:** OFDM Modulation and Demodulation — serial data mapped to symbols, split into parallel subcarriers, modulated at orthogonal frequencies (f₀ through f₅), combined as OFDM symbol; receiver performs reverse process

### Simulink Model

```
┌────────────────────────────────────────────────────────────────────────┐
│                                                                        │
│  Bernoulli ──► QPSK ──► IFFT ──────────────────────────────────────►  │
│  Binary                   ▲                                           │
│                        Binary Data  Modulated Symbols                 │
│                        (Display)    (Display)        IFFT constell.   │
│                                                                        │
│              ──► Tx   ──► Error Rate ──► 4.104e+06                    │
│              ──► Rx       Calculation   9.945e+06                     │
│                                         0.4127 (BER)                  │
│                                                                        │
│                    Signal ──► |u|∠u ──► Add ──────────────────────►  │
│                    (random                 ▲                          │ Scope
│                     wave)                  └──────── |u|u ◄──────────│
│                                                                       │
│                    QPSK ◄── FFT ◄────────────────────────────────────│
│                    (Demod)                     FFT constellation      │
│                                                                        │
│              Constellation after FFT to the noisy IFFT                │
└────────────────────────────────────────────────────────────────────────┘
```

> **Figure 10b:** Simulink Model of OFDM Modulation and Demodulation — Bernoulli Binary → QPSK modulator → IFFT (OFDM modulator) → noise addition → FFT (OFDM demodulator) → QPSK demodulator; Error Rate Calculation block measures BER; constellation diagrams shown at IFFT and FFT outputs

### Procedure

1. Connect the blocks as shown in the diagram.
2. For **Bernoulli Binary** block: source of initial seed = parameter, initial seed = **61**, sample time = `stime`, samples per frame = **200**, output data type = **double**.
3. For **QPSK**: input type = bit, M array number = `M`, phase offset = `pi/M`.
4. Choose random wave for signal.
5. For **FFT** and **IFFT**: choose **auto** mode of implementation.

### Output

**Figure 10c — Constellation after FFT to the noisy IFFT:**
```
Quadrature Amplitude
 1.2 │                 • (single noisy point)
 0.9 │
 0.6 │      +                       +
 0.3 │                         •
 0.0 │                    •
-0.3 │
-0.6 │      +                       +
-0.9 │ •         •
-1.2 │       •
      └──────────────────────────────────────────► In-phase Amplitude
           -1.2                              1.2
```
> Scattered points near ideal QPSK constellation (+,+), (+,−), (−,+), (−,−); noise causes deviation

**Figure 10d — FFT Constellation:**
```
Quadrature Amplitude
 1.2 │
 0.9 │
 0.6 │      +                       +
 0.3 │              •••••••••
 0.0 │           ••••••••••••
-0.3 │              •••••••••
-0.6 │      +                       +
      └──────────────────────────────────────────► In-phase Amplitude
           -1.2                              1.2
```
> Points form a cluster between the four QPSK constellation points due to channel noise

**Figure 10e — IFFT Constellation:**
```
Quadrature Amplitude
 0.6 │      +                    −
 0.3 │         ••••••
 0.0 │       ••••••••••
-0.3 │         ••••••
-0.6 │      +                    −
      └──────────────────────────────────────────► In-phase Amplitude
           -1.2                              1.2
```
> Cluster of received points centered near origin due to IFFT operation; ideal constellation points shown at corners

**Figure 10f — OFDM and Received Signal:**
```
OFDM signal (amplitude ~0.19–0.27):
  0.27 │       ║           ║           ║
  0.24 │   ║   ║   ║       ║   ║       ║
  0.21 │
       └──────────────────────────────────────────► Time (1.4779–1.4794)

Received signal (amplitude −0.4 to 0.6):
  0.6 │ ██████████████████████████████████████████
  0.4 │ ██████████████████████████████████████████
  0.2 │
  0.0 │
 -0.2 │
 -0.4 │
       └──────────────────────────────────────────► Time (1.4779–1.4794)
```

**Result:**

---

## Viva Questions

### Experiment 1 — Generation of Basic Signals

1. **What is Simulink, and how is it different from MATLAB?**
   Simulink is a graphical programming environment in MATLAB used for modeling, simulating, and analyzing dynamic systems. Unlike MATLAB, which is text-based, Simulink uses block diagrams for system representation.

2. **What are the different types of basic signals that can be generated in Simulink?**
   The basic signals include: Sine Wave, Square Wave, Sawtooth Wave, Step Signal, Pulse Signal, Ramp Signal.

3. **What is a sine wave?**
   Sine waves are continuous, periodic signals characterized by their smooth, oscillatory waveform. They are fundamental in analog communication systems, serving as carriers for transmitting information through AM, FM, and PM.

4. **How do you generate a sine wave in Simulink?**
   A sine wave can be generated using the **Sine Wave** block from the Sources library. The frequency, amplitude, phase, and sample time can be adjusted.

5. **What parameters can be configured in the Sine Wave block?**
   Amplitude, Frequency, Phase, Sample time.

6. **What is a square wave?**
   Square waves feature sharp changes between high and low discrete levels. They are composed of odd harmonics and used as clock signals for digital synchronization and PWM.

7. **What is a triangle wave?**
   Triangle waves have linearly increasing and decreasing slopes. They are used in FM synthesis and PLL circuits for frequency tracking and synchronization.

8. **What is a ramp signal?**
   Ramp signals exhibit a linearly increasing or decreasing amplitude over time. They are used for pulse shaping and in radar systems for LFM waveform generation.

9. **What are the applications of sine wave and triangular wave?**

   *Sine Wave:* AC power supply, communication systems (AM/FM radio), signal processing (Fourier analysis), mechanical vibrations, medical imaging (ultrasound, MRI).

   *Triangular Wave:* Signal modulation, analog synthesizers (FM synthesis), testing/measurement (oscilloscopes), PWM circuits, power electronics.

10. **What are the applications of square wave and ramp signal?**

    *Ramp Signal:* Control systems (stability analysis), oscilloscope sweep control, motion control (uniform acceleration), image processing (edge detection).

    *Square Wave:* Digital electronics (digital signals), clock signals (synchronous circuits), PWM (motor speed control, LED dimming), communication systems (digital signal processing), testing and troubleshooting.

---

### Experiment 2 — DPSK

1. **What is DPSK?**
   DPSK encodes information in the phase difference between consecutive signal elements, eliminating the need for a reference carrier at the receiver.

2. **How does DPSK differ from PSK?**
   PSK uses absolute phase values; DPSK uses relative phase differences between successive bits, allowing non-coherent detection.

3. **Why is DPSK preferred over PSK in some applications?**
   DPSK does not require a coherent carrier, reducing system complexity, though it has slightly higher BER.

4. **What is the role of a differential encoder in DPSK?**
   It ensures each bit is represented by a phase change rather than an absolute phase value.

5. **What is the main disadvantage of DPSK?**
   Higher BER compared to coherent PSK; errors in one bit can propagate to the next bit.

6. **How does a differential encoder work in DPSK modulation?**
   If bit = 1, phase remains the same. If bit = 0, phase shifts by 180°.

7. **What blocks are used in Simulink to generate DPSK?**
   Bernoulli Binary Generator, DPSK Modulator Baseband, Scope Blocks.

8. **How does the carrier signal affect the DPSK modulation process?**
   DPSK does not use a separate carrier reference for detection; phase change itself encodes information.

9. **What happens if the delay block is not used in DPSK demodulation?**
   The receiver cannot compare phase differences, leading to incorrect demodulation.

10. **What are practical applications of DPSK?**
    Wireless communication (Wi-Fi, Bluetooth), satellite and optical communication, RFID, powerline communication systems.

---

### Experiment 3 — Multiband Signal

1. **What is a multiband signal?**
   A bandlimited signal with spectral support restricted to several continuous intervals (bands), with no information outside those bands.

2. **What is the significance of multiband signals?**
   Efficient spectrum use, multi-carrier modulation (OFDM), parallel data transmission in different frequency bands.

3. **What are the applications of multiband signals?**
   5G and LTE, Wi-Fi and Bluetooth, cognitive radio (dynamic spectrum allocation), radar and satellite communication.

4. **What happens if the frequency bands overlap?**
   Causes ISI and distortion; guard bands and proper filtering are needed to prevent interference.

5. **What is the role of filters in multiband signal generation?**
   Bandpass filters keep each frequency band within its designated range, preventing interference.

6. **How does a multiband signal improve spectrum efficiency?**
   Using multiple simultaneous frequency bands increases data throughput and optimizes spectral usage.

7. **What are the challenges in generating and processing multiband signals?**
   Synchronization between bands, inter-band interference, complex receiver design.

8. **How can you analyze the bandwidth of a multiband signal?**
   Using the Spectrum Analyzer block or `spectrumAnalyzer` function in MATLAB.

9. **What are the key components in the Communications Toolbox for multiband signals?**
   Signal generation functions (`sin`, `sawtooth`), frequency shifting (`comm.FrequencyShift`), `comm.MultibandCombiner`.

10. **How do you combine multiple signals into a single multiband signal in Simulink?**
    The **Sum Block** is used to add different band-limited signals together.

---

### Experiment 4 — Random Noise Generation

1. **What is random noise?**
   An unpredictable signal that varies over time, used to simulate real-world interference.

2. **What are the types of random noise?**
   Gaussian noise, Uniform noise, Impulse noise, White noise.

3. **What is the significance of random noise in communication systems?**
   Simulates real-world interference, helps test signal robustness, used in filter design and performance evaluation.

4. **How do you display histogram plots in Simulink?**
   Generate noise → connect to **Histogram Block** → run simulation → observe distribution.

5. **What is the purpose of the histogram in noise analysis?**
   Shows the probability distribution of noise values to verify expected distribution.

6. **What is Gaussian noise?**
   Noise with a bell-shaped (normal) probability distribution; most values near the mean.

7. **Where is Gaussian noise commonly found?**
   Thermal noise in electrical circuits, channel noise in wireless communication, image sensor noise.

8. **What is uniform noise?**
   Noise with constant probability for all values within a specific range [a, b].

9. **Where is uniform noise used?**
   Testing systems with random input signals, cryptography, Monte Carlo simulations.

10. **What is the difference between white noise and Gaussian noise?**
    White noise has equal power across all frequencies. Gaussian noise refers to amplitude distribution following a Gaussian curve, which may or may not be white.

---

### Experiment 5 — Equalization, Convolution, and Cyclic Prefix on OFDM

1. **Define OFDM.**
   A high-efficiency modulation technique dividing data across multiple orthogonal subcarriers, used in Wi-Fi, LTE, and 5G.

2. **How does OFDM combat ISI?**
   Through Cyclic Prefix (CP), extended symbol duration, parallel transmission on low-rate subcarriers, and robustness to frequency-selective fading.

3. **What is the role of IFFT in OFDM?**
   Converts frequency-domain subcarriers into a time-domain signal for transmission while maintaining orthogonality.

4. **What is the purpose of equalization in OFDM?**
   Corrects channel-induced distortion from multipath propagation, frequency-selective fading, and ISI.

5. **Types of equalizers used in OFDM:**
   Zero-Forcing (ZF), MMSE, Decision Feedback Equalizer (DFE), Adaptive Equalizer, Frequency Domain Equalizer (FDE).

6. **Difference between frequency-domain and time-domain equalizers:**
   Frequency-domain equalizers (used in OFDM) handle frequency-selective fading efficiently using FFT; time-domain equalizers handle ISI but are more complex.

7. **Define MMSE equalizer.**
   Minimizes the mean square error between transmitted and received signals, balancing channel distortion correction and noise enhancement.

8. **What role does convolution play in OFDM?**
   Multipath propagation convolves transmitted signal with channel impulse response, causing distortion; CP transforms linear convolution to circular convolution.

9. **Difference between convolutional coding and block coding:**
   Convolutional coding is better for real-time transmission and burst errors; block coding is simpler for fixed-size data blocks.

10. **What is a cyclic prefix and why is it added?**
    CP is a copy of the last portion of the OFDM symbol prepended to the front, providing a guard interval to prevent ISI and enabling FFT-based signal processing.

---

### Experiment 6 — QPSK Transmitter and Receiver

1. **What is QPSK?**
   A phase modulation scheme encoding 2 bits per symbol using four phase states: 0°, 90°, 180°, and 270°.

2. **What is the basic principle of a QPSK transmitter?**
   Bit Source → Bit-to-Symbol Mapping → I/Q component separation → carrier modulation → summing → transmission.

3. **What is the role of I and Q components in QPSK?**
   The In-phase (I) and Quadrature (Q) components are orthogonal (90° phase shift), each carrying one bit of a dibit, enabling 2 bits per symbol.

4. **How to implement QPSK modulation in Simulink?**
   Bit Generator → Serial-to-Parallel → Symbol Mapping → I/Q Channels → Carrier Modulation → Summing.

5. **What is the QPSK receiver structure?**
   Received Signal → Matched Filtering → Demodulation → Symbol Decision → Bit Mapping → Error Detection.

6. **How to handle noise in QPSK?**
   AWGN Channel block, Matched Filtering, BER analysis.

7. **Common errors in QPSK communication:**
   ISI, Phase Noise, Bit Errors.

8. **How to calculate BER in QPSK?**
   `BER = Number of Errors / Total Number of Bits Transmitted`

9. **Advantages of QPSK over BPSK:**
   Higher data rate, greater spectral efficiency, better bandwidth utilization.

10. **How to visualize QPSK signal in Simulink?**
    Scope block, Constellation Diagram block, Scatter Plot block.

---

### Experiment 7 — Low Pass and High Pass Filter

1. **Difference between LPF and HPF?**
   LPF passes frequencies below cutoff, attenuates above. HPF passes frequencies above cutoff, attenuates below.

2. **How is an LPF designed?**
   Using Butterworth, Chebyshev, or Elliptic filter algorithms based on desired passband ripple and stopband attenuation.

3. **How is an HPF designed?**
   Using FIR or IIR digital filter algorithms with the desired cutoff frequency and filter characteristics.

4. **Significance of cutoff frequency?**
   Defines the boundary between passband and stopband; at cutoff, output power is reduced by half (−3 dB).

5. **Frequency response of an LPF?**
   Frequencies below cutoff pass; frequencies above cutoff are attenuated.

6. **Frequency response of an HPF?**
   Frequencies above cutoff pass; frequencies below cutoff are attenuated.

7. **Key differences between analog and digital filters?**
   Analog filters: continuous-time, use R/L/C components. Digital filters: discrete-time, implemented as algorithms (FIR/IIR), more flexible and precise.

8. **Advantages of Butterworth filter?**
   Maximally flat response in passband, smooth roll-off, simplicity of design.

9. **How does filter order affect performance?**
   Higher order → steeper roll-off, sharper transition, more complex implementation. Lower order → gradual roll-off, simpler design.

10. **How to calculate filter order?**
    Using formulas based on desired cutoff frequency, passband ripple, and stopband attenuation specifications.

---

### Experiment 8 — Band Pass and Band Reject Filter

1. **What is a band-pass filter?**
   Allows frequencies within a specific range (bandwidth) to pass while attenuating all others.

2. **What is a band-reject (notch) filter?**
   Attenuates a specific range of frequencies while passing all others.

3. **Applications of band-pass and band-reject filters?**
   *Band-pass:* Audio processing, wireless communication, biomedical (EEG, ECG).
   *Band-reject:* Noise cancellation, power line interference suppression (50/60 Hz removal).

4. **Difference between active and passive filters?**
   Active filters use op-amps/transistors, can amplify signals, no inductors needed. Passive filters use R/L/C components, cannot amplify.

5. **Advantages of active filters over passive filters?**
   No inductors, can provide gain, better impedance matching, more stable design.

6. **How to design a band-pass filter?**
   Combine LPF and HPF such that HPF cutoff < LPF cutoff, defining the passband.

7. **How to design a band-reject filter?**
   Combine LPF and HPF in parallel with their cutoff frequencies defining the rejected band.

8. **Significance of cutoff frequencies?**
   Define the bandwidth in BPF and the rejected band in BRF.

9. **Key components in active band-pass and band-reject filters?**
   Resistors (R), capacitors (C), and operational amplifiers (op-amps).

10. **Significance of gain in a band-pass filter?**
    Determines amplification of passband signals; higher gain produces stronger output.

---

### Experiment 9 — Scatter Plots & Eye Diagrams of QPSK with AWGN

1. **What is QPSK?**
   A digital modulation scheme transmitting data by shifting carrier phase among four values (0°, 90°, 180°, 270°).

2. **What is a scatter plot in QPSK context?**
   A graphical representation of received signal points in the I-Q plane, showing modulation quality and noise effects.

3. **What is an eye diagram?**
   A tool that overlays multiple segments of a signal waveform to show signal integrity, noise effects, and timing errors.

4. **What is AWGN?**
   Additive White Gaussian Noise — constant power spectral density across all frequencies, Gaussian amplitude distribution.

5. **How does AWGN affect QPSK?**
   Introduces random variations in phase and amplitude, causing distortion in the constellation diagram and signal degradation.

6. **How does noise affect the scatter plot?**
   Constellation points spread around their ideal locations, forming clouds instead of precise points.

7. **What happens to the eye diagram with noise?**
   The eye opening closes; a completely closed eye indicates severe degradation.

8. **How does SNR impact scatter plot and eye diagram?**
   Higher SNR → well-defined points, wider eye. Lower SNR → more spread, closing eye.

9. **Why is QPSK preferred over BPSK?**
   QPSK transmits 2 bits per symbol, doubling the data rate without increasing bandwidth.

10. **What is Symbol Error Rate (SER) in QPSK?**
    Probability of incorrect symbol detection; increases as noise level increases.

---

### Experiment 10 — OFDM Modulation and Demodulation

1. **What is OFDM?**
   A digital modulation technique dividing a data stream into multiple parallel subcarriers, each modulated at a lower data rate.

2. **Why is OFDM used?**
   Improves spectral efficiency, reduces ISI, and provides robustness against multipath fading.

3. **Key applications of OFDM?**
   Wi-Fi (802.11a/g/n/ac/ax), LTE, 5G, DVB-T, ADSL, underwater communications.

4. **Main advantage of OFDM over single-carrier modulation?**
   Effectively combats multipath fading and ISI by distributing data across multiple orthogonal subcarriers.

5. **What is orthogonality in OFDM?**
   Ensures subcarriers do not interfere with each other, allowing efficient bandwidth utilization without ICI.

6. **How is OFDM modulation performed?**
   Serial-to-parallel conversion → symbol mapping (QPSK/QAM) → IFFT → add cyclic prefix → parallel-to-serial conversion.

7. **What is ISI and how does OFDM handle it?**
   ISI occurs when one symbol overlaps another due to multipath. OFDM minimizes it using cyclic prefix and subcarrier orthogonality.

8. **Role of IFFT and FFT in OFDM?**
   IFFT converts frequency-domain subcarriers to time-domain for transmission. FFT at receiver transforms back to frequency domain for decoding.

9. **Significance of cyclic prefix in OFDM?**
   Acts as guard interval to absorb ISI from multipath propagation and enables circular convolution model for simple equalization.

10. **What happens if cyclic prefix is too short?**
    May not fully eliminate ISI, causing signal distortion and degraded system performance.

---

## Institute Vision and Mission

### Institute Vision
Become a premier institution imparting quality education in engineering and management to meet the changing needs of society.

### Institute Mission
- **M1.** Create environment conducive for continuous learning through quality teaching and learning processes supported by modern infrastructure.
- **M2.** Promote Research and Innovation through collaboration with industries.
- **M3.** Inculcate ethical values and environmental consciousness through holistic education programs.

---

## Department Vision and Mission

### Department Vision
To provide quality technical education in Electronics and Communication Engineering focusing on global challenges and societal needs.

### Department Mission
- **M1.** Comprehensive outcome-based education in the field of Electronics and Communication Engineering through good practices of teaching–learning with strong industry–institute interaction.
- **M2.** Create state-of-the-art infrastructure that enables system and subsystem level development in hardware and software.
- **M3.** Prepare students for development, research, innovation in emerging areas of electronics and communication to become innovators, entrepreneurs and leaders in the domain and interdisciplinary areas.
- **M4.** Imbibe professional ethics and social values among the students with concern for environment.

---

*Communication Simulink Toolbox Laboratory Manual (ECE23607A) — Dept. of Electronics and Communication Engineering, Global Academy of Technology, Bengaluru-560 098*
