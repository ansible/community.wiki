`Intro windows`

`old docs have moved to ...`

`Windows Setup`

`Follow these steps to get connected to your windows hosts.`

`Use a flowchart to choose auth and connection settings which are then documented on separate focused pages.`

`Windows Next Steps`

`Once you have successfully connected to your windows hosts, its worth understanding some differences between linux and`
`windows before you dive in and start automating your windows systems.`

`This will help you 'go with the grain' and avoid windows-specific gotchas.`

`Windows paths - understand how to construct paths when running ad-hoc ansible command and when writing playbooks.`

`Common Error messages.`
	`'Access is denied'  `
	`This very generic error message is all too common.`
	`Access can be denied not just to files, but also, registry keys, certificates, processes (users)?`
		`Debugging 'Access is denied' errors`
			`'procmon' - sysinternals tools`
		

`WinRM restrictions - read this to understand the limitations that WinRM imposes and the strategies available for escaping WinRM's restrictions`

	`winrm is not ssh`
	`you have a batch logon, not an interactive user (usually)`
		`no gui`
			`.msi installers sometimes need telling not to try and pop up user dialogs`
	`things winrm doesn't want you to do`
		`run windows updates`
		`configure winrm`
	`escaping winrm restrictions`
		`become runas`
		`psexec`
		`scheduled tasks`
		`autologon`
		

`Windows Installers (.msi) files`
	`not all installers are created equal`
	`various different technologies are used to create windows installers, with varying degrees of support for fully unattended installation.`
		`there is a good overview of the various switches you may or may not need to pass to win_package in order`
                `to persuade installers not to attempt to pop up a gui component (which will hang indefinitely) here: http://unattended.sourceforge.net/installers.php`
	`use product id if you can`
		`get the product id from the registry or using `
			`Get-WmiObject Win32_Product | Format-Table IdentifyingNumber, Name - win_installed_facts`
	`local install .msi files if you can`

`Starting long-running programs`
	`options`
		`async with poll: 0`
		`schedule a task`
		`wrap programs as a service`
			`may need to rejig your program for debugging purposes - logging to file is likely the best option`

`Powershell`
	`Powershell is microsoft's scripting language intended for administration.  It is worth being a little familiar with it`
	`powershell primers`
		`lunchtime read: https://developer.rackspace.com/blog/powershell-101-from-a-linux-guy/`
		`useful reference when you need the powershell equivalent of a bash command: https://www.gitbook.com/book/devops-collective-inc/a-unix-person-s-guide-to-powershell/details`
	`powershell gotchas`
		`https://www.gitbook.com/book/devops-collective-inc/the-big-book-of-powershell-gotchas/details`
	`powershell 1 liners  `
		
	
	`Is a hotfix installed? (just an example from 2.5 use win_hotfix_facts )`

	`- win_command: Get-Hotfix -Id KB299662 -ErrorAction SilentlyContinue`
          `register: hotfix_result`
          `ignore_errors: yes`


	`- debug:`
             `msg: hotfix installed`
          `when: hotfix_result.rc != 1`


`---- THiNGS TO ADD TO EXISTING WORDS`

`use hostnames in your inventory, rather than ip addresses.  Particularly for kerberos auth.`
