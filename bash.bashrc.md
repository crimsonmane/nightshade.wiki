A backup of my favorite aliases - for new system installations. You MUST run 'su' before you copy/paste this code into a terminal window (you must already be root for this to work).

`wget https://raw.github.com/crimsonmane/nightshade/master/alias.bkup;
cat alias.bkup >> /etc/bash.bashrc;
rm alias.bkup;
exit;`