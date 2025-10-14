# [PREAMBLE]

	Thanks for taking interest in cli.de! This project will be a command
	line interface (CLI) desktop environment. While there is not a window
	manager, obviously, the ability to switch between "desktops" can be
	achieved using the familiar Ctrl+Alt+F# key combination, acting as
	somewhat of a substitution. The rest of the system will enable a user
	to perform all the tasks found in a typical graphical interface. In
	fact, this project is slated to become the future foundation for our
	complimentary GUI desktop environment, web.de. Currently this project
	is only a partial mockup of what it will become. Those interested can
	download and navigate to the following areas: Device, Desktop, Info,
	and State. Some of those menu actions can be viewed as well.

		TODO
		- Complete the entire mockup
		- Migrate the code from web.de to perform the actual tasks
		- Institute "desktop" cycling keys (Win+Tab, Win+Shift+Tab)
		  while retaining direct access using Ctrl+Alt+F# keys
		  https://askubuntu.com/questions/147128/change-default-tty-shortcut




# [FOR THE IMPATIENT]

	To Install:
		1. Nothing yet to install

	To Use:
		1. cd /path/to/cli.de
		2. ./cli.de

	To Exit:
		1. Press the Ctrl+C keys
		2. Navigate to the "State" screen and use any Action there




# [DESIGN GOALS]

	The initial plans behind this project are to have a single shell script
	named "cli.de" that will act as the interface for the user. All the
	actual functionality will be in various library scripts (under /lib)
	to maintain readability and keep the size of cli.de to a minimum. Each
	library should be aptly named (e.g. alerts.sh, communication.sh, ...).
	In addition to these guidelines, the libraries should be able to output
	in both text and XML formats so they can be used with our complementary
	project, web.de. Between these two projects, any device should have a
	well-structured interface to accomplish any normal or administrative
	task by its users.




# [FUTURE DEV TIMELINE]

	Since we are working with several many projects (13 on github alone),
	we are going to provide an anticipated timeline of releases using
	internal staff. Obviously outside contribution will advance these
	forecasted dates.

	2025 Oct - completion of ModuleMaker for webWorks
	2025 Dec - migration of existing webWorks modules using ModuleMaker
	2026 Jan - migration of Tracker into webWorks and deprecation of
	           of standalone project
	2026 Feb - update paged to 2018 code base from ACME
	         - update pax to work with (TC) TinyCore Linux
	         - apply any patches for bug fixes to existing projects
	2026 Mar - update web.libs for dittodata and web.de
	2026 Jul - move code from web.de into cli.de and update the former
	           to use the latter via XML communication
	2026     - rest of 2026 tbd

