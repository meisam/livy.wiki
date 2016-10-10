# What are audit logs?

An audit log records information about executed request/statements. The log can contain statements, time of execution, the user, or any other information that the users or system managers need to know about the usage of Livy. 

# Why does Livy need audit logs?

Spark has a pluggable mechanism for collecting various metrics. It allows Spark users collect metrics such as number of cores used, amount of data read/written, etc. But this mechanism does not provide any mechanism for collection the actual statements being executed.

In Scala/Java Spark, obtaining the actual code is tricky at best because Spark accepts compiled bytecode files. Mapping the bytecode to the Java/Scala code is not trivial when the source code is not available.

But Livy interactive sessions directly accept Scala/Python/R code. Livy can easy log this information.

# How to add audit logs to Livy?

Ideally, the audit logs are pluggable and cab store records in a variety of sinks (e.g. Log4j, Kafka, ...), but Livy should remain agnostic the implementation of its audit log. All Livy needs to do is it should provide an interface for auditing statements it executes. The default implementation for the interface should do nothing, but if users wish to add a custom implementation, they should override the methods in the interface.
Livy should accept the name of the concrete class that implements its audit log as a setting (in `conf/livy.conf?) and dynamically load the audit log class.