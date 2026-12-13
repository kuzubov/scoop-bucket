# Scoop bucket for Farmchestra

[Scoop](https://scoop.sh) manifests for [Farmchestra](https://github.com/kuzubov/farmchestra), the free,
open-source manager for 3D printer farms.

```powershell
scoop bucket add farmchestra https://github.com/kuzubov/scoop-bucket
scoop install farmchestra/farmchestra
```

Start **Farmchestra** from the Start menu (the tray program starts the server), then open
http://localhost:8080. Settings and data (`config.yaml`, `data`) are kept in Scoop's persist folder, so
`scoop update farmchestra` keeps them. Updating stops the running tray and server first.

The manifests point to the official release files on GitHub and check them by SHA-256.
