# Exasol Kafka Connector Extension 2.0.2, released 2026-??-??

Code name: Fixed vulnerabilities CVE-2026-132043, CVE-2026-132784

## Summary

This release fixes the following 2 vulnerabilities:

### CVE-2026-132043 (CWE-362) in dependency `org.eclipse:yasson:jar:3.0.4:test`
In Eclipse Yasson versions 3.0 to 3.0.5, a race condition (CWE-362) exists in the handling of @JsonbNumberFormat. Yasson creates one java.text.NumberFormat instance per annotated property and shares it across all threads that use the same Jsonb instance. NumberFormat is not thread-safe, and the deserializer called parse() on it without synchronization. When multiple threads deserialize concurrently, a thread can receive a numeric value that belongs to another thread's input, receive an incorrect value, or fail with an exception. A remote attacker who can send concurrent requests to an application that deserializes untrusted JSON this way may cause incorrect data to be processed or cause another user's value to be returned. Exploitation requires that the application use @JsonbNumberFormat with a shared Jsonb instance and that the attacker win a timing race. This issue is fixed in version 3.0.6 by synchronizing access to the shared NumberFormat instances.
#### References
* https://guide.sonatype.com/vulnerability/CVE-2026-132043?component-type=maven&component-name=org.eclipse%2Fyasson&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1
* http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2026-132043
* https://gitlab.eclipse.org/security/vulnerability-reports/-/work_items/1356

### CVE-2026-132784 (CWE-287) in dependency `org.conscrypt:conscrypt-openjdk-uber:jar:2.5.2:test`
org.conscrypt:conscrypt-openjdk - Improper Authentication
#### References
* https://guide.sonatype.com/vulnerability/CVE-2026-132784?component-type=maven&component-name=org.conscrypt%2Fconscrypt-openjdk-uber&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1
* http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2026-132784
* https://github.com/google/conscrypt/security/advisories/GHSA-h3wp-2gww-26c4

## Security

* #306: Fixed vulnerability CVE-2026-132043 in dependency `org.eclipse:yasson:jar:3.0.4:test`
* #307: Fixed vulnerability CVE-2026-132784 in dependency `org.conscrypt:conscrypt-openjdk-uber:jar:2.5.2:test`

## Dependency Updates

### Compile Dependency Updates

* Updated `ch.qos.logback:logback-classic:1.6.6` to `1.6.8`
* Updated `io.confluent:kafka-avro-serializer:8.4.0` to `8.4.1`
* Updated `org.apache.kafka:kafka-clients:4.4.0` to `8.4.1-ce`
* Updated `org.scala-lang:scala-library:2.13.18` to `3.10.1`

### Test Dependency Updates

* Updated `com.exasol:test-db-builder-java:4.0.3` to `5.0.0`
* Updated `com.squareup.wire:wire-runtime:6.4.7` to `7.2.2`
* Updated `io.confluent:kafka-schema-registry:8.4.0` to `8.4.1`
* Updated `io.confluent:kafka-streams-avro-serde:8.4.0` to `8.4.1`
* Updated `io.github.embeddedkafka:embedded-kafka-schema-registry_2.13:8.3.1` to `8.4.1`
* Updated `org.apache.commons:commons-lang3:3.21.0` to `3.22.0`
* Updated `org.apache.kafka:kafka_2.13:4.4.0` to `8.4.1-ce`
* Updated `org.apache.zookeeper:zookeeper:3.9.6` to `3.10.0`
* Updated `org.mockito:mockito-junit-jupiter:5.24.0` to `5.25.0`

### Plugin Dependency Updates

* Updated `com.exasol:project-keeper-maven-plugin:5.8.1` to `5.8.2`
