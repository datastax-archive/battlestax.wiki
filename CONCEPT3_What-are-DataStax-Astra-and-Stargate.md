# 📚 What are DataStax Astra and Stargate
### Reading time: _~5 minutes_

If you are already familiar with **DataStax Astra and Stargate** and just want to move on to the next exercise go to
**next section** => [Set environment variables in your application](LAB4_Set-environment-variables-in-your-application). Otherwise, read on.

We will cover:
1. [Introduction to Astra](#1-introduction-to-astra)
2. [Introduction to Stargate](#2-introduction-to-stargate)
3. [Want to know More](#3-want-to-know-more-)

---

## 1. Introduction to Astra

![](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/astra.png?raw=true)

**`NoSQL Database Apache Cassandra as-a-service + DevTools`**

> *Sources [Astra Documentation](https://docs.astra.datastax.com/docs)*

DataStax Astra, built on the best distribution of Apache Cassandra™, provides the ability to develop and deploy data-driven applications with a cloud-native service, without the hassles of database and infrastructure administration. By automating tuning and configuration, DataStax Astra radically simplifies database operations.

![](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/architecture-astra.png?raw=true)

## 2. Introduction to STARGATE

![](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/stargate.png?raw=true)

**`Data Gateway providing REST + GraphQL = Included in ASTRA`**

> *Sources [Stargate Documentation](https://stargate.io/docs/stargate/0.1/concepts/concepts.html)*

**Developers...**
- Do you like learning query languages (CQL, N1QL, GQL, cypher, gremlin….) No. Save my JSON, give it to me back when I need it
ORM / Spring Data are so popular nowadays
- Do you care about how your data is stored?
Physical data model part of the interface…yikes.
Create structures based on queries
- Do you like installing and running Databases locally,
especially distributed databases,
especially with datasets and integration tests?

**Operators and Databases Administrators…**
- Do you allow developers to execute direct queries against your database?
- Do you like opening port ranges like 0-65536 to allow communications with applications, especially in the cloud?
- Do you like creating dedicated projects and hiring people just to create APIs to expose an existing treatment? (digital transformation FTW)

![](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/architecture-stargate.png?raw=true)

Stargate is a framework used to customize all aspects of data access. It is deployed between client applications and a database to provide an abstraction layer that can be used to shape your data access to fit your application’s needs.

## 3. Want to know more ?

- 📄 Official **Stargate** WebSite [Stargate.io](http://stargate.io)
- 📄 [Stargate DISCORD](http://stargate.io)
- 📄 Astra Portal [astra.datastax.com](astra.datastax.com)
- 📄 Official **K8ssandra** website [k8ssandra.io](http://k8ssandra.io)
- 📄 [Document API Skills Page](https://www.datastax.com/dev/document) on datastax.com/dev

#### Click below to move to the next lab.

<p align="center">
<a href="../../battlestax/wiki/LAB4_Set-environment-variables-in-your-application">
 <img src="https://dabuttonfactory.com/button.png?t=NEXT+-+Move+to+LAB4%3A+Set+environment+variables&f=Roboto-Bold&ts=26&tc=fff&hp=45&vp=20&c=11&bgt=unicolored&bgc=15d798" />
</a>
</p>