**If you would like to build the .deb file, Enter this code in your terminal:**<br><br>
`wget -O "${HOME}/Desktop/build-decal-converter.sh" "https://raw.githubusercontent.com/Justme488/build-decal-converter/main/build-decal-converter.sh" && chmod u+x "${HOME}/Desktop/build-decal-converter.sh" && sh "${HOME}/Desktop/build-decal-converter.sh"`<br><br>
**If you would like to completely remove Decal Converter, Enter this code in your terminal:**<br><br>
`sudo apt-get remove decal-converter -y`<br>
`sudo rm -rf "/usr/share/decal-converter"`<br><br><br>

**How To Uninstall Dependencies (If you don't need them)**<br>
**Uninstall imagemagick**<br>
`sudo apt-get remove imagemagick* -y`<br><br>
**Uninstall potrace**<br>
`sudo apt-get remove potrace* -y`<br><br>
**Uninstall pngquant**<br>
`sudo apt-get remove pngquant* -y`