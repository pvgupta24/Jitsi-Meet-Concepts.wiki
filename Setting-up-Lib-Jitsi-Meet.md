# Instructions for setting up Lib Jitsi Meet

Lib-Jitsi-Meet's source code is hosted on [GitHub](https://github.com/). For its installation, you need to install [git](https://git-scm.com/) in your local machine and have an account on [GitHub](https://github.com/).

The following are the steps to set up Lib Jitsi Meet on Linux. The same instructions can be followed for other operating systems with minor changes.

1. Fork the lib-jitsi-meet GitHub repository from [here](https://github.com/jitsi/lib-jitsi-meet).
2. Lets say, you want the lib-jitsi-meet repository in the path _~/workspace/lib-jitsi-meet_ in your local machine. Make a directory called _workspace_ using the terminal by typing `cd` to go into the home directory and then typing `mkdir workspace` to create a directory called _workspace_. Then type `cd workspace` to go into the _workspace_ directory.
3. Clone your forked lib-jitsi-meet GitHub repository by running `git clone <lib_jitsi_meet_fork_uri>`, where <lib_jitsi_meet_fork_uri> is the uri needed to clone this repository.
4. Install [nodejs](https://nodejs.org/en/) and [npm](https://www.npmjs.com/) by typing `sudo apt-get install nodejs` and `sudo apt-get install npm` in terminal.
5. Enter _~workspace/lib-jitsi-meet_ and run `npm install`. 
6. You can make a small change in the code to see if you are correctly using your own version. Let’s edit _Chatroom.js_ in _lib-jtisi-meet/modules/xmpp/_. On line 942 (may vary), we can do something like:

```JavaScript
if (txt) {

    const realTxt = txt + ' and this is my first change!';

    if (type === 'chat') {
        this.eventEmitter.emit(XMPPEvents.PRIVATE_MESSAGE_RECEIVED,
            from, nick, realTxt, this.myroomjid, stamp);
    } else if (type === 'groupchat') {
        this.eventEmitter.emit(XMPPEvents.MESSAGE_RECEIVED,
            from, nick, realTxt, this.myroomjid, stamp);
    }
}
```

