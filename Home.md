The rabbitmq-autocluster plugin clusters RabbitMQ nodes automatically using a pre-configured service discovery mechanism.

The currently supported service discovery backends are:

- [Amazon AWS EC2 Tags](/aweber/rabbitmq-autocluster/wiki/AWS%20Configuration)
- [Amazon AWS Autoscaling Group Membership](/aweber/rabbitmq-autocluster/wiki/AWS%20Configuration)
- [Consul](/aweber/rabbitmq-autocluster/wiki/Consul%20Configuration)
- A-Record based [DNS Round-robins](/aweber/rabbitmq-autocluster/wiki/DNS%20Configuration)
- [etcd2](/aweber/rabbitmq-autocluster/wiki/etcd%20Configuration)

Check out the [Getting Started](/aweber/rabbitmq-autocluster/wiki/General%20Settings) page to learn about the initial configuration. Then consult the specific backend configuration pages.

The documentation in this Wiki is a work in progress. If you find errors and would like to correct them, please do. If you would like to add tutorials or other helpful information, we welcome that as well.

**Note**: The autocluster plugin is not meant as an alternative to understanding how RabbitMQ clusters function. If you're new to RabbitMQ Clustering, the [official documentation](https://www.rabbitmq.com/clustering.html) is a good place to start before using the plugin.