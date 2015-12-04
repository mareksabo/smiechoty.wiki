## Welcome to the smiechoty wiki!
This project was developed for downloading and storing jokes. This repository contains multiple sripts which enable retrieving and storing jokes to database.

# What are these scripts used for?

* `create_links.sh`: Script which retrieves from [http://www.funny.sk](http://www.funny.sk) links to jokes from current month. New links are added to `links.txt` file.

* `download_funny.sh`: For all new links, it creates new .txt files with the joke content. The name of the file is used from link, if that file already exists, it adds random unique number to it. Information mail about duplicates is sent, too. Last line of the file defines the category of the joke. If the joke is incorrect and not parsed, the empty joke is detected and the mail is sent.

* `fill_database.sh`: Script goes through all new text files which are parsed and inserted into database. If the category of the joke is new, it is also created. The poblem with insertion is detected and logged into file.

* `jokes_eq_links.sh`: Checks if the number of links equals the number of jokes in the database. If the number does not equal, an email is sent.

* `delete_all.sh`: Clears database and text files. Usually, the `create_links.sh` is run afterward.

* `check_links.sh`: Checks if the links have their .txt files, does not check duplicates. If the log file `insert_error.txt`including database insertion problems exists, it sends an email. Can be run as a cron job.