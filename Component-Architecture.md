![Helios Architecture](https://github.com/canepat/Helios/blob/master/docs/architecture.png)

Helios is a Java component library providing flexible and lightweight abstract data types for domain-specific scalable applications composed by protocol-layer Gateways (GW) and business-layer Services (SVC), exploiting some state-of-the-art techniques for journalling, replicating and archiving protocol messages.

Helios is tailored for application architectures which can be naturally decomposed into one or more SVCs handling business logic as fast as possible and one or more (possibly many) GWs performing protocol adaptation towards external interfaces.