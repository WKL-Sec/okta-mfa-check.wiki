A few prerequisites are required to use the script to the fullest.

* Valid OKTA Accounts
* Python3
* OKTA URL Target
* Selenium Python
* ChromeDriver


Help Message
```
optional arguments:
  -h, --help            show this help message and exit
  -U USERNAMEFILE, --usernamefile USERNAMEFILE
                        Text file containing list of usernames
  -P PASSWORDFILE, --passwordfile PASSWORDFILE
                        Text file containing list of passwords to match each line of usernames in file
  -u USERNAME, --username USERNAME
                        Username to test for MFA
  -p PASSWORD, --password PASSWORD
                        Password for Username to test MFA
  -d CHROMEDRIVERPATH, --chromedriverpath CHROMEDRIVERPATH
                        Chromedriver path to use with selenium
  -x URL, --url URL     OKTA URL to be tested against: https://stigs.okta.com
  -o [OUTFILE], --outfile [OUTFILE]
                        Outfile to Log file. Default log file set in current dir.
  -t [TIMEDELAY], --timedelay [TIMEDELAY]
                        Set time delay for OKTA /user/settings/account page to load. Default is 7 seconds
  --proxy PROXY         Set proxy server for selenium. Ex: 11.456.448.110:8080
```
