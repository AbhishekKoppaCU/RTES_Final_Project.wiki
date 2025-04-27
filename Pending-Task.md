| # | Topic | Implement | Demonstrate | Report |
|:-|:------|:-----------|:------------|:-------|
| 1 | DPDK Overview | No code. | Explain verbally (2 mins) during presentation. | Introduction section: 1–2 paragraphs describing DPDK, uses, features. |
| 2 | Product-Level System Requirements | Update wording: remove "DPDK", "GPIO". | Read final system requirements clearly. | Section: "System Requirements" — 5–7 bullet points like "System shall capture packets in real time", "System shall indicate threat status via LEDs". |
| 3 | Correct Block Diagram | Update diagram: show Ethernet ➔ NIC ➔ DPDK ➔ Threads. | Use diagram in your presentation slides. | In report: new Block Diagram in "System Design Overview". |
| 4 | Thread-Core Assignment Table | Update table to show each thread, core number, period, WCET, Deadline. | Briefly show in demo presentation. | Report: Full Real-Time Thread Table (mandatory). |
| 5 | Sequencer Control of All Threads | Code update: start RX, Detection threads from sequencer. | Show during demo: sequencer initializes all. | Mention in detailed design and implementation. |
| 6 | Latency Measurement: Reception → Detection → Logging | Code: Add timestamps at RX, Detection, Logger points. | Show latency graph or histogram in slides. | In Test Results section: graphs + table of latency. |
| 7 | Deadline Miss Detection | Code: check if thread missed period based on timestamps. | Mention "No deadline misses observed" if true, or show occasional misses. | Report: Deadline miss analysis (short paragraph). |
| 8 | Utilization Analysis (RM Theory Check) | Do calculation: (WCET/Period) sum for all threads. | Briefly mention RMS compliance in demo. | Report: Section "RM Scheduling Analysis" with calculation. |
| 9 | Stress Testing | Generate heavy traffic using iperf or burst scripts. | Show live: system still logging under heavy load. | Report: Stress Test results, CPU usage, packet capture stats. |
| 10 | Two LED Indicators | Code: 1 LED for heartbeat, 1 LED for Threat level. | Show in demo: different blinking frequencies. | Describe LED logic in "Subsystem Design". |
| 11 | DPDK vs. No-DPDK Comparison | Write separate small C program (non-DPDK socket capture) and use Python script to send packets. Measure and log packet reception time difference. | Show comparison of packet receive latency live: DPDK is faster vs normal Linux stack. | Report: Dedicated section with graphs/tables comparing DPDK and non-DPDK receive delay. |
| 12 | Filtering Suspicious Packets | Code: drop certain TCP/UDP/ICMP types in Detection thread. | Mention packet drop in logs. | Mention briefly under "Stretch Goal Features". |
| 13 | Configuration File for Runtime Control | Code: simple config file parser (detect_enable=1 etc.). | Demo: show turning on/off detection via config file. | "Configuration Features" section. |
| 14 | CPU and Memory Load Measurement | Use top, htop, or Linux APIs. | Show screenshot in demo if needed. | Report: Resource Usage Analysis (graphs and % CPU usage). |
| 15 | RM Theory Citation | No code. | Mention verbally if asked. | Report: Add citation to Liu & Layland (1973) paper. |
| 16 | Soft Real-Time Compliance Statement | No code. | Mention during conclusion of demo. | Report: Conclusion section with compliance explanation. |
| 17 | Common Mistake Avoidance | Code and report quality (error checks, correct shutdown). | N/A | Mention in "Design Considerations" if you avoided stack overflow, no memory leaks, proper shutdown. |
| 18 | Test Plan and Validation Results | Formalize test cases: functional tests, real-time tests. | N/A separately. | Full "Testing and Validation" section — major part of report. |
