## Install (bash)

```bash
cd ~;
mkdir -p repos;
git clone git@github.com:ephjos/dotfiles.git ~/repos/dotfiles;
source ~/repos/dotfiles/.config/.aliasrc;
dots checkout -- .;
reload;
```

## For Mac (manual)


- Install homebrew
  - `brew install nodejs python3 git git-lfs entr`
  - `pip3 install neovim`
  - `brew install coreutils findutils gnu-tar gnu-sed gawk gnutls gnu-indent gnu-getopt grep`
    - https://apple.stackexchange.com/a/69332
- Checkout dotfiles repo
  - Follow above steps
- Open 10 workspaces
- Settings -> Trackpad -> Scroll & Zoom -> Natural scrolling
- Settings -> Keyboard
  - Key repeat rate -> Fast
  - Delay until repeat -> Short
- Settings -> Keyboard -> Keyboard Shortcuts -> Modifier Keys
  - Control -> Command
  - Option -> Control
  - Command -> Option
  - For Kinesis:
    - Control -> Command
    - Option -> Option
    - Command -> Control
- Settings -> Keyboard -> Keyboard Shortcuts -> Mission Control
  - Enable all "Switch to Desktop N"
- Settings -> Mission Control
  - Disable "Automatically rearrange Spaces based on most recent use"
- Install Chrome
  - Install lastpass
  - Install adblock
- Install iterm2
  - iTerm2 -> Settings -> Keys -> Remap Modifiers
    - Left and Right Command -> Control
- Install Tiles
  - Set to run on startup
- ssh keys
  - Github
  - VMs
