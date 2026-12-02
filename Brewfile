brew "fzf"
brew "fd"
brew "go"
brew "ripgrep"
brew "zoxide"
brew "tlrc"
brew "tmux"

brew "dockutil" if OS.mac?
brew "wl-clipboard" if OS.linux?

if OS.mac? && ENV["DOTFILES_GUI"] == "1"
  tap "boringbar/chest"
  cask "ghostty"
  cask "tinycast"
  cask "rectangle"
  cask "alt-tab"
  cask "boringbar/chest/chest"
  cask "maccy"
  cask "snipaste"
  cask "itsycal"
  cask "betterdisplay"
  cask "obsidian"
  cask "font-fira-code-nerd-font"
  cask "font-sauce-code-pro-nerd-font"
  cask "font-google-sans-code"
  cask "font-symbols-only-nerd-font"
end
