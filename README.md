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

## CLI Options

The Crawljax CLI supports the following command-line flags:

```
usage: java -jar crawljax-cli-version.jar theUrl theOutputDir [OPTIONS]
```

### Available Flags:

- **`-a, --crawlHiddenAnchors`** - Crawl anchors even if they are not visible in the browser
- **`-b, --browser <arg>`** - Browser type: chrome (default), chrome_headless, firefox, firefox_headless, phantomjs, REMOTE
- **`-browserRemoteUrl <arg>`** - The remote URL if you have configured a remote browser
- **`-click <arg>`** - Comma-separated list of HTML tags that should be clicked (default: A and BUTTON)
- **`-clickMultipleTimes`** - Allow clicking elements multiple times across different states (by default elements are clicked only once)
- **`-d, --depth <arg>`** - Crawl depth level (default: 2)
- **`-h, --help`** - Print help message
- **`-log <arg>`** - Log to this file instead of the console
- **`-o, --override`** - Override the output directory if non-empty
- **`-p, --parallel <arg>`** - Number of browsers to use for crawling (default: 1)
- **`-s, --maxstates <arg>`** - Max number of states to crawl (default: 0 = unlimited)
- **`-t, --timeout <arg>`** - Maximum crawl time in minutes
- **`-v, --verbose`** - Be extra verbose
- **`-version`** - Print the version information and exit
- **`-waitAfterEvent <arg>`** - Time to wait after an event has been fired in milliseconds (default: 500)
- **`-waitAfterReload <arg>`** - Time to wait after a URL has been loaded in milliseconds (default: 500)

### Example Usage:

```bash
# Basic crawl with headless Chrome, depth 3, and override output
java -jar crawljax-cli-5.2.4-SNAPSHOT.jar http://127.0.0.1:5173/ ./output -b chrome_headless -d 3 -o

# Crawl with multiple options
java -jar crawljax-cli-5.2.4-SNAPSHOT.jar http://example.com ./output \
  -b chrome_headless \
  -d 3 \
  -p 2 \
  -s 50 \
  -t 10 \
  -v \
  -o \
  -clickMultipleTimes
```
