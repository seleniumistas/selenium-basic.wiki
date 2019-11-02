# Configuring Selenium for Python 3 in a Mac machine

Mac computers come with Python 2.7 which is [set to retire in January 1st, 2020](https://pythonclock.org). Unfortunately that's the Python version that comes by default and to code with Python 3 Mac users are forced to implement different workarounds to avoid the use of Python 2.

The following procedure is a very well organized way to work with different Python versions in Mac and and get all dependencies updated accordingly.

## Install `brew` in your `/usr/local` folder

### Requirements

- A 64-bit Intel CPU
- macOS High Sierra (10.13) (or higher)
- Command Line Tools (CLT) for Xcode: `xcode-select --install`

### Install `brew`

- Open a Terminal
- Run: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

## Install `pyenv` using `brew`

```bash
brew install pyenv
```

## Add `pyenv init` to the shell:

```bash
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
```

## Reload the shell:

```bash
source ~/.bash_profile
```

## Install Python version you need (e.g. 3.7.4):

```bash
pyenv install 3.7.4
```

## Set the default Python version via `pyenv`:

```bash
pyenv global 3.7.4
```

## Check the default Python version:

```bash
pyenv version
```

## Create a virtual environment using `virtualenv`

Make sure you have `virtualenv` installed:

```bash
pip install virtualenv
```

Go to your project folder and make a new environment:

```bash
virtualenv ./env
source env/bin/activate
```

## Install Selenium bindings

```bash
pip install selenium
```

## Sources
- https://treehouse.github.io/installation-guides/mac/homebrew
- https://opensource.com/article/19/5/python-3-default-mac