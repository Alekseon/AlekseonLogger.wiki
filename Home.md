# How to use it
With this tool you can easy add some logs in magento 2 in any place in code just by adding line:
`\Alekseon\Logger\Logger::info(MESSAGE, LOG_FILE_NAME);`

***

* MESSAGE, can be any string 
* LOG_FILE_NAME, is optional, if its not provided then log file is: "alekseon.log"

Your log will in file /var/log/LOG_FILE_NAME