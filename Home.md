# Changelog Wiki


## v0.1.1-beta

- Modified the application to fully erase the dependency of "locate", as "updatedb" takes ages:
  - Deleted "updatedb" and "locate" from installMissingTools()
  - Deleted func updatedb()
- Added "nikto" and "whatweb" to installMissingTools()
- Improved help flag
  - Created new function printUsageExamples()
- Added -i / --install flag
  - Modified func checks()
- Improved getWordlists()
  - Created global variable wordlistsLocated
  - Added check for wordlist snmp.txt



## v0.1.0-beta

Ported tool from Bash to Go
