ClickerData
===========

config\settings.ini
  Production settings, progress snapshot and Lua access token.

config\settings.local.ini
  Local-test settings for the 127.0.0.1 API. Kept separate from production.

Both settings files may contain a Lua access token.
  Do not publish or send this file to other people.

assets\
  Images and other visual resources used by Clicker.

assets\shop-icons\*.png
  The 24 product icons used by the web admin picker and the in-game shop.

assets\shop-icons.svg / assets\shop-icons.png
  Vector source and generated atlas for the product icon set.

cache\
  Re-creatable local cache. Its contents may be removed while the game is closed.

updates\
  Temporary update downloads, a backup named after the running script, and migrated legacy files.

Clicker.lua remains in the moonloader root because MoonLoader loads it from there.
