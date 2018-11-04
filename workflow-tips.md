To run a node-based experiment on the server (assuming you're already logged in):

1. start a screen session (see below)
2. clone the repo of the experiment you want to run
3. use `cd` to navigate to the `experiments` folder containing `app.js` and `package.json`
4. run `npm install` to make sure you have the dependencies
5. run `node app.js` to launch the experiment
6. if your experiment is using a mongo database, open a new screen window (see below) and run `node store.js`

Picking ports
=============

The only ports on `rxdhawkins.me` that are publicly accessible to run experiments are 8880 - 8889; the others are blocked by a firewall. If you try to launch on a port and get an error saying the port is already in use, that either means you have an instance of your experiment already running on that port (maybe in another screen window) or someone else is running their experiment on that port, in which case you should pick another one. let me know if all 10 ports are unavailable.

GNU Screen
==========

+ call `screen -S blahblah` to start a new screen session with the name blahblah
+ inside the session, use these commands to navigate
  + open new window: "action" key + C 
  + go to next window: "action" key + N
  + go to previous window: "action" key + P
  + detach: type "screen -d"
+ to reopen old screen, type "screen -rx" 

save this in homefolder as `.screenrc` for nice features:

```
# the following two lines give a two-line status, with the current window highlighted
hardstatus alwayslastline
hardstatus string '%{= kG}[%{G}%H%? %1`%?%{g}][%= %{= kw}%-w%{+b yk} %n*%t%?(%u)%? %{-}%+w %=%{g}][%{B}%m/%d %{W}%C%A%{g}]'

# huge scrollback buffer
defscrollback 5000

# no welcome message
startup_message off

# 256 colors
term screen-256color
attrcolor b ".I"
termcapinfo xterm 'Co#256:AB=\E[48;5;%dm:AF=\E[38;5;%dm'
defbce on

# mouse tracking allows to switch region focus by clicking
mousetrack on

escape ^||
# this changes "action" key to 'option+c' (by default it is control+a)
bindkey "^[c" command
```