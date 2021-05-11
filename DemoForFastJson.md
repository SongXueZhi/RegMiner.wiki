# Demo for fastjson miner
## Configration
Configure operation and test information for the target mining project:
     
 1. Modify the env.properties file in the root directory of the miner project. File content as follow:
   
``` python
#Note ,check carefully , special symbols will cause path failure
path=/usr/bin/mvn;
project_name =fastjson
root_dir =/home/sxz/Documents/pcode/
command_line=mvn compile test-compile
test_line=mvn test -Dtest=
test_symbol=#
#command_line=./gradlew compileJava compileTestJava
#test_line=./gradlew test --tests 
#test_symbol=.
```
## General attributes
### path
This attribute is used to force the specification of related system environment variables，use';' to separate multiple environment variables. E.g.
```
path=/usr/bin/mvn;/usr/bin/git
```
At the beginning of use, if the system environment variables have been set for tools such as maven, git, etc., no configuration is required.

### root_dir
The root directory used to store the project to be mined
### project_name
The file name of the project to be mined，Please clone the project to be mined to this directory and name the project file ‘meta’. For example:
```bash
#cd root_dir
cd /home/sxz/Documents/pcode/
#mkdir project_name
mkdir fastjson
# clone project to be mined,and names meta
cd fastjson
git clone https://github.com/alibaba/fastjson.git meta
```
### command_line
Compile the target project to be mined, This command comes from human prior experience.
### test_line
Prefix command specifying target test method.This command also comes from human prior experience.
### test_symbol
Note that! this attribute is used to connect the name of the class and method to be tested.
For example(maven:"#", gradle:".")，effect after connection:
```xml
mvn test -Dtest=com.alibaba.fastjson.ClassName#MethodName
./gradlew test --tests com.alibaba.fastjson.ClassName.MethodName
```
## Run miner
Run start.Start.java in miner ptoject，regression mining will begin