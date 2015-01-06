A backup of my favorite aliases - for new system installations. Copy/paste this code into a terminal window.

`do_it(){
wget https://raw.github.com/crimsonmane/nightshade/master/bashrc.bkup;
sudo cat bashrc.bkup >> /etc/bash.bashrc;
rm bashrc.bkup}; do_it`