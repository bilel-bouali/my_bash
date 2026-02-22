# my_bash

1-install latest starship version in your machine using this command
sudo curl -sS https://starship.rs/install.sh | sh

2-create ~/.config/starship/starship.toml and add this contenent to it:

add_newline = false

format = "$directory$git_branch$git_status$character"

[character]
success_symbol = "[>](bold #00aa00)"
error_symbol = "[>](bold #00aa00)"

[directory]
truncation_length = 0
truncate_to_repo = false
style = "bold #00aa00"
format = "[ $path ]($style)"

[git_branch]
symbol = " "
style = "bold #00aa00"

[python]
disabled = true

3-In your ~/.bashrc, add these two lines at the end of the file

export STARSHIP_CONFIG="$HOME/.config/starship/starship.toml"
eval "$(starship init bash)"

4- source the .bashrc file
source ~/.bashrc
