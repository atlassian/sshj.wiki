Maven
======

sshj artifact
-------------

**Releases**

sshj releases are present in the central maven repository: <http://mvnrepository.com/artifact/net.schmizz/sshj/>

**Snapshots**

You will need to add the sonatype remote repository if you don't have it:

```xml
<repositories>
    <repository>
        <id>sonatype</id>
        <url>http://oss.sonatype.org/content/groups/public/</url>
    </repository>
</repositories>
```

See <https://oss.sonatype.org/content/repositories/snapshots/net/schmizz/sshj> for available snapshot versions.

additional dependencies
-----------------------

**Required**

[[slf4j|http://slf4j.org]] is a logging facade that sshj depends on. You need to add a slf4j binding and the implementation for that binding. If you don't have strong preferences for some logging framework, try [[logback|http://logback.qos.ch]] which natively implements the slf4j API.

**Optional**

Throw in [[BouncyCastle|http://www.bouncycastle.org/java.html]] to get better crypto.

```xml
<dependency>
    <groupId>org.bouncycastle</groupId>
    <artifactId>bcprov-jdk15on</artifactId>
    <version>1.49</version>
</dependency>
```

[[jzlib|http://www.jcraft.com/jzlib]] if you intend to use zlib compression.

```xml
<dependency>
    <groupId>com.jcraft</groupId>
    <artifactId>jzlib</artifactId>
    <version>1.1.2</version>
</dependency>
```