On 2017-12-14 we fixed a bug causing all duplicity [S3] backups to use a fixed, incorrect passphrase.

If you have an installation of aenigma with S3 backups enabled from before such date, please:

1. **Update aenigma** [see project front page for instructions] and make sure you copy your backups passphrase to a safe place when prompted to do so, as always.
2. **Manually run a backup** as root with `bash openspace42/tools/aenigma-backup`
3. **Log in to your S3 file storage server** and check you have a directory called "aenigma" inside the S3 root directory.

You're done. Now your aenigma install is safely backed up and correctly encrypted with your actual passphrase.

You can now remove all files with filename starting with `duplicity-` **in the root of your S3 server**, do not touch anything inside the newly created "aenigma" directory as that contains your new, correctly encrypted backups.

If you need to restore a backup from S3 that was made prior to 2017-12-14 you can now run the `openspace42/tools/aenigma-restore-old` script that will restore any old, incorrectly encrypted backups you might have from before this date. As soon as you've done this, please follow the above steps.

Thank you and sorry for the mistake.