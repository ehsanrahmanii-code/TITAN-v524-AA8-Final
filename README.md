# TITAN 5.2.4 AA8 Final

Exact same method as successful **AA7** builds.

**Critical fix:** AA8 source locks both `config.py` and `app/__init__.py` to require the Python package to live inside `/storage/emulated/0/AA8`. That is impossible with Chaquopy. Both files are rewritten at build to the **AA7 pattern** (data folder separate from package).

- Data: `/storage/emulated/0/AA8`
- Port: **11391**

## Build
1. Upload `TITAN524_AA8_ROOT.zip` to repo root
2. Actions → Build → Run workflow once
3. Install new APK (uninstall old first)
