### EWW Documentation website  
https://elkowar.github.io/eww/

### Install rustup  
`curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`

### Extra package needed (not recorded until build failed)  
`sudo apt install -y libglib-2.0-0`  
`sudo apt install -y libgobject-2.0-0`  
`sudo apt install pkg-config`  
`sudo apt install libdbusmenu-glib-dev`  
`sudo apt install libdbusmenu-gtk3-dev`  

### Build  
`git clone https://github.com/elkowar/eww.git`  
`cd eww/`  
`cargo build --release --no-default-features --features x11`  