# Package backup for pacman(package manager for Arch Linux)
## Usage
### Backup
```bash
cd path_to_this_repository
./package-backup.sh path_to_your_backup
```

### Restore
```bash
cd path_to_your_backup
pacman -S --needed `cat main.plst`
aura -A --needed `cat aur.plst`
#you can see abs package. build it yourself.
cat abs.plst
```

## Q&A
### How do I adjust my abs group name?
you can modify backup script about abs group
```bash
#line 20
pacman -Qqg | grep '^user ' <- here  ...  > abs.plst
```