# Crawljax

Crawljax is a tool for automatically crawling and testing modern web applications.
Crawljax can explore any (even single-page dynamic JavaScript-based) web application through an event-driven dynamic crawling engine.
It produces as output a state-flow graph of the dynamic DOM states and the event-based transitions between them.
Crawljax can easily be extended through its easy-to-use [plugin architecture](https://github.com/crawljax/crawljax/wiki/Writing-a-plugin).

## Maven

Crawljax releases are available on [Maven central repository](https://central.sonatype.com/search?smo=true&q=crawljax).

    <dependency>
        <groupId>com.crawljax</groupId>
        <artifactId>crawljax-core</artifactId>
        <version>${crawljax-version}</version>
    </dependency>

## Documentation

You can find more technical documentation in our [project wiki](https://github.com/crawljax/crawljax/wiki/).

## Community

Keep track of development and community news.

- We welcome [contributions](https://github.com/crawljax/crawljax/blob/master/CONTRIBUTING.md)!
- Follow [@crawljax](https://twitter.com/crawljax) on Twitter.

## Changelog

Detailed change history is available in our [changelog](https://github.com/crawljax/crawljax/blob/master/CHANGELOG.md).

# Building and Executing the Project

```bash
sudo apt install openjdk-11-jdk openjdk-11-source openjdk-11-doc
sudo update-alternatives --config java # Choose Java 11
 mvn spotless:apply
mvn clean install -DskipTests
unzip -q ./cli/target/crawljax-cli-5.2.4-SNAPSHOT.zip -d ./crawljax-dist
cd ./crawljax-dist
java -jar crawljax-cli-<version>.jar http://your.site.com outputfolder
```

- Sometimes you have to clean the selenium cache and execute the java with force download:

```bash
rm -rf ~/.cache/selenium && java -Dwdm.forceDownload=true -jar ./crawljax-dist/crawljax-cli-5.2.4-SNAPSHOT/crawljax-cli-5.2.4-SNAPSHOT.jar ...
```
