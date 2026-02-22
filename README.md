# my_bash
Install your desired font from nrd-fonts web site then apply these commands:
mkdir -p ~/.local/share/fonts/fira_code
mv ~/Downloads/FiraCode*.ttf ~/.local/share/fonts/fira_code/
fc-cache -fv

1. Install the latest Starship version on your machine:

   sudo curl -sS https://starship.rs/install.sh | sh

2. Create the Starship configuration file at this path:

   ~/.config/starship/starship.toml

   Add the following content to the created file:

   add_newline = false

   format = "$directory$git_branch$git_status$character"

   [character]
   success_symbol = "[>](bold #00aa00)"
   error_symbol   = "[>](bold #00aa00)"

   [directory]
   truncation_length = 0
   truncate_to_repo  = false
   style             = "bold #00aa00"
   format            = " $path "

   [git_branch]
   symbol = " "
   style  = "bold #00aa00"

   [python]
   disabled = true

3. Update your ~/.bashrc file by adding these lines at the end:

   export STARSHIP_CONFIG="$HOME/.config/starship/starship.toml"
   eval "$(starship init bash)"

4. Apply the changes by running:

   source ~/.bashrc

