# Flatpak

For installing apps from https://flathub.org/:

Also see https://flathub.org/setup/Ubuntu

Setup Flatpak with:

```bash
# Install Flatpak:
sudo apt install flatpak

# Add the Flathub repository:
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Manage Flatpak apps mainly with these commands:

```bash
# See installed Flatpak apps
flatpak list

# Search for an app
flatpak search <name>

# Install an app
flatpak install flathub <app-id>

# Run an app
flatpak run <app-id>

# Update all Flatpak apps and runtimes
flatpak update

# Remove an app
flatpak uninstall <app-id>

# Remove unused runtimes
flatpak uninstall --unused

# Show details about an installed app
flatpak info <app-id>
```

To see the exact application IDs:

```bash
flatpak list --app
flatpak list --app | grep -i firefox
```

For example:

```bash
# Installing Firefox:
flatpak install flathub org.mozilla.firefox
flatpak run org.mozilla.firefox

# Resetting all custom changes:
flatpak override --user --reset org.mozilla.firefox
flatpak info --show-permissions org.mozilla.firefox

# Removing Firefox:
flatpak kill org.mozilla.firefox  # stop firefox
flatpak uninstall --delete-data org.mozilla.firefox
flatpak uninstall --unused  # Remove all unused applications
ls -la ~/.var/app/org.mozilla.firefox
```

If something does not work right away, try rebooting your PC.
