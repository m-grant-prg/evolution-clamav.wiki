After package installation Evolution needs to be instructed on how to use these scripts. They are setup as incoming mail filters.

* Determine where the scripts have been installed. This will almost certainly be /usr/bin or /usr/local/bin but can be discovered by typing:-
	* 'which evolution-clamav.sh'

* Open Evolution

* Go to "Edit" > "Message Filters"

* Click "Add"

* Apply following settings:

	* Rule Name: ClamAV (or anything else)
	* Click "Add Condition"
	* Select "Pipe to Program"
	* Then using the location determined above, either:
		* Select the evolution-clamav.sh file for foreground scanning
		* or
		* Select the evolution-clamavd.sh file to use the daemon
	* Select "does not return"
	* Enter "0"
	* Click "Add Action"
	* Choose "Delete"

* Click "OK"
