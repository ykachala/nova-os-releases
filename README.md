# NOVA OS: versions

Finished versions of NOVA, a small operating system for 64-bit PCs. An installed NOVA updates itself from here. Type this in Terminal:

```
update https://github.com/ykachala/nova-os-releases/releases/latest/download
```

After that, `update net`, or From the network in Install, is enough. NOVA never looks for new versions by itself.

Each version has three files:

- `nova.update`: the version. It is signed, and NOVA refuses it if anything in it was changed. It does not start a PC by itself.
- `nova.txt`: its number and size.
- `LICENSES.txt`: the licences of the libraries and fonts in it.

NOVA is an experiment. Most of it was only tested in a simulator, so keep a copy of what matters to you.
The source code is not public.
