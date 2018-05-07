# Building Theia

The instructions provided below specify the steps to build Theia 0.3.8 on Linux on IBM Z for the following distributions:

*	Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

## Step 1: Building and installing Theia
#### 1.1) Install Build Dependencies

* Ubuntu (16.04, 18.04)
 
  ```bash  
  sudo apt-get update
  sudo apt-get install -y curl openjdk-8-jdk  tar wget git unzip npm
  ```

#### 1.2) Install Nodejs v4+
* Ubuntu 16.04

```bash
  wget http://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/nodejs/8.9.0.0/linux/s390x/ibm-8.9.0.0-node-v8.9.0-linux-s390x.bin
  chmod +x ibm-8.9.0.0-node-v8.9.0-linux-s390x.bin
  ./ibm-8.9.0.0-node-v8.9.0-linux-s390x.bin
  export PATH=$PATH:/root/ibm/node/bin
```

* Ubuntu 18.04

```bash
  sudo apt-get -y install nodejs
```

#### 1.3) Install phantomjs
* Ubuntu (16.04, 18.04)

```bash
  sudo apt-get -y install phantomjs
  export QT_QPA_PLATFORM=offscreen
```

#### 1.4) Set the environment variable 
```bash
  export JAVA_HOME=/<path to OpenJDK8>/   
  export PATH=$JAVA_HOME/bin:$PATH
```
	
#### 1.5) Download Theia source code
```bash
  cd /<source_root>/
  git clone https://github.com/theia-ide/theia
  cd theia/
  git checkout v0.3.8
```
	
#### 1.6) Build the package
```bash
  cd /<source_root>/theia
  yarn
  ```
  _**Note:** Above command will fail with following error:Error: Failed to find Electron v1.8.2-beta.5 for linux-s390x at https://github.com/electron/electron/releases/download/v1.8.2-beta.5/electron-v1.8.2-beta.5-linux-s390x.zip, Continue with the next command._
```bash
  yarn run build
  ```


## Step 2: Testing(Optional)

```bash
  cd /<source_root>/theia
  yarn test
```	

## Step 3: Verification      

#### 3.1) Run the browser-based example application

  ```bash    
  cd /<source_root>/theia/examples/browser
  yarn run start --hostname 0.0.0.0
  ```
  
#### 3.2) Access application on browser
 
* Open ```http://<ip_address>:3000``` in your browser to access Web UI. 

    
## References:
https://github.com/theia-ide/theia  
https://github.com/theia-ide/theia/blob/master/doc/Developing.md