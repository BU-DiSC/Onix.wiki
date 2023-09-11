**Thesis Plan**

**1. Abstract**  

- Brief overview of LSM trees and their importance in modern database systems.
- Significance of dynamic parameter optimization for LSM-based databases.
- Problem statement and research objectives.
- Outline of the thesis.

**2. Literature Review** 

- Review existing literature on LSM-based databases, RocksDB, and parameter optimization techniques.
- Identify key parameters that impact database performance.

**3. Data Generation and Preprocessing (2 week)**

- Develop a Python program to generate a representative database.
- Ensure the generated data includes a variety of workloads and access patterns.
- Preprocess the data to ensure it is suitable for benchmarking.

**4. Parameter Identification (2 week)**

- Develop tools to monitor and collect performance metrics of the database system.
- Implement a profiling mechanism to identify critical parameters that impact performance.
- Analyze the collected data to identify key parameters.

**5. Optimization Strategy Design (3 weeks)**

- define the optimization problem
- Develop an optimization strategy for dynamically adjusting critical parameters.
- Consider MLOS based approaches for adaptive parameter tuning.
- create an objective function that takes parameters to be optimzed - size ratio, bloom filter settings
- plot graphs for performace - latency, throughput, disk space usage

**6. Parameter Optimization Implementation (3 weeks)**

- Implement the designed optimization strategy into RocksDB.
- Develop an interface for real-time parameter adjustments.
- Ensure the system can self-optimize based on performance metrics.

**7. Database Benchmarking Framework (3 weeks)**

- Develop a comprehensive benchmarking framework - we need to focus on latency and throughput.
- Include various workloads, scalability tests, and performance metrics.

**8. Experimental Evaluation (2 weeks)**

- Conduct extensive experiments using the generated database.
- Compare the performance of the optimized database against default settings.