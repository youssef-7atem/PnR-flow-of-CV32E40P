This project demonstrates a complete ASIC RTL-to-GDSII physical design flow for the CV32E40P RISC-V core using Synopsys industry-standard EDA tools. It implements a full production-style backend methodology including synthesis, floorplanning, power grid construction, standard-cell placement, clock-tree synthesis, routing, post-route optimization, timing closure, and final GDS export. The flow achieves legal placement, balanced clock distribution, proper power routing, congestion-aware routing, and finished chip layout suitable for tape-out. All design stages are documented and supported with screenshots capturing hierarchy inspection, floorplan quality checks, power plan integrity, placement density, pin distribution, clock tree structure, and routed database. This repository serves as a practical learning and reference platform for students and VLSI engineers working on advanced physical design flows for real CPU cores, ensuring timing, power, and physical sign-off quality aligned with industry standards.

---

### 📸 Flow Outputs — Refer to the output section at the top of the file

#### 🧠 Synthesis
![synthesis](https://github.com/user-attachments/assets/97415a25-d91c-47d3-a199-270e73df8db3)  
*Displays synthesis results showing netlist generation and design readiness for physical implementation.*

#### 🧱 Floorplan
![floor_plan](https://github.com/user-attachments/assets/1fa6751b-7142-4afd-9be8-6c8df6b4fe83)  
*Shows floorplan boundaries, IO ring, placement rows, and routing channels defining the chip layout.*

#### ⚡ Power Distribution Network
![power_plan](https://github.com/user-attachments/assets/cf9248f0-00d2-4ddc-b181-37604579568e)  
*Illustrates robust power rings and metal straps ensuring reliable power delivery across the chip.*

#### 📐 Placement Layout
![placement_layout](https://github.com/user-attachments/assets/fc653340-ff80-4137-87b5-506b87e6a345)  
*Shows standard cell placement with balanced density and minimal congestion.*

#### 📌 Pin Density Map
![pin_denisty](https://github.com/user-attachments/assets/f0aea2fd-3fce-4a7b-8c62-1c2778b71fd4)  
*Indicates pin placement distribution, highlighting regions of high routing activity.*

#### 🧩 Cell Density
![cell_denisty](https://github.com/user-attachments/assets/08d39d30-c066-4e8f-b331-339c5e76103d)  
*Visualizes overall cell utilization and uniformity across the core area.*

#### 🕒 Clock Tree Synthesis (CTS)
![cts_results](https://github.com/user-attachments/assets/769d2d13-0f9c-40cc-82ac-d5f1087413dd)  
*Displays CTS results with clock buffers and routing ensuring minimal skew and balanced timing.*

#### 🛠 Routing & Chip Finishing
![routing_auto_opt](https://github.com/user-attachments/assets/628ed786-6442-4e37-938a-a23dafe975e4)  
*Shows complete routing, post-route optimization, DRC cleanup, and the final layout ready for GDS export.*

---

