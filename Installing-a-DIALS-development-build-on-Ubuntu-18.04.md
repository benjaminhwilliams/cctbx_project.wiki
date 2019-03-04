Unless otherwise stated, and in case later edits make it unclear, unqualified first person pronouns refer to [@benjaminhwilliams](https://github.com/benjaminhwilliams) (DIALS/Diamond Light Source).  Just in case you need someone to blame when these instructions don't work for you...

# The problem

Updates in one or two core packages common to most Linux distibutions mean that you will likely encounter a number of issues if you try to create a DIALS development build on newer Linux systems.  These problems have particularly come to the fore because Debian releases have latterly shipped with GCC version 6 or 7, which causes problems when trying to build GLib as part of the base install.  Specifically, the version of GLib that `bootstrap.py` downloads from the LBL CCI dependencies archive is 2.46, which raises warnings during the build.  Under GCC versions ≤ 5, these warnings were simply treated as such and did not cause any issue in the build.  Newer versions of GCC interpret the warnings as `Werror` (warning errors) and this causes the build to fall over.  All later stable releases of GLib resolve the issue that causes the warnings to be raised in the first place, so possible workarounds to get a working build are either to downgrade the system GCC or to introduce a more up-to-date GLib into the dependencies.

~~There appear also to be problems in various dependencies of wxPython, namely FreeType and Fontconfig (and possibly HarfBuzz?).  It's not clear why the old versions on the LBL CCI archive are no longer adequate, but an obvious solution is to get up-to-date versions of those packages too.~~

These issues were previously identified by [@ndevenish](https://github.com/ndevenish) and raised as [cctbx/cctbx_project issue #85](https://github.com/cctbx/cctbx_project/issues/85).  To quote from that issue,
>`fontconfig` also fails; `glibc` `2.25` included some new macro specifications which broke `fontconfig`. These were fixed [here](https://cgit.freedesktop.org/fontconfig/commit/?id=1ab5258f7c2abfafcd63a760ca08bf93591912da) - for `2.12.2`, released in March this year. We're still using `2.11.1` from 2014. This upgrade isn't so simple - there seems to have been an introduced build-time dependency on [gperf](https://www.gnu.org/software/gperf/), and we do some other patching so that would probably need to be updated.

# The stop-gap solution

In this fork, I have cooked `bootstrap.py` and various components of `libtbx/auto_build/` so as to build with the latest stable versions (as of 2018-06-18) of GLib, FreeType, Fontconfig and HarfBuzz.  These introduce various other dependency requirements that can be satisfied with some system-level installations.  More details are given below, but if you're in a hurry and just want a working build, this is what you need to do (this assumes a clean install of Ubuntu 18.04 and hasn't been tested on any other distribution):
1. Get the system-level dependencies (details of the why and wherefore are given below):
```
sudo apt-get install build-essential curl python python-pip libmount-dev \
  libpcre3-dev gperf zlib1g-dev pkg-config xorg-dev libgl1-mesa-dev \
  libglu1-mesa-dev git subversion libbz2-dev libreadline-dev libsqlite3-dev \
  libtiff5-dev
```
2. Navigate to the directory in which you want to build.
3. Get the version of `bootstrap.py` that contains Ben's secret blend of eleven herbs and spices:
```
wget https://raw.githubusercontent.com/benjaminhwilliams/cctbx_project/master/libtbx/auto_build/bootstrap.py
```
Also, note that if you already have a cctbx_project repo in `modules/cctbx_project`, you'll need to make sure that it's pointing to this fork to start with:
```
git remote set-url origin git@github.com:benjaminhwilliams/cctbx_project.git && \
  git fetch && \
  git reset --hard origin/master
```
4. Build the base.  Feel free to use any extra flags (see [the regular DIALS development build instructions](https://dials.github.io/documentation/installation_developer.html)), just as normal:
```
python bootstrap.py --builder=dials base
```
5. As usual, it will take a while.  Have a cup of tea.
6. Change the `cctbx_project` module directory so that git points to the true cctbx repo.  Of course, we want to be up to date with all the commits there, but we don't want to accidentally push the magic pixie dust in the forked-up `libtbx/auto_build/` and pollute the kosher `cctbx_project`.  This command will do things nicely for you (thanks Nick D!):
```
cd modules/cctbx_project/ && \
  git remote set-url origin git@github.com:cctbx/cctbx_project.git && \
  git fetch && \
  git reset --hard origin/master
```
7. Build the rest!  As above, use any extra flags you fancy.
```
python bootstrap.py --builder=dials hot update build
```
8. Again, it will take a little while.  Time for another cuppa!  Isn't this fun?
9. (¿Share and?) enjoy!

## All in one command

Feeling confident?  Here are all the above commands strung together with `&&`s into one great big mess you can copy and paste in a fire-and-forget frenzy of tea-drinking (or, better still, tidy up into a shell script):
```
sudo apt-get install build-essential curl python python-pip libmount-dev \
    libpcre3-dev gperf zlib1g-dev pkg-config xorg-dev libgl1-mesa-dev \
    libglu1-mesa-dev git subversion libbz2-dev libreadline-dev libsqlite3-dev \
    libtiff5-dev && \
  wget https://raw.githubusercontent.com/benjaminhwilliams/cctbx_project/master/libtbx/auto_build/bootstrap.py && \
  python bootstrap.py --builder=dials base && \
  cd modules/cctbx_project/ && \
  git remote set-url origin git@github.com:cctbx/cctbx_project.git && \
  git fetch && \
  git reset --hard origin/master && \
  cd ../.. && \
  python modules/cctbx_project/libtbx/auto_build/bootstrap.py --builder=dials hot update build
```

# Notes on the solution

## Explanation of packages installed with `apt-get`

The following packages have been prerequisites of a DIALS development build on Ubuntu since before the latest Long Term Support (LTS) release.  Here, they are listed with the reason for the dependency (thanks again to Nick D):

| Package              | Supports                     |
|----------------------|------------------------------|
| `curl`/`this`        | `bootstrap.py`               |
| `pkg-config`         | GLib/libffi & Fontconfig     |
| `xorg-dev`           | XRender (for Render package) |
| `libgl1-mesa-dev`    | wxPython                     |
| `libglu1-mesa-dev`   | wxPython                     |
| `libsqlite3-dev`     | Python SQLite support        |
| `libbz2-dev`         | Python BZ2 support           |
| `libreadline-dev`    | Python line niceties         |
| `zlib1g-dev`         | Python zip support           |
| `libtiff5-dev`       | dxtbx TIFF file reader       |

`libreadline-dev` is technically not required, but it makes Python's interpreter more legible.

The three new dependencies introduced in this guide are listed below, with the packages that require them:

| Package        | Supports                    |
|----------------|-----------------------------|
| `libmount-dev` | GLib (newer versions)       |
| `libpcre3-dev` | GLib (newer versions)       |
| `gperf`        | Fontconfig (newer versions) |

An explanation of the need for newer versions of the GLib and Fontconfig packages, and of the HarfBuzz and FreeType packages, follows.

## Updated packages in the build — what and why?

### GLib version 2.56.1

To overcome the GCC `Werror` issue, it is necessary to use GLib version 2.48 or higher, rather than the currently used 2.46.2 (i.e. just one stable release above what the `bootstrap.py` apparatus currently uses — GLib uses the old-school Linux even = stable/odd = development release numbering).  In the interest of minimising dependency hell, and in a desperate rush to get a working build on Ubuntu 18.04, I've bumped GLib to the latest stable version (2.56.1) in the `bootstrap.py` apparatus of this fork, rather than the more conservative approach of moving to version 2.48.  Two things to note:
1. Unfortunately, this introduces a new dependency on libmount (as of GLib version 2.49.5, see the [GLib release notes](https://github.com/GNOME/glib/blob/0b9cdf07f74c27f27670550844d0374ce2fa0bd6/NEWS#L942)), hence my installing `libmount-dev`.  An alternative would be to configure GLib with the option `--disable-libmount`.
2. As of GLib version 2.47.5, the system version of PCRE is used by default, instead of GLib's built-in PCRE (again, see the [GLib release notes](https://github.com/GNOME/glib/blob/0b9cdf07f74c27f27670550844d0374ce2fa0bd6/NEWS#L1265)).  For this reason, I have included `libpcre3-dev`, to provide a suitable system version.  An alternative would be to configure GLib with `--with-pcre=internal` when building it.

### Fontconfig version 2.13.0

See [cctbx/cctbx_project issue #85](https://github.com/cctbx/cctbx_project/issues/85) and the notes above.

Fontconfig versions 2.12.2 and newer introduce a build-time dependency on GNU gperf.  For now, the workaround has been to install this with `apt-get` (in step 1 above).  A longer term solution probably requires this package to be included in the DIALS development build.

### FreeType version 2.9.1

Upgrading to Fontconfig from version 2.11.1 to version 2.13.0 seems to require FreeType to be upgraded too.  Again, I've opted for the latest stable version, which takes us from 2.6.3 to 2.9.1.

### HarfBuzz version 1.8.1

The above changes appear to be all that is necessary to install a DIALS development build on a clean Ubuntu 18.04 set-up.  However, for fellow DIALS/DLS developer [@jmp1985](https://github.com/jmp1985), who was upgrading Ubuntu from the previous 16.04 LTS, the DIALS development build fell over when installing HarfBuzz, so I bumped it from version 1.1.3 to version 1.8.1.  Subsequent testing suggests that this may not have been necessary after all, and may simply have been a case of dependency hysteresis.  For now, I've left it in this fork.