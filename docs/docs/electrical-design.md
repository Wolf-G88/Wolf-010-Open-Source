# Wolf 010 - Electrical System Design

## ⚡ Power Architecture Overview

The Wolf 010 electrical system is designed to handle over 1600W of power delivery while maintaining stability, safety, and efficiency across all operating conditions. The system employs enterprise-grade power management with intelligent thermal control.

### System Requirements
- **Maximum Power**: 1600W continuous, 1800W peak
- **Input Voltage**: 100-240V AC, 50/60Hz (universal)
- **Power Factor**: >0.9 (active PFC)
- **Efficiency**: >90% at typical loads
- **Safety Standards**: IEC 62368-1, UL 2089
- **EMI Compliance**: FCC Class B, CE Mark

## 🔌 Power Supply Unit (PSU) Design

### Primary PSU Specifications
| Parameter | Specification | Notes |
|-----------|---------------|-------|
| **Input Power** | 1600W continuous | 1800W peak capability |
| **Input Voltage** | 90-264V AC | Universal input with PFC |
| **Input Current** | 16A @ 100V, 8A @ 200V | IEC C19 connector rated |
| **Efficiency** | 92% @ 50% load, 90% @ 100% load | 80+ Gold equivalent |
| **Form Factor** | Custom laptop design | 200x100x30mm maximum |
| **Cooling** | Variable speed fan | Temperature controlled |
| **Protection** | OCP, OVP, UVP, SCP, OTP | Full protection suite |

### Output Rail Distribution
| Rail | Voltage | Current | Power | Purpose |
|------|---------|---------|-------|---------|
| **+12V1** | 12V ± 1% | 60A | 720W | Graphics GPU primary |
| **+12V2** | 12V ± 1% | 50A | 600W | AI GPU & CPU |
| **+12V3** | 12V ± 1% | 20A | 240W | System components |
| **+5V** | 5V ± 2% | 30A | 150W | Logic, USB, peripherals |
| **+3.3V** | 3.3V ± 2% | 25A | 82.5W | Logic, memory |
| **-12V** | -12V ± 5% | 0.5A | 6W | Legacy support |
| **+5VSB** | 5V ± 5% | 3A | 15W | Standby power |

### Power Management Features
- **Dynamic Load Balancing**: Intelligent switching between rails
- **Soft Start**: Prevents inrush current damage
- **Remote Sensing**: Voltage regulation at load points
- **Power Good Signal**: System health monitoring
- **Over-temperature Protection**: Automatic shutdown at 85°C
- **Fan Control**: PWM speed control based on load and temperature

## 🖥️ Motherboard Power Distribution

### Power Delivery Architecture
The Wolf 010 motherboard employs a multi-phase VRM (Voltage Regulator Module) design to provide clean, stable power to all system components.

#### CPU Power (ARM Processor)
- **Input**: +12V from PSU rail 2
- **Output**: Variable (0.8V - 1.2V typical)
- **Phases**: 8-phase buck converter
- **Current Capability**: 150A peak
- **Switching Frequency**: 500kHz
- **Efficiency**: >92% at typical loads
- **Control IC**: Digital PWM controller with telemetry

#### GPU Power Distribution

**Graphics GPU (AMD RX 7900 XTX)**
- **PCIe Slot Power**: 75W (12V, 6.25A)
- **8-pin PCIe 1**: 150W (12V, 12.5A)  
- **8-pin PCIe 2**: 150W (12V, 12.5A)
- **Total GPU Power**: 375W maximum
- **Protection**: Individual rail current monitoring

**AI GPU (Tesla K80)**
- **PCIe Slot Power**: 75W (12V, 6.25A)
- **6-pin PCIe 1**: 75W (12V, 6.25A)
- **6-pin PCIe 2**: 75W (12V, 6.25A)
- **8-pin PCIe**: 150W (12V, 12.5A)
- **Total AI GPU Power**: 375W maximum
- **Note**: May require power limiting in software

#### Memory Power (DDR5)
- **VDD**: 1.1V ± 50mV
- **VDDQ**: 1.1V ± 50mV  
- **VPP**: 1.8V ± 100mV
- **Power Phases**: 4-phase per channel
- **Total Memory Power**: 60W maximum
- **Current Monitoring**: Per-channel telemetry

#### Storage Power (NVMe SSDs)
- **+3.3V Rail**: 3.3W per drive (typical)
- **+12V Rail**: Not used (M.2 form factor)
- **Total Storage Power**: 40W maximum
- **Hot-swap Capability**: Supported with proper drivers

### Power Monitoring & Telemetry
- **Digital Power Monitor**: Individual rail monitoring
- **Current Sensing**: Hall effect sensors on major rails
- **Temperature Monitoring**: Multiple thermal sensors
- **Power Logging**: Real-time consumption tracking
- **Alert System**: Threshold-based warnings
- **User Interface**: Software dashboard for monitoring

## 🌡️ Thermal Control System

### Intelligent Cooling Management
The Wolf 010 employs a sophisticated thermal management system that actively monitors and controls component temperatures through multiple cooling technologies.

#### Piezoelectric Fan Control System
**Fan Driver ICs**
- **Quantity**: 12 individual fan controllers
- **Drive Voltage**: 12V/24V selectable
- **Control Method**: PWM (20Hz - 25kHz)
- **Current Sensing**: Per-fan current monitoring
- **Fault Detection**: Stall detection, overcurrent protection
- **Communication**: I2C bus for centralized control

**Fan Control Algorithm**
```
Temperature Zones:
Zone 1 (CPU): Target 70°C, Max 85°C
Zone 2 (GPU1): Target 75°C, Max 90°C  
Zone 3 (GPU2): Target 75°C, Max 85°C
Zone 4 (System): Target 50°C, Max 65°C

Fan Speed Control:
- Below Target: Minimum speed (20%)
- Target to Target+10°C: Linear increase
- Above Target+10°C: Maximum speed (100%)
- Emergency (Max temp): All fans 100% + thermal throttling
```

#### Thermoelectric Cooler (TEC) Control
**TEC Driver Specifications**
- **Quantity**: 8 TEC controllers
- **Drive Current**: 0-15A per TEC
- **Drive Voltage**: 0-15V per TEC
- **Control Method**: PWM with current limiting
- **Efficiency**: H-bridge with synchronous rectification
- **Protection**: Over-temperature, over-current
- **Feedback**: Temperature sensing at hot and cold sides

**TEC Control Strategy**
- **Proportional Control**: Based on temperature differential
- **Current Limiting**: Prevent TEC damage
- **Condensation Prevention**: Dew point monitoring
- **Power Budgeting**: Limit total TEC power to 300W

### Temperature Sensor Network
| Sensor Location | Type | Accuracy | Purpose |
|-----------------|------|----------|---------|
| **CPU Die** | On-chip thermal diode | ±1°C | CPU thermal control |
| **GPU1 Die** | On-chip thermal diode | ±2°C | GPU thermal control |  
| **GPU2 Die** | On-chip thermal diode | ±2°C | AI GPU thermal control |
| **CPU Heat Sink** | Thermistor | ±1°C | Cooling effectiveness |
| **GPU1 Heat Sink** | Thermistor | ±1°C | Cooling effectiveness |
| **GPU2 Heat Sink** | Thermistor | ±1°C | Cooling effectiveness |
| **Memory DIMMs** | Thermistor (2x) | ±2°C | Memory thermal monitoring |
| **Storage Drives** | NVMe integrated | ±3°C | SSD thermal throttling |
| **PSU Internal** | Thermistor | ±2°C | PSU thermal protection |
| **Ambient Internal** | Thermistor | ±1°C | System ambient reference |
| **Chassis Hot Spots** | Thermistor (4x) | ±2°C | Thermal mapping |

## 📡 Connectivity & I/O Systems

### Modular I/O Architecture
The Wolf 010 uses Framework-inspired modular I/O ports with high-speed connectivity and hot-swap capability.

#### I/O Module Electrical Interface
**Physical Connector**
- **Type**: Custom 40-pin high-density connector
- **Pitch**: 0.5mm
- **Current Rating**: 5A per power pin
- **Signal Integrity**: Differential pairs for high-speed signals
- **Hot-swap Support**: Power sequencing and detection

**Electrical Specifications**
| Pin Function | Pin Count | Specification |
|--------------|-----------|---------------|
| **Power (+5V)** | 4 pins | 5V ± 250mV, 3A max |
| **Power (+3.3V)** | 4 pins | 3.3V ± 165mV, 2A max |
| **Ground** | 8 pins | Return path and shielding |
| **High-Speed Diff Pairs** | 16 pins | USB 3.2, DP, PCIe lanes |
| **Low-Speed Signals** | 4 pins | I2C, GPIO, detection |
| **Reserved** | 4 pins | Future expansion |

#### USB-C Implementation (4 ports)
**Per-Port Specifications**
- **Standard**: USB4 Gen 3 (40 Gbps)
- **Power Delivery**: USB PD 3.1 (240W)
- **Alternate Modes**: DisplayPort 2.1, Thunderbolt 4
- **Controller**: Dedicated USB4 host controller
- **Protection**: ESD protection, over-current limiting
- **Cable Detection**: E-marker chip support

**USB-C Port Distribution**
- **Left Side**: 2 ports (Port 0, Port 1)
- **Right Side**: 2 ports (Port 2, Port 3)
- **Dedicated Controllers**: 1 controller per 2 ports
- **PCIe Allocation**: 4 lanes per port for Thunderbolt

#### Display Outputs
**HDMI 2.1 Port**
- **Bandwidth**: 48 Gbps (uncompressed 4K@120Hz)
- **Features**: Variable Refresh Rate, Auto Low Latency Mode
- **Audio**: 32-channel audio support
- **Protection**: ESD protection on all pins
- **Connector**: Full-size HDMI Type A

**DisplayPort 2.1 Ports (2x)**
- **Bandwidth**: 80 Gbps (UHBR 20)
- **Resolution**: 8K@60Hz, 4K@240Hz
- **Features**: Display Stream Compression (DSC)
- **Multi-Stream**: Up to 4 displays per port
- **Connector**: Full-size DisplayPort

#### Network Connectivity
**10 Gigabit Ethernet**
- **Controller**: Intel X550-AT or equivalent
- **Speed**: 10GBASE-T (10 Gbps)
- **Connector**: RJ45 with integrated magnetics
- **Features**: Wake-on-LAN, PXE boot support
- **Power**: Energy Efficient Ethernet (EEE)

**Wireless Connectivity**
- **Wi-Fi**: Wi-Fi 6E (802.11ax) with 6GHz support
- **Bluetooth**: Bluetooth 5.3
- **Antenna**: 4x4 MIMO with diversity
- **Location**: Internal with external antenna ports

### Audio System Electronics

#### Digital Audio Processing
**Audio Codec**
- **Model**: Realtek ALC4080 or ESS Sabre equivalent
- **SNR**: >120 dB
- **THD+N**: <0.0003%
- **Sample Rates**: Up to 384kHz/32-bit
- **Channels**: 8-channel DAC, 2-channel ADC

**Digital Signal Processing**
- **DSP Engine**: Dedicated audio DSP chip
- **Features**: Real-time EQ, crossover, room correction
- **Surround Processing**: DTS:X, Dolby Atmos
- **User Control**: Software-based audio control panel

#### Audio Amplification
**Speaker Amplifiers**
- **Configuration**: 7.1 channel amplification
- **Power Output**: 7W RMS per channel (main speakers)
- **Subwoofer Power**: 12W RMS per subwoofer
- **Efficiency**: Class D amplification (>85%)
- **Protection**: Thermal, over-current, DC protection

**Audio Routing Matrix**
```
Audio Signal Path:
Digital Source → Audio Codec → DSP Engine → Crossover → Amplifiers → Speakers
                           ↓
                    Headphone Output ← Headphone Amp
```

## 🔋 Battery Integration (Future Option)

### Battery System Design
While the initial Wolf 010 focuses on AC operation, the design includes provisions for future battery integration.

#### Battery Specifications (Planned)
- **Chemistry**: Lithium Iron Phosphate (LiFePO4)
- **Capacity**: 2000Wh (48V, 42Ah)
- **Cell Configuration**: 16S13P (52 cells total)
- **Weight**: ~15kg additional
- **Runtime**: 1.5-2 hours typical use
- **Charging**: 500W fast charging capability

#### Battery Management System (BMS)
- **Cell Monitoring**: Individual cell voltage/temperature
- **Balancing**: Active cell balancing during charge
- **Protection**: Over/under voltage, over-current, thermal
- **Communication**: CAN bus interface to system
- **Safety**: Fuse protection, emergency disconnect

## 📊 Power Budget Analysis

### Detailed Power Consumption
| Component | Idle (W) | Typical (W) | Peak (W) | Notes |
|-----------|----------|-------------|----------|-------|
| **ARM CPU** | 20 | 80 | 124 | With boost clocks |
| **Tesla K80** | 30 | 200 | 300 | AI workload dependent |
| **RX 7900 XTX** | 25 | 280 | 355 | Gaming/rendering loads |
| **Memory (128GB)** | 30 | 45 | 60 | DDR5 power scaling |
| **Storage (2x20TB)** | 15 | 25 | 40 | NVMe active power |
| **Display Panel** | 15 | 18 | 25 | Brightness dependent |
| **Audio System** | 5 | 15 | 50 | Volume dependent |
| **Cooling Fans** | 10 | 20 | 30 | Temperature dependent |
| **TEC Coolers** | 0 | 50 | 300 | Thermal load dependent |
| **Motherboard** | 20 | 25 | 35 | Logic and I/O |
| **I/O Modules** | 5 | 8 | 15 | USB PD and data |
| **PSU Losses** | 18 | 85 | 155 | 90% efficiency |

### Power State Management
**S0 (Active)**
- **Minimum**: 205W (idle, fans minimum)
- **Typical**: 851W (mixed workload)
- **Maximum**: 1535W (stress test scenario)

**S3 (Standby)**
- **Components Active**: Memory refresh, wake logic
- **Power Consumption**: 15W
- **Wake Sources**: Keyboard, network, USB

**S4/S5 (Hibernate/Off)**
- **Components Active**: Wake logic only
- **Power Consumption**: 3W
- **Wake Sources**: Power button, network WoL

## 🛡️ Protection & Safety Systems

### Electrical Protection
**Over-Current Protection**
- **Implementation**: Electronic fuses on all major rails
- **Response Time**: <10μs typical
- **Reset**: Automatic after fault clearance
- **Monitoring**: Real-time current sensing

**Over-Voltage Protection**
- **Implementation**: Crowbar circuits on sensitive rails
- **Trigger Levels**: 10% above nominal voltage
- **Response**: SCR-based fast shutdown
- **Recovery**: Manual reset required

**Under-Voltage Protection**
- **Implementation**: Brownout detection circuits
- **Trigger Levels**: 15% below nominal voltage
- **Response**: Controlled system shutdown
- **Hysteresis**: 5% between trip and reset

### Thermal Protection
**Over-Temperature Protection**
- **Primary**: Component-level thermal throttling
- **Secondary**: System-level thermal shutdown
- **Emergency**: Hard power disconnect at 95°C
- **Recovery**: Automatic after cooling

**Thermal Runaway Prevention**
- **TEC Monitoring**: Hot and cold side temperatures
- **Current Limiting**: Prevent excessive TEC power
- **Failsafe**: TEC shutdown on sensor failure

### EMI/EMC Compliance
**Electromagnetic Interference Mitigation**
- **Chassis Grounding**: Multi-point ground system
- **Cable Shielding**: All high-speed cables shielded
- **Ferrite Filtering**: Common-mode chokes on power lines
- **PCB Design**: Proper ground planes and signal routing

**Electromagnetic Compatibility**
- **Conducted Emissions**: Input line filtering
- **Radiated Emissions**: Chassis shielding effectiveness
- **Immunity**: Surge, burst, and ESD protection
- **Testing**: Full EMC compliance testing required

This electrical design provides the foundation for a robust, safe, and efficient power delivery system capable of handling the Wolf 010's extreme performance requirements while maintaining reliability and regulatory compliance.
