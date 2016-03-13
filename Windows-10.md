Windows 10 is a different beast from all Windows versions of the past. There is a lot more that must be done to improve performance and mitigate spying.

== Applications ==

=== Classic Shell ===

For users who are not used to new start menu interface, [Classic Shell](http://www.classicshell.net/) is a nice fix (it's more helpful on Windows 8, however.

=== Uninstalling built-in applications suite ===

Win 10 comes with many applications preinstalled. Not only do these applications take up unnecessary space on the hard drive, a couple of them are heavily resource intensive (Cortana and Windows defender).

1. Open a PowerShell window with Administrator privileges.
2. Issue: `Get-AppxPackage | Select Name, PackageFullName` to get a list of all the installed packages on the system.
3. Remove the desired packages with `Remove-Appxpackage <PackageFullName>` (second column).