## Install fish 
`sudo apt install fish`

## Run fish by default
`echo /usr/local/bin/fish | sudo tee -a /etc/shells`
`chsh -s /usr/bin/fish`

## Configuration
### Theme
add .theme file into .config/fish/themes/  
https://github.com/rose-pine/fish

add the line into .config/fish/config.fish  
`fish_config theme choose "Rosé Pine Moon"`

### Disable welcome message  
`set fish_greeting`