# Ubuntu/Debian (clean box)

    sudo apt-get update
    sudo apt-get install build-essential libssl-dev git
    git clone https://github.com/giltene/wrk2.git
    cd wrk2
    make
    # move the executable to somewhere in your PATH
    sudo cp wrk /usr/local/bin

Installs the build tools, open ssl dev libs (including headers), and git. Then uses git to download wrk and build.

# CentOS / RedHat / Fedora

    sudo  yum groupinstall 'Development Tools'
    sudo yum install  openssl-devel
    sudo yum install  git
    git clone https://github.com/giltene/wrk2.git
    cd wrk2
    make
    # move the executable to somewhere in your PATH
    sudo cp wrk /somewhere/in/your/PATH

Installs the build tools, open ssl dev libs (including headers), and git. Then uses git to download wrk and build.