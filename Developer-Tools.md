### 1. UML diagrams - [http://www.umlet.com/](http://www.umlet.com/).

* **Install:** Just copy JAR to eclipse\dropins\ folder.
* **Tutorial:** http://www.ibm.com/developerworks/rational/library/dec04/bell/

### 2. Arduino IDE

* **Main page:** [https://www.arduino.cc/en/Guide/HomePage](https://www.arduino.cc/en/Guide/HomePage).
* **Install Arduino IDE on Ubuntu:** [https://www.arduino.cc/en/Guide/Linux](https://www.arduino.cc/en/Guide/Linux)
* **Install Arduino IDE on Windows:** [https://www.arduino.cc/en/Guide/Windows](https://www.arduino.cc/en/Guide/Windows)

For USB port use:

```
sudo chmod a+rw /dev/ttyACM0
sudo chown username /dev/ttyUSB0
```
### 3. Wemos library for Arduino IDE

* **Install Wemos D1 mini library support for Arduino IDE** [https://wiki.wemos.cc/tutorials:get_started:get_started_in_arduino](https://wiki.wemos.cc/tutorials:get_started:get_started_in_arduino)

### 4. Arduino Eclipse plug-in - [http://eclipse.baeyens.it/](http://eclipse.baeyens.it/)

### 5. Fritzing - [http://fritzing.org/home/](http://fritzing.org/home/)

* **Install on Ubuntu:**

```
sudo apt-get update
sudo apt-get install fritzing
```
### 6. Atom editor

Great editor for markdown, wiki, code atc... [Atom webpage](https://atom.io/)

```
$sudo add-apt-repository ppa:webupd8team/atom
$sudo apt update; sudo apt install atom
```

**Plugins needed for Atom:**
- markdown-writer
- language-gfm-enhanced
- markdown-preview-enhanced
- mathjax-wrapper
- pandoc-convert

### 7. Front-end Typescript setup
1. [Nodejs and NPM](https://docs.npmjs.com/getting-started/installing-node).  Then fix NPM permisions see more on that page.
2. [Angular cli](https://cli.angular.io/)
3. [Visual Studio Code](https://code.visualstudio.com/)
4. Install JQuery
* ```npm install jquery --save```
* ```npm install @types/jquery --save-dev```
* Go to the **./angular-cli.json** file at the root of your Angular CLI project folder, and find the ```scripts: []``` property, add this inside it: ```"../node_modules/jquery/dist/jquery.min.js"```
5. Install [SweetAlert2](https://limonte.github.io/sweetalert2/)
6. How to setup proxy: 
  - Create file ```proxy.conf.json``` in root of project
  - Put inside this:
```
{
  "/services": {
    "target": "http://localhost:7070",
    "secure": false
  }
}
```
where ```http://localhost:7070/services``` is your rest-api services address,
  - In TS codes please refer to url this way: ```services/ohs_site_data```
  - Start this way: ```$ng serve --proxy-config proxy.conf.json```

