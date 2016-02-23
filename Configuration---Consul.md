Consul Configuration
--------------------

The following settings apply to the consul backend only.

**Consul URL Scheme**

The URI scheme to use when connecting to Consul

+----------------------+------------------------+
| Environment Variable | ``CONSUL_SCHEME``      |
+----------------------+------------------------+
| Setting Key          | ``consul_scheme``      |
+----------------------+------------------------+
| Data type            | ``list``               |
+----------------------+------------------------+
| Default Value        | ``http``               |
+----------------------+------------------------+

**Consul Host**

The hostname to use when connecting to Consul's API

+----------------------+------------------------+
| Environment Variable | ``CONSUL_HOST``        |
+----------------------+------------------------+
| Setting Key          | ``consul_host``        |
+----------------------+------------------------+
| Data type            | ``list``               |
+----------------------+------------------------+
| Default Value        | ``localhost``          |
+----------------------+------------------------+

**Consul Port**

The port to use when connecting to Consul's API

+----------------------+------------------------+
| Environment Variable | ``CONSUL_PORT``        |
+----------------------+------------------------+
| Setting Key          | ``consul_port``        |
+----------------------+------------------------+
| Data type            | ``int``                |
+----------------------+------------------------+
| Default Value        | ``8500``               |
+----------------------+------------------------+

**Consul ACL Token**

The Consul access token to use when registering the node with Consul *(optional)*

+----------------------+------------------------+
| Environment Variable | ``CONSUL_ACL``         |
+----------------------+------------------------+
| Setting Key          | ``consul_acl``         |
+----------------------+------------------------+
| Data type            | ``list``               |
+----------------------+------------------------+
| Default Value        | null                   |
+----------------------+------------------------+

**Consul Service Name**

The name of the service to register with Consul for automatic clustering

+----------------------+-------------------------+
| Environment Variable | ``CONSUL_SERVICE``      |
+----------------------+-------------------------+
| Setting Key          | ``consul_service``      |
+----------------------+-------------------------+
| Data type            | ``list``                |
+----------------------+-------------------------+
| Default Value        | ``rabbitmq``            |
+----------------------+-------------------------+

**Consul Service Prefix**

A prefix that is prepending to the service name when registering with Consul
for automatic clustering *(optional)*

+----------------------+---------------------------+
| Environment Variable | ``CONSUL_SERVICE_PREFIX`` |
+----------------------+---------------------------+
| Setting Key          | ``consul_service_prefix`` |
+----------------------+---------------------------+
| Data type            | ``list``                  |
+----------------------+---------------------------+
| Default Value        | null                      |
+----------------------+---------------------------+

**Consul Service Port**

Used to set a port for the service in Consul, allowing for the automatic clustering
service registration to double as a general RabbitMQ service registration

+----------------------+-------------------------+
| Environment Variable | ``CONSUL_SERVICE_PORT`` |
+----------------------+-------------------------+
| Setting Key          | ``consul_service_port`` |
+----------------------+-------------------------+
| Data type            | ``list``                |
+----------------------+-------------------------+
| Default Value        | ``5672``                |
+----------------------+-------------------------+

.. note:: Set the ``SERVICE_PORT`` to an empty value to disable port announcement
and health checking.  For example: ``SERVICE_PORT=""``

**Consul Service TTL**

Used to specify the Consul health check TTL interval that is used to let Consul
know that RabbitMQ is alive an healthy.

+----------------------+-------------------------+
| Environment Variable | ``CONSUL_SERVICE_TTL``  |
+----------------------+-------------------------+
| Setting Key          | ``consul_service_ttl``  |
+----------------------+-------------------------+
| Data type            | ``list``                |
+----------------------+-------------------------+
| Default Value        | ``30``                  |
+----------------------+-------------------------+