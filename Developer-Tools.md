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

* **Install Wemos D1 mini library support for Arduino IDE** [https://www.wemos.cc/tutorial/get-started-arduino.html](https://www.wemos.cc/tutorial/get-started-arduino.html)

### 4. Arduino Eclipse plug-in - [http://eclipse.baeyens.it/](http://eclipse.baeyens.it/)

### 5. Fritzing - [http://fritzing.org/home/](http://fritzing.org/home/)

* **Install on Ubuntu:**

```
sudo apt-get update
sudo apt-get install fritzing
```

### 6. Typescript - [https://www.typescriptlang.org/](https://www.typescriptlang.org/)

* Install [Typescript Eclipse plugin](https://github.com/palantir/eclipse-typescript).
* In Eclipse run **Window->Preferences** and in the left window select **Typescript** and select proper **Node path**. Then select **Typescript->Compiler** and select **Compile all Typescript files on build**, then press **OK**.

### 7. Atom editor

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
