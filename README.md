# Yolk updates

The Yolk app reads this repository when you tap "Şimdi güncelle" in its settings.

- `version.txt`: number of the newest version
- `update.yolk`: the signed update. Yolk refuses it if it was changed after signing.
- `Yolk.apk`: the full app, for a first install

The first two files must stay on the `main` branch, and the repository must stay public.
