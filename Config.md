## Config (igirst.cfg)
The config file holds a lot of variables for settings, and was holding a lot of comments making it huge, I've moved most of those comments to here.

### 7z Support
> If ROM name is correct in 7z file(s), but 7z filename is incorrect, IGIR will fix on COPY/MOVE\
If ROM name is incorrect in 7z file(s) IGIR will report it 'unused'\
Extracts 'unused' 7z files, IGIR handles extracted file(s), 7z repack matched & IGIR final report\
Files remaining in INPUT or BACKUP on completion are unmatched/unused
>
>Requirements\
1: 7z **MUST** be present on your system and the command or binary set in `_7z_command=""` \
2: Only works with MOVE currently(COPY is a big can of worms I *may* attempt, but not sure it even has a use case)\
3: If system INPUT and OUTPUT paths are equal, `clean --clean-backup` **MUST** be set in Additional Commands
>
>If system INPUT and OUTPUT paths are NOT equal, `clean --clean-backup` is not required\
Any requirement above not met and 7z will silently be skipped and your files left as IGIR leaves them

### DAT Files
>If using a wildcard, you may want to ensure only 1 DAT exists for the system unless purposely using multiple\
Use `"<path>/<filename>".<ext>` if replacing DAT source with a single file\
Leave the parentheses in place for DAT Filename variable creation\
`$dat_filename` for full dat name or `$dat_filename_no_parentheses` for a stripped version

### Output Directory for COPY
>You may want to use a different directory than you do for IGIR's MOVE\
such as for copying ROMs to the folder structure RomM uses with IGIR's `Link` option\
or to an SD card for a retro handheld, or other use case

### Output Directory for MOVE
>You may want to use a different directory than you do for IGIR's COPY\
such as using the same output as input for maintaining your existing collection

### Report Filename
>This can be set to whatever path and naming scheme you want to use\
DAT filename varibles are dynamically created by IGIR Shell Tools based on the DAT used\
`$dat_filename` for full dat name or `$dat_filename_no_parentheses` for a stripped version

### Additional IGIR Commands
>If using clean with `--clean-backup`, you may use input/output variables\
eg; `clean --clean-backup $_2600_output_move/../backup` moves 'unused' to a 'backup' directory 1 level up from 'output_move'