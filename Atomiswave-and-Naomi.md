## Atomiswave/Naomi BIOS

### BIOS Instructions

Download the Mame BIOS pack. Place the following BIOS files in:

`/home/pigaming/RetroArena/BIOS/dc`

* airlbios.zip
* awbios.zip
* f355bios.zip
* f355dlx.zip
* hod2bios.zip
* naomi.zip

### BIOS Selector
The emulator allows you to select the appropriate BIOS via RetroArch RGUI `Options` -> `Region`. The default region is `USA`. You can also select `Japan` and `Europe` which is actually the Export BIOS.

RetroArch allows you to save per ROM setting by selecting the name of the ROM in `Options` menu (hint: it's the top first option).

The following Mame ROMS must use `Japan` as the Region in Options menu.
* ausfache
* azumanga
* bdrdown
* chocomk
* cvsgd
* derbyoc
* derbyoc2
* dybb99
* dybbnao
* ggram2
* ggxxac
* ggxxrl
* ggxxrlo
* ggxxsla
* ikaruga
* inunoos
* jingystm
* kurucham
* lupinsho
* luptype
* mamonoro
* marstv
* mbaa
* mbaao
* meltyb
* meltybld
* meltyblo
* meltybo
* moeru
* psyvar2
* qmegamis
* quizqgd
* radirgy
* radirgyn
* radirgyo
* rhytngk
* senko
* senkoo
* shangril
* shikgam2
* sl2007
* ss2005
* ss2005o
* starseek
* suchie3
* takoron
* tduno
* tetkiwam
* trgheart
* trghearto
* trizeal
* undefeat
* usagiym
* zunou

### Reipack
If you'd like to skip all of the steps required to make a rom work, then you can opt to use the Reipack. Details are inside the ZIP file linked below.

https://github.com/Retro-Arena/RetroArena-Bins/raw/master/odroid-xu4/Reipack.zip

## Atomiswave/Naomi Roms

### Rom Formats

Mame roms (0.198 and above) are now supported after updating the core from binary or source. Direct loading of BIN/DAT files are supported and use the same BIOS selection as described above.

Place your `.bin`, `.dat`, or `.zip` files in:

`/home/pigaming/RetroArena/roms/naomi` for Naomi 

And

`/home/pigaming/RetroArena/roms/atomiswave` for Atomiswave

If you prefer not to split your roms between Naomi and Atomiswave, either folder will work and launch the game without issue.

## Error Codes

If you get an error code during boot, you will need to enter TEST mode. To do this, go to RetroArch RGUI then `Options` and enable `Allow Naomi service buttons`. You can enter TEST mode via L3 button and R3 to cycle thru menu items.

### ERROR 02

Display: THIS GAME IS NOT ACCEPTABLE BY MAIN BOARD.

Resolution: The game isn't compatible with the USA BIOS, Select `Japan` as the Region in RetroArch RGUI Options.

### CAUTION 51

Display: GAME ASSIGNMENTS ARE INCORRECT. SET CORRECTLY IN SYSTEM ASSIGNMENTS OF TEST MODE.

Resolution: Enter TEST mode. Go to `System Assignments` -> `Cabinet Type` -> `1Player(s)`

### CAUTION 54

Display: GAME ASSIGNMENTS ARE INCORRECT. SET CORRECTLY IN SYSTEM ASSIGNMENTS OF TEST MODE.

Resolution: Enter TEST mode. Go to `System Assignments` -> `Monitor Type` -> `Vertical`. This will cause the game to display sideways, set the Screen Orientation to `Vertical` in RetroArch RGUI Options menu.

## Atomiswave/Naomi Compatibility List

The spreadsheet has been updated with BIN and Mame tabs. The BIN tab is outdated. The Mame tab has a list of roms to stay away from as they have issues.

[Click here](https://docs.google.com/spreadsheets/d/1DAFY-dUV4UgJVQ7_f3c-xo9gKSroeOID-f6rQksi0p0)