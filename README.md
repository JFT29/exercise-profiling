# Performance Testing and Profiling Report

## 📊 Performance Comparison (JMeter)

| Endpoint | Baseline (Avg) | Optimized (Avg) | Improvement |
| :--- | :--- | :--- | :--- |
| `/all-student` | 208,543 ms | 1,566 ms | 99.2% |
| `/all-student-name` | 3,102 ms | 55 ms | 98.2% |
| `/highest-gpa` | 185 ms | 32 ms | 82.7% |

## 🔍 Profiling Results (IntelliJ Profiler)

### Before Optimization
*   **Endpoint `/all-student`**: The `getAllStudentsWithCourses` method was the primary bottleneck. The flame graph showed a massive number of database calls (N+1 problem) and string allocations.
*   **Endpoint `/all-student-name`**: Significant time spent in `StringBuilder` and GC due to inefficient string concatenation (`+=`) in a loop.
*   **Endpoint `/highest-gpa`**: High memory overhead from fetching all 21,000+ student objects into the JVM heap.

### After Optimization
*   **N+1 Fix**: Using `JOIN FETCH` reduced the logic to a single database query.
*   **String Fix**: Using `String.join` and fetching only the `name` column significantly reduced memory allocation.
*   **Query Fix**: Delegating the GPA calculation to the database (`ORDER BY ... LIMIT 1`) minimized data transfer.

---

## 💭 Reflection Answers

### 1. What is the difference between the approach of performance testing with JMeter and profiling with IntelliJ Profiler in the context of optimizing application performance?
JMeter is a **black-box performance testing tool** that measures the application's behavior from the outside (response time, throughput, errors). IntelliJ Profiler is a **white-box analysis tool** that looks inside the JVM to see exactly which methods, lines of code, or objects are consuming CPU cycles and memory.

### 2. How does the profiling process help you in identifying and understanding the weak points in your application?
Profiling provides a "Flame Graph" or "Call Tree" that visually highlights which methods are taking the longest. For example, it revealed that `getAllStudentsWithCourses` was spending almost all its time waiting for thousands of individual database queries, which is invisible to JMeter.

### 3. Do you think IntelliJ Profiler is effective in assisting you to analyze and identify bottlenecks in your application code?
Yes, it is highly effective. It allows developers to stop guessing and start measuring. By showing the "CPU Time" vs "Total Time," it helped distinguish between code that was executing slowly and code that was simply waiting for external resources (like the DB).

### 4. What are the main challenges you face when conducting performance testing and profiling, and how do you overcome these challenges?
The main challenge was the sheer volume of data (21,000 students) making initial runs extremely slow and sometimes timing out. I overcame this by reducing the seed data temporarily to verify the logic and then optimizing the queries to handle large datasets efficiently via the database engine.

### 5. What are the main benefits you gain from using IntelliJ Profiler for profiling your application code?
The main benefits are precision and visual evidence. Seeing a "fat" block in a Flame Graph makes it obvious where to focus optimization efforts, preventing "premature optimization" of code that doesn't actually impact performance.

### 6. How do you handle situations where the results from profiling with IntelliJ Profiler are not entirely consistent with findings from performance testing using JMeter?
If JMeter shows slow response times but the Profiler shows low CPU usage, it usually points to an I/O or network bottleneck (like waiting for a database lock or a slow connection). In this exercise, the results were consistent: high database latency in JMeter matched the N+1 query patterns seen in the Profiler.

### 7. What strategies do you implement in optimizing application code after analyzing results from performance testing and profiling? How do you ensure the changes you make do not affect the application's functionality?
The strategy was:
1. **Database-first**: Let the DB handle sorting and filtering.
2. **Batching**: Use Eager Loading (`JOIN FETCH`) to avoid round-trips.
3. **Data Efficiency**: Only fetch columns needed (e.g., just names).
To ensure functionality, I verified that the endpoints still returned the correct JSON/String data after every refactor.

---
*Note: Screenshots of JMeter and Profiler results are located in the /screenshots directory.*
