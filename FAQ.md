## General
### Is there anywhere more information about DBAHelper available?
Yes, it is. First, there is the documentation shipped with the software - which you will find either in the `doc/html/` subdirectory of the `dbahelper*.tar.gz` distribution – or in `/usr/share/doc/dbahelper` (for Debian/RPM packages). Additionally, there is an article available about the [RMan Framework](https://www.izzysoft.de/?topic=oracle;page=ifaqmaker;id=6), which gives you some more descriptive information about the usage of the stuff in the `rman/` subdirectory.

### Why aren't there any DBAHelper executables in the PATH?
You even installed from a (DEB/RPM) package, but still there is nothing from DBAHelper in the PATH - why so? And why the heck is everything installed where it is?

Let's put both questions together, and save to much techno-bubble: We cannot simply install everything in your `/usr/bin` directory since that would cause a real mess (forget about if all other progs would do so!). But somehow you are still right with the PATH question. While you _could_ try to simply add the `/usr/share/dbahelper` and `/usr/share/dbahelper/rman` directories to your PATH variable as a fast work-around, it is not guaranteed that this works in all cases. But soon, there will be central "hooks" implemented: with v0.2.6 comes the `rmanw` script to your `/usr/bin` directory, and you can call that like you did call `rman.sh` before – but from anywhere you are, since that directory is in the PATH environment. For the remaining scripts, there will be a similar central `dbah` command available as soon as possible.

## RMan Framework
### rman.sh crashes with "syntax error: operand expected "
If rman.sh crashes with a message like
```
  ./rman.sh: line 400: ·────────────────────────────────────────────────────────: syntax error: operand expected (error token is "·────────────────────────────────────────────────────────")
```
the cause is most likely that you added some kind of "greeting" in your `$ORACLE_HOME/sqlplus/admin/glogin.sql` script. In the above example, the corresponding lines have been
```
PROMPT ·────────────────────────────────────────────────────────
PROMPT | Hello &_USER! Welcome to &_CONNECT_IDENTIFIER.
PROMPT | You are connected &_PRIVILEGE
PROMPT ·────────────────────────────────────────────────────────
```
Since rman.sh in some places uses SQL*Plus to retrieve some database values, this additional (and unexpected) output interferes. At the moment, only the ` force_cleanup ` command is affected by this. Since you will use that only in rare conditions, the solution is to (temporarily) take those lines out of your `glogin.sql` file.

### What is Dryrun?
*DryRun* is a mode used with the `rman.sh` script by passing it the option `--dryrun`. In DryRun mode, no actions are performed – but the script shows you what it _would_ do if you omit that option. This is useful to check the behavior of the script under certain conditions (or with provided parameters/input) in a safe way, without the danger of eventual data destruction. Or if you don't trust the script :-/