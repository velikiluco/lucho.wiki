Welcome to the lucho wiki!
# Service level Docker image template
This setup has been used to create and run a Docker image for service level tests. It includes Java, Maven and SoapUI Maven plugin. The only thing needed for running the tests is mounting the project folder, and specifying SoapUI project xml file.

**Note**: pom.xml file needs to in the same location as the Dockerfile, otherwise build will fail. 

### Useful commands
## Usage
Building: `Docker build -t <image-name>:<image-tag> .`

Running: `Docker run -v "<path-to-project-folder>":/project <image-name>:<image-tag> ./start.sh -p <SoapUI-project-name.xml> -s <SoapUI-settings-name.xml> -a <Attribute-name>=<Attribute-value> -to <tagName> -ta <TagAttribute> -tc <tagName>`


Pushing to Bedrock registry: `Docker push <image-name>:<image-tag>`

## Example
Building: `Docker build -t docker.br.hmheng.io/soapui:v0.3 .`

Running: `docker run --rm -v "//c/Users/veljko.lucic/Docker images/IDM":/project docker.br.hmheng.io/soapui:v0.3 ./start.sh -p Rostering.xml -s soapui-settings.xml -a env=cert -a server_uri=http://idmadevebr01.hmhdevaws.local -a tenant_id=88200057 -a component=TC -a batch_type=HRW -to exportwAll -ta true -tc exportwAll`

* Open docker image : 
```
docker run -i -t docker.br.hmheng.io/soapui:v0.4 /bin/bash
```  

* Open file in docker image
```
vi <file name> 
```

### Changelog
**v0.1** : Initial push

**v0.1** : svn client added. same image version kept

**v0.2** : Modified start.sh and pom.xml to be able to pass SoapUI parameters to the pom.xml

**v0.3** : Modified start.sh and pom.xml to be able to pass SoapUI parameters to the pom.xml

**v0.4** : Modified pom.xml to be able to pass SoapUI parameters to the pom.xml added ojdbc6 jar file and instaled in docker image

# v0.4
In version 04 pom.xml has added new dependencies.
 
###dockerfile

```
#Image to be used as base for new image
FROM docker.br.hmheng.io/base-ubuntu:java_1.8.0_74-b02

ENV DEBIAN_FRONTEND noninteractive

RUN wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
RUN sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'
RUN apt-get update

#Installing Maven tool
RUN apt-get install -y maven \
	subversion   

#Creating a folder for mounting project files
VOLUME ["/project"]

#Adding external files to an image
ADD start.sh start.sh
ADD pom.xml pom.xml
ADD ojdbc6-11.2.0.1.0.jar ojdbc6-11.2.0.1.0.jar

#Setting full access level to the added files
RUN chmod 777 start.sh
RUN chmod 777 pom.xml
RUN chmod 777 ojdbc6-11.2.0.1.0.jar

#Setting Java and Maven environment variables
ENV JAVA_HOME /usr/lib/jvm/java-8-oracle
RUN export JAVA_HOME=/usr/lib/jvm/java-8-oracle
ENV M3_HOME /opt/apache-maven-3.3.9/bin
RUN export M3_HOME=/opt/apache-maven-3.3.9/bin

#Install maven dependencies, but skip test, as the file is not yet mounted to the image
RUN mvn install:install-file -Dfile=ojdbc6-11.2.0.1.0.jar -DgroupId=oracle -DartifactId=ojdbc6 -Dversion=11.2.0.1.0 -Dpackaging=jar
RUN mvn -Dmaven.test.skip=true install
```

###pom.xml 

```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <organization>
        <name>HMH Dublin</name>
        <url>http://hmhco.com</url>
    </organization> 
    <contributors>
        <contributor>
            <name>Veljko Lucic</name>
            <email>veljko.lucic@hmhco.com</email>
            <organization>HMH Dublin</organization>
        </contributor>
    </contributors>

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.hmhco.soapui</groupId>
    <artifactId>soapui</artifactId>
    <packaging>jar</packaging>
    <version>1.1</version>
    <name>SoapUI template</name>
    <url>http://maven.apache.org</url>
	
    <pluginRepositories>
		<pluginRepository>
            <id>central</id>
            <url>http://central.maven.org/maven2</url>
        </pluginRepository>
		<pluginRepository>
			<id>nexus</id>
			<url>http://dubv-engnex01.dubeng.local:8082/nexus/content/groups/public/</url>
		</pluginRepository> 
        <pluginRepository>
            <id>SmartBearPluginRepository</id>
            <url>http://www.soapui.org/repository/maven2/</url>
        </pluginRepository>
    </pluginRepositories>
	
	<dependencies>
        <dependency>
            <groupId>com.jcraft</groupId>
            <artifactId>jsch</artifactId>
            <version>0.1.53</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>com.smartbear.soapui</groupId>
				<artifactId>soapui-pro-maven-plugin</artifactId>
				<version>5.0.0</version>
                <configuration>
                    <projectProperties>
                    </projectProperties>
                    <projectFile>
                    </projectFile>
                    <outputFolder>/project/target</outputFolder>
                    <junitReport>true</junitReport>
                    <printReport>true</printReport>
                    <settingsFile>
                    </settingsFile>
                    <junitreport todir="report">
                        <fileset dir="report">
                            <include name="**/*.xml" />
                        </fileset>
                        <fileset>
                            <directory>log</directory>
                            <includes>
                                <include>**/log/**</include>
                            </includes>
                            <followSymlinks>false</followSymlinks>
                        </fileset>
                        <report format="noframes" todir="report" />
                    </junitreport>
                </configuration>
					<dependencies>
							<dependency>
								<groupId>oracle</groupId>
								<artifactId>ojdbc6</artifactId>
								<version>11.2.0.1.0</version>
							</dependency>
							<dependency>
								<groupId>com.jcraft</groupId>
								<artifactId>jsch</artifactId>
								<version>0.1.53</version>
							</dependency>
                            <dependency>
                                <groupId>com.hmhpub.common.token</groupId>
				                <artifactId>common-token-jdk6</artifactId>
				                <version>2.0.0.77</version>
						    </dependency>
						    <dependency>
								<groupId>commons-codec</groupId>
								<artifactId>commons-codec</artifactId>
								<version>1.10</version>
							</dependency>
							<dependency>
								<groupId>org.json</groupId>
								<artifactId>json</artifactId>
								<version>20140107</version>
							</dependency>
							<dependency>
								<groupId>com.microsoft.sqlserver</groupId>
								<artifactId>sqljdbc4</artifactId>
								<version>4.0</version>
							</dependency>
							<dependency>
								<groupId>org.postgresql</groupId>
								<artifactId>postgresql</artifactId>
								<version>9.3-1102-jdbc41</version>
							</dependency>
							<dependency>
								<groupId>org.apache.ivy</groupId>
								<artifactId>ivy</artifactId>
								<version>2.4.0</version>
							</dependency>
							<dependency>
								<groupId>mysql</groupId>
								<artifactId>mysql-connector-java</artifactId>
								<version>5.1.6</version>
							</dependency>
					</dependencies>
                <executions>
                    <execution>
                        <phase>validate</phase>
                        <goals>
                            <goal>test</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

*start.sh script is same as in 0.3

# v0.3
This version has a modified way of running the tests. Start.sh script accepts several parameters which are going to be injected to the pom.xml file. 

Available options: 

-p|--project-path Path to the SoapUI project xml [**Required**] 

-s|--settings-path Path to the SoapUI settings xml [Optional] 

-a|--attribute Properties to be used inside SoapUI project [Optional, Multiple]

-to|--tag open inside <configuration> tab in pom.xml [Optional, Multiple]

-ta|--tag-attribute inside <configuration> tab in pom.xml [Optional, Multiple]

-tc|--tag closed inside <configuration> tab in pom.xml [Optional, Multiple]



###pom.xml 
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <organization>
        <name>HMH Dublin</name>
        <url>http://hmhco.com</url>
    </organization> 
    <contributors>
        <contributor>
            <name>Veljko Lucic</name>
            <email>veljko.lucic@hmhco.com</email>
            <organization>HMH Dublin</organization>
        </contributor>
    </contributors>

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.hmhco.soapui</groupId>
    <artifactId>soapui</artifactId>
    <packaging>jar</packaging>
    <version>1.1</version>
    <name>SoapUI template</name>
    <url>http://maven.apache.org</url>
	
    <pluginRepositories>
        <pluginRepository>
            <id>SmartBearPluginRepository</id>
            <url>http://www.soapui.org/repository/maven2/</url>
        </pluginRepository>
    </pluginRepositories>
	
	<dependencies>
        <dependency>
            <groupId>com.jcraft</groupId>
            <artifactId>jsch</artifactId>
            <version>0.1.53</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>com.smartbear.soapui</groupId>
				<artifactId>soapui-pro-maven-plugin</artifactId>
				<version>5.0.0</version>
                <configuration>
                    <projectProperties>
                    </projectProperties>
                    <projectFile>
                    </projectFile>
                    <outputFolder>${project.basedir}/target</outputFolder>
                    <junitReport>true</junitReport>
                    <printReport>true</printReport>
                    <settingsFile>
                    </settingsFile>
                    <junitreport todir="report">
                        <fileset dir="report">
                            <include name="**/*.xml" />
                        </fileset>
                        <fileset>
                            <directory>log</directory>
                            <includes>
                                <include>**/log/**</include>
                            </includes>
                            <followSymlinks>false</followSymlinks>
                        </fileset>
                        <report format="noframes" todir="report" />
                    </junitreport>
                </configuration>
					<dependencies>
							<dependency>
								<groupId>oracle</groupId>
								<artifactId>ojdbc6</artifactId>
								<version>11.2.0.1.0</version>
							</dependency>
							<dependency>
								<groupId>com.jcraft</groupId>
								<artifactId>jsch</artifactId>
								<version>0.1.53</version>
							</dependency>
                            <dependency>
                                <groupId>com.hmhpub.common.token</groupId>
				                <artifactId>common-token-jdk6</artifactId>
				                <version>2.0.0.77</version>
						    </dependency>
						    <dependency>
								<groupId>commons-codec</groupId>
								<artifactId>commons-codec</artifactId>
								<version>1.10</version>
							</dependency>
							<dependency>
								<groupId>org.json</groupId>
								<artifactId>json</artifactId>
								<version>20140107</version>
							</dependency>
							<dependency>
								<groupId>com.microsoft.sqlserver</groupId>
								<artifactId>sqljdbc4</artifactId>
								<version>4.0</version>
							</dependency>
							<dependency>
								<groupId>org.postgresql</groupId>
								<artifactId>postgresql</artifactId>
								<version>9.3-1102-jdbc41</version>
							</dependency>
					</dependencies>
                <executions>
                    <execution>
                        <phase>validate</phase>
                        <goals>
                            <goal>test</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

### start.sh
```
#!/bin/bash

while [[ $# -gt 0 ]] 
do
    key="$1"
    case $key in
        -p|--project-path)
            if ! [[ $2 == *".xml" ]]
            then
                echo "Project path must be a full path to the SoapUI project xml!" >&2
                exit 1
            fi
            PROJECTXML=$(echo '${project.basedir}'/project/"$2" | sed 's/\//\\\//g')
            sed -i "/<\/projectFile>/ s/.*/${PROJECTXML}\n&/" pom.xml
            shift
            ;;
        -s|--settings-path)
            if ! [[ $2 == *".xml" ]]
            then
                echo "Settings path must be a full path to the SoapUI settings xml!" >&2
                exit 1
            fi
            SETTINGSXML=$(echo '${project.basedir}'/project/"$2" | sed 's/\//\\\//g')
            sed -i "/<\/settingsFile>/ s/.*/${SETTINGSXML}\n&/" pom.xml
            shift
            ;;
        -a|--attribute)
            if ! [[ $2 == *"="* ]]
            then
                echo "An attribute format bust be in key=value format!" >&2
                exit 1
            fi
            ATTRIBUTEXML=$(echo "<projectProperty>$2</projectProperty>" | sed 's/\//\\\//g')
            sed -i "/<\/projectProperties>/ s/.*/${ATTRIBUTEXML}\n&/" pom.xml
            shift
            ;;
		-to|--tagOpen)
            if ! [[ $2 == *""* ]]
            then
                echo "An attribute format bust be in key=value format!" >&2
                exit 
            fi
            ATTRIBUTEXML=$(echo "<$2>" | sed 's/\//\\\//g')
            sed -i "/<\/configuration>/ s/.*/${ATTRIBUTEXML}\n&/" pom.xml
            shift
            ;;
		-tc|--tag-close)
            if ! [[ $2 == *""* ]]
            then
                echo "An attribute format bust be in key=value format!" >&2
                exit 
            fi
            ATTRIBUTEXML=$(echo "</$2>" | sed 's/\//\\\//g')
            sed -i "/<\/configuration>/ s/.*/${ATTRIBUTEXML}\n&/" pom.xml
            shift
            ;;
		-ta|--tag-attribute)
            if ! [[ $2 == *""* ]]
            then
                echo "An attribute format bust be in key=value format!" >&2
                exit 
            fi
            ATTRIBUTEXML=$(echo "$2" | sed 's/\//\\\//g')
            sed -i "/<\/configuration>/ s/.*/${ATTRIBUTEXML}\n&/" pom.xml
            shift
            ;;
        --help)
            printf "\nAvailable options: \n\t-p|--project-path\t Path to the SoapUI project xml [Required] \n\t-s|--settings-path\t Path to the SoapUI settings xml [Optional] \n\t-a|--attribute\t\t Properties to be used inside SoapUI project [Optional] \n\t-to|--attribute\t\t pom.xml tag open [Optional] \n\t-tc|--attribute\t\t pom.xml tag closed [Optional] \n\t-ta|--attribute\t\t pom.xml tag attribute [Optional]"
            exit 1
            ;;
        *)
            printf "\nUnknown option $key\nAvailable options: \n\t-p|--project-path \n\t-s|--settings-path \n\t-a|--attribute"
            exit 1
            ;;
    esac
    shift
done

if [ -z ${PROJECTXML+x} ];
then
    echo "Option -p with project path must be included!" >&2
    exit 1
fi

mvn test
```

# v0.2
This version has a modified way of running the tests. Start.sh script accepts several parameters which are going to be injected to the pom.xml file. 

Available options: 

-p|--project-path Path to the SoapUI project xml [**Required**] 

-s|--settings-path Path to the SoapUI settings xml [Optional] 

-a|--attribute Properties to be used inside SoapUI project [Optional, Multiple]

## Usage
Building: `Docker build -t <image-name>:<image-tag> .`

Running: `Docker run -v "<path-to-project-folder>":/project <image-name>:<image-tag> ./start.sh -p <SoapUI-project-name.xml> -s <SoapUI-settings-name.xml> -a <Attribute-name>=<Attribute-value>`

Pushing to Bedrock registry: `Docker push <image-name>:<image-tag>`

## Example
Building: `Docker build -t docker.br.hmheng.io/soapui:v0.2 .`

Running: `docker run --rm -v "//c/Users/igor.perzic/Docker images/idm-ebr":/project docker.br.hmheng.io/soapui:v0.2 ./start.sh -p Tests/SoapUI/EBR.xml -s Tests/SoapUI/soapui-settings.xml -a env=cert -a server_uri=http://idmadevebr01.hmhdevaws.local -a tenant_id=88200057 -a component=TC -a batch_type=HRW
`

Pushing to Bedrock registry: `docker push docker.br.hmheng.io/soapui:v0.2`

### pom.xml
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
	<organization>
		<name>HMH Dublin</name>
		<url>http://hmhco.com</url>
	</organization>	
	<contributors>
		<contributor>
			<name>Igor Perzic</name>
			<email>igor.perzic@hmhco.com</email>
			<organization>HMH Dublin</organization>
		</contributor>
	</contributors>
	
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.hmhco.soapui</groupId>
	<artifactId>soapui</artifactId>
	<packaging>jar</packaging>
	<version>1.0</version>
	<name>SoapUI template</name>
	<url>http://maven.apache.org</url>
	
	<pluginRepositories>
		<pluginRepository>
			<id>SmartBearPluginRepository</id>
			<url>http://www.soapui.org/repository/maven2/</url>
		</pluginRepository>
	</pluginRepositories>
	<build>
		<plugins>
			<plugin>
				<groupId>com.smartbear.soapui</groupId>
				<artifactId>soapui-pro-maven-plugin</artifactId>
				<version>5.0.0</version>
				<configuration>
					<projectProperties>
					</projectProperties>
					<projectFile>
					</projectFile>
					<outputFolder>/project/target</outputFolder>
					<junitReport>true</junitReport>
					<printReport>true</printReport>
					<settingsFile>
					</settingsFile>
					<junitreport todir="report">
						<fileset dir="report">
							<include name="**/*.xml" />
						</fileset>
						<fileset>
							<directory>log</directory>
							<includes>
								<include>**/log/**</include>
							</includes>
							<followSymlinks>false</followSymlinks>
						</fileset>
						<report format="noframes" todir="report" />
					</junitreport>
				</configuration>
				<executions>
					<execution>
						<phase>validate</phase>
						<goals>
							<goal>test</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
		</plugins>
	</build>
</project>
```

### start.sh
```
#!/bin/bash

while [[ $# -gt 0 ]] 
do
	key="$1"

	case $key in
		-p|--project-path)
			if ! [[ $2 == *".xml" ]]
			then
				echo "Project path must be a full path to the SoapUI project xml!" >&2
				exit 1
			fi
			PROJECTXML=$(echo '${project.basedir}'/project/"$2" | sed 's/\//\\\//g')
			sed -i "/<\/projectFile>/ s/.*/${PROJECTXML}\n&/" pom.xml
			shift
			;;
		-s|--settings-path)
			if ! [[ $2 == *".xml" ]]
			then
				echo "Settings path must be a full path to the SoapUI settings xml!" >&2
				exit 1
			fi
			SETTINGSXML=$(echo '${project.basedir}'/project/"$2" | sed 's/\//\\\//g')
			sed -i "/<\/settingsFile>/ s/.*/${SETTINGSXML}\n&/" pom.xml
			shift
			;;
		-a|--attribute)
			if ! [[ $2 == *"="* ]]
			then
				echo "An attribute format bust be in key=value format!" >&2
				exit 1
			fi
			ATTRIBUTEXML=$(echo "<projectProperty>$2</projectProperty>" | sed 's/\//\\\//g')
			sed -i "/<\/projectProperties>/ s/.*/${ATTRIBUTEXML}\n&/" pom.xml
			shift
			;;
		--help)
			printf "\nAvailable options: \n\t-p|--project-path\t Path to the SoapUI project xml [Required] \n\t-s|--settings-path\t Path to the SoapUI settings xml [Optional] \n\t-a|--attribute\t\t Properties to be used inside SoapUI project [Optional]\n"
			exit 1
			;;
		*)
			printf "\nUnknown option $key\nAvailable options: \n\t-p|--project-path \n\t-s|--settings-path \n\t-a|--attribute"
			exit 1
			;;
	esac
	shift
done

if [ -z ${PROJECTXML+x} ];
then
    echo "Option -p with project path must be included!" >&2
    exit 1
fi

mvn test
```

### Dockerfile
```
#Image to be used as base for new image
FROM docker.br.hmheng.io/base-ubuntu:java_1.8.0_74-b02

ENV DEBIAN_FRONTEND noninteractive

RUN wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
RUN sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'
RUN apt-get update

#Installing Maven tool
RUN apt-get install -y maven \
	subversion   

#Creating a folder for mounting project files
VOLUME ["/project"]

#Adding external files to an image
ADD start.sh start.sh
ADD pom.xml pom.xml

#Setting full access level to the added files
RUN chmod 777 start.sh
RUN chmod 777 pom.xml

#Setting Java and Maven environment variables
ENV JAVA_HOME /usr/lib/jvm/java-8-oracle
RUN export JAVA_HOME=/usr/lib/jvm/java-8-oracle
ENV M3_HOME /opt/apache-maven-3.3.9/bin
RUN export M3_HOME=/opt/apache-maven-3.3.9/bin

#Install maven dependencies, but skip test, as the file is not yet mounted to the image
RUN mvn -Dmaven.test.skip=true install
```

# v0.1

## Usage
Building: `Docker build -t <image-name>:<image-tag> .`

Running: `Docker run -v "<path-to-project-folder>":/project <image-name>:<image-tag> sh start.sh <SoapUI-project-name.xml>`

Pushing to Bedrock registry: `Docker push <image-name>:<image-tag>`

## Example
Building: `Docker build -t docker.br.hmheng.io:v0.1 .`

Running: `Docker run -v "//c/Users/igor.perzic/Docker images/CERT":/project service-test:v0.1 sh start.sh Cellos-CERT-soupui-project.xml`

Pushing to Bedrock registry: `docker push docker.br.hmheng.io/soapui:v0.1`

### pom.xml
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.test</groupId>
  <artifactId>mytest</artifactId>
  <packaging>jar</packaging>
  <version>1.0-SNAPSHOT</version>
  <name>mytest</name>
  <url>http://maven.apache.org</url>
  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>3.8.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
  <pluginRepositories>
   <pluginRepository>
      <id>eviwarePluginRepository</id>
      <url>http://www.eviware.com/repository/maven2/</url>
   </pluginRepository>
</pluginRepositories>
<build>
<plugins>
  <plugin>
  <groupId>com.smartbear.soapui</groupId>
  <artifactId>soapui-maven-plugin</artifactId>
  <version>5.1.2-m-SNAPSHOT</version>
  <configuration>
    <!--soapUI project file location-->
    <projectFile>${project.path}</projectFile>
    <!--output file location-->
    <outputFolder>/output</outputFolder>
    <!--junit results file-->
    <printReport>true</printReport>
  </configuration>
  <executions>
    <execution>
      <id>soapUI</id>
      <phase>test</phase>
      <goals>
       <goal>test</goal>
      </goals>
    </execution>
  </executions>
  </plugin>
</plugins>
</build>
<reporting>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-report-plugin</artifactId>
        <version>2.18.1</version>
      </plugin>
    </plugins>
  </reporting>
</project>
```

### start.sh
```
path=$1
echo 'starting soapui'
mvn test -Dproject.path=project/"$path"
```

### Dockerfile
```
#Image to be used as base for new image
FROM docker.br.hmheng.io/base-ubuntu:java_1.8.0_74-b02

ENV DEBIAN_FRONTEND noninteractive

RUN wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
RUN sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'
RUN apt-get update

#Installing Maven tool
RUN apt-get install -y maven

#Creating a folder for mounting project files
VOLUME ["/project"]

#Adding external files to an image
ADD start.sh start.sh
ADD pom.xml pom.xml

#Setting full access level to the added files
RUN chmod 777 start.sh
RUN chmod 777 pom.xml

#Setting Java and Maven environment variables
ENV JAVA_HOME /usr/lib/jvm/java-8-oracle
RUN export JAVA_HOME=/usr/lib/jvm/java-8-oracle
ENV M3_HOME /opt/apache-maven-3.3.9/bin
RUN export M3_HOME=/opt/apache-maven-3.3.9/bin

#Install maven dependencies, but skip test, as the file is not yet mounted to the image
RUN mvn -Dmaven.test.skip=true install
```

