<h1 align="center">STM32F030 Development Board</h1>
<p align="center"><strong>Custom STM32F030C8T6 development board designed in Altium Designer.</strong></p>
<p align="center"><img src="https://img.shields.io/badge/EDA-Altium%20Designer-A5915F?logo=altiumdesigner&amp;logoColor=white" alt="Altium Designer" />
<img src="https://img.shields.io/badge/MCU-STM32F030C8T6-03234B?logo=stmicroelectronics&amp;logoColor=white" alt="STM32" />
<img src="https://img.shields.io/badge/Core-ARM%20Cortex--M0-0091BD" alt="ARM" />
<img src="https://img.shields.io/badge/PCB-2%20Layer-238636" alt="PCB" />
<img src="https://img.shields.io/badge/Revision-1.0-blue" alt="Revision" />
<img src="https://img.shields.io/badge/Status-Design%20Complete-orange" alt="Status" />
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" /></a></p>

<h2>Project Overview</h2>
<p>This is my first custom PCB design using Altium Designer. The project is based on the STM32F030C8T6 microcontroller and was developed to build practical experience in embedded hardware engineering, schematic capture, component selection, PCB layout, power distribution and signal routing.</p>
<p>The board integrates a 12 V to 3.3 V switching regulator, programming and debugging connections, communication interfaces, user controls and custom FERNEX Dynamics silkscreen branding.</p>
<h2>Key Features</h2>
<ul>
<li>STM32F030C8T6 ARM Cortex-M0 microcontroller</li>
<li>TPS5430-based 12 V to 3.3 V buck regulator</li>
<li>Two USART interfaces and an I²C interface</li>
<li>SWD programming and debugging connections</li>
<li>Four exposed GPIO pins (PA4–PA7)</li>
<li>8 MHz external crystal</li>
<li>User and reset push buttons</li>
<li>Power and user indicator LEDs</li>
<li>Two-layer PCB layout with four mounting holes</li>
<li>Custom silkscreen branding and 3D visualization</li>
</ul>
<h2>Hardware Specifications</h2>
<table>
<thead>
<tr>
  <th>Parameter</th>
  <th>Specification</th>
</tr>
</thead>
<tbody>
<tr>
  <td>Microcontroller</td>
  <td>STM32F030C8T6</td>
</tr>
<tr>
  <td>Processor core</td>
  <td>ARM Cortex-M0</td>
</tr>
<tr>
  <td>Input supply (design nominal)</td>
  <td>12 V DC</td>
</tr>
<tr>
  <td>Logic supply (design nominal)</td>
  <td>3.3 V DC</td>
</tr>
<tr>
  <td>Voltage regulator</td>
  <td>TPS5430 switching buck regulator</td>
</tr>
<tr>
  <td>External crystal</td>
  <td>8 MHz</td>
</tr>
<tr>
  <td>Communication</td>
  <td>USART1, USART2, I²C1</td>
</tr>
<tr>
  <td>Debug interface</td>
  <td>SWD</td>
</tr>
<tr>
  <td>PCB layers</td>
  <td>2</td>
</tr>
<tr>
  <td>EDA software</td>
  <td>Altium Designer</td>
</tr>
<tr>
  <td>PCB revision</td>
  <td>1.0</td>
</tr>
</tbody>
</table>
<h2>Pinout</h2>
<p>Header numbering is based on the schematic. The top-to-bottom sequence corresponds to the labels in the PCB top view.</p>
<table>
<thead>
<tr>
  <th style="text-align:center">Pin</th>
  <th>J2 — Left Header</th>
  <th>J1 — Right Header</th>
</tr>
</thead>
<tbody>
<tr>
  <td style="text-align:center">8</td>
  <td>+3.3V</td>
  <td>I2C1 SDA (SDA1)</td>
</tr>
<tr>
  <td style="text-align:center">7</td>
  <td>USART2 TX</td>
  <td>I2C1 SCL (SCLK1)</td>
</tr>
<tr>
  <td style="text-align:center">6</td>
  <td>USART2 RX</td>
  <td>SWDCLK</td>
</tr>
<tr>
  <td style="text-align:center">5</td>
  <td>PA4</td>
  <td>SWDIO</td>
</tr>
<tr>
  <td style="text-align:center">4</td>
  <td>PA5</td>
  <td>NRST</td>
</tr>
<tr>
  <td style="text-align:center">3</td>
  <td>PA6</td>
  <td>USART1 RX</td>
</tr>
<tr>
  <td style="text-align:center">2</td>
  <td>PA7</td>
  <td>USART1 TX</td>
</tr>
<tr>
  <td style="text-align:center">1</td>
  <td>GND</td>
  <td>GND</td>
</tr>
</tbody>
</table>
<h2>Schematic Design</h2>
<p>The schematic is organized into functional blocks for the STM32 microcontroller, voltage regulation, bypass capacitors and expansion headers.</p>
<img width="1917" height="1017" alt="Screenshot 2026-12-12 234302" src="https://github.com/user-attachments/assets/00fdaea9-b7ee-4bda-8786-a19db4a372fc" />

<p><img src="images/schematic.png" alt="Altium Designer circuit schematic" /></p>
<h2>PCB Layout</h2>
<p>The board uses a two-layer layout with routed signal connections, power distribution, decoupling components, labeled interfaces and mounting holes.</p>
<img width="1917" height="1020" alt="Screenshot 2026-12-13 000327" src="https://github.com/user-attachments/assets/fc7a9b79-cfb3-46f4-bb75-0abec5778caf" />

<p><img src="images/pcb-layout.png" alt="Altium Designer PCB routing" /></p>
<h2>3D Visualization</h2>
<table>
<thead>
<tr>
  <th>Top View</th>
  <th>Bottom View</th>
</tr>
</thead>
<tbody>
<tr>
  <td><img width="960" height="792" alt="Screenshot 2026-12-13 000035" src="https://github.com/user-attachments/assets/5c965a94-915d-4b07-96c7-9d4ea6bab6b5" />
<img src="images/pcb-top.png" alt="Top view" /></td>
  <td><img width="752" height="662" alt="Screenshot 2026-12-12 234201" src="https://github.com/user-attachments/assets/ce92599c-4ba8-454e-b86c-38a272980289" />
<img src="images/pcb-bottom.png" alt="Bottom view" /></td>
</tr>
</tbody>
</table>
<table>
<thead>
<tr>
  <th>Front Perspective</th>
  <th>Isometric Perspective</th>
</tr>
</thead>
<tbody>
<tr>
  <td><img width="1033" height="546" alt="Screenshot 2026-12-12 233818" src="https://github.com/user-attachments/assets/75dc0368-a037-48b7-878d-3f8618abc4a5" />
<img src="images/pcb-front.png" alt="Front view" /></td>
  <td><img width="817" height="461" alt="Screenshot 2026-12-13 000104" src="https://github.com/user-attachments/assets/b2772077-b2bc-4b20-8b85-e1093b3ed72f" />
<img src="images/pcb-perspective.png" alt="Isometric view" /></td>
</tr>
</tbody>
</table>
<h2>Development Workflow</h2>
<ol>
<li>Define the hardware requirements and select components.</li>
<li>Create the circuit schematic in Altium Designer.</li>
<li>Assign component footprints and transfer the design to the PCB editor.</li>
<li>Arrange components and route power and signal connections.</li>
<li>Add pin labels, board revision and FERNEX Dynamics branding.</li>
<li>Inspect the board using the Altium 3D visualization tools.</li>
</ol>
<h2>Repository Contents</h2>
<p>This README documents the hardware design and includes the board visualization assets. Native Altium project files, Gerber files, drill files and the bill of materials can be added as they become available.</p>
<h2>Project Status</h2>
<ul>
<li class="task-list-item">☑ Schematic design</li>
<li class="task-list-item">☑ PCB layout and routing</li>
<li class="task-list-item">☑ Silkscreen and branding</li>
<li class="task-list-item">☑ 3D visualization</li>
</ul>
<blockquote>
<p><strong>Note:</strong> This is a design-stage prototype. The images are Altium Designer renders, not photographs of a fabricated board. Electrical performance and hardware operation have not yet been confirmed. Review the schematic, component ratings, PCB rules and manufacturing outputs before fabrication or applying power.</p>
</blockquote>
<h2>Tools and Technologies</h2>
<ul>
<li>Altium Designer — schematic capture, PCB layout and 3D visualization</li>
<li>STM32F030C8T6 — embedded microcontroller platform</li>
<li>TPS5430 — DC-DC step-down regulator</li>
<li>Git and GitHub — project documentation and version control</li>
</ul>
<h2>Author</h2>
<p><strong>S.M.H.G. Fernando (Hirusha Fernando)</strong><br />
PCB Design &amp; Embedded Hardware Development<br />
<strong>FERNEX Dynamics</strong></p>
<p>GitHub: <a href="https://github.com/Hirusha785">@Hirusha785</a></p>
<p>Feedback, suggestions and constructive hardware design reviews are welcome. Feel free to open an issue.</p>
<h2>License</h2>
<p>This repository is distributed under the <a href="LICENSE">MIT License</a>. See the license file for details.</p>
<hr />
<p><strong>FERNEX Dynamics — Engineering Beyond Limits.</strong></p>
