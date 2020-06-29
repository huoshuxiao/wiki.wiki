```
Spring Cloud

	Spring Cloud Context
		bootstrap context
		encryption
		refresh scope
		environment endpoints

	Spring Cloud Commons
		Spring Cloud Netflix(Eureka, Hystrix, Zuul, Archaius, etc.)
		Spring Cloud Consul


Spring Cloud Config(Spring Cloud Bus[spring-cloud-config-monitor])
	spring-cloud-starter-config(client)
	spring-cloud-config-server


Spring Security RSA(加密解密)


Service discovery, load balancing, circuit breakers
	Spring Cloud Netflix Eureka
	Spring Cloud Consul Discovery
	Spring Cloud Zookeeper Discovery

	Spring Cloud LoadBalancer starter (spring-cloud-starter-loadbalancer[Caffeine Cache])
		eureka.instance.metadata-map.zone/spring.cloud.loadbalancer.zone 基于zone进行 loadbalancer

	Spring Cloud Circuit Breaker
		Netfix Hystrix
		Resilience4J (circuitbreaker)
		Sentinel (alibaba)
		Spring Retry (circuitbreaker)


maintenance mode
	spring-cloud-starter-netflix-ribbon is already in maintenance mode, use spring-cloud-starter-loadbalancer
	

```