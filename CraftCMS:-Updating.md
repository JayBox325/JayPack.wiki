## Check for updates

If Craft was successfully installed simply run the following command from within the `/build` directory to check for any available updates to CraftCMS or any installed plugins.
```
./craft update
```

## Installing updates
If there are updates available, run the following command to fetch and install the updates.
```
./craft update all
```

## Troubleshooting
Sometimes I have had my initial update check command return a `Craft isn’t installed yet!` error. To resolve this, re-run the `./craft setup` command. It shouldn't break anything because it will find Craft has been setup previously.