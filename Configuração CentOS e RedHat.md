Não funcionou!



yum install Xvfb

yum install firefox

yum install xorg-x11-server-Xorg.i686

yum -y groupinstall "X Window System" "Desktop" "Fonts" "General Purpose Desktop" (Demora alguns minutos)

## On your CentOS 6.X host

Follow these steps to set up a CentOS 6.3 host to run headless Selenium tests with Firefox.

0. `sudo yum -y install firefox Xvfb libXfont Xorg`
0. `sudo yum -y groupinstall "X Window System" "Desktop" "Fonts" "General Purpose Desktop"` (installation takes a few minutes)
1. Launch an XWindows Virtual Frame Buffer(XVFB) session on display port 99: `Xvfb :99 -ac -screen 0 1280x1024x24 &`
2. Tell all XWindows applications in this terminal session to use the new Xvfb display port: `export DISPLAY=:99`
3. Start the Selenium server, eg: `java -jar /opt/selenium-server-standalone.jar &`
4. Now start your Selenium tests. The Selenium server should spawn a headless Firefox instance and your tests should run successfully.