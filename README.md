```systemverilog
module milo #(
  parameter string UNI   = "AGH University of Kraków",
  parameter string MAJOR = "Applied Informatics",
  parameter int    YEAR  = 3
)(
  input  logic clk,         // coffee
  input  logic rst_n,       // sleep (rarely asserted)
  input  logic [7:0] ideas,
  output logic fpga_designs,
  output logic c_code,
  output logic embedded_stuff
);
  always_ff @(posedge clk)
    if (ideas) {fpga_designs, c_code, embedded_stuff} <= '1;
endmodule
```
<div align="center">

**Hi, I'm Milo 👋 · Applied Informatics student @ AGH University of Kraków**

I'm into low-level stuff: FPGA, C and embedded systems,
but I'm also happy writing software in C++, Java or Python.

</div>

---

### 🌍 Open source
- [openFPGALoader](https://github.com/trabucayre/openFPGALoader): SPI flash sector erase fix

### 🏆 Hackathons

| Event | When | Result |
|---|---|---|
| **EUDIS Defence Hackathon "Defending Airspace"**, Kraków | Mar 2026 | 🏅 Honorable mention (cash prize) for **Jastrząb**, a modular multi-sensor system for detecting and locating aerial threats |
| **Nokia FPGA Hackathon**, Kraków | Sep 2026 | 🎯 Top 20 (team *Low Iq Level Programming*) |

### 🚀 Currently working on
- 🧠 **Engineering thesis**: custom RISC-V instructions on the Hazard3 core + Clang/LLVM support
- 📺 **HDMI video output** on ZedBoard (SystemVerilog)

### 💻 Projects

| Project | Description |
|---|---|
| [**JGit**](https://github.com/Milo0x1/JGit) | Mini Git implementation in Java |
| [**UNWIRED**](https://github.com/KN-Hardwire/UNWIRED) | KN Hardwire: software development |
| [**Electronic Flute**](https://github.com/KN-Hardwire/Electronic-Flute) | KN Hardwire, pair programming (commits pushed by my teammate) |
| [**dron**](https://github.com/Skylink-drone-detection/dron) · [**audio-driver**](https://github.com/Skylink-drone-detection/audio-driver) | Skylink: drone detection based on a microphone array |

### 🎓 Community
- **KN Kernel**: running FPGA classes, helping teach C to other students

### 🛠️ Tech stack

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-1A1A1A?style=for-the-badge&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=for-the-badge&logo=riscv&logoColor=F9B21D)
![LLVM](https://img.shields.io/badge/LLVM-262D3A?style=for-the-badge&logo=llvm&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Vivado](https://img.shields.io/badge/Vivado-ED1C24?style=for-the-badge&logo=amd&logoColor=white)
![LabVIEW](https://img.shields.io/badge/LabVIEW-FFDB00?style=for-the-badge&logoColor=black)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
