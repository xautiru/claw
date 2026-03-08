# 参考に
https://zenn.dev/kathmandu/articles/1b7f4a603adf2d

# claw 用PC 初期化
```
# 1. Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(brew shellenv zsh)"' >> ~/.zprofile
source ~/.zprofile

# 2. brew でもろもろインストール 
brew install --cask google-chrome tailscale iterm2 

# 3 tailscaleログイン+有効化

# 4. セキュリティ>フルディスクアクセス> iterms2

# 5. 一般>共有>リモートログイン ssh ユーザー名@tailscaleIPで接続できる
sudo systemsetup -setremote login on

# 6. 一般>共有>リモートマネジメント
sudo /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -deactivate -configure -access -on

# 7. tailscale 経由でしかリモートマネジメントできないように
```
sudo vim /etc/pf.conf
```
/etc/pf.conf
```
pass in quick proto tcp from 100.64.0.0/10 to any port 5900
block in proto tcp to any port 5900
```
```
sudo pfctl -f /etc/pf.conf
sudo pfctl -e
```

# リモートPCでリモート接続+SSHで変更 
画面共有アプリでtailscaleIPを指定

```
defaults write -g com.apple.mouse.scaling 5
defaults write -g com.apple.trackpad.scaling 5
defaults write -g KeyRepeat -int 1
defaults write -g InitialKeyRepeat -int12 

# 1. mise
curl https://mise.run | sh

exec $SHELL -l
mise use -g node@24 tmux

# 3. GitHub CLI
brew install gh
gh auth login # OpenClaw専用のGitHubアカウントを使用

# 4. OpenClaw 本体
curl -fsSL https://openclaw.ai/install.sh | bash
```
