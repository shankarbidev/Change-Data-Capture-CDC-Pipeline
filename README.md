# Change-Data-Capture-CDC-Pipeline

Goal: Replicate database changes to Snowflake in near real-time.

Architecture

MySQL → Debezium → Kafka → Kafka Connect → Snowflake

Key concepts

CDC
schema evolution
incremental loading

Most companies run CDC pipelines.
