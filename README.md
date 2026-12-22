# Irrlicht Upstream
An unmodified, unofficial mirror of the Irrlicht engine for use as a git submodule, with branches for version 1.8.5, 1.8.6, and 1.9-trunk.

## Branches

| Branch | Upstream SVN Path | Status | Description |
| :--- | :--- | :--- | :--- |
| **`1.8.5`** | `tags/release-1.8.5/` | Frozen | Official Irrlicht 1.8.5 release snapshot. |
| **`1.8.6`** | `branches/releases/1.8/` | Auto-synced | Irrlicht 1.8.5 plus post-release 1.8.x maintenance commits. See [changes.txt](https://sourceforge.net/p/irrlicht/code/HEAD/tree/branches/releases/1.8/changes.txt) for version confirmation. |
| **`1.9-trunk`** | `trunk/` | Auto-synced | Active Irrlicht 1.9 development branch. |

## Notes

- Only the `main` branch contains this `README.md` and `.github/` workflow files, all other branches are unmodified from their original import.
- git branch `1.8.6` is the recommended branch to use for projects making use of the Irrlicht engine.
- Active branches are synchronised once a week, however it is still recommended to check last commit time for confirmation. (e.g Last week)

## Using as a Git Submodule

Add the repository to your project and track your preferred branch (for example, `1.9-trunk` or `1.8.6`):

```bash
git submodule add -b 1.9-trunk https://github.com/DeviousMalcontent/Irrlicht-Upstream.git external/irrlicht
git submodule update --init --recursive
```

To pull newer upstream commits into your parent project later:

```bash
git submodule update --remote external/irrlicht
```

### Notes for adding new branches

SVN root is: ```https://svn.code.sf.net/p/irrlicht/code/```

Use commands like this:

Branch for version 1.8.5 based off:
```git svn clone -r HEAD https://svn.code.sf.net/p/irrlicht/code/tags/release-1.8.5/ irrlicht-1.8.5-git```

Branch for version 1.8.6 based off:
```git svn clone -r HEAD https://svn.code.sf.net/p/irrlicht/code/branches/releases/1.8/ irrlicht-1.8-git```

Branch for version 1.9-trunk based off:
```git svn clone -r HEAD https://svn.code.sf.net/p/irrlicht/code/trunk irrlicht-trunk-git```

### To Do:
- Add branch for [`ogl-es`](https://svn.code.sf.net/p/irrlicht/code/branches/ogl-es/)
