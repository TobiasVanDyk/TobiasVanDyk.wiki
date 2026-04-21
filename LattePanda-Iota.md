## DFRobot LattePanda IOTA x86 N150, 16GB RAM / 128GB eMMC (No OS)

The [**LattePanda IOTA**](https://www.robotics.org.za/DFR1227) is a next-generation, palm-sized x86 single-board computer designed for powerful embedded computing, industrial automation, robotics, and intelligent edge applications. Built around the Intel® Processor N150 and paired with 16GB LPDDR5 memory with IBECC, it delivers up to 8× the performance of the original LattePanda V1—all while maintaining the same compact 88 × 70 mm form factor for seamless upgrades and project continuity.

Alongside its high-performance x86 platform, the IOTA integrates an RP2040 co-processor for real-time I/O control, sensor interfacing, and hardware-level responsiveness. This dual-processor architecture enables reliable multitasking, offloading time-critical tasks from the main CPU. With rich connectivity—including triple USB 3.2 Gen2 ports, Gigabit Ethernet, HDMI 2.1, eDP, and multiple expansion options—the LattePanda IOTA is engineered for demanding professional workflows and flexible integration across multiple industries.

The bios shipped with the 16GB LattePanda IOTA has a well-known Platform key vulnerability. To remove that [**follow the instructions**](https://github.com/CERTCC/PKfail) from the [Software Engineering Institute](https://www.sei.cmu.edu/) at [Carnegie Mellon University](https://www.cmu.edu/). [**Mosby**](https://github.com/pbatard/Mosby) could be a solution as well.

The picture below is with a DIY active cooler and a Rapberry Pi 5 Waveshare M.2 Hat with a Western Digital SN550 SSD added.

The Active heat-sink was made from a thin 1mm thick aluminium plate the same size as the SBC board - it is thin on purpose because it can then make a flexible contact with the CPU. Between the 1mm plate and the CPU is a 5mm thick aluminium rectangle with the same size as the outline of the N150 CPU. Heat-sink compound was applied between the CPU and 5mm rectangle and also between the rectangle and the plate. A 50 mm 12v fan is mounted at the top with four 6mm nylon spacers between the fan  and the top 1mm plate The fan is powered from a 9v source with gives a good balance between sufficient airflow and (almost) no fan-noise. Six 7mm holes were made in the 1mm aluminum plate below the fan and alongside the edge of the 5mm rectangle below so that air is also forced past the top plate to the board below. The correct force to apply to the CPU from the 1mm plate is measured by the flexing of the SBC board on the non-GPIO side - a 0.1mm to 0.2mm downward PCB bending is considered sufficient force.

The [**Waveshare M.2 hat**](https://www.waveshare.com/pcie-to-m.2-board-c.htm) is mounted with its PCIe flex-connector directly underneath the SBC board connector and the 4cm supplied flexi-cable was used to connect the two boards.

Because I use the Windows 10 *Send to* for almost all file operations I replaced the installed Windows 11 with Windows 10. The few missing drivers are attached below as three zip files - strangely LattePanda does not provide a full (or even one) driver set for the LattePanda Iota.

[Intel Serial IO I2C Host Controller 54E8.zip](https://github.com/user-attachments/files/24170247/Intel.Serial.IO.I2C.Host.Controller.54E8.zip)
[goodixtouchdriver.zip](https://github.com/user-attachments/files/24170248/goodixtouchdriver.zip)
[INTC1057 Intel Serial IO GPIO Host Controller.zip](https://github.com/user-attachments/files/24170249/INTC1057.Intel.Serial.IO.GPIO.Host.Controller.zip)



![LattePanda1](https://github.com/user-attachments/assets/67b4f74b-7ac9-4daa-8787-27dbd235d41d)




