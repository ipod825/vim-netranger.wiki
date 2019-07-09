```bash
#!/bin/bash 

# If using pyenv, you need to temporarily select system python version
# Comment the following line if you don't use pyenv
pyenv shell system

# Install dependencies
sudo apt-get install -y liblua5.1-dev luajit libluajit-5.1 python-dev ruby-dev libperl-dev libncurses5-dev libatk1.0-dev libx11-dev libxpm-dev libxt-dev

# (optional) clean old version, you don't need to do this if you install vim in specific path using --prefix flag
# sudo rm -rf /usr/local/share/vim /usr/bin/vim

git clone --depth 1 https://github.com/vim/vim ~/vimproeject
cd ~/vimproeject
cd src
make distclean
cd ..

./configure \
--prefix=$HOME/opt/vim \    # (specify path to install vim)
--enable-multibyte \
--enable-perlinterp=dynamic \
--enable-rubyinterp=dynamic \
--with-ruby-command=/usr/bin/ruby \
--enable-pythoninterp=dynamic \
--with-python-config-dir=/usr/lib/python2.7/config-x86_64-linux-gnu \
--enable-python3interp \
--with-python3-config-dir=/usr/lib/python3.6/config-3.6m-x86_64-linux-gnu \
--enable-luainterp \
--with-luajit \
--enable-cscope \
--enable-gui=auto \
--with-features=huge \
--with-x \
--enable-fontset \
--enable-largefile \
--disable-netbeans \
--with-compiledby="yourname" \
--enable-fail-if-missing

make -j 9 && make install
```