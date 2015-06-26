# r/WebDev Developer Environment Setup

This document identifies the software components that need to be installed to
run and develop Collabor8 on an OS X machine.

## Install Xcode
Either install full Xcode via the App store or just the command line tools, using the following command:
`$ xcode-select --install`

If you got XCode from the app store, then start it up to accept the license

## Install Postgresql
The simplest thing to do is download the app, and start it. 
Note: You will need to launch the app every time you login unless you set the app to load automatically

http://postgresapp.com/

Add the following to your `.bash_login`
```
export PATH="$HOME/bin:$HOME/.rvm/bin:/Applications/Postgres93.app/Contents/MacOS/bin:$PATH"
```