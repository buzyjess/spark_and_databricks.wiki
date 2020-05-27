# Installing Spark in Mac 
 The instructions are for installing Spark in Mac OS version Catalina (10.15.3) 

## Prerequisites 

Below are are prerequisites required in a Mac before the installation of Apache Spark

1. Xcode Installation 

Xcode is the standard IDE for Apple Mac OS,iOS et al. Xcode installation is required for installation for most of the packages or softwares that are not from Apple house

- Check whether xcode is installed by typing "xcode" in Spotlight search - Command ⌘ + spacebar ,
if not download the xcode from the Mac App store. 

After Xcode is installed check whether xcode-select(CLT - command line tool) is installed by typing the below in the 'Terminal'(Spotlight search 'Terminal') 

`xcode-select --install` , follow the prompts to install Xcode

2. Brew Installation 
Brew is a package manager build using  Ruby on Rails.Brew is required to install packages from github or other  package repositories 

- Open Terminal,  Command ⌘ + spacebar, type 'Terminal'
- copy the below and press enter/return . This command essentially downloads the package for homebrew and install the package to your Mac.

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Once installation is completed, run the below command to update brew.

`brew upgrade && brew update`

3. Java Installation 

- open Terminal,  Command ⌘ + spacebar, type 'Terminal'
- check whether java is installed by typing the below 
`java -version`

if java is not installed,

`brew tap homebrew/cask-versions`

`brew cask install java8`

I am going for java 8 and not going for the java install to avoid the latest version which may not be yet fully tested and compatible for spark/scala

Java version in my mac is java 1.8.0_161-b12

4. Scala Installation 

What is Scala ? 

Scala stands for scalable-language and scala means stairs in Italian. 
Scala language is a general purpose language able to support functional programming and strong static type.   Built on Java and is object oriented like Java and compiles as java byte code,run in jvms, use both java and scala libraries.
 
`brew install scala` 

Scala version in my mac is scala 2.12.6


5. Installing Spark

- Using brew install 

`brew install apache-spark`

![Installation status](https://user-images.githubusercontent.com/20022871/81373711-b93df000-9140-11ea-94b2-457e50884e2a.png)

- Validate spark installation by typing below 

`spark-shell`

![apache spark shell](https://user-images.githubusercontent.com/20022871/81373774-db377280-9140-11ea-87ea-67d52440b3cb.png)

- Install pyspark

Install pyspark (by default pyspark comes bundled with new Spark versions) for some reason I had issues and had to install pyspark separately

`pip3 install pyspark`

- Update profile file  . Update the paths on the  bash file. The bash file could be bashrc or bash_profile etc


```
export SPARK_HOME=/usr/local/Cellar/apache-spark/2.4.5/libexec
export PATH=$SPARK_HOME/bin:$PATH

export PYSPARK_PYTHON=/usr/local/bin/python3
export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_DRIVER_PYTHON_OPTS='notebook'
```

- validate pyspark

type `pyspark` in the terminal and you should see a jupyter notebook getting launched 

![pyspark successful !!!! ](https://user-images.githubusercontent.com/20022871/81377032-ff4a8200-9147-11ea-97cc-67a539b18a89.png)