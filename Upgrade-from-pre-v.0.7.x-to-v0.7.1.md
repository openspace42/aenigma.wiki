## What is this about and who's affected

It's about a delicate situation regarding existing aenigma users currently running any version *prior and NOT including* to v0.7.0. If you're on v0.7.0-beta, this affects you as well in the exact same way. However, if you're on v0.7.0 stable, skip the entire article and wait until v0.7.1 stable release, after which you'll be able to upgrade normally with `aenigma-upgrade`, until then don't do anything.

## Background:

On 12/jun/2019, shortly after the v0.7.0 stable release, and on the verge of the v0.7.1 stable release, but just before it was ready, this happened:

```
VERY IMPORTANT: Hi guys and girls using aenigma! If you're running on Ubuntu 18, absolutely do *NOT* run any kind of apt upgrade from now until further notice. A new version of openssl [v1.1.1] was released today on the Ubuntu repo and this will break TLS in ejabberd for you until we update it. Right now we use the jabber.at repo for ejabberd which however hasn't released updates in some months, so this is probably the ideal time to switch to a direct-building provisioning method which I will start working on tomorrow. This will be a pretty invasive change but it will be handled - hopefully - seamlessly by aenigma. In the mean time simply refrain from doing anything on your Ubuntu 18 aenigma servers, no apt upgrades, no aenigma upgrades/reinstalls [as those will trigger an apt upgrade automatically].
```

After some days of work, on 17/jun/2019:

```
Hi all! It seems like we have a functioning ejabberd installer from DEB package, now testing out migration from old repo-based ejabberd to deb-based ejabberd, which will also upgrade the version from 18.12.1 to 19.05.

aenigma v0.7.1, when ready, will bring deb-based ejabberd v19.05 and nginx-handled xmpp uploads. To upgrade to v0.7.1 it is *absolutely essential* to first upgrade to v0.7.0, as - out of a streak of pure luck - we introduced postgresql backend in v0.7.0, separating the database data from the ejabberd installation. This means we can entirely purge ejabberd from the system without any data loss, which is essential for the migration.

However, if you perform any kind of re-installation, aenigma will trigger an apt upgrade and your system will install openssl v1.1.1, therefore breaking ejabberd until you upgrade to aenigma v0.7.1.
```

## How to work your way out of this and upgrade to the other side ;]

Again, this affects *anyone* running *any version* of aenigma **except v0.7.0 stable**. If you're running v0.7.0 stable, don't do anything for now.

Therefore [TL;DR] when you decide to upgrade your aenigma instance, follow these instructions, and write me on xmpp:aenigma@xc.aenigma.xyz before you do anything if you want so we can verify together that you're doing everything perfectly.

This is a little tricky, but hopefully as we get towards v1.0 we'll never have any of these issues again:

```
cd
if [ -d ~/aenigma ]; then rm -r ~/aenigma; fi
git clone https://github.com/openspace42/aenigma
bash aenigma/setup -d "v0.3.14-beta.2" -p "v0.7.1-beta.2" ### read following instructions immediately after issuing this command before proceeding with the setup.
```

When prompted:

1. skip the introduction
2. press to continue if you are warned about an incomplete installation
3. run one last backup before continuing when prompted

After you see the aenigma logo splash screen, when you're asked 