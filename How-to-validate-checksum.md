# AppImage

Use the following command line, replacing `<Sengi.AppImage>` with the proper binary name:

```
sha512sum -b <Sengi.AppImage> | cut -f1 -d\ | xxd -r -p | base64
```