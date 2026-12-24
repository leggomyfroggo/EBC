# EBC

<img src="images/readme_header.jpg" height="600">

The Egg Boy Color is a Game Boy Color small enough to fit on a keychain.

# Current Status: BETA
Build at your own risk. I am the only person who has built one so far, and while the production files are near complete, there is a chance that it will not work for you.

Status will move to RC(release candidate) if and when multiple other people build one successfully.

# Attribution
Before getting to the build, it's important to provide attribution to the other project(s) that have in part gone into the Egg Boy Color.
- **[Gekkio/gekkio-kicad-libs](https://github.com/Gekkio/gekkio-kicad-libs)**: The EBC incorporates several of Gekkio's excellent kicad symbols and footprints, including for the CPU, RAM(modified), link port, and cartridge connector. Huge thanks to Gekkio for making these available for others to use!

# License
The Egg Boy Color and associated files are licensed under a CC BY-NC-ND 4.0 license. In short, this means:
- If you share the files, you must provide attribution.
- Commercial uses are not allowed without permission, i.e. production and sale of Egg Boy Colors or parts for profit is not allowed.
- You are free to modify these files for your own private use, but you are not allowed to distribute modified files.
Full license is linked at the bottom of this document.

# Disclaimer/Warning/For the love of God, read this
The Egg Boy is not an easy project, nor is it a professional product, and as such there are some things to keep in mind as you consider building one.

Assembly of the Egg Boy requires intermediate-advanced skills in soldering and electronics tinkering, including:
- Desoldering/soldering of large ICs
- Desoldering of through hole parts
- Soldering of small surface mount components, down to 0402
- Soldering of leadless ICs
- Proficiency with a multimeter for troubleshooting and validation

This is in no way a project for beginners, and if you don't have experience with the above, I highly recommend starting smaller -- solder practice kits are cheap and easily available.

Along with needing the requisite skills, there is a very real possibility that you will irreparably damage either your donor Game Boy Color, or the resulting Egg Boy. Even the most skilled among us make mistakes, but it's important to keep in mind your own limits to avoid heartache and sorrow.

I am in no way a professional electrical engineer. All of my skills are self taught, or learned from other members of the modding community. While I have taken common sense measures to ensure that the Egg Boy is functional and safe, I can not guarantee that each and every decision made is correct. Build at your own discretion.

In summary, build at your own risk. I am not liable for any damage or injury caused by your insatiable need to build a Game Boy named after a pre-tadpole.

# Navigating this Repo
- The files you will need to produce the Egg Boy Color parts are located in the `production_files` folder.
  - Files for each major piece are located in their own subfolders.
  - In general, production files are named according to the name of the part plus a 6 digit date code indicating the date of release.
    - PCB versions are the exception to this rule, and are labeled according to the board revision, e.g. X2, 01, 02, etc
  - Production files for old parts are located in those parts' respective `archive` folders.
  - The latest versions of each part will be guaranteed to work with one another. I only recommend downloading archived versions if you really know what you're doing.
- An interactive BOM is available in the `ibom` folder. iBOMs for different PCB revisions are in their own subfolders. Select the iBOM version that matches your PCB.

# Bill of Materials(BOM)
Below is the breakdown of all materials you will need to build a Egg Boy Color.

## Build Components
- **CGB uCart:** The EBC uses the CGB uCart standard for cartridges. While the cartridges aren't technically part of the EBC build, it's useless without at least one.
  - [CGB uCart repo](https://github.com/leggomyfroggo/CGBuCart)
  - NOTE: There are MBC3 and MBC5 designs for CGB uCarts, which covers most games. Production files for those are coming soon -- **license for initial designs will be fully non-commercial, no exceptions.**
- **PCB:** The EBC uses a fully custom PCB designed to fit within the custom shell while still using many of the original GBC components. The following board parameters are **required** or highly recommended, all other paremeters(color, etc) are up to you:
  - **Layers:** 4-layer
  - **Thickness:** 0.8mm
  - **Surface finish:** HASL, ENIG, etc.
- **Shell:** The shell for the Egg Boy Color is a fully custom design, designed specifically for CNC machining -- resin 3D printing should work, but is untested. Tested and verified materials are below, but all orders are at your own risk:
  - Verified CNC materials: Aluminum
- **Screws:** The shell is designed to be put together using 2 x M1.6 6mm and 2 x M1.2 4mm screws.
  - 2 x M1.6 by 6mm machine screws
  - 2 x M1.2 by 4mm machine screws
- **Buttons:** The Egg Boy Color uses custom buttons that have been designed for CNC machining. Resin printing should also work, but is untested. The current buttons require membranes, but a membrane-less design is in the works.
  - Verified CNC materials: Aluminum, PC, Delrin/Acetal
- **Membranes:** Membranes are custom designed, and are intended to be cast/molded from 60A silicone. A possible alternative is FDM printing from TPU, but this is untested
  - [**Order from FroggoCustoms**](https://froggocustoms.com/) - coming soon
- **Screen:** Youritech ET015SQ05 1.54" 320x320 LCD display
  - [Order from Youritech](https://youritech-online.com/products/1-54-inch-320x320-square-lcd-24pin-spi-4-interface-full-view-angle-tft-lcd-display?_pos=2&_sid=3bbec8eb2&_ss=r)
- **Screen Lens:** The Egg Boy Color makes use of a custom designed glass screen lens. Suggested suppliers:
  - [**Order from FroggoCustoms**](https://froggocustoms.com/) - coming soon
  - Alibaba, requires obtaining quote with technical drawings
- **Battery:** The Egg Boy Color is designed to make use of a 402030 lipo battery with a Molex Pico-EZmate 2-pin 1.2mm pitch connector.

  NOTE: LiPo batteries can be dangerous if mishandled. NEVER use unprotected cells.

## Shell Ordering Notes
### CNC Machining
- For both front and back shells, be sure to include the technical drawings(WIP), request tapped holes, and select 0.1mm as the tightest tolerance.

## PCB Components
- **Harvested GBC Parts:** You will need a donor GBC of revision CPU-05 or earlier -- CPU-06 revisions will NOT work -- that retains the following components in working order:
  - CPU
  - RAM
- **New parts:** The full BOM for the Egg Boy Color be found in the repo, `bom.xlsx`. All non-Game Boy parts can be found in the shared Mouser cart below, and for that reason is the preferred vendor.
  - [Mouser Shared Project(TODO)](https://www.mouser.com/)
  - [DigiKey Shared Project(TODO)](https://www.digikey.com/)

<p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/leggomyfroggo/EBC/">Egg Boy Color</a> by <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://github.com/leggomyfroggo">Chris Hackmann</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-nd/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">CC BY-NC-ND 4.0<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/nc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/nd.svg?ref=chooser-v1" alt=""></a></p>
