When importing high volumes of data it is much more efficient to run the import from the command line.

Here is an example of how to run an import from the command line on a Windows Server, assumption is that the PHP.EXE is on the PATH and that the CSV you wish to process is in the root folder on drive c:\

* Login to Moodle as an admin
* Create a new category this will be the "parent" where all the new categries in the file will be created.
* Make a note of the unique categoryid that Moodle assigns. You can see this in the URL https://hostname/moodle/course/management.php?**categoryid=2**
* Open an admin command prompt
* Change into the moodle directory
* Run `php.exe "admin\tool\uploadpage\cli\uploadpage.php" --source="C:\import.csv" --categoryid=2`
* The script will report its progress to the command prompt and provide a summary once completed.

