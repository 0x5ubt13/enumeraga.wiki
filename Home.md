# Changelog Wiki

## v0.1.1-beta

- Added -i / --install flag
  - Modified func checks()
  - Modified the application to fully erase the dependency of "locate", as "updatedb" takes ages:
  - Deleted "updatedb" and "locate" from installMissingTools()
  - Deleted func updatedb()
  - Modified func checkToolExists()
  - Added "nikto" and "whatweb" to installMissingTools()
- Improved help flag
  - Created new function printUsageExamples()
- Improved func getWordlists()
  - Created global variable wordlistsLocated to avoid running func getWordlists() more than once
  - Added check for wordlist snmp.txt
  - Modified runRangeTools() to reflect the change
- Improved overall readability of the program
  - Added new comments
  - Cleaned up statements

## v0.1.0-beta

Ported tool from Bash to Go
