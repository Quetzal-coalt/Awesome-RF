# Awesome RF [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

A curated list of awesome resources, tools, and projects related to radio frequencies (RF), software-defined radio (SDR), and related fields.

## Distributions

- **[DragonOS](https://sourceforge.net/projects/dragonos-focal/)** 🐉: A Linux distribution preconfigured with a suite of tools for SDR and RF analysis.
- **[Skywavelinux](https://skywavelinux.com/downloads.html)** ☁: A Linux distribution preconfigured with a suite of tools for SDR and RF analysis.
- **[Sigintos](https://www.sigintos.com/download/)**: A Linux distribution focused on SDR and RF-related workflows.

## Software-defined Radio (SDR)

### SDR Software

- **[GNU Radio](https://www.gnuradio.org/)** 📡: An open-source development environment for building software radios.
- **[SDR# (SDRSharp)](https://airspy.com/download/)** 🎛️: A popular software for receiving and processing radio signals, compatible with a wide range of SDR receivers.
- **[CubicSDR](https://cubicsdr.com/)** 🔲: A cross-platform SDR software for scanning and demodulating various radio signals.

### Spectrum Analysis

- **[GQRX](http://gqrx.dk/)** 📈: An SDR receiver for Linux and macOS, based on GNU Radio and Qt, used for receiving and visualizing RF signals.
- **[Inspectrum](https://github.com/miek/inspectrum)** 📊: A tool for visualizing and analyzing captured IQ (in-phase and quadrature) signals.

### Libraries and Frameworks

- **[Pothos](https://github.com/pothosware/Pothos)** 🧩: An open-source framework for creating, managing, and deploying signal processing algorithms.
- **[SoapySDR](https://github.com/pothosware/SoapySDR)** 🧼: A vendor-neutral SDR support library.
- **[vamp-mimo-gpu](https://github.com/SaloQT/vamp-mimo-gpu)**: Cross-vendor zero-CUDA 5G NR GPU PHY engine in Rust and WGSL (Vulkan, Metal, DX12) with 3GPP BG1/BG2 Layered QC-LDPC, Soft-Output MIMO (Slot-VAMP, Cholesky-EP, MMSE), C ABI, Sionna 2.2 wrappers, and a GNU Radio block.

## SDR Hardware

- **[HackRF One](https://greatscottgadgets.com/hackrf/)** 🛠️: A wideband SDR peripheral capable of receiving and transmitting radio signals from 1 MHz to 6 GHz.
- **[RTL-SDR](https://www.rtl-sdr.com/)** 🔌: A low-cost USB SDR receiver based on DVB-T TV tuners with RTL2832U chips.
- **[bladeRF](https://www.nuand.com/bladerf/)** 🔪: A flexible and powerful SDR platform for advanced applications.

## RF and Network Analysis Tools

- **[Kismet](https://kismetwireless.net/)** 🕵️‍♂️: A wireless network sniffer and intrusion detection system.
- **[Aircrack-ng](https://www.aircrack-ng.org/)** 💻: A suite of tools for auditing wireless networks.

## RF Hacking and Security Tools

- **[Dronesploit](https://github.com/dhondta/dronesploit)** 🛸: A framework for assessing the security of drone communication systems.
- **[Airgeddon](https://github.com/v1s1t0r1sh3r3/airgeddon)** 🌬️: A bash script for auditing wireless networks.
- **[Drone-Hacking-Tool](https://github.com/HKSSY/Drone-Hacking-Tool)** 🤖: A collection of scripts and tools for drone-related RF research.
- **[Mayhem Firmware](https://github.com/portapack-mayhem/mayhem-firmware)** ⚙️: Custom firmware for the HackRF One with Portapack.
- **[gr-gsm](https://github.com/bkerler/gr-gsm)** 📞: An SDR-based GSM air interface analysis tool.
- **[Proxmark3](https://github.com/RfidResearchGroup/proxmark3)** 🆔: A tool for RFID research, including reading, writing, and emulating tags.
- **[SatIntel](https://github.com/ANG13T/SatIntel)** 🛰️: A tool for tracking and analyzing satellite communication signals.
- **[RasComm-RaspberryPi-MorseCode-Translator](https://github.com/Defcon27/RasComm-RaspberryPi-MorseCode-Translator)** 📟: A Morse code translator using a Raspberry Pi.
- **[Skylift](https://github.com/adamhrv/skylift)** 🪂: A tool for intercepting and analyzing satellite signals.
- **[FISSURE](https://github.com/ainfosec/FISSURE)** 🧨: An open-source framework for SDR-based signal analysis.
- **[esp8266_deauther](https://github.com/SpacehuhnTech/esp8266_deauther)** 📶: A deauthentication tool for testing Wi-Fi networks using an ESP8266.
- **[IMSI-catcher](https://github.com/Oros42/IMSI-catcher)** 📡: A tool for capturing IMSI numbers from mobile phones.

## Databases and Online Resources

- **[RF Explorer Online](https://www.rf-explorer.com/)** 🌐: Documentation and guides for the RF Explorer spectrum analyzer tool.
- **[Signal Identification Guide](https://www.sigidwiki.com/wiki/Signal_Identification_Guide)** 📚: A community database for identifying radio signals.

## Forums and Communities

- **[RTL-SDR.com](https://www.rtl-sdr.com/forum/)** 💬: A forum and blog dedicated to RTL-SDR and other SDR receivers.
- **[Reddit - r/RTLSDR](https://www.reddit.com/r/RTLSDR/)** 👥: An active Reddit community discussing RTL-SDR and related topics.

## Aviation and Aircraft Decoding

- **[acarsdec](https://github.com/TLeconte/acarsdec)** ✈️: A decoder for ACARS messages used in aircraft communications.
- **[libacars](https://github.com/szpajder/libacars)** 📦: A library for decoding and parsing ACARS messages.
- **[dumpvdl2](https://github.com/szpajder/dumpvdl2)** 📶: A decoder for VDL2 aircraft data link communications.
- **[dumphfdl](https://github.com/szpajder/dumphfdl)** 🌍: A decoder for HFDL high-frequency aircraft communications.
- **[JAERO](https://github.com/jontio/JAERO)** 🛰️: A tool for decoding AERO satellite ACARS messages from Inmarsat.
- **[CrocodileHunter](https://github.com/ganau/CrocodileHunter)** 🛬: A decoder and logger for aircraft-related signals.

## ADS-B and Air Traffic

- **[airspy_adsb](https://github.com/sdr-enthusiasts/airspy_adsb)** 📡: ADS-B decoding support for Airspy SDR receivers.
- **[gr-adsb](https://github.com/mhostetter/gr-adsb)** 🧠: A GNU Radio module for decoding ADS-B transmissions.
- **[gr-air-modes](https://github.com/bistromath/gr-air-modes)** 🛫: A GNU Radio receiver for Mode S and ADS-B aircraft signals.
- **[bladeRF-adsb](https://github.com/Nuand/bladeRF-adsb)** 🔪: ADS-B decoding examples for bladeRF devices.
- **[RTLSDR-Airband](https://github.com/charlie-foxtrot/RTLSDR-Airband)** 🎙️: A multichannel VHF airband receiver for RTL-SDR.

## Satellite and Space

- **[Auto137](https://github.com/altillimity/Auto137)** 🛰️: An automated NOAA APT weather satellite decoding pipeline.
- **[noaa-apt](https://github.com/martinber/noaa-apt)** 🌦️: A decoder for NOAA weather satellite APT images.
- **[SatDump](https://github.com/SatDump/SatDump)** 🪐: A full-featured satellite data processing and decoding suite.
- **[gr-satellites](https://github.com/daniestevez/gr-satellites)** 📻: GNU Radio blocks for receiving and decoding satellite transmissions.
- **[gpredict](https://github.com/csete/gpredict)** 🧭: A real-time satellite tracking application.
- **[iridium-toolkit](https://github.com/muccc/iridium-toolkit)** ☄️: Tools for decoding and analyzing Iridium satellite signals.
- **[iridiumlive](https://github.com/microp11/iridiumlive)** 📍: Live visualization and decoding of Iridium satellite traffic.
- **[strf](https://github.com/cbassa/strf)** 📊: Software for receiving and decoding satellite telemetry.

## GNU Radio Modules

- **[gr-correctiq](https://github.com/ghostop14/gr-correctiq)** ⚙️: A GNU Radio block for correcting IQ imbalance.
- **[gr-fhss_utils](https://github.com/sandialabs/gr-fhss_utils)** 🔀: Utilities for working with frequency-hopping spread spectrum signals.
- **[gr-foo](https://github.com/bastibl/gr-foo)** 🧪: A collection of miscellaneous GNU Radio blocks and experiments.
- **[gr-ieee802-11](https://github.com/bastibl/gr-ieee802-11)** 📶: GNU Radio implementation of Wi-Fi signal processing.
- **[gr-ieee802-15-4](https://github.com/bastibl/gr-ieee802-15-4)** 🕸️: GNU Radio blocks for IEEE 802.15.4 and Zigbee-like protocols.
- **[gr-iio](https://github.com/analogdevicesinc/gr-iio)** 🔌: GNU Radio support for devices using the Industrial I/O framework.
- **[gr-inspector](https://github.com/gnuradio/gr-inspector)** 🔍: A signal inspection and visualization tool for GNU Radio.
- **[gr-iridium](https://github.com/muccc/gr-iridium)** 🛰️: GNU Radio blocks for decoding Iridium satellite communications.
- **[gr-limesdr](https://github.com/myriadrf/gr-limesdr)** 🟢: GNU Radio support for LimeSDR hardware.
- **[gr-lora](https://github.com/rpp0/gr-lora)** 📡: GNU Radio implementation for LoRa signal processing.
- **[gr-lora_sdr](https://github.com/tapparelj/gr-lora_sdr)** 📶: A GNU Radio LoRa transceiver implementation.
- **[gr-nfc](https://github.com/jcrona/gr-nfc)** 🪪: GNU Radio tools for NFC signal analysis.
- **[gr-rds](https://github.com/balint256/gr-rds)** 📻: A GNU Radio receiver for FM RDS data.
- **[gr-reveng](https://github.com/tkuester/gr-reveng)** 🧬: GNU Radio tools for reverse engineering unknown radio protocols.

## Wireless and RF Analysis

- **[qspectrumanalyzer](https://github.com/xmikos/qspectrumanalyzer)** 📈: A graphical spectrum analyzer for SDR hardware.
- **[SigDigger](https://github.com/BatchDrake/SigDigger)** 🪄: A Qt-based signal analyzer for inspecting radio signals.
- **[Universal Radio Hacker](https://github.com/jopohl/urh)** 🧠: A powerful tool for analyzing and reverse engineering unknown wireless protocols.
- **[rfcat](https://github.com/atlas0fd00m/rfcat)** 📡: A toolkit for interacting with sub-GHz radio transceivers.
- **[RFCrack](https://github.com/cclabsInc/RFCrack)** 🔓: A tool for scanning, sniffing, replaying, and testing RF communications.
- **[rfsoapyfile](https://github.com/roseengineering/rfsoapyfile)** 💾: A utility for recording and replaying SDR samples with SoapySDR devices.
- **[rx_tools](https://github.com/rxseger/rx_tools)** 🧰: Command-line tools for capturing and processing SDR signals.

## Cellular and GSM

- **[Kalibrate-HackRF](https://github.com/scateu/kalibrate-hackrf)** 📶: A GSM scanner and frequency calibration tool for HackRF.
- **[LTE-Cell-Scanner](https://github.com/JiaoXianjun/LTE-Cell-Scanner)** 📱: A scanner for discovering and analyzing LTE cells.
- **[LTE_HACKRF](https://github.com/jhonnybonny/LTE_HACKRF)** 📡: Scripts and tools for LTE analysis with HackRF.
- **[LTESniffer](https://github.com/SysSec-KAIST/LTESniffer)** 🕵️: A tool for sniffing and decoding LTE traffic.
- **[srsLTE-Sniffer](https://github.com/Wooniety/srsLTE-Sniffer)** 📶: LTE sniffing utilities built around srsLTE.
- **[srsRAN](https://github.com/srsran/srsRAN_4G)** 🏗️: An open-source LTE stack for research and experimentation.
- **[OpenBTS](https://github.com/RangeNetworks/openbts)** 📡: An open-source GSM base station implementation.
- **[YateBTS](https://github.com/Nuand/YateBTS)** ☎️: A GSM base station implementation built on Yate.
- **[Osmo-NITB](https://osmocom.org/projects/osmonitb/wiki/OsmoNITB)** 🧱: A complete GSM network-in-a-box solution from Osmocom.
- **[osmo-nitb-scripts](https://github.com/godfuzz3r/osmo-nitb-scripts)** 🤖: Helper scripts for deploying and managing Osmo-NITB.
- **[OsmoBSC](https://github.com/osmocom/osmo-bsc)** 🗼: Osmocom’s base station controller for GSM networks.
- **[OsmoTRX](https://github.com/osmocom/osmo-trx)** 📻: A transceiver implementation used with Osmocom GSM stacks.
- **[OsmoHLR](https://github.com/osmocom/osmo-hlr)** 👤: A home location register component for Osmocom mobile networks.
- **[OsmoMGW](https://github.com/osmocom/osmo-mgw)** 🔀: A media gateway for Osmocom cellular infrastructure.
- **[OsmoMSC](https://github.com/osmocom/osmo-msc)** ☎️: A mobile switching center for Osmocom GSM networks.
- **[Osmo SIP Connector](https://github.com/osmocom/osmo-sip-connector)** 🔗: A bridge between Osmocom GSM networks and SIP systems.

## Bluetooth, Wi-Fi, and IoT

- **[blue_hydra](https://github.com/pwnieexpress/blue_hydra)** 🔵: A Bluetooth device discovery and monitoring tool.
- **[Ubertooth](https://github.com/greatscottgadgets/ubertooth)** 🦷: An open-source platform for Bluetooth monitoring and experimentation.
- **[Ice9 Bluetooth Sniffer](https://github.com/mikeryan/ice9-bluetooth-sniffer)** ❄️: A Bluetooth sniffing and analysis tool.
- **[BladeRF-Wiphy](https://github.com/Nuand/bladeRF-wiphy)** 📶: A bladeRF-based Wi-Fi radio driver project.
- **[Sparrow-WiFi](https://github.com/ghostop14/sparrow-wifi)** 🐦: A Wi-Fi analyzer and reconnaissance tool for Linux.
- **[Probequest](https://github.com/SkypLabs/probequest)** 📡: A sniffer for Wi-Fi probe requests.
- **[yellowShoes](https://github.com/evuraan/yellowShoes)** 👟: A Wi-Fi device tracking tool based on probe requests.
- **[Photonmap](https://github.com/ckoval7/photonmap)** 🗺️: A Wi-Fi signal mapping and visualization tool.
- **[Meshtastic-PyGUI](https://github.com/ZebusJesus/Meshtastic-PyGUI)** 🧭: A GUI for interacting with Meshtastic mesh radio devices.
- **[RTL_433](https://github.com/merbanan/rtl_433)** 📻: A decoder for 433 MHz devices such as sensors and weather stations.

## Amateur Radio and Digital Voice

- **[Direwolf](https://github.com/wb2osz/direwolf)** 📟: A software TNC and APRS modem for amateur radio.
- **[Fldigi](https://github.com/w1hkj/fldigi)** 🧾: A digital modem program for amateur radio communication.
- **[Qsstv](https://github.com/ON4QZ/QSSTV)** 🖼️: An SSTV receiver and transmitter for amateur radio.
- **[Qt-DAB](https://github.com/JvanKatwijk/qt-dab)** 🎶: A receiver for DAB and DAB+ digital radio.
- **[NRSC5](https://github.com/theori-io/nrsc5)** 📻: An open-source HD Radio decoder.
- **[OP25](https://github.com/osmocom/op25)** 🚓: A decoder for APCO P25 digital radio systems.
- **[DSD-FME](https://github.com/lwvmobile/dsd-fme)** 🗣️: A decoder for multiple digital voice formats.
- **[QRadioLink](https://github.com/qradiolink/qradiolink)** 🔊: A digital voice and data communication platform for radio operators.
- **[WSJT-X](https://github.com/saitohirga/WSJT-X)** 🌐: Weak-signal digital communication software for amateur radio.
- **[JTDX](https://github.com/jtdx-project/jtdx)** 📡: An enhanced WSJT-X derivative for weak-signal DXing.
- **[JS8CallUtilities_V2](https://github.com/m0iax/JS8CallUtilities_V2)** ✉️: Utilities for JS8Call digital messaging workflows.
- **[M17-Gnuradio](https://github.com/mobilinkd/m17-gnuradio)** 🧩: GNU Radio support for the M17 open digital radio protocol.
- **[MMDVM](https://github.com/g4klx/MMDVM)** 📻: Multi-mode digital voice modem software for amateur radio.
- **[MMDVMHost](https://github.com/g4klx/MMDVMHost)** 🏠: Host software for managing MMDVM digital voice systems.
- **[mmdvm-sdr](https://github.com/r4d10n/mmdvm-sdr)** 📡: SDR-based implementation of the MMDVM project.

## Web and Remote SDR

- **[OpenWebRX](https://github.com/jketterl/owrx_connector)** 🌐: A web-based interface for remote SDR access and listening.
- **[ShinySDR](https://github.com/kpreid/shinysdr)** ✨: A web-based SDR application with remote control features.
- **[SpyServer](https://github.com/lloydpick/docker-spyserver)** 🛰️: A remote SDR server for streaming radio data over a network.
- **[RSPTCPServer](https://github.com/SDRplay/RSPTCPServer)** 🔌: A TCP server for remotely accessing SDRplay receivers.
- **[Signal Server GUI](https://github.com/thetacom/signalserver_gui)** 🖥️: A graphical interface for managing signal servers.

## Libraries and Development

- **[LimeSuite](https://github.com/myriadrf/LimeSuite)** 🧪: Drivers, utilities, and APIs for LimeSDR devices.
- **[libhackrf](https://github.com/greatscottgadgets/hackrf)** 🛠️: The official host software and library for HackRF devices.
- **[PyRtlSDR](https://github.com/pyrtlsdr/pyrtlsdr)** 🐍: A Python interface for RTL-SDR dongles.
- **[pyadi-iio](https://github.com/analogdevicesinc/pyadi-iio)** 🔬: A Python library for interfacing with Analog Devices hardware.
- **[LuaRadio](https://github.com/vsergeev/luaradio)** 🌙: A lightweight signal processing framework for SDR in Lua.
- **[LeanSDR](https://github.com/pabr/leansdr)** 🪶: A lightweight SDR framework for experimenting with digital communications.
- **[libosmo-dsp](https://github.com/osmocom/libosmo-dsp)** 📚: A DSP library from the Osmocom ecosystem.

## Learning Resources

- **[PySDR](https://pysdr.org/)** 📘: A practical guide to SDR and DSP using Python.
