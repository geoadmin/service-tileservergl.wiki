**[DRAFT] - THIS PAGE IS UNDER DEVELOPMENT!**

# Generating Sprites using Mapbox Spritezero

For a description what sprites are see: [https://www.mapbox.com/help/define-sprite/](https://www.mapbox.com/help/define-sprite/)


## Getting the Tools

Mapbox provides an open source tool with CLI to generate sprites from SVG files.

See: [https://github.com/mapbox/spritezero-cli](https://github.com/mapbox/spritezero-cli)


Check, if `spritezero` is already installed on your Linux instance:

```bash
$ spritezero
```

Install `spritezero` if needed:

```bash
$ npm install -g @mapbox/spritezero-cli
```

or

```bash
$ sudo npm install -g @mapbox/spritezero-cli
```

If `npm` is missing, ask your "admin"... ;)


## Generating the sprites

All icons used on the maps on the tile server will be combined in just one single sprite file.

Create the following path in your home directory of your Linux instance:

```bash
$ mkdir -p vib2d/icons/svg
```

Copy all the SVG icon files to be putted in the sprite file to the following BGDI scratch folder:

```
file:\\v0t0020a.adr.admin.ch\kogis\igeb\BGDI\bgdiscratch\vib2d\icons\svg
```

Start a PuTTY session on `data-1.dev.lt.admin.ch` and copy the SVG icons from the scratch folder to your Linux instance (example user@ip, path: youser@192.168.1.123, ~/vib2d/icons/svg):

```bash
$ scp -r /var/local/scratch/vib2d/icons/svg youser@192.168.1.123:/home/youser/vib2d/icons/svg
```

*to be continued...*
