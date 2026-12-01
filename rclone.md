# RCLONE
> Used to clone file to google drive or vice-versa

### To sync the local file location to the google drive's `college` folder
```bash
rclone sync '/data/Manas/College/' gdrive:college
```

### To sync the folder and showing the progress of it
```bash
rclone sync '/data/Manas/College/' gdrive:college --progress
```

### To check if there are any problem IF we sync the file to google drive
```bash
rclone sync '/data/Manas/College/' gdrive:college --dry-run
```
### To exclude
```bash
--exclude ".venv/"
```

### Format of rclone
```bash
rclone sync SOURCE DESTINATION
```
