URL: [https://roxanageambasu.github.io/publications/eurosys2015synapse.pdf](https://roxanageambasu.github.io/publications/eurosys2015synapse.pdf)

Video: [https://www.youtube.com/watch?v=OmsdO1mccgE](https://www.youtube.com/watch?v=OmsdO1mccgE)

# Abstract

The growing demand for data-driven features in today's Web applications – such as targeting, recommendations, or predictions – has transformed those applications into complex conglomerates of services operating on each others’ data without a coherent, manageable architecture. We present Synapse, an easy-to-use, strong-semantic system for large- scale, data-driven Web service integration. Synapse lets independent services cleanly share data with each other in an isolated and scalable way. The services run on top of their own databases, whose layouts and engines can be completely different, and incorporate read-only views of each others' shared data. **Synapse synchronizes these views in real-time using a new scalable, consistent replication mechanism that leverages the high-level data models in popular MVC-based Web applications to replicate data across heterogeneous databases**. We have developed Synapse on top of the popular Web framework Ruby-on-Rails. It supports data replication among a wide variety of SQL and NoSQL databases, including MySQL, Oracle, PostgreSQL, MongoDB, Cassandra, Neo4j, and Elasticsearch. We and others have built over a dozen microservices using Synapse with great ease, some of which are running in production with over 450,000 users.

## Reviews and personal summaries

### Markus

* The claim "Microservices Architecture" does not really match the contribution. I would say: Synapse is a replication middleware for heterogeneous-database MVC web applications (in particular Ruby on Rails).
* Synapse relies on the existence of an ORM abstraction (such as Active Record) for Model-Driven replication across heterogeneous DBs. Each Web application connects to a heterogeneous DB via ORM. Synapse supports 9 different ORMs, each ORM support layer must be manually implemented and maintained (section 4.6).
* To intercept writes, Synapse uses a DB-engine specific query interceptor (sectin 4.1)
* Synapse enforces update-message ordering from publishers to subscribers to be able to provide subscribers with a view of the object updates that is consistent with what would be perceivd if the subscribers had direct access to publisher's DB (sec 4.2).
* Bootstrapping is not very well explained (sec 4.4). The way it probably works: the latest write requests can be retrieved from the version store and then are replayed at the bootstrapping subscriber.
* The approach is related/similar to event sourcing + CQRS although the authors don't use these terms. See also: [https://www.nginx.com/blog/event-driven-data-management-microservices/](https://www.nginx.com/blog/event-driven-data-management-microservices/)