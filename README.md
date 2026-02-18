# Scheduling-Algorithms-Analysis-and-Real-World-Simulation
The project is divided into two major sections:  1. CPU Process Scheduling Analysis 2. Hospital Emergency Room Scheduling Simulation

Overview
This project presents a comprehensive analysis of classical scheduling algorithms used in Operating Systems and demonstrates their application in a real-world hospital emergency scenario.

The objective is to compare algorithm efficiency, fairness, and real-world applicability.

# Part 1: CPU Process Scheduling Analysis
 Problem Statement Given processes with:
	•	Arrival Time
	•	Burst Time
	•	Priority

We apply the following scheduling algorithms:
	•	First Come First Serve (FCFS)
	•	Shortest Job First (SJF)
	•	Priority Scheduling (PS)
	•	Round Robin (RR) – Time Quantum = 4

After scheduling, the following metrics are calculated:
	•	Waiting Time (WT)
	•	Turnaround Time (TAT)
	•	Average Waiting Time
	•	Average Turnaround Time

⸻
 Algorithms Implemented

1. FCFS
	•	Non-preemptive
	•	Executes processes in order of arrival
	•	Simple but can cause high waiting times

2️. SJF
	•	Selects process with shortest burst time
	•	Minimizes average waiting time
	•	Risk of starvation

3. Priority Scheduling
	•	Executes highest priority process first
	•	Efficient for priority-driven systems
	•	May starve low-priority processes

4️. Round Robin
	•	Each process gets fixed time quantum
	•	Fair and balanced
	•	Suitable for time-sharing systems

Performance Evaluation
The algorithms are compared based on:
	•	Average Waiting Time
	•	Average Turnaround Time
	•	Fairness
	•	Efficiency

Key Insight
	•	SJF typically gives the lowest average waiting time.
	•	Round Robin provides better fairness.
	•	Priority Scheduling favors urgent processes.
	•	FCFS is simple but inefficient for mixed workloads.




 # Part 2: Real-World Scheduling – Hospital Emergency Room

 Scenario Description
This section applies scheduling algorithms to a hospital emergency room model.
Each patient has:
	•	Arrival Time
	•	Estimated Treatment Time
	•	Urgency Level (1–5, where 5 is most urgent)
The goal is to determine which scheduling algorithm provides the most efficient and fair patient handling.

⸻
 Algorithms Applied
	•	FCFS → Patients treated in arrival order
	•	SJF → Shortest treatment time first
	•	Priority Scheduling → Most urgent patients first
	•	Round Robin → Time-based fair rotation

⸻
 Evaluation Criteria
	•	Patient Waiting Time
	•	Total Treatment Completion Time
	•	Fairness
	•	Practical Medical Suitability

⸻
 Observations
	•	Priority Scheduling is most suitable for emergency medical systems.
	•	SJF improves efficiency but may delay critical patients.
	•	FCFS is fair but medically inefficient.
	•	Round Robin ensures fairness but is not ideal for critical triage systems.

⸻
 Learnings
	•	Scheduling algorithms directly impact system efficiency.
	•	There is always a trade-off between fairness and performance.
	•	Real-world systems often require priority-based models.
	•	Operating System concepts extend beyond computing into healthcare and resource management.

⸻
 Technologies Used
	•	Operating System Concept's
	•	Algorithm Analysis
⸻

Learning Conclusion
This project bridges theoretical Operating System scheduling concepts with real-world problem-solving.

While SJF optimizes performance in CPU systems, Priority Scheduling proves more suitable in real-world emergency scenarios where urgency outweighs efficiency.


