# big-store

Big Store, the BigBashView store, is retired: it searched and showed native
packages through libpamac, which Pamac no longer ships. The store's code
remains in this repository's history.

The `big-store` package now keeps only its menu entry. Opening it tells that
Big Store was discontinued and that the new Pamac replaces it, naming Pamac as
the system menu shows it (read from Pamac's own menu entry, in the person's
language). Its **Remove Big Store** button opens Pamac's removal review for
`big-store`, which takes the icon out of the menu.

| Path | What |
|---|---|
| `big-store/usr/bin/big-store` | the notice, a small libadwaita window |
| `big-store/usr/share/applications/big-store.desktop` | the menu entry |
| `locale/` | the notice's translations, compiled when the package is built |

After editing the notice's text, refresh the template and the catalogs:

```bash
xgettext --language=Python --from-code=UTF-8 --add-location=file \
    --package-name=big-store -o locale/big-store.pot big-store/usr/bin/big-store
for po in locale/*.po; do msgmerge -q --update --backup=none --add-location=file "$po" locale/big-store.pot; done
```
