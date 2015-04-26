# My Slate, Seil, and Karabiner setup notes


seil, karabiner, slate are available on brew cask.  You can also install manually but visiting the links and downloading from the site.

    brew cask info seil karabiner slate
    brew install seil karabiner slate

Configure in the following order: 

1. Seil
2. Karabiner
3. Slate

## 1 - Seil
_Prior to version 10.7.0, Seil was called PCKeyboardHack._

https://pqrs.org/osx/karabiner/seil.html.en


1. In Seil set your Caps Lock key to key code 80 (F19) 
![](https://cloud.githubusercontent.com/assets/572069/7337136/f02c24fc-ec58-11e4-8016-297e1075251b.png)

2. In OSX prefs set caps lock to no action
![](https://cloud.githubusercontent.com/assets/572069/7337137/f0485618-ec58-11e4-9d6e-f55ad7ccf24d.png)
![](https://cloud.githubusercontent.com/assets/572069/7337139/f04de8b2-ec58-11e4-87bd-b3346dc8ded2.png)

## 2 - Karabiner
_Prior to version 9.3.0, Karabiner was called KeyRemap4MacBook._

https://pqrs.org/osx/karabiner/

From http://brettterpstra.com/2012/12/08/a-useful-caps-lock-key/ 

1. Launch Karabiner, select Misc & Uninstall tab and Click Open Private xml (private.xml file in repository). Copy and paste contents from this repo's private.xml
![](https://cloud.githubusercontent.com/assets/572069/7337138/f048e632-ec58-11e4-81c0-f8795258274d.png)
2. Enable “Remap Caps Lock to Hyper"
![](https://cloud.githubusercontent.com/assets/572069/7337135/f0298a08-ec58-11e4-80d3-eb6050f20fb7.png)

## 3 - Slate

https://github.com/jigish/slate

My slate config file (.slate file in repository) just has full, half, quarters, send to second screen and hints.  I would recommend just starting with the basics and add bits yourself when you are familiar versus importing a big slate config from someone else.  The location is in your home directory (~/)

## Usage

Once set-up I can use `caps lock j` for full screen, `caps lock ;` to send current window to next screen, `command e` for hints and so on.  