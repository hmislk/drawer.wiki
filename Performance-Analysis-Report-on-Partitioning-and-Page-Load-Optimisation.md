
## **Performance Analysis Report on Partitioning and Page Load Optimisation**

### **Objective**
To assess the performance impact of partitioning the `BILL` table and identify the root causes of slow page loading in the *Drawer Application*.

### **Findings**

#### **1. Partitioning Impact**
The `BILL` table was partitioned to enhance query performance. However, the execution time before and after partitioning remained nearly identical, as shown below:

**Before Partitioning:**
- Total time: approximately **8 minutes 40 seconds**.

**After Partitioning:**
- Total time: approximately **8 minutes 38 seconds**.

This confirms that partitioning the `BILL` table did **not yield significant performance improvements** for the targeted process.

**Reason:**  
Partitioning benefits queries that directly filter on the partition key (`createdAt`). However, in this scenario:
- The page loads complete datasets, including associated entities (like `billItems`, `billItemsSettle`, etc.), without sufficiently limiting data via partition-aware queries.
- Key attributes such as `department`, `institution`, and `created` lacked appropriate secondary indexes, which might also contribute to query delays.

#### **2. Root Cause of Performance Degradation**
The primary cause of the slow page load is the JSF page structure itself:
- Business logic is executed within getter methods (for example, loading large collections in getters).
- As the JSF lifecycle repeatedly invokes these getters, expensive database operations are executed multiple times during a single page load.
- The page loads large datasets (such as thousands of `billItems`) without optimised pagination or lazy loading.

#### **3. Example Observations**
- `billItemsSettle.size() = 4403` indicates excessive data is being fetched and processed.
- Repeated log times show that the page takes over **4 minutes** for intermediate steps and over **8 minutes** for total load.
- The `summeryController.bills`, `billItems`, and `billItemsSettle` are evaluated via getters that may invoke fresh database queries on each access.

---

### **Recommendations**

#### **A. Application-Level Optimisations**
1. **Move Business Logic from Getters to Action Methods:**
   - Implement all data-fetching logic in an explicit `@PostConstruct` method or within the action method (`prepareAdd`).
   - Initialise required data once and store it in variables to avoid redundant queries.

2. **Use Lazy Loading:**
   - Implement `LazyDataModel` for large tables such as `billItems` and `billItemsSettle`.
   - Apply pagination and load only the required subset of data per request.

3. **Reduce Initial Page Load Complexity:**
   - Load only essential data at first.
   - Allow optional loading of secondary or large datasets via user-triggered actions (such as `Load More` buttons).

4. **Optimise Queries:**
   - Review all JPQL queries to ensure proper use of indexes.
   - Add missing secondary indexes on high-use columns such as `createdAt`, `department`, and `institution`.

5. **Use DTOs or Projections:**
   - If only partial data is required, avoid fetching full entity graphs with heavy relationships.

#### **B. Database-Level Optimisations**
1. **Indexing:**
   - Add composite indexes where applicable (e.g., `createdAt`, `department_id`, `institution_id`) to support query filters.
   
2. **Query Profiling:**
   - Profile slow queries with `EXPLAIN ANALYZE`.
   - Adjust queries to utilise available indexes.

3. **Partition Awareness:**
   - Ensure that queries filtering on `createdAt` use partition-aware conditions to leverage the partitioning scheme.

---

### **Conclusion**
Partitioning alone did not provide the expected performance gains. The principal factor for slow page loading is the design pattern of executing logic in getters, causing multiple redundant and heavy database calls during the page lifecycle. Meaningful improvement can only be achieved by refactoring the application to handle data preparation within explicit action methods and reducing the amount of data processed during page load.

Further tuning of database indexes and queries is also recommended to complement application-level improvements.

