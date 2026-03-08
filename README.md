# 参考に
https://zenn.dev/kathmandu/articles/1b7f4a603adf2d

- PC 初期化

```
defaults write -g com.apple.mouse.scaling 5
defaults write -g com.apple.trackpad.scaling 5
defaults write -g KeyRepeat -int 1
defaults write -g InitialKeyRepeat -int12 

# 1. Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(brew shellenv zsh)"' >> ~/.zprofile
source ~/.zprofile

# 2. mise（多言語バージョン管理）
brew install mise
mise use --global node@24

# 3. GitHub CLI
brew install gh
gh auth login # OpenClaw専用のGitHubアカウントを使用

# 4. OpenClaw 本体
curl -fsSL https://openclaw.ai/install.sh | bash

# 5. Claude Code
curl -fsSL https://claude.ai/install.sh | bash

# 6. brew install --cask google-chrome tailscale iterm2 

# 7 tailscaleログイン

# 7 mise use -g tmux

# 8. セキュリティ>フルディスクアクセス> iterms2

sudo systemsetup -setremote login on
```
