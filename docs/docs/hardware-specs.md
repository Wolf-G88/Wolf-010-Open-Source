# Wolf 010 - Detailed Hardware Specifications

## 🏗️ System Architecture Overview

The Wolf 010 employs a heterogeneous computing architecture combining ARM CPU cores, dedicated AI acceleration, and high-end graphics processing in a mobile form factor.

### Computing Architecture
- **Primary Compute**: ARM-based multicore processor
- **AI Acceleration**: Dedicated NVIDIA Tesla GPU for machine learning workloads  
- **Graphics Processing**: High-end AMD RDNA3 GPU for gaming and content creation
- **Memory Hierarchy**: Large system RAM with high-bandwidth storage subsystem

## 🔧 Component Specifications

### Central Processing Unit (CPU)
| Specification | Details |
|---------------|---------|
| **Model** | Ampere Altra Q64-30 |
| **Architecture** | ARM v8.2+ |
| **Cores** | 64 cores |
| **Base Clock** | 3.0 GHz |
| **Max Boost** | 3.3 GHz (estimated) |
| **Threads** | 64 (no SMT) |
| **Socket** | LGA4926 |
| **TDP** | 124W |
| **Cache L1** | 64KB I-Cache + 64KB D-Cache per core |
| **Cache L2** | 1MB per core (64MB total) |
| **Cache L3** | 32MB shared |
| **Memory Support** | DDR4-3200, up to 4TB |
| **PCIe Lanes** | 128 lanes PCIe 4.0 |
| **Source** | [eBay Listing](https://www.ebay.com/itm/236254340611) |
| **Est. Cost** | $210 |

### AI Acceleration GPU
| Specification | Details |
|---------------|---------|
| **Model** | NVIDIA Tesla K80 |
| **Architecture** | Kepler (GK210) |
| **CUDA Cores** | 4,992 (2x2496) |
| **Memory** | 24GB GDDR5 |
| **Memory Bus** | 768-bit (2x384-bit) |
| **Memory Bandwidth** | 480 GB/s |
| **Base Clock** | 562 MHz |
| **Boost Clock** | 875 MHz |
| **TDP** | 300W |
| **Form Factor** | Dual GPU on single card |
| **Cooling** | Passive (requires external cooling) |
| **Purpose** | Dedicated AI/ML compute, CUDA workloads |
| **Est. Cost** | $200-300 |

### Graphics Processing Unit (GPU)
| Specification | Details |
|---------------|---------|
| **Model** | AMD Radeon RX 7900 XTX |
| **Brand** | PowerColor HellHound |
| **Architecture** | RDNA 3 |
| **Stream Processors** | 6,144 |
| **Memory** | 24GB GDDR6 |
| **Memory Bus** | 384-bit |
| **Memory Bandwidth** | 960 GB/s |
| **Base Clock** | 2230 MHz |
| **Game Clock** | 2500 MHz |
| **Boost Clock** | 2640 MHz |
| **TDP** | 355W |
| **Display Outputs** | 2x HDMI 2.1, 2x DisplayPort 2.1 |
| **Source** | [eBay Listing](https://www.ebay.com/itm/406149453776) |
| **Est. Cost** | $479 |

### System Memory (RAM)
| Specification | Details |
|---------------|---------|
| **Capacity** | 128GB |
| **Configuration** | 2x 64GB DIMMs |
| **Type** | DDR5 |
| **Speed** | DDR5-5600 |
| **Latency** | CL46 |
| **Form Factor** | UDIMM |
| **Brand** | Crucial Pro |
| **Voltage** | 1.1V |
| **Features** | On-die ECC, Intel XMP 3.0 |
| **Source** | Best Buy |
| **Est. Cost** | $400-500 |

### Storage Subsystem
| Specification | Details |
|---------------|---------|
| **Primary Drive** | 20TB NVMe SSD |
| **Secondary Drive** | 20TB NVMe SSD |
| **Total Capacity** | 40TB |
| **Interface** | PCIe 4.0 x4 |
| **Form Factor** | M.2 2280 |
| **Controller** | TBD (enterprise-grade) |
| **Endurance** | 1 DWPD (enterprise rating) |
| **Sequential Read** | 7,000+ MB/s (per drive) |
| **Sequential Write** | 6,500+ MB/s (per drive) |
| **Random IOPS** | 1M+ IOPS (per drive) |
| **Est. Cost** | $2,500 total |

### Display Panel
| Specification | Details |
|---------------|---------|
| **Size** | 19 inches |
| **Resolution** | 3200x1800 (3K) |
| **Aspect Ratio** | 16:9 |
| **Panel Type** | IPS/OLED Hybrid |
| **Refresh Rate** | 160Hz |
| **Response Time** | 1ms GTG |
| **Color Gamut** | 100% DCI-P3, 95% Adobe RGB |
| **Brightness** | 600 nits peak |
| **Contrast** | 100,000:1 (OLED sections) |
| **HDR Support** | HDR10, DisplayHDR 600 |
| **Surface** | Anti-glare coating |
| **Backlight** | Mini-LED with OLED enhancement |
| **Est. Cost** | $700 |

### Audio System
| Specification | Details |
|---------------|---------|
| **Configuration** | 7.1 surround sound |
| **Speakers** | 5 main speakers + 2 subwoofers |
| **Main Speakers** | 2x front-firing, 2x side-firing, 1x top-firing |
| **Subwoofers** | 2x down-firing, 6W each |
| **Total RMS Power** | 50W |
| **Frequency Response** | 20Hz - 20kHz |
| **Driver Size** | 40mm main drivers, 60mm subs |
| **Audio Codec** | Realtek ALC4080 or equivalent |
| **Features** | DTS:X, Spatial Audio, EQ presets |
| **Amplification** | Dedicated audio amplifier chip |
| **Est. Cost** | $250 |

### Cooling System
| Specification | Details |
|---------------|---------|
| **Technology** | Piezoelectric fan array |
| **Fan Count** | 8-12 piezoelectric fans |
| **Voltage** | 12V/24V configurable |
| **Control** | PWM speed control |
| **Noise Level** | <20 dB at full speed |
| **Airflow** | 200+ CFM total |
| **Heat Dissipation** | 1000W+ capability |
| **Additional Cooling** | Thermoelectric coolers (TECs) |
| **TEC Specifications** | 30x39x4.7mm, multi-stage |
| **Source** | [Alibaba Piezo Fans](https://www.alibaba.com/product-detail/Customizable-9V-12V-24V-Piezoelectric-Fan_1601057658049.html), [Mouser TECs](https://www.mouser.com/ProductDetail/Wakefield-Thermal/TEC-30-39-71) |
| **Est. Cost** | $200 |

### Power Supply Unit (PSU)
| Specification | Details |
|---------------|---------|
| **Capacity** | 1600W |
| **Efficiency** | 80+ Gold (90%+ efficient) |
| **Input Voltage** | 100-240V AC |
| **Input Frequency** | 50/60Hz |
| **Connector** | IEC C19 (20A rating) |
| **Output Rails** | +3.3V, +5V, +12V, -12V |
| **Protection** | OCP, OVP, UVP, SCP, OPP, OTP |
| **Modular Cables** | Fully modular |
| **Cooling** | Variable speed fan |
| **Form Factor** | Custom laptop PSU |
| **Est. Cost** | $400 |

### Chassis & Build
| Specification | Details |
|---------------|---------|
| **Manufacturing** | 3D printed mixed-metal framework |
| **Primary Material** | Titanium-aluminum powder (structural) |
| **Secondary Material** | Carbon fiber reinforced plastic |
| **Heat Dissipation Zones** | Magnesium alloy |
| **Outer Shell** | Injection molded polymer |
| **Dimensions** | ~420mm x 300mm x 50mm (estimated) |
| **Weight** | 8-10 kg (estimated) |
| **Modularity** | Framework-style port modules |
| **Serviceability** | Tool-less access to all components |
| **Aesthetic** | Dell XPS M1730 inspired design |
| **Est. Cost** | $400 |

### Connectivity & I/O
| Port Type | Quantity | Specifications |
|-----------|----------|----------------|
| **USB-C** | 4 | USB 4.0, 40Gbps, PD 100W |
| **USB-A** | 2 | USB 3.2 Gen 2, 10Gbps |
| **HDMI** | 1 | HDMI 2.1, 48Gbps |
| **DisplayPort** | 2 | DP 2.1, 80Gbps |
| **Ethernet** | 1 | 10 Gigabit |
| **Audio** | 1 | 3.5mm combo jack |
| **SD Card** | 1 | UHS-II, 312 MB/s |
| **Expansion Slots** | 4 | Framework-style modules |

## ⚡ Power Consumption Analysis

### Component Power Draw
| Component | Idle (W) | Load (W) | Peak (W) |
|-----------|----------|----------|----------|
| **ARM CPU** | 20 | 80 | 124 |
| **Tesla K80** | 30 | 250 | 300 |
| **RX 7900 XTX** | 25 | 300 | 355 |
| **RAM (128GB)** | 30 | 50 | 60 |
| **Storage (40TB)** | 15 | 30 | 40 |
| **Display** | 15 | 20 | 25 |
| **Audio System** | 5 | 25 | 50 |
| **Cooling** | 15 | 25 | 30 |
| **Motherboard** | 20 | 30 | 40 |
| **PSU Efficiency** | 90% | 90% | 87% |

### Total System Power
- **Idle**: ~175W input power (~158W system draw)
- **Typical Load**: ~810W input power (~730W system draw)  
- **Peak Performance**: ~1,150W input power (~1,000W system draw)
- **Maximum Theoretical**: ~1,380W input power (~1,200W system draw)

## 🔄 Upgradeability & Modularity

### User Replaceable Components
- ✅ Memory (DDR5 SO-DIMMs)
- ✅ Storage (M.2 NVMe drives) 
- ✅ I/O Modules (Framework-style)
- ✅ Audio drivers (modular speakers)
- ✅ Cooling fans (piezoelectric modules)

### Advanced User Replaceable
- 🔧 Graphics GPU (PCIe slot)
- 🔧 AI GPU (PCIe slot)
- 🔧 Display panel (connector-based)
- 🔧 Power supply unit

### Non-User Replaceable
- ❌ Main processor (BGA/LGA socket)
- ❌ Motherboard (integrated design)

## 📋 Bill of Materials (BOM) Summary

### Core Components Cost Breakdown
| Category | Individual Cost | Mass Production Cost | Savings |
|----------|----------------|---------------------|---------|
| **CPU** | $210 | $150 | 29% |
| **AI GPU** | $250 | $200 | 20% |
| **Graphics GPU** | $479 | $350 | 27% |
| **Memory** | $450 | $320 | 29% |
| **Storage** | $2,500 | $1,800 | 28% |
| **Display** | $700 | $450 | 36% |
| **Audio** | $250 | $180 | 28% |
| **Cooling** | $200 | $140 | 30% |
| **PSU** | $400 | $280 | 30% |
| **Chassis** | $400 | $250 | 38% |

### Cost Analysis Summary
- **Individual Build**: $5,839
- **Small Batch (100)**: $4,970 (15% savings)
- **Mass Production (10,000+)**: $4,120 (29% savings)

*Note: Costs exclude assembly labor, testing, certification, and profit margins*

## 🛠️ Sourcing Information

### Recommended Suppliers
- **CPUs**: eBay enterprise sellers, surplus dealers
- **GPUs**: eBay, Amazon, Newegg
- **Memory**: Crucial, Kingston, major distributors  
- **Storage**: Samsung, WD, enterprise suppliers
- **Display**: Custom panel manufacturers, BOE, AUO
- **Cooling**: Alibaba piezoelectric fan suppliers
- **Chassis**: Local 3D printing services, Protolabs
- **PCBs**: PCBWay, JLCPCB, OSH Park

### Quality Considerations
- **Enterprise grade** components preferred for reliability
- **Extended warranties** available for most components
- **Testing requirements** for all critical components
- **Certification needs** for commercial sales

This specification serves as the foundation for the Wolf 010 open source project. All component choices prioritize performance, upgradability, and cost-effectiveness while maintaining the open source philosophy of transparency and community involvement.
