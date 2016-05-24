The rabbitmq-autocluster plugin clusters RabbitMQ nodes automatically using a pre-configured service discovery mechanism.

The currently supported service discovery backends are:

- [Amazon AWS EC2 Tags](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html)
- [Amazon AWS Autoscaling Group Membership](https://aws.amazon.com/autoscaling/)
- [Consul](http://consul.io)
- A-Record based [DNS Round-robins](https://en.wikipedia.org/wiki/Round-robin_DNS)
- [etcd2](https://coreos.com/etcd/docs/latest/)

Check out the [Getting Started](/aweber/rabbitmq-autocluster/wiki/General%20Settings) page to learn about the initial configuration. Then consult the specific backend configuration pages. 