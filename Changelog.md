# Changelog entry

## v0.1.15-beta
- Launch testssl.sh when 443 detected
- (TO TEST) Included a consent function to capture when user might want to do OSCP so that tools like metasploit don't run
- (TODO) Launch dnscan.py when domain passed as arg

## v0.1.14-beta
- Updated README.md to show how the binary can be self-built
- Fixed multi-target function to show correct strings to stdout

## v0.1.13-beta
- Implemented --top-ports flag, reducing drastically scanning times!
- Ran gofmt -s in throughout the codebase

## v0.1.12-beta
- Modified portsIterator.go
  - Added comments to each function to improve readability
  - Added scanning port 593 to MSRPC's enumeration function
  - Correctly configured Rsync's enumeration function to point towards port 873
  - Cleared TODO: Implemented showmount and mount for NFS
- Improved flow chart on README.md

## v0.1.11-beta
- Refactored the HTTP enumeration function in portsIterator.go
  - Fixed a bug that created a bottleneck
  - Fixed output from dirsearch

## v0.1.10-beta
From now on changelog messages will be less precise
- Added GoDoc badge to README.md
- Fixed several errors in utils.Install() when installing enum4linux-ng that made the installation fail
- Simplified a redundant return statement in utils.checkToolExists()
- Improved message presented to the user when waiting for main Nmap scan to finish

## v0.1.9-beta
- Refactored functions to increase maintainability
  - Refactored the entirety of internal/portsIterator/portsIterator.go
    - Created 21 new functions, one per enumerated protocol
    - Left the switch case statement clean with only 1 function call
  - Refactored func InstallMissingTools()
    - Created func getKeyTools()
  - Refactored func runTool()
    - Created func printToolSuccess()
  - Modified all functions of internal/scans/scans.go

## v0.1.8-beta
- Refactored all files to eliminate debug strings and replace for OptVVerbose when applicable to increase maintainability

## v0.1.7-beta
- Rewrote func installEnum4linuxNg(), splitting it to increase maintenability
  - Created new func enum4linuxNgPreReqs()
  - Created new func gitCloneCmd()
  - Created new func pipInstallCmd()
  - Created new func runCmd()

## v0.1.6-beta
- Rewrote the whole application using packages to enable `go get`
  - Binary compiled without errors but further testing is required

## v0.1.5-beta 

- Added impacket-rpcdump to list of installable tools
  - Modified func aptGetInstallCmd()
  - Modified func installMissingTools()
- Code hygiene: improved code readability deleting redundant comments and taking out redundant else statements
  - Modified func checks()
  - Modified func checkToolExists()
  - Modified func main()
  - Modified func targetInit()
  - Modified func runTool()

## v0.1.4-beta

- Added metasploit-framework, nbtscan-unixwiz and responder-RunFinger to list of installable tools
  - Modified func aptGetInstallCmd()
  - Modified func installMissingTools()
- Avoided an unintentional bottleneck while calling func runRangeTools()
  - Modified func runRangeTools()
  - Modified func runTool()
  - Modified func cidrInit()
  - Created func callEternalBlueSweepCheck()
- Changed the way phases are notified
  - Deleted func printPhase()
  - Modified all functions printing phases

## v0.1.3-beta

- Changed the last phase to throw a more accurate message
  - Modified func main()
  - Modified func finishLine()
  - Modified func targetInit()
  - Added new global bool "interrupted"

## v0.1.2-beta

- Added a mutex to avoid an annoying race condition that saw output being mixed on the terminal
  - Created global outputMutex
  - Modified func printCustomBiColourMsg()
- Changed the directory busting flow, now dirsearch is called for a light enumeration without need for the -b flag
  - Added dirsearch as a requirement
  - Modified func portsIterator()
- Added new ideas to the README.md to do list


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