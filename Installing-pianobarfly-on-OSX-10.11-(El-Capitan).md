* Install [MacPorts](https://www.macports.org/install.php)
 * https://www.macports.org/install.php
* Update Macports
 * `sudo port selfupdate`
* Install git
 * `sudo port install git`
* Clone the repository
 * `git clone https://github.com/nega0/pianobarfly/`
* Install the necessary libraries
 * `sudo port install faac libmad libid3tag ffmpeg faad2 json-c libgcrypt gnutls libao`
* Enter the pianobarfly directory
 * `cd pianobarfly`
* Make the project
 * `make`