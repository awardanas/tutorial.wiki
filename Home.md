Welcome to the awardanas tutorial wiki!

======== Menggeser Layar Keatas 280px di Monitor All-in One yang rusak ===============

untuk mengatasi layar rusak di linux mint

cari informasi resolusinya dulu dan cari tau nama monitornya, dalam kasus ini nama monitornya EDP-1 karna PC all in one ( umumnya namanya itu )<br>
`xrandr`

perintah dasar <br>
`xrandr --output <nama_layar> --fb <resolusi_virtual> --panning <resolusi_virtual>+<offset_horizontal>+<offset_vertikal>`

`xrandr --output eDP-1 --fb 2560x1440 --panning 2560x1440+0+360`

untuk merubahnya seperti semula <br>
`xrandr --output <nama_layar> --auto`