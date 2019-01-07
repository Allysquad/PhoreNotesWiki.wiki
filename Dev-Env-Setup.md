This is a page to document the initial setup of the dev environment.

LINUX INSTALL NOTES
Install dependencies
You need to have gcc and git installed to compile and run the daemon.

sudo apt-get update
sudo apt-get install build-essential git -y
Install Go 1.9 or greater
wget https://storage.googleapis.com/golang/go1.9.1.linux-amd64.tar.gz
sudo tar -zxvf  go1.9.1.linux-amd64.tar.gz -C /usr/local/
Setup Go
Create a directory to store all your Go projects (below we just put the directory in our home directory but you can use any directory you want).

mkdir go
Set that directory as your go path:

Edit .profile in your home directory and append the following to the end of the file (if you used a different go directory make sure to change it below):

export GOPATH=$HOME/go
export PATH=$PATH:/usr/local/go/bin
Then run:

source ~/.profile
Go should now be installed.

Install openbazaar-go
go get github.com/phoreproject/openbazaar-go
It will put the source code in $GOPATH/src/github.com/phoreproject/openbazaar-go

alli@allipc:~/go/src/github.com/phoreproject/openbazaar-go$ git submodule update --recursive
Submodule path 'vendor/github.com/phoreproject/btcd': checked out '45bd0b2acd0c1e40654e20b772a579007a32cacc'
Submodule path 'vendor/github.com/phoreproject/btcutil': checked out '49c0dc73329bd362941232efdd62065817c5c3f0'
Submodule path 'vendor/github.com/phoreproject/btcwallet': checked out '33f0a04fe5aca33ba5d0c2152733580b2df8836b'
Submodule path 'vendor/github.com/phoreproject/spvwallet': checked out '075cce8df0f536acc07c25dd1275775c55d587ba'
Submodule path 'vendor/github.com/phoreproject/wallet-interface': checked out '5d298be53cb82503253965ac47565bd861629b2c'

To compile and run the source:

cd $GOPATH/src/github.com/phoreproject/openbazaar-go
go run openbazaard.go start