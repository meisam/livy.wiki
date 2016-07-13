# What are audit logs?

An audit log records all activities in the system.

# Why does Livy need audit logs?

For security reasons.

# How to add audit logs to Livy?

Ideally, the audit logs are pluggable and cab store records in a variety of sinks (e.g. Log4j, Kafka, ...).