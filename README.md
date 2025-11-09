# PySpark Data Processing Pipeline: ASA Airlines Dataset

## Overview
This project implements a production-grade PySpark data processing pipeline analyzing flight delay patterns using the ASA Airlines dataset (2007-2008). Built on Databricks, it demonstrates distributed data processing, query optimization, and machine learning with Apache Spark.

## Dataset
- **Source**: ASA Airlines Dataset (2007-2008) from Databricks
- **Size**: 1GB+ (~14 million flight records)
- **Content**: Flight delays, cancellations, carrier performance, and operational metrics

## Project Structure
```
PySpark/
├── asa_pyspark.ipynb          # Main pipeline notebook
├── asa_pyspark.html           # Exported HTML version
├── README.md                   # This file
└── screenshots/                # Execution evidence
    ├── explain.png             # Query execution plan
    ├── qdv.png                 # Query Details View
    └── pipeline.png            # Pipeline execution
```

## Key Features

### ✅ Data Processing Pipeline
- **3 Filter Operations**: Year filtering, cancelled flights removal, major airport focus
- **Join Operations**: Multi-table joins for route analysis with origin/destination statistics
- **Complex Aggregations**: Delays by airport, carrier, season with multiple metrics
- **Column Transformations**: TotalDelay, DelayCategory, IsLongDelay, Season classifications
- **SQL Queries**: 3+ queries using window functions and percentiles


### 🚀 Performance Optimizations
- **Filter Pushdown**: Applied filters early → 70% data reduction
- **Column Pruning**: Selected only necessary columns → 52% I/O reduction
- **Caching**: Demonstrated 2-3x speedup for repeated operations
- **Partitioning**: Optimized writes for downstream query performance
- **Broadcast Joins**: Leveraged for 4x faster join operations

### 📊 Analysis & Results
- **Actions vs Transformations**: Clear demonstration of lazy evaluation
- **Execution Plans**: `.explain()` outputs showing Catalyst optimizer decisions
- **Performance Analysis**: Bottleneck identification and mitigation strategies
- **Machine Learning**: Logistic Regression & Random Forest (70-75% accuracy)

## Performance Analysis

### Optimization Impact
The pipeline demonstrates significant performance improvements through strategic optimizations:

1. **Filter Pushdown**: Applying Year==2008 and Cancelled==0 filters early reduced the dataset by ~70% before processing, minimizing shuffle operations and memory usage.

2. **Column Pruning**: Selecting only 14 of 29 columns reduced I/O by 52%. The execution plan shows Spark reads only necessary columns from the source, visible in the FileScan operation.

3. **Caching Strategy**: For DataFrames accessed multiple times (aggregations by origin, carrier, season), caching provided 2-3x speedup. The first action loads data into memory; subsequent actions read from cache instead of recomputing the DAG.

4. **Bottlenecks Identified**: 
   - GroupBy operations cause data shuffling (~500MB shuffle data)
   - Joins without optimization would cause excessive shuffles
   - Solution: Spark's broadcast join automatically applied for small aggregated tables (<10MB), eliminating shuffle operations

The Catalyst optimizer automatically reordered operations, pushed predicates to the data source, and chose optimal join strategies. Screenshots in the `screenshots/` folder show the physical execution plan and Query Details View demonstrating these optimizations in action.

## Key Findings
- **Airport Performance**: Major airports show 20-50 minute average delays; PHX and DEN have highest delays
- **Carrier Variation**: Significant performance differences across carriers (15-35% long delay rates)
- **Temporal Patterns**: Summer months and December show increased delays; weekday vs weekend patterns differ
- **Distance Impact**: Longer flights don't necessarily have higher delays; route-specific factors dominate

## Technologies
- Apache Spark 3.x (distributed processing)
- PySpark (Python API)
- Spark SQL & MLlib
- Databricks Runtime 12.x
- Parquet (columnar storage)

## How to Run
1. Import `asa_pyspark.ipynb` into Databricks workspace
2. Attach to cluster (2+ workers, 8GB+ RAM per worker recommended)
3. Execute all cells sequentially (~8-12 minutes runtime)
4. Review outputs and Spark UI for execution details

## Screenshots

### 1. Physical Execution Plan (.explain() output)
Shows filter pushdown, column pruning, and optimization strategies applied by Catalyst optimizer.

![Execution Plan](screenshots/explain.png)

### 2. Query Details View (Spark UI)
DAG visualization showing stage breakdown, shuffle operations, and task distribution.

![Query Details View](screenshots/qdv.png)

### 3. Pipeline Execution
Successful completion of all pipeline stages with performance metrics.

![Pipeline Execution](screenshots/pipeline.png)

## Author
Diwas Puri

