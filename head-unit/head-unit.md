# Head Unit

I have decided to build my own head unit as I want good audio and I also want to collect telemetry while driving the car. Notice this project assumes telemetry is collected directly from the **CAN Bus** of a standalone ECU (**Ecumaster EMU Black / PRO** or **Link G4X**), since the factory 1991 Toyota MR2 SW20 does not have a factory OBD2 / CAN bus.
This project also provides the possibility to use Android Auto and a hands-free system for picking up and making calls.

## Contents

1. [Parts](#parts)
    - [Computer](#computer)
    - [Audio](#audio)
    - [Power section Amplifier](#power-section-amplifier)
    - [Power section Raspberry Pi](#power-section-raspberry-pi)
    - [Software](#software)
    - [Additional parts](#additional-parts)
2. [Whole system high level schema](#whole-system-high-level-schema)
    - [Mermaid schema](#mermaid-schema)
    - [Picture](#picture)
3. [How to connect Amplifier](#how-to-connect-amplifier)
    - [Amplifier - Instruction step by step](#amplifier---instruction-step-by-step)
    - [Amplifier - High level schema (Mermaid)](#amplifier---high-level-schema-mermaid)
    - [Amplifier - High level schema (Plain)](#amplifier---high-level-schema-plain)
    - [Amplifier - High level schema (Picture)](#amplifier---high-level-schema-picture)
4. [How to connect Computer](#how-to-connect-computer)
    - [RPI5 - Instruction step by step](#rpi5---instruction-step-by-step)
    - [RPI5 - High level schema (Mermaid)](#rpi5---high-level-schema-mermaid)
    - [RPI5 - High level schema (Plain)](#rpi5---high-level-schema-plain)
    - [RPI5 - High level schema (Picture)](#rpi5---high-level-schema-picture)

## Parts

### Computer

1. Raspberry Pi 5 8GB RAM
2. Raspberry Pi Active Cooler
3. RTC JST Battery (CR1220)
4. Waveshare 2-CH CAN FD HAT (Waveshare 17075)
5. Waveshare PCIe to M.2 HAT+ adapter (Waveshare 26583)
6. Waveshare LCD IPS 7" Screen (Waveshare 11199)
7. Geekworm X1200 Raspberry Pi 5 UPS HAT + 2x high-drain 18650 cells (e.g., Sony/Murata VTC6 or Samsung 30Q)
8. SSD M.2 2230 PCIe NVMe 512GB (Western Digital SN530 SDBPTPZ-512G-1012)
9. 40-pin Extra-Tall Stacking Header (2x20) — mounted between Waveshare 26583 and Waveshare 17075 with Pin 27 (`ID_SD`) and Pin 28 (`ID_SC`) clipped/bent out to prevent HAT ID EEPROM (`0x50`) collision
10. Waterproof 1-Wire Temperature Probe DS18B20 (stainless steel sleeve, 0.5–1m) + 4.7 kΩ (0.25W) pull-up resistor — placed between the 18650 cells on X1200 and connected to `GPIO 17` (`Pin 11`)
11. External Momentary Push Button (NO – Normally Open) + 2-pin JST-XH connector pigtail — soldered in parallel to the onboard side SMD tactile power button pads on Geekworm X1200 for waking up the UPS after prolonged storage / BMS cutoff

### Audio

1. Audio Amplifier (Pioneer GM-D8704)
2. 2x front speaker + 2x tweeter component set (Audio System R165 EVO3, 3 Ω, 100W RMS)
3. 1x subwoofer 20cm 300W RMS / 500W Max (2x 150W RMS), Dual Voice Coil 2x 4 Ω (Audio System R08 EVO)
4. USB Sound Card Unitek Y-247A (USB-A to separate 3.5mm TRS Microphone and Headphone jacks)
5. Behringer U-CONTROL UCA202 USB Audio Interface (DAC)
6. 2x RCA (male) - RCA (male) shielded cable
7. Microphone (3.5mm TRS audio jack) or custom project:
   - Electret microphone capsule 2.2 kΩ; Ø9.7×5mm; 0.5mA; 1–10V; -24±3dB (PUI Audio AOM-5024L-HD-R)
   - Jack 3.5mm male TRS connector, 3-pole (Amphenol KS3PC-AU)
   - 3m of 2-core shielded audio cable (Tasker C114)
8. `[OPTIONAL]` 12V Time-Delay Relay (6–8s) OR 1-Channel 5V Optocoupler Relay Module (High-Level Trigger 3.3V) + 1A Fuse — optional add-on on the amplifier `REM` wire if turn-on pop occurs during bench testing

### Power section Amplifier

1. M8 Ring Terminal 16mm²
2. Fuse holder Mini-ANL 16mm² + Fuse 80A
3. Wire H01N2-D 16mm² (3m)
4. Wire OFC 2x2.5mm² to connect subwoofer (2m)
5. Speaker wire OFC 2x1.5mm² or 2x2.5mm² to connect front component speakers (8–10m)
6. Wire FLRY-B 1mm² for amplifier `REM` control signal (1m)

### Power section Raspberry Pi

1. M8 Ring Terminal 1.5mm² (connected downstream of Main Battery Isolator Switch; main battery terminal is already protected by the existing MTA main fuse)
2. Sealed fuse holder 1.5mm² + Fuse 5A (downstream of Main Battery Isolator Switch, feeding Relay Pin 30)
3. Inline fuse holder + Fuse 1A–2A (on the `IGN (IG1 / IG2)` trigger line feeding Relay Pin 86)
4. Automotive Relay JD 1914 (12V / 40A) + Flyback Diode 1N4007 across coil (`Pin 85` anode to `Pin 86` cathode), or relay with integrated flyback diode
5. Automotive TVS Diode (`SMBJ24A` or `1.5KE27A` unidirectional, or `1.5KE27CA` bidirectional) — wired **in parallel (shunt)** across `+12V` and `GND` at the DC-DC converter input (for unidirectional: cathode stripe to `+12V`, anode to `GND`)
6. Automotive / Industrial DC-DC Step-Down Converter (`9–36V DC → 5V / 10A` continuous) meeting project requirements: wide input range (`≤ 9V` for cranking dips up to `≥ 24–36V`), stable `5V` output (ideally adjustable to `5.1–5.15V` or `±1–2%` regulation), preferably with galvanic I/O isolation to prevent audio ground loops (e.g., *Mean Well DDR-60G-5* or equivalent)
7. USB-C male connector / pigtail (rated for 5A)
8. Neutral Electronics Silicone (RTV) — vibration strain relief for the USB-C plug and X1200 wake-up button pigtail
9. `[OPTIONAL]` Separate Display Power Kit: 2-pin JST-XH 2.54mm cable (for X1200 `XH2.54-2P 5V OUT` port) + USB Power Blocker (or modified micro-USB cable with red `+5V` wire disconnected on the RPi USB-A side)

### Software

1. Raspberry Pi OS (with EEPROM configured to `POWER_OFF_ON_HALT=1` and `WAKE_ON_GPIO=0`)
2. LIVI Android Auto
3. Python power & thermal management script:
   - Monitors `GPIO 6` (X1200 power-loss detection) with a **10–15s debounce delay** before initiating a safe shutdown
   - Reads cell temperature from the `DS18B20` 1-Wire probe on **`GPIO 17`** and disables 18650 charging (`GPIO 16 = HIGH`) whenever temperature is **`< 2°C`** or **`> 45°C`**

### Additional parts

1. Shielded Twisted-Pair CAN Bus Cable 120 Ω — LAPP UNITRONIC® BUS CAN 1x2x0.34mm² (P/N 2170263) + 0.34mm² insulated wire ferrules (connects `CAN_H` / `CAN_L` directly from Ecumaster EMU Black / PRO or Link G4X to Waveshare 17075)
2. ISO adapter connector for Toyota MR2
3. `[OPTIONAL]` USB - CAN adapter TJA1051T/3 (needed for bench testing CAN HAT signals)

## Whole system high level schema

### Mermaid schema

```mermaid
flowchart TD

    %% ==========================================
    %% 1. CAR BATTERY AND POWER DISTRIBUTION
    %% ==========================================

    subgraph BATTERY["1. CAR BATTERY AND POWER DISTRIBUTION"]
        BAT["Car Battery 12V<br/>(with MTA Main Fuse)"]
        DIST(("12V Power Distribution"))
        CHASSIS["Shared Chassis Star Ground Point"]
        IGN["Ignition Switch IGN (IG1 / IG2)"]

        BAT --> DIST
    end

    %% ==========================================
    %% 2. DEDICATED AMPLIFIER POWER SUPPLY
    %% ==========================================

    subgraph AMP_POWER["2. AMPLIFIER POWER SUPPLY — DIRECT CIRCUIT (TODO: Move Behind Isolator Later)"]
        AFUSE["Mini-ANL Fuse 80A<br/>Max 30 cm from battery"]
        AMP_BATT["Pioneer GM-D8704<br/>BATT +12V Terminal"]
        AMP_GND["Pioneer GM-D8704<br/>GND Terminal"]
        AMP_REM["Pioneer GM-D8704<br/>REM Terminal"]

        DIST -->|"16 mm² H01N2-D Power Cable"| AFUSE
        AFUSE --> AMP_BATT

        CHASSIS -->|"16 mm² Ground Cable"| AMP_GND
    end

    %% ==========================================
    %% 3. RASPBERRY PI POWER SUPPLY
    %% ==========================================

    subgraph PI_POWER["3. RASPBERRY PI 5 POWER SUPPLY"]
        ISOLATOR["Main Battery Isolator Switch"]
        FUSE5["5A Fuse"]
        FUSE_IGN["1A–2A Fuse"]
        RELAY30["JD 1914 — Pin 30<br/>12V Power Input"]
        RELAY87["JD 1914 — Pin 87<br/>Switched 12V Output"]
        RELAY86["JD 1914 — Pin 86<br/>IGN (IG1 / IG2) Control"]
        RELAY85["JD 1914 — Pin 85<br/>Coil Ground + 1N4007 Flyback Diode"]
        TVS["TVS Diode (SMBJ24A / 1.5KE27A)<br/>SHUNT / PARALLEL to GND<br/>(Cathode stripe to +12V, Anode to GND)"]
        CONV_IN(("Switched +12V<br/>Converter Input Node"))
        CONVERTER["DC-DC Step-Down Converter<br/>9–36V → 5V (5.15V) / 10A<br/>(Preferably Galvanically Isolated)"]
        USB_C["USB-C Male Connector<br/>(Secured with Neutral RTV Silicone)"]
        UPS["Geekworm X1200 UPS HAT<br/>+ 2x 18650 Cells"]
        WAKE_BTN["External Momentary Wake Button (NO)<br/>(JST-XH soldered to X1200 SMD switch)"]
        PI["Raspberry Pi 5<br/>8GB RAM"]

        DIST --> ISOLATOR
        ISOLATOR -->|"1.5 mm² Wire"| FUSE5
        FUSE5 --> RELAY30

        RELAY30 -.->|"Internal Working Contact"| RELAY87

        IGN --> FUSE_IGN
        FUSE_IGN --> RELAY86
        CHASSIS --> RELAY85
        RELAY87 --> CONV_IN
        RELAY87 -->|"Switched +12V (Optional: via Delay / GPIO Relay)"| AMP_REM
        CONV_IN -->|"IN+ (+12V)"| CONVERTER
        CONV_IN -->|"Parallel Branch: Cathode (Stripe)"| TVS
        TVS -->|"Anode"| CHASSIS
        CHASSIS -->|"IN- (12V Input Ground)"| CONVERTER

        CONVERTER -->|"Stable 5V / 5.15V Output"| USB_C
        USB_C --> UPS
        WAKE_BTN --> UPS
        UPS -->|"5.1V Power & GPIO 2,3,6,16 via Pogo Pins"| PI
    end

    %% ==========================================
    %% 4. RASPBERRY PI MODULES & TELEMETRY
    %% ==========================================

    subgraph PI_MODULES["4. RASPBERRY PI 5 MODULES & CAN TELEMETRY"]
        RTC["RTC CR1220 Battery"]
        COOLER["Raspberry Pi Active Cooler"]
        DS18B20["DS18B20 Temp Probe<br/>(Between 18650 Cells, 4.7kΩ Pull-up)"]
        PCIE["Waveshare PCIe to M.2 HAT+ (26583)<br/>(I2C1 0x40)"]
        SSD["WD SN530 NVMe SSD<br/>512GB M.2 2230"]
        HEADER["40-pin Extra-Tall Stacking Header<br/>(Pins 27 & 28 ID_EEPROM Isolated)"]
        CAN["Waveshare 2-CH CAN FD HAT (17075)<br/>(VIO=3.3V, 120Ω Terminator ON)"]
        ECU["Standalone ECU<br/>(Ecumaster EMU Black / PRO or Link G4X)"]

        PI --> RTC
        PI --> COOLER
        DS18B20 -->|"GPIO 17 (1-Wire)"| PI
        PI --> PCIE
        PCIE --> SSD
        PCIE --> HEADER
        HEADER --> CAN
        ECU -->|"LAPP UNITRONIC BUS CAN 120Ω<br/>(Shield grounded at ECU end only)"| CAN
    end

    %% ==========================================
    %% 5. DISPLAY
    %% ==========================================

    subgraph DISPLAY["5. DISPLAY"]
        HDMI["Micro-HDMI Port"]
        USB_TOUCH["USB-A Port<br/>(Touch + Default 5V Power)"]
        SCREEN["Waveshare 7-inch IPS LCD<br/>(11199)"]

        PI --> HDMI
        HDMI -->|"HDMI Cable"| SCREEN

        PI --> USB_TOUCH
        USB_TOUCH -->|"USB Cable"| SCREEN
        UPS -.->|"[OPTIONAL] XH2.54-2P 5V OUT<br/>(+5V blocked/cut on RPi USB-A)"| SCREEN
    end

    %% ==========================================
    %% 6. AUDIO SOURCES AND MICROPHONE
    %% ==========================================

    subgraph AUDIO_SOURCE["6. AUDIO SOURCES AND MICROPHONE"]
        UNITEK["Unitek Y-247A<br/>USB-A Sound Card (Separate TRS Mic Jack)"]
        MIC["3.5mm TRS Microphone<br/>(PUI AOM-5024L-HD-R + Amphenol KS3PC-AU)"]
        BEHRINGER["Behringer U-CONTROL UCA202<br/>USB Audio DAC"]
        RCA["Shielded RCA / Cinch Cables<br/>Left + Right Channels"]

        PI -->|"USB Audio"| UNITEK
        UNITEK --> MIC

        PI -->|"USB Audio"| BEHRINGER
        BEHRINGER -->|"LINE OUT L / R"| RCA
    end

    %% ==========================================
    %% 7. PIONEER AMPLIFIER AND CONFIGURATION
    %% ==========================================

    subgraph AMPLIFIER["7. PIONEER GM-D8704 AMPLIFIER"]
        AMP["Pioneer GM-D8704<br/>4-Channel Amplifier"]
        INPUT["INPUT CH A — L / R"]
        SELECT["INPUT SELECT: 2CH"]
        CH_A["CHANNEL A<br/>HPF @ 80Hz"]
        CH_B["CHANNEL B<br/>LPF @ 80Hz, Bass Boost: 0dB"]
        TERM_A_L["CH A: L+ / L-"]
        TERM_A_R["CH A: R+ / R-"]
        TERM_B_LPLUS["CH B: L+ (POSITIVE)"]
        TERM_B_RMINUS["CH B: R- (NEGATIVE)"]
        UNUSED["CH B: L- and R+<br/>Not Used"]

        RCA --> INPUT
        INPUT --> AMP
        AMP --> SELECT
        SELECT --> CH_A
        SELECT --> CH_B

        CH_A --> TERM_A_L
        CH_A --> TERM_A_R

        CH_B --> TERM_B_LPLUS
        CH_B --> TERM_B_RMINUS
        CH_B --> UNUSED

        AMP_BATT --> AMP
        AMP_GND --> AMP
        AMP_REM --> AMP
    end

    %% ==========================================
    %% 8. FRONT SPEAKERS
    %% ==========================================

    subgraph FRONT["8. FRONT SPEAKERS"]
        FRONT_L["Front Left Component Set<br/>Audio System R165 EVO3 (3Ω)"]
        FRONT_R["Front Right Component Set<br/>Audio System R165 EVO3 (3Ω)"]

        TERM_A_L -->|"OFC 2x1.5–2.5 mm²"| FRONT_L
        TERM_A_R -->|"OFC 2x1.5–2.5 mm²"| FRONT_R
    end

    %% ==========================================
    %% 9. SUBWOOFER — PARALLEL VOICE COIL CONNECTION (2Ω BRIDGED)
    %% ==========================================

    subgraph SUB["9. SUBWOOFER — PARALLEL VOICE COIL CONNECTION (2Ω BRIDGED, 250W RMS)"]
        SUB_C1_P["Voice Coil 1: (+)"]
        SUB_C1_N["Voice Coil 1: (-)"]
        SUB_C2_P["Voice Coil 2: (+)"]
        SUB_C2_N["Voice Coil 2: (-)"]
        SUBWOOFER["Audio System R08 EVO<br/>2x 4Ω DVC → 2Ω Parallel Load"]

        TERM_B_LPLUS -->|"OFC 2.5 mm² (+)"| SUB_C1_P
        SUB_C1_P -->|"Parallel Jumper (+)"| SUB_C2_P

        TERM_B_RMINUS -->|"OFC 2.5 mm² (-)"| SUB_C1_N
        SUB_C1_N -->|"Parallel Jumper (-)"| SUB_C2_N

        SUB_C1_P --- SUBWOOFER
        SUB_C1_N --- SUBWOOFER
        SUB_C2_P --- SUBWOOFER
        SUB_C2_N --- SUBWOOFER
    end

    %% ==========================================
    %% COLOR STYLING
    %% ==========================================

    classDef power fill:#ffcccc,stroke:#b30000,stroke-width:2px,color:#222;
    classDef relay fill:#fff0c2,stroke:#b87900,stroke-width:2px,color:#222;
    classDef core fill:#d7f2d4,stroke:#238636,stroke-width:2px,color:#222;
    classDef display fill:#e9defa,stroke:#7040a0,stroke-width:2px,color:#222;
    classDef audio fill:#d9efff,stroke:#1674b8,stroke-width:2px,color:#222;

    class BAT,DIST,CHASSIS,IGN,AFUSE,AMP_BATT,AMP_GND,AMP_REM power;
    class ISOLATOR,FUSE5,FUSE_IGN,RELAY30,RELAY87,RELAY86,RELAY85,CONV_IN,TVS,CONVERTER,USB_C relay;
    class UPS,WAKE_BTN,PI,RTC,COOLER,DS18B20,PCIE,SSD,HEADER,CAN,ECU core;
    class HDMI,USB_TOUCH,SCREEN display;
    class UNITEK,MIC,BEHRINGER,RCA,AMP,INPUT,SELECT,CH_A,CH_B,TERM_A_L,TERM_A_R,TERM_B_LPLUS,TERM_B_RMINUS,UNUSED,FRONT_L,FRONT_R,SUB_C1_P,SUB_C1_N,SUB_C2_P,SUB_C2_N,SUBWOOFER audio;
```

### Picture

![whole system connection](../pictures/rpi-amplifier-whole-connection.png)
> Note: This AI-generated illustration reflects an earlier hardware revision. Refer to the Mermaid and Plain-text schemas above for the current wiring specification.

## How to connect Amplifier

### Amplifier - Instruction step by step

#### **Step 1: Amplifier Power & Control Terminals**

All power cables must be of appropriate gauge to ensure stable operation and safety inside the vehicle.

- **`+12V (BATT)`**: Run a `16 mm²` (`H01N2-D`) power wire directly from the car battery. **You must install a Mini-ANL fuse (80A)** on this power wire within a maximum distance of `30 cm` (12 inches) from the battery terminal.
  > **TODO:** Relocate the main amplifier power feed behind the `Main Battery Isolator Switch` in a future revision for full track-safety compliance.
- **`GND` (Ground)**: Connect a short `16 mm²` ground wire (same gauge as `+12V`) to a clean, unpainted, solid metal **Shared Chassis Star Ground Point** shared with the 12V input ground of the Raspberry Pi power circuit.
- **`REM` (Remote / Turn-On Signal)**: Connect the turn-on control wire (`FLRY-B 1mm²`) to the switched `+12V` output (**`Pin 87`**) of the **`JD 1914`** ignition relay (triggered by `IGN (IG1 / IG2)`).
  - **`[OPTIONAL]` Anti-Pop Delay:** If an audible turn-on pop occurs during bench testing when the Raspberry Pi boots and initializes the USB DAC, insert a 12V time-delay relay (`6–8s`) or a 1-channel 5V optocoupler relay module controlled by RPi GPIO (with a `1A` fuse) in series with the `REM` wire.

---

#### **Step 2: Audio Signal Connection (USB DAC U-CONTROL UCA202 → Amplifier)**

Use a single high-quality, dual-shielded RCA (Cinch) cable to connect the audio source to the amplifier:

- **DAC Output**: Connect the RCA cable to the `LINE OUT` jacks (labeled **L** and **R**) on the **Behringer U-CONTROL UCA202** audio interface.
- **Amplifier Input**: Plug the RCA connectors directly into the **`INPUT CH A` (`L` and `R`)** jacks on the Pioneer amplifier panel.
- **`INPUT CH B` Jacks (Left Unused)**: The UCA202 interface only provides one stereo output pair. The audio signal is passed internally to Channel B inside the amplifier by setting the `INPUT SELECT: 2CH` switch in Step 3.
- **`RCA OUTPUT` Jacks (Left Unused)**: These pass-through outputs are only used to chain signal to a second external amplifier, which is not required in this setup.

---

#### **Step 3: Switch & Crossover Configuration**

Set the switches on the amplifier body according to the following specifications for a front component set + subwoofer system:

- **`INPUT SELECT`**: Set to the **`2CH`** position (internally splits the signal from `CH A` input to all 4 output channels, eliminating external RCA Y-splitters).
- **`CHANNEL A` (Front Speakers)**: Set the crossover switch to **`HPF`** (High-Pass Filter), and set the frequency dial (`FREQ`) to approximately **`80 Hz`** (protects the front door speakers from reproducing low bass frequencies).
- **`CHANNEL B` (Subwoofer)**: Set the crossover switch to **`LPF`** (Low-Pass Filter), and set the frequency dial (`FREQ`) to approximately **`80 Hz`** (ensures only low frequencies are sent to the subwoofer).
- **`BASS BOOST` & Thermal Clearance (2 Ω Bridged Operation)**: When running Channel B bridged into a `2 Ω` load, keep **`Bass Boost` at `0 dB`** and ensure unobstructed airflow around the amplifier heatsink per the Pioneer GM-D8704 manual.

---

#### **Step 4: Connecting Front Speakers – Section A (Stereo)**

The front component set (**Audio System Radion R165 EVO3**, `3 Ω`) is powered in standard stereo mode via Channel A using dedicated **`OFC 2x1.5mm²` or `2x2.5mm²`** speaker cables:

- **Left Channel**: Connect the speaker wires from the left crossover network to the **`CH A (L+)`** and **`CH A (L-)`** terminals on the amplifier.
- **Right Channel**: Connect the speaker wires from the right crossover network to the **`CH A (R+)`** and **`CH A (R-)`** terminals on the amplifier.

---

#### **Step 5: Connecting & Bridging the Subwoofer – Section B (Bridged at 2 Ω)**

The dual-voice-coil (DVC) subwoofer (**Audio System R08 EVO**, `2 × 4 Ω`, `300W RMS`) is wired in **parallel** to present a **`2 Ω` bridged load** to Channel B, delivering **`250W RMS` @ `14.4V`** (officially supported by Pioneer GM-D8704 per Owner's Manual Diagram A & Specifications):

1. **Subwoofer Voice Coil Wiring (Parallel Connection → 2 Ω):**
   - Connect a short jumper wire (`2.5 mm²`) between **Coil 1 (+)** and **Coil 2 (+)** directly on the subwoofer terminal block.
   - Connect a second short jumper wire (`2.5 mm²`) between **Coil 1 (-)** and **Coil 2 (-)** directly on the subwoofer terminal block.
2. **Amplifier-to-Subwoofer Wiring (`OFC 2x2.5mm²`):**
   - Connect the positive wire from the **`CH B (L+)`** amplifier terminal to **Coil 1 (+)** on the subwoofer.
   - Connect the negative wire from the **`CH B (R-)`** amplifier terminal to **Coil 1 (-)** (or **Coil 2 (-)**) on the subwoofer.
3. **`CH B (L-)` and `CH B (R+)` Terminals (Left Unused)**: In bridged mode, the amplifier drives the load exclusively across the outer terminals (`L+` and `R-`), leaving the inner Channel B terminals unconnected.

### Amplifier - High level schema (Mermaid)

```mermaid
graph TD
    %% Main power supply for amplifier and system
    Battery["Car Battery 12V<br/>(with MTA Main Fuse)"] --> Fuse["Mini-ANL Fuse 80A<br/>(Max 30 cm from Battery)"]
    Fuse --> AmpBATT["Terminal: BATT (+12V)"]

    %% Audio source (Raspberry Pi 5)
    Pi5["Sound Source (Raspberry Pi 5)"]

    Chassis["Shared Chassis Star Ground"] --> AmpGND["Terminal: GND (16 mm²)"]
    Relay87["JD 1914 Pin 87<br/>Switched +12V (IGN IG1/IG2)<br/>(Optional: via Delay / GPIO Relay)"] --> AmpREM["Terminal: REM"]

    %% USB DAC to Amplifier
    Pi5 --> DAC["USB DAC (Behringer U-CONTROL UCA202)"]
    DAC --> AmpInput["INPUT CH A"]

    %% Pioneer Amplifier Block
    subgraph Pioneer_Amp["Pioneer GM-D8704 Amplifier"]
        AmpBATT
        AmpGND
        AmpREM

        AmpInput --> Switch["INPUT SELECT: 2CH"]

        Switch --> ChannelA["CH A: HPF 80Hz"]
        Switch --> ChannelB["CH B: LPF 80Hz, Bass Boost 0dB"]

        ChannelA --> TermA_L["CH A Front Left Terminals"]
        ChannelA --> TermA_R["CH A Front Right Terminals"]

        subgraph Bridged_Section["CH B Bridged Output Terminals (2Ω Load, 250W RMS)"]
            ChannelB --> TermB_LPlus["CH B L+ Terminal POSITIVE"]
            ChannelB --> TermB_RMinus["CH B R- Terminal NEGATIVE"]
            ChannelB --> TermB_Unused["CH B L- and R+ Terminals LEFT OPEN"]
        end
    end

    %% Subwoofer Voice Coils (Parallel = 2Ω)
    subgraph Subwoofer_Terminals["Subwoofer Audio System R08 EVO (2x 4Ω DVC → 2Ω Parallel)"]
        Sub_C1_Plus["Coil 1: Terminal (+)"]
        Sub_C1_Minus["Coil 1: Terminal (-)"]
        Sub_C2_Plus["Coil 2: Terminal (+)"]
        Sub_C2_Minus["Coil 2: Terminal (-)"]

        Sub_C1_Plus -->|"Parallel Jumper (+)"| Sub_C2_Plus
        Sub_C1_Minus -->|"Parallel Jumper (-)"| Sub_C2_Minus
    end

    %% Front speaker outputs
    TermA_L -->|"OFC 2x1.5–2.5 mm²"| FrontLeft["Front Left Speaker R165 EVO3 (3Ω)"]
    TermA_R -->|"OFC 2x1.5–2.5 mm²"| FrontRight["Front Right Speaker R165 EVO3 (3Ω)"]

    %% Bridged subwoofer connections
    TermB_LPlus -->|"OFC 2.5 mm² (+)"| Sub_C1_Plus
    TermB_RMinus -->|"OFC 2.5 mm² (-)"| Sub_C1_Minus
```

### Amplifier - High level schema (Plain)

```plaintext
[ CAR BATTERY 12V (with MTA Main Fuse) ]
       │
       ├──( 1. Direct 16 mm² cable + Mini-ANL Fuse 80A )────────────────────────┐
       │       (TODO: Move behind Main Isolator in future revision)             ▼
       │                                                       [ PIONEER GM-D8704 AMPLIFIER ]
       └──( 2. Main Isolator → 5A Fuse → JD 1914 Relay Pin 87 ) • [ +12V ] (BATT)
              │                                                 • [ GND ]  (Shared Chassis Star Ground)
              ├──( Switched +12V via IGN IG1/IG2 )──────────────► [ REM ]  (Optional: via Delay/GPIO Relay)
              ├──( Parallel Shunt: Cathode [|] )──► [ TVS DIODE (SMBJ24A / 1.5KE27A) ] ──► [ SHARED CHASSIS GND ] (Anode)
              ▼
       [ DC-DC STEP-DOWN CONVERTER 9-36V -> 5V (5.15V) / 10A ]
              │
              └──( Stable 5V / 5.15V output )
                     │
                     ▼
       [ GEEKWORM X1200 UPS HAT + 2x 18650 CELLS + DS18B20 PROBE ]
              │
              └──( Power & telemetry via Pogo Pins )
                     │
                     ▼
       [ RASPBERRY PI 5 + NVMe SSD + CAN FD HAT ]
              │
              └──( USB audio data transfer )
                     │
                     ▼
       [ BEHRINGER U-CONTROL UCA202 USB DAC ]
              │
              └──( Shielded RCA Cable: L and R ) ────────────────► [ INPUT CH A (L / R) ]
                                                                   [ INPUT CH B ] (Left empty)
                                                                           │
                                         ┌─────────────────────────────────┴─────────────────────────────────┐
                                         ▼                                                                   ▼
                             [ CH A OUTPUT SECTION ]                                             [ CH B OUTPUT SECTION (BRIDGED 2Ω) ]
                             • Setting: HPF @ 80 Hz                                              • Setting: LPF @ 80 Hz, Bass Boost 0 dB
                             • CH A (L+ / L-) ──► Front Left R165 EVO3                           • CH B (L+) ──► Coil 1 (+) ==jumper== Coil 2 (+)
                             • CH A (R+ / R-) ──► Front Right R165 EVO3                          • CH B (R-) ──► Coil 1 (-) ==jumper== Coil 2 (-)
                                                                                                     (CH B: L- and R+ left open; 250W RMS)
```

### Amplifier - High level schema (Picture)

![amplifier connection](../pictures/amplifier-connection.png)
> Note: This AI-generated illustration reflects an earlier hardware revision. Refer to the Mermaid and Plain-text schemas above for the current wiring specification.

## How to connect Computer

### RPI5 - Instruction step by step

#### **Step 1: Main Power Section Setup (12V)**

1. **Main Battery Isolator Switch:** Fed from the positive terminal of the 12V car battery (already protected by the existing **MTA main fuse** on the battery terminal).
2. **Circuit Protection:** Downstream of the isolator switch, run a `1.0–1.5 mm²` wire directly to the **5A sealed fuse** holder.
3. **Connecting to the JD 1914 Automotive Relay:**
   - Crimp a terminal onto the output wire from the `5A` fuse and connect it to **`Pin 30`** of the relay (12V power input).
   - Connect the true ignition signal **`IGN (IG1 / IG2)`** (which does **not** drop out during starter cranking, unlike `ACC`) through an inline **`1A–2A` fuse** to **`Pin 86`** (relay coil control).
   - Connect **`Pin 85`** to the **Shared Chassis Star Ground Point**.
   - Install a **`1N4007` flyback diode** across the relay coil (`cathode` stripe to `Pin 86`, `anode` to `Pin 85`) unless using a relay with an integrated flyback diode.
   - Fully isolate unused **`Pin 87a`** with heat-shrink tubing to prevent short circuits.
   - Run the switched `+12V` output wire from **`Pin 87`** to the DC-DC converter input (and to the amplifier `REM` terminal).

---

#### **Step 2: Voltage Conversion, Surge Protection, and UPS Modifications**

1. **DC-DC Step-Down Converter (`9–36V DC → 5V / 10A`) & Parallel TVS Surge Protection:**
   - **TVS Diode Wiring (PARALLEL / SHUNT — NEVER IN SERIES):** Connect an automotive **TVS diode (`SMBJ24A` or `1.5KE27A`)** **in parallel** across the converter's 12V input terminals (downstream of the `5A` fuse and relay `Pin 87`):
     - **Cathode (marked with a silver/white stripe)** → **`+12V` (`IN+` from Relay `Pin 87`)**.
     - **Anode (unmarked end)** → **`GND` (`IN-` / Shared Chassis Star Ground Point)**.
     - *(If using a bidirectional TVS diode such as `1.5KE27CA`, polarity does not matter, but it is still wired strictly in parallel between `+12V` and `GND`.)*
     - **Why this TVS diode is needed:** A standard `5A` fuse only reacts to sustained overcurrent and is far too slow to stop automotive voltage spikes. In a 12V car electrical system, switching off inductive loads (cooling fans, blower motor, starter, relays) or a brief battery disconnect / alternator load dump can inject `40–100V` transients onto the 12V rail. During normal operation (`12–14.8V`), the TVS diode does nothing (zero current draw). If a high-voltage spike hits, it clamps the excess voltage to ground in under a nanosecond (`< 1 ns`), protecting the DC-DC converter and Raspberry Pi 5; if a sustained overvoltage occurs (e.g., failed alternator voltage regulator), the TVS diode shorts the line to ground and intentionally blows the upstream `5A` fuse to disconnect and save the computer.
   - **Converter Requirements & Grounding:** Use any automotive/industrial step-down converter rated for **`9–36V DC` input** and **`5V / 10A` continuous output** (e.g., *Mean Well DDR-60G-5* or equivalent).
     - If using a **galvanically isolated** converter, do **not** tie the 5V output negative (`-Vout`) to chassis ground — keeping it isolated breaks audio ground loops completely.
     - If the converter has a **`Vo Adj`** trimpot, power it before connecting the RPi 5 / X1200 and adjust the output to **`5.15V DC`** verified with a multimeter.
2. **Geekworm X1200 UPS Module Wiring:**
   - Connect the `5V / 5.15V` output from the DC-DC converter to the USB-C power input port on the Geekworm X1200 board and secure the connector with **neutral electronics silicone (RTV)** for vibration resistance (do **not** use hot-melt thermal glue, which softens above `55°C` inside a car cabin).
   - Insert 2x high-drain 18650 cells into the UPS battery holder.
3. **External Wake-Up Button Modification (X1200):**
   - Solder a short 2-wire **`JST-XH 2-pin`** pigtail **in parallel to the two signal pads of the onboard side SMD tactile power button** on the Geekworm X1200 PCB (strain-relieve with neutral RTV silicone) and connect an external momentary `NO` push button so the UPS can be woken up after long storage / BMS cutoff without disassembling the unit.
   > **CAUTION:** Never connect a push button to the white 2-pin **`XH2.54-2P`** headers on the Geekworm X1200 PCB — those are **`5V OUT` power outputs**, and shorting them will damage the board.
4. **18650 Battery Thermal Probe (`DS18B20`):**
   - Place the stainless-steel **`DS18B20`** probe directly in the groove between the two 18650 cells on the X1200 holder and secure it with Kapton tape.
   - Wire `VCC` → `Pin 1 (3.3V)`, `GND` → `Pin 9 (GND)`, and `DATA` → **`Pin 11 (GPIO 17)`** with a **`4.7 kΩ`** pull-up resistor between `3.3V` and `DATA`. Enable 1-Wire in `/boot/firmware/config.txt` with `dtoverlay=w1-gpio,gpiopin=17`.
   - Configure Raspberry Pi 5 EEPROM with `POWER_OFF_ON_HALT=1` and `WAKE_ON_GPIO=0`, and run the Python management script (`10–15s` debounce on `GPIO 6` for safe shutdown; disable charging via `GPIO 16 = HIGH` whenever battery temperature is `< 2°C` or `> 45°C`).

---

#### **Step 3: Installing HATs and Modules on the Raspberry Pi 5 (Stacking & Pin Conflict Prevention)**

Assemble the hardware stack in the following bottom-to-top order to avoid electrical and mechanical conflicts:

1. **Bottom — Geekworm X1200 UPS HAT:** Mount beneath the Raspberry Pi 5 via pogo pins (evenly tightened standoffs and clean underside pads). Uses `I2C1` (`GPIO 2/3`) at address **`0x36`**, `GPIO 6` (PLD), and `GPIO 16` (charge control).
2. **Middle — Raspberry Pi 5 + RTC + Active Cooler + NVMe HAT+ (`Waveshare 26583`):**
   - Plug the **RTC CR1220 battery** into the dedicated RTC connector on the Pi 5.
   - Mount the **Active Cooler** on the Pi 5 SoC.
   - Install the `WD SN530` M.2 2230 SSD onto the **`Waveshare 26583`** HAT+ and mount it on top of the Pi 5 using the factory standoffs and 16-pin PCIe FFC ribbon cable (`I2C1` INA219 power monitor uses address **`0x40`** — no conflict with X1200 `0x36`).
3. **Intermediate Header — `40-pin Extra-Tall Stacking Header`:**
   - Before installing the top CAN HAT, **clip or bend out `Pin 27 (ID_SD)` and `Pin 28 (ID_SC)`** on the intermediate stacking header placed between `Waveshare 26583` and `Waveshare 17075`. This prevents HAT ID EEPROM (`0x50`) address collision on the `ID_I2C` bus (the CAN HAT is configured via `dtoverlay=mcp251xfd,...` in `/boot/firmware/config.txt`).
4. **Top — `Waveshare 2-CH CAN FD HAT (17075)`:**
   - **CRITICAL:** Verify that the onboard logic-level jumper **`VIO` is set to `3.3V`** before powering on (setting `5V` will damage Raspberry Pi 5 GPIO pins).
   - Keep the factory default `SPI0`/`SPI1` jumper configuration (`CS_0=GPIO8`, `INT_0=GPIO25`, `CS_1=GPIO18`, `INT_1=GPIO24`) — do **not** solder optional jumper pads to `GPIO 16` (reserved by Geekworm X1200).
   - Enable the onboard **`120 Ω` termination jumper** on the active CAN channel.
   - Connect `CAN_H` and `CAN_L` from the **Ecumaster EMU Black / PRO** or **Link G4X** harness using **`LAPP UNITRONIC® BUS CAN 1x2x0.34mm²` (`120 Ω`)** terminated with `0.34 mm²` insulated wire ferrules. Ground the cable shield **on one end only (at the ECU side)** and insulate the shield at the Raspberry Pi end.

---

#### **Step 4: Touchscreen Display Setup (Waveshare 7" IPS 11199)**

- **Default Configuration (Single USB Cable for Touch + Power):**
  1. **Video Signal:** Connect the micro-HDMI port on the Raspberry Pi 5 to the HDMI input on the Waveshare 11199 screen.
  2. **Touch & Power:** Connect one USB-A port on the Raspberry Pi 5 to the screen's micro-USB Touch/Power port. Combined draw of the screen (`~0.6A`), Behringer UCA202 (`~0.1A`), and Unitek Y-247A (`~0.1A`) is `~0.8A`, well within the Raspberry Pi 5's `1.6A` USB-A limit (do not charge a phone from the Pi's USB-A ports).
- **`[OPTIONAL]` Separate Display Power from Geekworm X1200 (`XH2.54-2P 5V OUT`):**
  - Recommended if you want to isolate PWM backlight current from the USB audio rail or keep the full `1.6A` USB-A budget free on the Raspberry Pi 5.
  - Power the display (`5V / GND`) from one of the switched **`XH2.54-2P` (`5V OUT`)** headers on Geekworm X1200 (turns off automatically with the Pi when `POWER_OFF_ON_HALT=1`).
  - Keep `D+`, `D-`, and `GND` connected to a Raspberry Pi 5 USB-A port for touch data, **while blocking `+5V` on the RPi USB-A side** so X1200 never back-powers the Pi's USB port: use a **USB Power Blocker** adapter (if the display revision has separate `Power` and `Touch` micro-USB ports) or cut and insulate the red `+5V` wire on the RPi USB-A end of the cable (if the display has a single shared micro-USB port).

---

#### **Step 5: Independent Audio Setup (USB Dual-Card)**

1. **Unitek Y-247A Sound Card (Audio Input / Microphone):**
   - Plug the Unitek Y-247A sound card directly into a free USB-A port on the Raspberry Pi 5.
   - Connect the 3-pole TRS microphone (`PUI Audio AOM-5024L-HD-R` + `Tasker C114` + `Amphenol KS3PC-AU`) to the dedicated pink 3.5mm TRS microphone jack on the Unitek Y-247A.
2. **Behringer U-CONTROL UCA202 Audio Interface (Audio Output / DAC):**
   - Plug the Behringer UCA202 interface directly into another free USB-A port on the Raspberry Pi 5.
   - Connect the `LINE OUT` RCA outputs via shielded RCA cables to `INPUT CH A` on the Pioneer GM-D8704 amplifier.
3. **Speakers:** Connect the amplifier outputs to the front component speakers (`CH A`) and bridged `2 Ω` parallel subwoofer (`CH B`).

### RPI5 - High level schema (Mermaid)

```mermaid
graph TD
    %% Main Power Section
    Batt["Car Battery 12V<br/>(with MTA Main Fuse)"] --> Isolator["Main Battery Isolator Switch"]
    Isolator -->|"1.5 mm² Wire"| Fuse["5A Fuse"]

    %% Relay group
    subgraph Relay["JD 1914 Automotive Relay (+ 1N4007 Flyback Diode on 85–86)"]
        Pin30["Pin 30: 12V Power Input"]
        Pin86["Pin 86: IGN (IG1 / IG2) Control"]
        Pin85["Pin 85: Coil Ground (GND)"]
        Pin87["Pin 87: Switched 12V Power Output"]

        Pin30 -.->|"Internal Working Contact"| Pin87
    end

    Fuse --> Pin30
    Ignition["Car Ignition Switch IGN (IG1 / IG2)"] --> FuseIGN["1A–2A Fuse"]
    FuseIGN --> Pin86
    CarBody["Shared Chassis Star Ground"] --> Pin85

    Pin87 -->|"When contacts close"| ConvIn(("Switched +12V<br/>Input Node"))
    Pin87 -->|"Switched +12V (Optional: via Delay/GPIO Relay)"| AmpREM["Pioneer GM-D8704 REM"]
    ConvIn -->|"IN+ (+12V)"| Converter["DC-DC Step-Down Converter<br/>9–36V → 5V (5.15V) / 10A<br/>(Preferably Isolated)"]
    ConvIn -->|"Parallel: Cathode (Stripe)"| TVS["TVS Diode (SMBJ24A / 1.5KE27A)<br/>SHUNT / PARALLEL to GND"]
    TVS -->|"Anode"| CarBody
    CarBody -.->|"IN- (12V Input Ground)"| Converter

    Converter -->|"USB-C Plug + Neutral RTV Silicone"| UPS["Geekworm X1200 UPS HAT<br/>+ 2x 18650 Cells"]
    WakeBtn["External Momentary Wake Button (NO)<br/>(JST-XH on X1200 SMD Switch)"] --> UPS
    UPS -->|"Pogo Pins (5.1V + GPIO 2,3,6,16)"| RPi["Raspberry Pi 5 (8GB)"]

    %% RPi 5 HATs, Sensors and CAN Telemetry
    RPi --> RTC["RTC CR1220 Battery"]
    RPi --> Cooler["Active Cooler"]
    TempProbe["DS18B20 Temp Probe<br/>(Between 18650 Cells + 4.7kΩ)"] -->|"GPIO 17 (1-Wire)"| RPi
    RPi --> NVMe["Waveshare 26583 NVMe HAT+ + WD SN530<br/>(I2C1 0x40)"]
    NVMe --> StackHdr["40-pin Extra-Tall Stacking Header<br/>(Pins 27 & 28 Isolated)"]
    StackHdr --> Can["Waveshare 17075 2-CH CAN FD HAT<br/>(VIO=3.3V, 120Ω Term ON)"]
    ECU["Standalone ECU<br/>(EMU Black / PRO or Link G4X)"] -->|"LAPP BUS CAN 120Ω<br/>(Shield grounded at ECU only)"| Can

    %% Display Section (Waveshare 11199)
    RPi --> HDMI["Micro-HDMI Port"]
    HDMI -->|"HDMI Cable (Video)"| Screen["Waveshare 7 inch IPS LCD (11199)"]
    RPi --> USBDisp["USB-A Port (Touch + Default Power)"]
    USBDisp -->|"USB Cable"| Screen
    UPS -.->|"[OPTIONAL] XH2.54-2P 5V OUT<br/>(+5V blocked/cut on RPi USB-A)"| Screen

    %% Audio Section (Dual-Card)
    RPi --> USB1["USB-A Port 1"]
    RPi --> USB2["USB-A Port 2"]

    USB1 --> Unitek["Unitek Y-247A Sound Card"]
    Unitek --> Mic["PUI AOM-5024L-HD-R + Amphenol TRS Mic"]

    USB2 --> Behringer["Behringer U-CONTROL UCA202 DAC"]
    Behringer -->|"Shielded RCA Cables"| Amp["Pioneer GM-D8704 Amplifier"]
    Amp --> Speakers["Front R165 EVO3 + Bridged 2Ω R08 EVO Sub"]

    %% Color Styling
    classDef power fill:#ffcccc,stroke:#333,stroke-width:2px;
    classDef relayBox fill:#fff3cd,stroke:#333,stroke-width:2px;
    classDef core fill:#d4edda,stroke:#333,stroke-width:2px;
    classDef audio fill:#d1ecf1,stroke:#333,stroke-width:2px;
    classDef display fill:#e2d9f3,stroke:#333,stroke-width:2px;

    class Batt,Isolator,Fuse,FuseIGN,ConvIn,TVS,Converter,AmpREM power;
    class Pin30,Pin86,Pin85,Pin87 relayBox;
    class UPS,WakeBtn,RPi,RTC,Cooler,TempProbe,NVMe,StackHdr,Can,ECU core;
    class Unitek,Behringer,Mic,Amp,Speakers audio;
    class HDMI,USBDisp,Screen display;
```

### RPI5 - High level schema (Plain)

```plaintext
[CAR BATTERY 12V (with MTA Main Fuse)]
      │
      ▼
[MAIN BATTERY ISOLATOR SWITCH]
      │
      ├──> [5A FUSE (1.5 mm²)]
      │         │
      │         ▼
      │    [JD 1914 RELAY PIN 30]
      │         │ (IGN IG1/IG2 On)
      │         ▼
      │    [JD 1914 RELAY PIN 87] ──> [AMP REM (Optional: via Delay/GPIO Relay)]
      │         │
      │         ├── (Parallel Shunt: Cathode [|]) ──> [TVS DIODE SMBJ24A / 1.5KE27A] ──> [SHARED CHASSIS STAR GROUND] (Anode)
      │         ▼
      │    [DC-DC STEP-DOWN CONVERTER 9-36V -> 5V (5.15V) / 10A] <── [IN- to SHARED CHASSIS STAR GROUND]
      │         │ (USB-C + Neutral RTV Silicone)
      │         ▼
      │    [GEEKWORM X1200 UPS + 2x 18650 CELLS] <── [EXTERNAL MOMENTARY WAKE BUTTON (JST-XH)]
      │         │ (Pogo Pins)
      │         ├── [OPTIONAL: XH2.54-2P 5V OUT] ──> [WAVESHARE 7" LCD POWER (+5V blocked on RPi USB)]
      │         ▼
      │    [RASPBERRY PI 5 (8GB)]
      │    ├── [RTC CR1220 Battery + Active Cooler]
      │    ├── [DS18B20 Temp Probe (GPIO 17, between 18650 cells + 4.7kΩ)]
      │    ├── [Waveshare 26583 NVMe HAT+ + WD SN530 (I2C1 0x40)]
      │    │     └── [40-pin Stacking Header (Pins 27 & 28 isolated)]
      │    │           └── [Waveshare 17075 CAN FD HAT (VIO=3.3V, 120Ω)] <── [LAPP CAN 120Ω] <── [EMU BLACK / LINK G4X]
      │    ├── [Micro-HDMI + USB-A] ──> [Waveshare 7" IPS LCD (11199)]
      │    └── [USB-A Ports]
      │          ├── [Unitek Y-247A] ──> [PUI AOM-5024L-HD-R + Amphenol TRS Mic]
      │          └── [Behringer UCA202] ──> [Shielded RCA] ──> [Pioneer GM-D8704]
      │
[IGN SWITCH (IG1/IG2)] ──> [1A-2A FUSE] ──> [JD 1914 RELAY PIN 86] ──┐ (1N4007 Flyback Diode
                                                                     │  across 85–86)
[SHARED CHASSIS STAR GROUND] ─────────────> [JD 1914 RELAY PIN 85] ──┘
```

### RPI5 - High level schema (Picture)

![rpi5 connection](../pictures/rpi-5-connection.png)
> Note: This AI-generated illustration reflects an earlier hardware revision. Refer to the Mermaid and Plain-text schemas above for the current wiring specification.
