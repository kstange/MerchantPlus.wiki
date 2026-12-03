This page contains the full release history for Merchant Plus from initial release to present.

# Version 12.1.7.1

- Fixed an issue where the new tab button for TSM overlaps with the Merchant Plus tab button

# Version 12.1.7.0

- Updated TOC for Retail 12.1.7

# Version 12.1.5.0

- Fixed an issue causing all regular items to show as collectable or restricted on Forever

# Version 12.1.0.2

- Updated TOC for Retail 12.1.5 (PTR)

# Version 12.1.0.1

- Updated TOC for Forever 1.60.1 (beta)

# Version 12.1.0.0

- Fixed a bug that prevented MerchantPlus from loading correctly in 12.1.0
- Updated TOC for Retail 12.1.0

# Version 12.0.7.0

- Updated TOC for Retail 12.0.7
- Added frFR (French) translation from Tulsow
- Updated zhCN (Simplified Chinese) translation from 7peanuts

# Version 12.0.5.2

- Fixed an error that could occur when reloading the UI due to background item loading

# Version 12.0.5.1

- Fixed an error that could occur on merchants containing currency items when the Collectable column is shown
- Fixed missing quality colors for currency items
- Fixed profession recipes showing as unavailable when they are known

# Version 12.0.5.0

- Updated TOC for Retail 12.0.5

# Version 12.0.1.1

- Fixed unavailable profession recipes showing as restricted if they craft an item that requires a known profession to use
- Fixed an error caused by broken decor items -- these items will not show as collectable because they can't be looked up in the catalog

# Version 12.0.1.0

- Refactored item type detection for collected status since Blizzard frequently puts items in the wrong categories
- Fixed collected status for transmog appearances in Midnight
- Fixed collected status for profession recipes in Midnight
- Added support for collected status of Decor items
- Changed appearances to show as collected if the appearance has been obtained from another item (fixes #12)

# Version 12.0.0.1

- Updated TOC for Retail 12.0.1 (beta)

# Version 12.0.0.0

- Fixed display of items with crafting qualities

# Version 11.2.7.0

- Replaced usage of deprecated function that was removed in 12.0.0
- Updated TOC for Retail 11.2.7
- Updated TOC for Retail 12.0.0 (beta)

# Version 11.2.5.0

- Updated TOC for Retail 11.2.5

# Version 11.2.0.1

- Updated zhTW (Traditional Chinese) translation from Pili

# Version 11.2.0.0

- Updated TOC for Retail 11.2.0

# Version 11.1.7.0

- Updated TOC for Retail 11.1.7

# Version 11.1.5.0

- Updated TOC for Retail 11.1.5
- Fixed a rare error caused by merchants selling things like currencies that have no item ID

# Version 11.1.0.2

- Added a missing translatable word reported by ZamestoTV

# Version 11.1.0.1

- Added ruRU (Russian) translation from ZamestoTV

# Version 11.1.0.0

- Updated TOC for Retail 11.1.0 (PTR)
- Fixed an error that sometimes occurs upon opening the first merchant per session

# Version 11.0.7.0

- Updated TOC for Retail 11.0.7
- Added Expansion merchant column that shows which expansion items are associated with
- Added an option to show the stack size after the name of each item
- Added a new section for Column Options to make room for options that are coming soon
- Added some invalid pets from the Anniversary event to the filter list
- Fixed a logic error when sorting that could sort in reverse incorrectly

# Version 11.0.5.1

- Fixed handling of temporary mounts like Magic Broom that can't be collected

# Version 11.0.5.0

- Updated TOC for Retail 11.0.5
- Added koKR (Korean) translation from hinski

# Version 11.0.2.0

- Fixed a failure when switching from the Buyback tab, buying a merchant item, then trying to buy another one
- Fixed an issue where after buying back an item from the Buyback tab, then buying a merchant item, the quick buyback button would no longer display the correct item
- Fixed an issue where a buyback price could appear on the quick buyback button even though default UI no longer supports it
- Removed compatibility code related to Dragonflight

# Version 11.0.0.1

- Added an option to set the width of the merchant window
- Changed equipment that a character can't equip to appear as collectable instead of restricted
- Fixed detection of collectable toys that are in the Consumable category instead of Miscellaneous

# Version 11.0.0.0

- Updated TOC for Retail 11.0.2 (beta)

# Version 10.2.7.1

- Updated for initial Retail 11.0.0 compatibility

# Version 10.2.7.0

- Updated TOC for Retail 10.2.7
- Updated for future API deprecations; no functional changes

# Version 10.2.6.0

- Updated TOC for Retail 10.2.6

# Version 10.2.5.0

- Updated TOC for Retail 10.2.5

# Version 10.2.0.1

- Updated zhCN (Simplified Chinese) translation from kuaishan

# Version 10.2.0.0

- Updated for Retail 10.2.0
- Fixed collectable status for toys that are mislabeled as pets (tflo)
- Fixed collectable status for upgradable armor with multiple appearances

# Version 10.1.7.0

- Updated for Retail 10.1.7
- Added support for the built-in Sell All Junk Items button

# Version 10.1.5.3

- Fixed the Buyback button position after switching from the Buyback tab with the ElvUI skin enabled

# Version 10.1.5.2

- Added support for ElvUI when the Merchant Frame is skinned
- Updated zhTW (Traditional Chinese) translation from BNS333

# Version 10.1.5.1

- Added zhCN (Simplified Chinese) translation from ekrid1107
- Added zhTW (Traditional Chinese) translation from ekrid1107

# Version 10.1.5.0

- Updated for Retail 10.1.5
- Added merchant column: Collectable - shows whether an item is known or if it can be collected
  - Supports Gear, Cosmetics, Ensembles, Pets, Mounts, Toys, Heirlooms, Recipes, Drakewatcher Manuscripts (Dragonriding)
  - Please report anything that isn't handled properly; merchant and item data have evolved over many expansions
- Fixed loading issues caused by a library that was missing unless another addon provided it
- Fixed inverted sort arrow in column headings (#3)
- Fixed a layout issue related to the built-in Sell All Junk Items button coming in 10.1.7

# Version 10.1.0.0

- Initial stable release
- Updated for Retail 10.1.0

# Version 10.0.7.3-beta

- Changed Item and Price columns to always be required
- Fixed an error caused by changing columns before a merchant has been opened

# Version 10.0.7.2-beta

- Added options to select which columns are shown
- Added merchant columns: Index, ID, Type, and Subtype
- Fixed errors when trying to look up items before they are cached

# Version 10.0.7.1-beta

- Fixed various sources of taint on the Merchant Frame, which should prevent Action Blocked errors

# Version 10.0.7.0-beta

- Initial Release
